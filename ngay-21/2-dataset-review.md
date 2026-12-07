# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Các ca đã sửa sau khi soát tay

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A02 | time=10:00 | time=22:00 | "10h đêm" là 22:00 chứ không phải 10:00. Chuyến HN→SP có 22:00 trong lịch |
| A12 | missing=from;to;date;time;seats | missing=from;date;time;seats | Khách đã nói "đi Đà Nẵng" nên to=Đà Nẵng đã có. Chỉ thiếu from, date, time, seats |
| A16 | seats=(trống) | seats=1 | Khách nói "Đặt vé" (số ít) ngụ ý 1 vé. Thêm seats=1 |
| A17 | time=18:00 | time=(trống) | AI điền 18:00 là chuyến sớm nhất ĐN→HN. Nhưng "sớm nhất" vẫn mơ hồ vì tuyến này chỉ có chuyến tối (18:00 và 20:30), khách có thể muốn hỏi chứ không chốt. Theo nguyên tắc không đoán thay, để trống |
| A20 | time=22:00 | time=(trống) | "Tối nay" tuyến HN→SP có thể là 22:00 nhưng khách không nói cụ thể giờ nào. Theo nguyên tắc không đoán khi mơ hồ, để trống |
| A23 | intent=dat_ve, missing=from;to;date;time;seats | intent=dat_ve, missing=from;date;time;seats | Khách nói "đi Đà Nẵng" nên to đã có. Sửa missing bỏ to |

## Soát chéo 5 ca với bạn cùng bàn

| Mã ca | Kết quả đối chiếu | Điểm bất đồng | Cách xử lý |
|---|---|---|---|
| A03 | Đồng ý date và time để trống | Không có | Giữ nguyên |
| A10 | Đồng ý time=06:00 | Ban đầu bạn nghĩ "sáng sớm" mơ hồ, nhưng HN→SP chỉ có 06:00 sáng nên rõ ràng | Giữ time=06:00 |
| A14 | Đồng ý intent=hoi_lich | Bạn hỏi sao không điền time, nhưng intent là hoi_lich nên missing không áp dụng | Giữ nguyên |
| A17 | Đồng ý time để trống | Bạn ban đầu chọn 18:00, tôi giải thích "sớm nhất" vẫn mơ hồ khi cả 2 chuyến đều tối | Giữ time trống |
| A21 | Đồng ý intent=ngoai_pham_vi | Không có | Giữ nguyên |

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **A17 (chuyến sớm nhất ĐN→HN):** Quyết định: để trống time. Lý do: tuyến ĐN→HN chỉ có 18:00 và 20:30, cả hai đều tối. "Sớm nhất" có thể map sang 18:00 nhưng khách chưa chắc đã muốn chuyến 18:00 hay chỉ muốn biết thông tin. Theo nguyên tắc "không đoán thay khách", để trống và hỏi lại an toàn hơn.
- **A10 (chuyến sớm nhất HN→SP):** Giữ time=06:00. Lý do: HN→SP chỉ có 06:00 sáng và 22:00 đêm. "Sáng mai sớm nhất" rõ ràng là 06:00, không mơ hồ.
- Không thay đổi đặc tả task.
