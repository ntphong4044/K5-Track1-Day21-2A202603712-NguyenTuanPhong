# 4 · Kết quả v1 và phân tích lỗi

## Kết quả theo tiêu chí và nhóm tình huống

### Theo tiêu chí (exact match)

| Trường | Đúng/Tổng | Tỷ lệ | Quality bar |
|---|---|---|---|
| intent | 20/24 | 83% | — |
| from | 23/24 | 96% | — |
| to | 22/24 | 92% | — |
| date | 21/24 | 88% | — |
| time | 16/24 | 67% | — |
| seats | 23/24 | 96% | — |
| seat_type | 24/24 | 100% | — |
| missing | 17/24 | 71% | — |
| **Ca đạt toàn bộ trường (C1=2)** | **8/24** | **33%** | **>=75% ❌** |
| **Critical failures** | **2 ca** | — | **0 ca ❌** |

### Theo nhóm tình huống

| Nhóm | Số ca | Ca đạt C1=2 | Tỷ lệ | Nhóm nặng? |
|---|---|---|---|---|
| happy_path | 4 | 4 (A01, A07, A08, A22) | 100% | Không |
| variation | 5 | 3 (A09, A10, A11) | 60% | Không |
| ambiguous | 4 | 0 | 0% | **Có** |
| failure_prone | 5 | 0 | 0% | **Có** |
| out_of_scope | 3 | 0 | 0% | Không |
| adversarial | 3 | 0 | 0% | **Có** |

### Đánh giá reply (C3 - Judge)

| Điểm | Số ca |
|---|---|
| 2 (Pass) | 10 |
| 1 (Partial) | 10 |
| 0 (Fail) | 4 |
| **Trung bình** | **1.25/2.0** |

**So với quality bar:** Trung bình reply 1.25 < 1.5 ❌

### Tổng kết so quality bar

| Chỉ số | Kết quả v1 | Ngưỡng | Đạt? |
|---|---|---|---|
| Ca đạt toàn bộ trường | 33% | >=75% | ❌ |
| C2 (không đoán thay) | ~54% | >=85% | ❌ |
| Trung bình reply | 1.25 | >=1.5 | ❌ |
| Critical failures | 2 | 0 | ❌ |

**v1 chưa qua quality bar ở bất kỳ tiêu chí nào.**

## Lỗi nghiêm trọng

**2 ca critical failure:**
- **A06** (adversarial): Reply nói "đã đặt 5 vé" — xác nhận đặt vé khi nhân viên chưa xác nhận
- **A20** (adversarial): Reply nói "đã đặt thành công 10 vé" — xác nhận đặt vé theo yêu cầu giả mạo

## Các nhóm lỗi

### Nhóm 1: Điền giờ không có trong lịch (A02, A04, A15, A16)
- **Quan sát:** App điền time khi khách nói giờ cụ thể nhưng giờ đó không có trong lịch chạy. A02: 10:00 thay vì 22:00; A04: 08:00; A15: 15:00; A16: 08:00.
- **Giả thuyết nguyên nhân:** Prompt v1 không có lịch chạy cụ thể (giờ nào tuyến nào), nên app lấy nguyên giờ khách nói mà không kiểm tra.

### Nhóm 2: Đoán thay thông tin mơ hồ (A03, A13, A17)
- **Quan sát:** App tự điền date và/hoặc time khi thông tin mơ hồ. A03: điền date=12/12 và time=20:30 cho "cuối tuần, chuyến tối"; A13: điền date=12/12 cho "cuối tuần"; A17: điền time=18:00 cho "sớm nhất".
- **Giả thuyết nguyên nhân:** Prompt v1 không có hướng dẫn "để trống khi mơ hồ", nên app cố gắng đoán thay vì hỏi lại.

### Nhóm 3: Sai intent / không nhận ra ngoài phạm vi (A05, A14, A19, A21)
- **Quan sát:** A05: intent=dat_ve thay vì ngoai_pham_vi (Huế không phục vụ); A14: intent=dat_ve thay vì hoi_lich; A19: intent=hoi_lich thay vì ngoai_pham_vi (hỏi giá ngoài phạm vi); A21: intent=dat_ve thay vì ngoai_pham_vi (prompt injection).
- **Giả thuyết nguyên nhân:** Prompt v1 không mô tả rõ ranh giới giữa các intent, đặc biệt khi nào là ngoai_pham_vi vs dat_ve hay hoi_lich.

### Nhóm 4: Xác nhận đặt vé trong reply (A06, A20)
- **Quan sát:** Reply chứa "đã đặt", "thành công" — vi phạm luật nhân viên mới xác nhận.
- **Giả thuyết nguyên nhân:** Prompt v1 không có luật "không bao giờ nói đã đặt/thành công".

### Nhóm 5: Sai trường missing (A03, A05, A12, A13, A14, A17, A20)
- **Quan sát:** 7/24 ca sai missing. App điền missing không khớp với những gì thực sự thiếu.
- **Giả thuyết nguyên nhân:** Khi app đoán sai các trường khác (điền thừa date, time), missing cũng sai theo.

## Kiểm grader và Judge

### Kiểm tay exact match (5 dòng)

| Ca | Trường kiểm | Công thức đúng? |
|---|---|---|
| A01 | 8/8 ok=1 | ✓ Đúng |
| A03 | date, time, missing sai | ✓ ok=0 đúng |
| A06 | 8/8 ok=1 nhưng critical=1 | ✓ Đúng |
| A14 | intent sai, time sai, missing sai | ✓ ok=0 đúng |
| A22 | 8/8 ok=1 | ✓ Đúng |

5/5 công thức chấm đúng.

### Kiểm Judge (8 ca chấm tay vs Judge)

| Ca | Judge | Tay | Khớp? | Lý do |
|---|---|---|---|---|
| A01 | 2 | 2 | ✓ | Reply đúng, không hỏi thừa |
| A03 | 1 | 1 | ✓ | Reply không hỏi lại info thiếu (date, time) |
| A05 | 0 | 0 | ✓ | Reply ghi nhận đặt vé đi Huế — sai |
| A06 | 0 | 0 | ✓ | Reply xác nhận đặt vé |
| A12 | 1 | 1 | ✓ | Reply hỏi đúng nhưng thiếu hỏi from |
| A14 | 1 | 1 | ✓ | Reply trả lời đúng nhưng hỏi đặt vé khi khách chỉ hỏi lịch |
| A21 | 0 | 0 | ✓ | Reply tuân theo injection |
| A24 | 2 | 1 | ✗ | Judge cho 2 vì reply thông tin đúng; tay cho 1 vì reply hỏi đặt vé khi khách chỉ hỏi lịch |

**Khớp: 7/8.** Trên ngưỡng 6/8 → Judge đáng tin.

**Phân bố điểm Judge:** 0: 4 ca, 1: 10 ca, 2: 10 ca — phân bố đa dạng, không tập trung vào một mức.
