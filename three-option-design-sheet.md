# Three-Option Design Sheet — Nhóm SAA

## 1. Hypothesis Problem
Khi tham gia chi tiêu chung và nhận bảng chia tiền muộn, người thanh toán gặp khó khi ghi nhớ và hoàn tất thanh toán đúng thời điểm bởi vì thông tin chia tiền được gửi chậm sau khi trải nghiệm đã qua nên dễ trôi qua hoặc bị lãng quên, dẫn đến tình trạng thanh toán chậm hoặc bỏ sót khoản cần trả, khiến người đứng ra chia tiền không nhận đủ tiền.

| Thành tố | Nội dung |
|---|---|
| Situation | Tham gia chi tiêu chung, nhận bảng chia tiền muộn |
| User | Thành viên nhóm phải thanh toán lại phần chia |
| Job | Ghi nhớ và hoàn tất thanh toán đúng thời điểm |
| Barrier | Thông tin chia gửi chậm, trải nghiệm đã qua nên dễ quên |
| Consequence | Trả chậm/sót; người chia tiền không nhận đủ |

- Bằng chứng ngày 17: Insight "chỗ chậm phụ thuộc vào người trả hộ, không phải trí nhớ hay thao tác của người chuyển" (3/3 PV). P01: *"Chắc phải sau đấy phải hai ba hôm đấy."* P03: *"Tầm 2 tiếng sau thì bạn ấy gửi hóa đơn vào nhóm Zalo."* P02: *"cứ việc đợi rồi nó báo tiền cho mình chuyển thôi."*
- Ẩn số then chốt: Ngày 17 chưa chứng minh người dùng *quên/bỏ sót*, mới thấy *chờ muộn* (0/3 kể sai sót hay người chia thiếu tiền). Nhắc đúng lúc / QR kèm số tiền có giúp trả sớm hơn không?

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
