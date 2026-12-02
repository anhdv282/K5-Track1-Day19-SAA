# Three-Option Design Sheet — Nhóm SAA

## 1. Hypothesis Problem
Khi ………, ……… gặp khó khi ……… bởi vì ………, dẫn đến ………
- Bằng chứng ngày 17: ………
- Ẩn số then chốt: ………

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
