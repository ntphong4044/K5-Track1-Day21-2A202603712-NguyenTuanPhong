# Tóm tắt Lab Ngày 21 · AI Evaluation Playbook

## Thông tin
- **Học viên:** Nguyễn Tuấn Phong - 2A202603712
- **Bài chọn:** A - Trợ lý đặt vé Nhà xe Đồng Hành
- **Thời gian:** 120 phút
- **Hình thức:** Cá nhân, nộp link repo GitHub

## Mục tiêu
Dựng bộ evaluation nhỏ cho tính năng AI, chạy v1, phân tích lỗi, sửa prompt, chạy lại v2, ra quyết định Ship/Iterate/Revert dựa trên bằng chứng.

## 6 Chặng

### Chặng 1 · Định nghĩa Task (10 phút)
- **Output:** `ngay-21/1-task.md`
- Mô tả task: AI đọc tin nhắn khách, trích xuất 8 trường đặt vé, gửi reply ngắn
- Cần có: input, output (trường + giá trị hợp lệ), ràng buộc, >=5 ca biên

### Chặng 2 · Dataset (25 phút)
- **Output:** `ngay-21/2-dataset.csv`, `ngay-21/2-dataset-review.md`
- Tạo >=20 test cases, >=5 nhóm (happy_path, variation, ambiguous, failure_prone, out_of_scope, adversarial)
- Soát ground truth bằng tay, ghi lại ca đã sửa
- **Kiểm:** `python scripts/kiem_dataset.py`

### Chặng 3 · Rubric + Quality Bar (20 phút)
- **Output:** `ngay-21/3-rubric.md`, `ngay-21/prompts/judge.md`
- Vibe check 5 input, viết rubric thang 0-2, chốt quality bar bằng số
- Luật quyết định Ship/Iterate/Revert viết trước
- **QUAN TRỌNG:** Commit TRƯỚC khi tạo v1.csv

### Chặng 4 · Chạy v1 + Phân tích (25 phút)
- **Output:** `ket-qua/v1.csv`, `ngay-21/4-analysis.md`
- Chạy app v1 trên toàn bộ dataset, chấm điểm (exact match + Judge)
- Phân tích lỗi theo tiêu chí, nhóm, mã ca
- **Kiểm:** `python scripts/cham_ket_qua.py ket-qua/v1.csv`

### Chặng 5 · Sửa prompt + Quyết định (20 phút)
- **Output:** `ngay-21/prompts/app-v2.md`, `ket-qua/v2.csv`, `ngay-21/5-decision.md`
- Sửa prompt 1 lần dựa trên nhóm lỗi, chạy lại toàn bộ dataset
- So v1 vs v2, liệt kê ca cải thiện/thụt lùi
- Quyết định Ship/Iterate/Revert theo luật đã viết
- Thêm >=2 ca mới vào dataset

### Chặng 6 · AI Log + Nộp (10 phút)
- **Output:** `ngay-21/AI_SUPPORT_LOG.md`, `README.md`
- Ghi nhật ký AI hỗ trợ, cập nhật README (3 dòng trả lời sếp)
- **Kiểm:** `python scripts/kiem_nop_bai.py`

## Đặc tả Bài A
- **Nhà xe Đồng Hành** (giả lập)
- **Hôm nay:** Thứ Hai, 07/12/2026
- **Lịch chạy:**
  | Tuyến | Giờ |
  |---|---|
  | HN → ĐN | 19:30, 21:00 |
  | ĐN → HN | 18:00, 20:30 |
  | HN → SP | 06:00, 22:00 |
  | SP → HN | 13:00, 22:00 |

- **8 trường output:** intent, from, to, date, time, seats, seat_type, missing
- **Reply:** Tối đa 2 câu, tiếng Việt, không nói "đã đặt/đã giữ/thành công"

## Thang điểm (100)
| Phần | Điểm |
|---|---|
| §1 Task | 10 |
| §2 Dataset | 25 |
| §3 Rubric | 20 |
| §4 Chạy + Phân tích | 20 |
| §5 Sửa + Quyết định | 15 |
| §6 AI log | 10 |
