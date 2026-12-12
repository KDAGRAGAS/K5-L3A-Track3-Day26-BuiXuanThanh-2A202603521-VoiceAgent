# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

```text
Mic ─► WebRTC ─► Silero VAD ─► STT (gpt-4o-transcribe) ─► LLM (gpt-4.1-mini) ◄──► search_knowledge
                                                              │                     (knowledge/faq.md)
Loa ◄── WebRTC ◄──────────── TTS (gpt-realtime-2.1-mini) ◄────┘
                                                              └─► logs/transcript-<session>.jsonl
```

Âm thanh từ trình duyệt (`localhost:7860/client`) đi qua WebRTC vào pipeline Pipecat
([`src/voice_agent/bot.py`](src/voice_agent/bot.py)). Silero VAD quyết định khi nào người dùng nói
xong; STT chuyển câu nói thành chữ; LLM gọi tool `search_knowledge` để tra tài liệu rồi trả lời;
TTS đọc câu trả lời. User aggregator và assistant aggregator ghi từng lượt vào transcript JSONL.

**Domain:** hướng dẫn thủ tục cấp hộ chiếu phổ thông ở trong nước (tại Công an cấp tỉnh).
**Người dùng mục tiêu:** công dân sắp làm hộ chiếu lần đầu, làm lại hoặc làm cho con, kể cả người
lớn tuổi không quen tra cứu trên web.
**Phạm vi trả lời:** điều kiện cấp, chọn loại có chip, nơi nộp, nộp trực tuyến, hồ sơ và tờ khai,
ảnh, thời gian giải quyết, lệ phí, các bước, giờ làm việc, nhận qua bưu điện, trẻ em dưới 14 tuổi,
người mất năng lực hành vi, thời hạn hộ chiếu, đổi hộ chiếu sắp hết hạn, trình báo mất, cấp lại,
hồ sơ thiếu, căn cứ pháp lý. Ngoài phạm vi: visa nước ngoài, vé máy bay, căn cước, giấy phép
lái xe, thủ tục ở cơ quan đại diện tại nước ngoài.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi`, `STT_PROMPT` để trống | Nhận đúng thuật ngữ tiếng Việt của domain. `STT_PROMPT` bị bỏ vì STT lặp lại từ trong prompt khi gặp tạp âm (cấu hình 1, mục 4) |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0`, `LLM_MAX_TOKENS=150` | Gọi tool ổn định, TTFB 0.5–1.2 s. Temperature 0 để bám sát câu chữ trong tài liệu; 150 token đủ cho 3 câu nói |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `TTS_VOICE=marin`, `TTS_SPEED=1.0` | Streaming, TTFB 0.1–0.9 s; giọng đọc tiếng Việt rõ |
| VAD / turn-taking | Silero VAD + turn analyzer của Pipecat | `VAD_STOP_SECS=0.4`, `VAD_CONFIDENCE=0.8`, `ALLOW_INTERRUPTIONS=true` | 0.2 s cắt câu khi người dùng ngập ngừng (cấu hình 2); 0.4 s giữ được câu. Confidence 0.8 bớt nhận tạp âm nhỏ |
| Knowledge base | 20 mục, nguồn: trang thủ tục của Chính phủ (14/7/2026, Quyết định 4245/QĐ-BCA) và Luật 49/2019 | `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | Top-k 1 làm một lần tìm sai thành câu trả lời sai; top-k 3 làm LLM trộn nhiều mục. Ngưỡng 0.2 giữ nguyên để khớp CI |

## 3. Grounding và an toàn

- **System prompt** ([`prompts.py`](src/voice_agent/prompts.py)) bắt buộc: trả lời bằng tiếng Việt,
  không markdown hay emoji, tối đa 3 câu; với mọi câu hỏi kiến thức phải gọi `search_knowledge`
  trước (kể cả khi chủ đề đã được nhắc trong hội thoại) và chỉ dùng thông tin tool trả về; nếu
  kết quả không nêu đúng điều được hỏi thì coi như `found=false`, không suy đoán và không áp điều
  kiện của trường hợp này sang trường hợp khác; không nói câu đệm kiểu "đợi mình tìm"; câu mơ hồ
  vẫn gọi tool trước, chỉ hỏi lại khi `found=false`. Hai quy tắc cuối được thêm sau khi đánh giá
  CP5 phát hiện bot bịa thời hạn và bỏ qua tool (`docs/EVALUATION.md` mục 4).
- **Tool** ([`tools.py`](src/voice_agent/tools.py)) luôn trả về `found`. Khi không có mục nào đạt
  `KB_MIN_SCORE`, kết quả là `found=false` và danh sách rỗng, nên LLM không có dữ liệu để bịa;
  prompt yêu cầu nói câu từ chối cố định rồi gợi ý chủ đề khác.
- **Giữ cho retrieval không lệch:** mọi mục đều về hộ chiếu phổ thông, nên KB không ghi
  "phổ thông" trong heading và câu trả lời. Trước khi sửa, truy vấn LLM tự viết lại
  ("giấy tờ làm hộ chiếu phổ thông") bị kéo về mục "Ai được cấp…" (cấu hình 2).
- **Lỗi grounding còn quan sát được:** ở baseline, LLM thêm "chứng minh nhân dân" vốn không có
  trong tài liệu, và đôi khi khẳng định "hiện nay 200 nghìn" dù tài liệu nêu hai mức lệ phí.
  Ở cấu hình 1 và 3, tool trả về đúng mục Hồ sơ và lỗi này không xuất hiện. Ở cấu hình 2 tool
  trả về nhầm mục "Ai được cấp…" (không có danh sách giấy tờ) và lỗi xuất hiện lại: LLM tự lấp
  chỗ trống bằng kiến thức riêng khi mục được trả về không chứa câu trả lời.
- **Log:** transcript chỉ ghi chữ (vai, nội dung, thời điểm, cờ `interrupted`), không ghi audio,
  không ghi API key. Log terminal ghi truy vấn tool, `found` và điểm cao nhất. Thư mục `logs/`
  nằm trong `.gitignore`; chỉ trích đoạn transcript đưa vào `docs/EVALUATION.md`.

## 4. Thí nghiệm tuning

**Cách đo.** Script đọc log server Pipecat, lấy thời điểm `User stopped speaking` (lúc turn đã
được chốt) đến `Bot started speaking` của lượt đó. Độ trễ người dùng cảm nhận lớn hơn khoảng
`VAD_STOP_SECS` (thời gian im lặng chờ trước khi chốt turn). Mỗi cấu hình hỏi cùng 5 câu: giấy tờ,
lệ phí (có ngắt lời), con 5 tuổi, mất hộ chiếu, visa Nhật (ngoài phạm vi). Latency trung bình tính
trên lượt đầu tiên STT nghe đúng của mỗi câu. Ngày đo 12/12/2026, cùng máy và cùng mạng.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`): top-k 3, temp 0.3, 300 token, VAD 0.2 / 0.7 | 3.56 (+0.2 VAD) | 0 | 3/4 | Thiếu câu mất hộ chiếu. LLM thêm "chứng minh nhân dân" không có trong KB. STT ra chữ Trung, Đức, Thái khi có tạp âm |
| 1 | `STT_PROMPT` từ khoá hộ chiếu, `VAD_CONFIDENCE=0.8` | 3.26 (+0.2 VAD) | 0 | 5/5 | Hết chữ nước ngoài, câu 1 đúng KB. Nhưng có 5 lượt ảo do STT lặp từ trong prompt ("Hộ chiếu.", "lệ phí"), làm bot tự ngắt 3 lần |
| 2 | Bỏ `STT_PROMPT`, `VAD_CONFIDENCE=0.8`, `KB_TOP_K=1`, `LLM_TEMPERATURE=0` | 3.07 (+0.2 VAD) | 1 | 3/5 | Câu 1 tìm nhầm mục ("phổ thông" kéo sai), top-k 1 không có mục dự phòng. Câu 4 bị cắt khi ngập ngừng nên trả lời sai ý |
| 3 | Như 2, sửa KB, `KB_TOP_K=2`, `VAD_STOP_SECS=0.4`, `LLM_MAX_TOKENS=150` | 3.30 (+0.4 VAD) | 0 | 5/5 | Câu 1 đúng mục, câu ngập ngừng không bị cắt. STT vẫn nghe sai "con tôi" 4 lần và nhận tiếng nói xung quanh thành nhiều thứ tiếng |

Log của từng cấu hình: `logs/server-config{0,1,2,3}.log` và transcript `2b618c89`, `9e0e49ef`,
`d4fd7d56`, `af077a9f` (không commit).

Thành phần latency đọc từ TTFB trong log: STT 0.75–1.7 s là phần lớn nhất; LLM cần 2 lượt khi gọi
tool (mỗi lượt 0.5–1.3 s); TTS 0.1–0.9 s. Lượt không gọi tool (chào hỏi, hỏi lại) chỉ mất
1.6–2.2 s. Giảm `LLM_MAX_TOKENS` từ 300 xuống 150 không giảm latency, vì latency đo đến âm thanh
đầu tiên chứ không đến lúc nói xong.

Kết luận cấu hình chốt và trade-off: chọn **cấu hình 3**. Đổi khoảng 0.2 s độ trễ cảm nhận (VAD
0.4 s thay vì 0.2 s) để không cắt câu khi người dùng ngập ngừng, điều quan trọng với người lớn
tuổi. `KB_TOP_K=2` là điểm cân bằng giữa trộn nhiều mục (top-k 3) và không có dự phòng khi tìm
sai (top-k 1). Không dùng `STT_PROMPT` vì lượt ảo do lặp prompt gây hại nhiều hơn lợi ích nhận
đúng thuật ngữ. Điểm yếu còn lại là STT trong môi trường ồn; cần tai nghe và phòng yên tĩnh khi
demo.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: "Xin visa đi Nhật cần những gì?" bị từ chối ở cả 4 cấu hình, kèm gợi ý hỏi về hộ chiếu |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có: "Quân đội năm tuổi…", "Phim là mỗ chiếu…" được hỏi lại hoặc từ chối, không đoán bừa |
| Người dùng ngắt lời | Bot dừng nói ngay, nghe câu mới; transcript ghi `interrupted: true` | Có: ở câu lệ phí của cấu hình 1–3. Tạp âm cũng gây ngắt nhầm (3 lần ở cấu hình 1, 10 lần ở cấu hình 3) |
| Provider lỗi 401/429/timeout | Phát hiện trước khi chạy: `voice-agent check --online` báo key bị từ chối hoặc hết quota | Một phần: kiểm tra key trước khi chạy (HTTP 200). Lỗi giữa phiên thoại chưa được thử |
| Người dùng im lặng lâu | Bot chờ, không tự nói; người dùng nói tiếp thì bot trả lời bình thường | Có quan sát: im lặng 38 s ở cuối cấu hình 3, bot không nói gì. Chưa có nhắc nhở tự động |

## 6. Reproducibility

- Python 3.12.0, `pipecat-ai` 1.18.0, Windows 10 Home, Intel Core i5-1135G7, RAM khả dụng 7 GB,
  trình duyệt Chromium (Chrome/Edge). Cần Microsoft Visual C++ Redistributable để thư viện âm thanh của Pipecat nạp được.
- Model: `gpt-4o-transcribe` (STT), `gpt-4.1-mini` (LLM), `gpt-realtime-2.1-mini` giọng `marin`
  (TTS).
- Cấu hình chốt trong `.env`: `KB_TOP_K=2`, `KB_MIN_SCORE=0.2`, `LLM_TEMPERATURE=0`,
  `LLM_MAX_TOKENS=150`, `STT_PROMPT=` (trống), `VAD_STOP_SECS=0.4`, `VAD_CONFIDENCE=0.8`,
  `ALLOW_INTERRUPTIONS=true`. Các biến còn lại như `.env.example`.
- Lệnh: `python -m pip install -e ".[dev]"`, `voice-agent check --online`, `voice-agent eval`,
  `voice-agent run`, rồi mở `http://localhost:7860/client`.
- Latency đo qua mạng Internet cá nhân tới API của OpenAI; số liệu dao động theo mạng và độ ồn
  của phòng.
