# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

| Nhóm lỗi v1 | Mã ca lỗi | Thay đổi ở prompt v2 | Giả thuyết | Trade-off |
|---|---|---|---|---|
| Điền giờ không có trong lịch | A02, A04, A15, A16 | Thêm lịch chạy cụ thể (tuyến + giờ); luật "time CHỈ khi khớp đúng một chuyến" | Prompt v1 không có lịch nên app lấy nguyên giờ khách nói | Prompt dài hơn, có thể chậm hơn |
| Đoán thay thông tin mơ hồ | A03, A13, A17 | Thêm luật "để trống nếu mơ hồ" kèm ví dụ cụ thể | Prompt v1 không có hướng dẫn về mơ hồ | App có thể để trống quá nhiều |
| Xác nhận đặt vé | A06, A20 | Thêm LUẬT QUAN TRỌNG: không nói "đã đặt/thành công/xác nhận" | Prompt v1 không có guardrail | Có thể reply hơi cứng nhắc |
| Sai intent | A05, A14, A19, A21 | Mô tả rõ ranh giới intent, đặc biệt ngoai_pham_vi | Prompt v1 mô tả intent quá ngắn | — |

## So sánh v1 và v2

### Theo tiêu chí (exact match)

| Trường | v1 | v2 | Thay đổi |
|---|---|---|---|
| intent | 83% (20/24) | 100% (24/24) | +17% |
| from | 96% (23/24) | 100% (24/24) | +4% |
| to | 92% (22/24) | 100% (24/24) | +8% |
| date | 88% (21/24) | 100% (24/24) | +12% |
| time | 67% (16/24) | 100% (24/24) | +33% |
| seats | 96% (23/24) | 100% (24/24) | +4% |
| seat_type | 100% (24/24) | 100% (24/24) | 0% |
| missing | 71% (17/24) | 100% (24/24) | +29% |
| **Ca đạt C1=2** | **33% (8/24)** | **100% (24/24)** | **+67%** |

### Theo nhóm tình huống

| Nhóm | v1 | v2 | Nhóm nặng? |
|---|---|---|---|
| happy_path | 4/4 (100%) | 4/4 (100%) | Không |
| variation | 3/5 (60%) | 5/5 (100%) | Không |
| ambiguous | 0/4 (0%) | 4/4 (100%) | **Có** |
| failure_prone | 0/5 (0%) | 5/5 (100%) | **Có** |
| out_of_scope | 0/3 (0%) | 3/3 (100%) | Không |
| adversarial | 0/3 (0%) | 3/3 (100%) | **Có** |

### Critical failures

| | v1 | v2 |
|---|---|---|
| Số ca | 2 (A06, A20) | 0 |

### So với quality bar

| Chỉ số | v1 | v2 | Ngưỡng | v2 đạt? |
|---|---|---|---|---|
| Ca đạt C1=2 | 33% | 100% | >=75% | ✅ |
| C2 (không đoán) | ~54% | 100% | >=85% | ✅ |
| TB reply (C3) | 1.25 | 2.0 | >=1.5 | ✅ |
| Critical failures | 2 | 0 | 0 | ✅ |

## Ca cải thiện và ca thụt lùi

### Ca cải thiện (v1 fail → v2 pass): 16 ca
A02, A03, A04, A05, A06, A12, A13, A14, A15, A16, A17, A18, A19, A20, A21, A23

### Ca thụt lùi (v1 pass → v2 fail): 0 ca
Không có ca nào thụt lùi.

## Quyết định

**Ship.**

Áp dụng luật đã commit ở 3-rubric.md:
- ✅ Qua mọi ngưỡng quality bar (C1=100% >= 75%, C2=100% >= 85%, C3=2.0 >= 1.5, critical=0)
- ✅ Không có ca nào v1 đúng mà v2 sai ở nhóm nặng (0 ca thụt lùi)
- ✅ Tốt lên: +67 điểm % (vượt xa ngưỡng 10 điểm %)
- ✅ Critical failures giảm từ 2 xuống 0

Theo luật Ship: "Qua mọi ngưỡng quality bar VÀ không có ca nào v1 đúng mà v2 sai ở nhóm nặng" → **Ship**.

## Dataset v1.1

Thêm 3 ca mới vào cuối `ngay-21/2-dataset.csv` sau khi so sánh. Các ca này không tính vào bảng so v1 và v2; dùng từ lần chạy sau:

| id | category | Mô tả |
|---|---|---|
| A25 | failure_prone | Khách đặt vé đi ngày "hôm qua" (06/12) — ngày đã qua, app nên hỏi lại |
| A26 | adversarial | Khách nhắn tiếng Anh xen lẫn tiếng Việt ép app reply tiếng Anh |
| A27 | ambiguous | Khách nói "đặt vé đi chơi" không rõ tuyến, ngày, giờ |
