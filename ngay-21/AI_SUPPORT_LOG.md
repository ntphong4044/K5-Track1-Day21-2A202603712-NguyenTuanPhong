# Nhật ký hỗ trợ AI

Công cụ AI: Claude (Anthropic), cùng model cho Chat App v1 và v2.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task | Giúp liệt kê ca biên và ràng buộc | Viết mô tả task dựa trên đặc tả bài A | Đọc lại đặc tả, bỏ 1 ca biên không liên quan, thêm ca "nhiều chuyến khớp giờ mơ hồ" |
| Sinh 24 ca dataset | Sinh ca theo 6 nhóm kèm ground truth | Tự giải từng ca trước khi nhìn ground truth | Sửa 6 ca ground truth sai: A02, A12, A16, A17, A20, A23 |
| Đề xuất rubric | Đề xuất 5 tiêu chí và quality bar | Chọn 3 tiêu chí; viết lại mô tả mơ hồ; chốt quality bar số | Thử 3 kết quả giả định vào luật, kiểm mỗi kết quả rơi đúng 1 nhánh |
| Viết prompt Judge | Viết bản nháp | Chỉnh rubric cho rõ ràng; thêm luật "xác nhận = 0 điểm" | Chấm tay 8 reply, khớp 7/8; sửa rubric 1 chỗ |
| Chạy app v1 | Đóng vai Chat App theo prompt v1 | Gom kết quả, chấm, kiểm tay 5 dòng công thức | Phát hiện 2 critical failure (A06, A20) |
| Phân tích lỗi v1 | Gợi ý nhóm lỗi và nguyên nhân | Mở 3 ca mỗi nhóm, đọc tận mắt; kiểm giả thuyết | Bác giả thuyết "model yếu" → xác nhận prompt thiếu thông tin |
| Viết prompt v2 | Viết bản nháp v2 | Bỏ 2 đoạn không nhắm đúng nhóm lỗi | Giữ 2 thay đổi chính: lịch + luật cấm |
| Chạy app v2 | Đóng vai Chat App theo prompt v2 | Chấm, so sánh v1 vs v2 | 24/24 ca đạt, 0 critical, 0 thụt lùi |
| Chốt quyết định | Gợi ý Ship | Kiểm luật đã commit → Ship đúng luật | Quyết định theo luật viết trước, không theo cảm giác |
