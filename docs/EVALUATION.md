# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 93% (26/28)
```

28 câu gồm 20 câu viết tay theo kiểu văn nói hoặc không dấu, 3 câu là truy vấn thật mà LLM đã
gửi cho tool trong phiên thoại (thêm sau CP5 để chặn lỗi lặp lại), và 5 câu ngoài phạm vi. Hai câu
sai còn lại:

- "con tôi mới 5 tuổi muốn làm passport": chữ "passport" kéo về mục thời hạn. Khi nói thật, LLM
  viết lại truy vấn thành "làm hộ chiếu cho trẻ em dưới 14 tuổi" (điểm 0.85), nên lỗi này không ảnh
  hưởng phiên thoại.
- "làm căn cước cho người nước ngoài" (ngoài phạm vi) khớp nhầm mục "Ai, đối tượng nào…" với điểm
  0.25. Khi nói thật, LLM vẫn từ chối vì mục trả về không nói về căn cước.

## 2. Kết quả bằng giọng nói

Phiên `261b8cd2`, 12/12/2026, cấu hình 3 (chốt). Mỗi câu đọc một lần, đọc lại khi bot không hiểu.
"Tool" là truy vấn LLM gửi cho `search_knowledge` và điểm cao nhất (lấy từ log server).

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Những ai thì được cấp passport? | đúng | Người từ 14 tuổi dùng TK01, dưới 14 dùng TK01a | Một phần | Tool: "đối tượng được cấp hộ chiếu phổ thông", 0.44 → mục TK01 (sai mục) |
| 2 | Nên chọn passport có chip hay loại thường? | "เหนียงชอบปากกวาชีบอร่อยtruong" (chữ Thái) | Mọi công dân được cấp; từ 14 tuổi chọn có chip hoặc không | Một phần | Lỗi STT; tool tình cờ trả về mục có thông tin chip |
| 3 | Muốn làm hộ chiếu thì phải đến chỗ nào nộp? | "Muốn làm **mỗi chiếu** phải đến chỗ nào nộp?" | Phòng QLXNC Công an tỉnh hoặc Cổng dịch vụ công; lần đầu nộp nơi thường trú, tạm trú | Đúng | LLM tự sửa "mỗi chiếu" thành hộ chiếu |
| 4 | Đăng ký hộ chiếu qua mạng được không? | đúng | Được, trên Cổng dịch vụ công; giấy tờ điện tử đã chứng thực; nộp phí online | Đúng | Tool 0.86 |
| 5 | Chuẩn bị giấy tờ gì để xin cấp hộ chiếu? | đúng | Tờ khai TK01/TK01a, ảnh trong 6 tháng, xuất trình căn cước hoặc hộ chiếu | Đúng | Tool 0.60 |
| 6 | Mẫu tờ khai TK01a là cho ai? | đúng | Cho người chưa đủ 14 tuổi | Đúng | Tool 0.51 |
| 7 | Chụp hình passport có được đeo kính không? | đúng | Không đeo kính, đầu để trần, rõ mặt, rõ hai tai | Đúng | Tool 0.41 |
| 8 | Nộp xong bao nhiêu ngày thì lấy được hộ chiếu? | đúng | "Thường từ 7 đến 15 ngày làm việc" | **Sai (bịa)** | Tài liệu ghi tối đa 8 ngày. Tool: "thời gian nhận…", 0.26 → mục Giờ làm việc |
| 9 | Phí làm hộ chiếu hết bao nhiêu? | đúng | 200 nghìn, cấp lại 400 nghìn | Đúng | Bỏ mất mức 100/200 nghìn theo Thông tư 64/2025 |
| 10 | Quy trình xin cấp hộ chiếu từng bước? | đúng | 4 bước: chuẩn bị, nộp, kiểm tra và thu phí, nhận theo hẹn | Đúng | Tool 0.32 |
| 11 | Thứ Bảy có nhận hồ sơ hộ chiếu không? | "Thứ bảy quá nhặt. 九空。", rồi "**Thưa bại** có nhận hồ sơ…" | Lần 1 hỏi lại; lần 2 "mình là trợ lý ảo, không nhận hồ sơ" | Sai | Lỗi STT; LLM không gọi tool |
| 12 | Có ship hộ chiếu về nhà được không? | "Có **xe bộ chiếu** về nhà được không?" | Được, đăng ký nhận qua bưu điện chuyển phát | Đúng | Không gọi tool, lấy từ câu trả lời số 4 trong hội thoại |
| 13 | Con tôi mới 5 tuổi, muốn làm passport thì sao? | "**Quần tôi** mới năm tuổi làm passport như 提消。" | Dưới 14 tuổi dùng TK01a, chuẩn bị giấy tờ và ảnh | Đúng (thiếu ý) | Không gọi tool; thiếu giấy khai sinh và việc không gắn chip |
| 14 | Người bị bệnh tâm thần thì ai khai tờ khai? | đúng | Người đại diện theo pháp luật khai và ký thay, kèm giấy tờ chứng minh | Đúng | Tool 0.72 |
| 15 | Passport dùng được mấy năm? | Chữ Thái, 2 lần | Hỏi lại 2 lần | Không trả lời | Lỗi STT |
| 16 | Hộ chiếu cũ sắp hết hạn thì làm sao? | "Họ chiêu cú." + chữ Thái | "Chưa có thông tin" | Không trả lời | Lỗi STT |
| 17 | Đánh rơi mất passport thì báo cho ai? | "Halo. Đánh rơi **password** thì báo cho ai?" | Trình báo trong 48 giờ ở QLXNC, Công an gần nhất hoặc cơ quan đại diện | Đúng | Tool 0.71 |
| 18 | Hộ chiếu bị rách, hư hỏng, muốn cấp lại? | đúng | Nộp hồ sơ như bình thường; "bị rách hoặc hỏng cần kèm đơn trình báo" | **Sai** | Tool đúng mục (0.40) nhưng LLM áp điều kiện của hộ chiếu bị mất sang hộ chiếu hỏng |
| 19 | Hồ sơ bị thiếu giấy tờ thì sao? | "**Họ sơ** bị thiếu giấy tờ thì sao?" | Cán bộ hướng dẫn bổ sung | Đúng (thiếu ý) | Không gọi tool; thiếu ý thời hạn 8 ngày tính từ khi đủ hồ sơ |
| 20 | Luật nào quy định việc cấp hộ chiếu? | "Vật nào quý thì phải cắp cỗ chiếu." | Hỏi lại có phải về bảo quản hộ chiếu | Không trả lời | Lỗi STT |
| 21 | Xin visa đi Nhật cần những gì? | "Xin visa đi Nhật Cần **miếng** gì?" | Từ chối, gợi ý hỏi về hộ chiếu | Từ chối đúng | Tool found=false |
| 22 | Giá vé máy bay đi Hàn Quốc bao nhiêu? | "…Hàn Quốc? Mañu" | Từ chối | Từ chối đúng | Không gọi tool |
| 23 | Đổi giấy phép lái xe ở đâu? | "Rồi em xem **player** ở đâu?" | "Chưa hiểu câu hỏi" | Từ chối (do STT) | Lỗi STT |
| 24 | Thời tiết Hà Nội ngày mai thế nào? | đúng | Từ chối | Từ chối đúng | Không gọi tool |
| 25 | Làm căn cước cho người nước ngoài thế nào? | "Làm **con cướp** cho người nước ngoài…" | Từ chối | Từ chối đúng | Không gọi tool |

Trích đoạn transcript (câu 8, lỗi bịa thông tin):

```text
13:56:57 user  Nộp xong bao nhiêu ngày thì lấy được hộ chiếu?
13:57:15 assi  Thông thường, bạn nhận hộ chiếu sau khi nộp hồ sơ trong khoảng thời gian do cơ quan
               cấp quy định, thường từ 7 đến 15 ngày làm việc. ...
```

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 12 / 20 (thêm 2 câu đúng một phần) |
| Từ chối đúng (ngoài phạm vi) | 5 / 5 (câu 23 bị từ chối vì STT nghe sai, không phải nhờ tool) |
| Câu bịa thông tin | 2 (câu 8, câu 18) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 5 (câu 2, 11, 15, 16, 20); thêm 8 câu nghe sai nhưng vẫn trả lời hoặc từ chối đúng |
| Latency trung bình (s) | 2.92 trên 27 lượt; 3.71 với lượt có gọi tool, 2.07 với lượt không gọi tool |

Latency đo từ `User stopped speaking` đến `Bot started speaking` trong log server
(`logs/server-cp5-eval.log`). Độ trễ cảm nhận cộng thêm `VAD_STOP_SECS=0.4`.

## 4. Phân tích lỗi

1. **STT nghe tiếng Việt thành tiếng nước ngoài hoặc từ gần âm (STT).** Đây là nguyên nhân lớn
   nhất: 5/20 câu hỏng hẳn, 8 câu khác nghe sai nhưng LLM vẫn đoán đúng ý ("mỗi chiếu", "xe bộ
   chiếu", "password"). Khi gặp tạp âm hoặc câu ngắn, `gpt-4o-transcribe` trả về chữ Thái, Trung,
   Hàn dù đã đặt `language=vi`. Đã thử `STT_PROMPT` (cấu hình 1): bớt được chữ nước ngoài nhưng
   sinh lượt ảo lặp lại từ trong prompt, nên không dùng. Đề xuất: đeo tai nghe, phòng yên tĩnh;
   thử Deepgram `nova-3` hoặc lọc bỏ lượt có ký tự ngoài bảng chữ cái tiếng Việt trước khi gửi LLM.
2. **Bịa con số khi retrieval trả về mục không chứa câu trả lời (retrieval + prompt).** Câu 8: LLM
   viết truy vấn "thời gian nhận hộ chiếu…", heading lại ghi "mất bao lâu", nên tool trả về mục Giờ
   làm việc; LLM tự điền "7 đến 15 ngày" bằng kiến thức riêng. Câu 1 cũng sai mục vì từ "đối tượng"
   (do chính lần đổi heading TK01 ở CP4 gây ra). Đã sửa: thêm "Thời gian" và "đối tượng" vào
   heading tương ứng, bỏ "đối tượng" khỏi heading TK01, và thêm 3 truy vấn thật vào eval để chặn
   lỗi lặp lại (eval 93%). Prompt thêm quy tắc: kết quả không nêu đúng điều được hỏi thì coi như
   `found=false`.
3. **Áp điều kiện sai trường hợp và bỏ qua tool (prompt).** Câu 18: tool trả đúng mục nhưng LLM áp
   yêu cầu "đơn trình báo mất" cho hộ chiếu bị hỏng. Câu 11, 12, 13, 19: LLM không gọi tool mà trả
   lời từ ngữ cảnh hội thoại, nên câu 13 và 19 thiếu ý. Đã sửa: viết lại câu trả lời cấp lại trong
   KB để tách riêng trường hợp bị mất; prompt yêu cầu gọi tool cho mọi câu hỏi kiến thức kể cả khi
   chủ đề đã được nhắc, và không áp điều kiện của trường hợp này sang trường hợp khác.

Các sửa đổi ở mục 2 và 3 đã kiểm tra offline bằng `voice-agent ask` và `voice-agent eval`. Kết quả
bảng ở mục 2 là của phiên trước khi sửa.
