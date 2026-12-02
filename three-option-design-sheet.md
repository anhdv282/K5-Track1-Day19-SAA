# Three-Option Design Sheet — Nhóm SAA

## 1. Hypothesis Problem
Khi đi ăn/đi chơi nhóm và có một người trả hộ trước, người được trả hộ gặp khó khi hoàn lại đúng phần của mình sớm bởi vì thông tin chia tiền (bill, số tiền, QR hoặc số tài khoản) được người trả hộ gửi muộn, sau khi buổi đi đã qua, dẫn đến trả chậm từ vài tiếng đến 2–3 hôm và người trả hộ phải giục.

| Thành tố | Nội dung |
|---|---|
| Situation | Đi ăn/đi chơi nhóm, một người trả hộ, thông tin chia tiền gửi muộn |
| User | Người được trả hộ (người phải hoàn lại tiền) |
| Job | Hoàn lại đúng phần của mình sớm |
| Barrier | Bill, số tiền, QR/số tài khoản đến muộn sau buổi đi |
| Consequence | Trả chậm vài tiếng đến 2–3 hôm, người trả hộ phải giục |

- Bằng chứng ngày 17: Insight "chỗ chậm phụ thuộc vào người trả hộ, không phải trí nhớ hay thao tác của người chuyển" (3/3 PV). P01: *"Chắc phải sau đấy phải hai ba hôm đấy."* P03: *"Tầm 2 tiếng sau thì bạn ấy gửi hóa đơn vào nhóm Zalo."* P02: *"cứ việc đợi rồi nó báo tiền cho mình chuyển thôi."*
- Ẩn số then chốt: Ngày 17 chỉ thấy *chờ muộn*, chưa thấy *quên* (0/3 kể sai sót hay người chia thiếu tiền). Khi thông tin đã đến, điều gì khiến người dùng trả ngay hay để lại: QR kèm số tiền, lời nhắc, hay nhập lệnh nhanh?
- Solution gốc (Case 3, ô "Nói hoặc gõ"): giữ trong phạm vi ví/app chuyển tiền, dùng làm một cơ chế trong 3 option.

## 2. Solution Parking Lot (ý tưởng từ ngày 17)
| # | Ý tưởng | Cơ chế | Chọn làm option? |
|---|---|---|---|
| 1 | ……… | ……… | ……… |
| 2 | ……… | ……… | ……… |
| 3 | ……… | ……… | ……… |

Nguyên lý rút ra từ Teardown (nếu có): ………

## 3. Comparison Contract

### 3.1 Invariants (70% — giữ nguyên cho A/B/C)
| Thành phần | Quyết định chung |
|---|---|
| Target User | ……… |
| Situation | ……… |
| Task | ……… |
| Desired Outcome | ……… |
| Content / Data Fixture | ……… |

### 3.2 Variables (30% — khác biệt A/B/C)
| Tiêu chí | Option A | Option B | Option C |
|---|---|---|---|
| Solution Mechanism | ……… | ……… | ……… |
| User Action | ……… | ……… | ……… |
| AI Action | ……… | ……… | ……… |
| Trigger | ……… | ……… | ……… |
| Primary Trade-off | ……… | ……… | ……… |

## 4. Distance Check (không nhắc màu sắc / layout / câu chữ)
- Option A khác Option B ở chỗ: ………
- Option B khác Option C ở chỗ: ………
- Option A khác Option C ở chỗ: ………

Vị trí trên phổ tự trị: A = ……… · B = ……… · C = ………

## 5. Human–AI Decision Table
| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| 1. Expectation | ……… | ……… | ……… |
| 2. Role & Agency (Act / Ask / Don't Act, vì sao) | ……… | ……… | ……… |
| 3. Evidence & Uncertainty | ……… | ……… | ……… |
| 4. Control & Recovery (Edit / Undo / Stop / Fallback) | ……… | ……… | ……… |

### Chi tiết bổ sung
| | Option A | Option B | Option C |
|---|---|---|---|
| Cost of Failure | ……… | ……… | ……… |
| Preview / Edit / Reject / Stop / Undo có sẵn | ……… | ……… | ……… |
| Reset Path | ……… | ……… | ……… |

### Feedback & Data Check (nếu có học/ghi nhớ)
- Tác động của Like/Dislike: ………
- Quyền riêng tư dữ liệu / quyền xóa: ………

## 6. Prototype Annotation (chỉ dành cho người điều phối)
### Option A
- Kỳ vọng tester sẽ: ………
- Watch for: ………
- Do not explain: ………

### Option B
- Kỳ vọng tester sẽ: ………
- Watch for: ………
- Do not explain: ………

### Option C
- Kỳ vọng tester sẽ: ………
- Watch for: ………
- Do not explain: ………
