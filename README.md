# K5-Track1-Day19-SAA

> Nhóm **SAA** · Lab Day 19 — Three Prototypes, One Next Change
> Thành viên: xem [TEAM.md](TEAM.md)

## 1. Case của nhóm

- **Case nghiên cứu (giữ từ ngày 17):** Chia tiền và hoàn trả trong chi tiêu chung của nhóm
- **Người dùng mục tiêu:** Thành viên nhóm phải thanh toán lại phần chia của mình
- **Tóm tắt bối cảnh:** Case 3 ngày 17 (ví điện tử: chuyển tiền bằng một câu) ban đầu giả định chỗ vướng nằm ở thao tác chuyển tiền. Qua 3 phỏng vấn người vừa hoàn lại tiền ăn cho bạn đã trả hộ (P01 Khánh Linh, P02 Hiếu, P03 Đoàn), nhóm thấy thao tác chuyển không khó (quét QR là xong); phần lớn thời gian trôi qua ở khâu chờ người trả hộ gửi bill, báo số tiền và gửi QR hoặc số tài khoản (từ vài tiếng đến 2–3 hôm). Nhóm vì vậy điều chỉnh (Refine) trọng tâm từ "chuyển tiền nhanh hơn" sang "thông tin chia tiền đến muộn khiến trả chậm". Việc người dùng có quên hay không chưa được chứng minh, đó là ẩn số buổi test ngày 19.

## 2. Hypothesis Problem

> Khi **[Situation]**, **[User]** gặp khó khi **[Job]** bởi vì **[Barrier]**, dẫn đến **[Consequence]**.

- **Hypothesis Problem của nhóm (Phương án 2 — User là thành viên nhóm phải thanh toán lại phần chia):** Khi tham gia chi tiêu chung và nhận bảng chia tiền muộn, người thanh toán gặp khó khi ghi nhớ và hoàn tất thanh toán đúng thời điểm bởi vì thông tin chia tiền được gửi chậm sau khi trải nghiệm đã qua nên dễ trôi qua hoặc bị lãng quên, dẫn đến tình trạng thanh toán chậm hoặc bỏ sót khoản cần trả, khiến người đứng ra chia tiền không nhận đủ tiền.
  - **Situation:** tham gia chi tiêu chung (đi ăn/đi chơi nhóm) và nhận bảng chia tiền muộn
  - **User:** người thanh toán — thành viên nhóm phải trả lại phần chia của mình
  - **Job:** ghi nhớ và hoàn tất thanh toán đúng thời điểm
  - **Barrier:** thông tin chia tiền được gửi chậm sau khi trải nghiệm đã qua, nên dễ trôi qua hoặc bị lãng quên
  - **Consequence:** thanh toán chậm hoặc bỏ sót khoản cần trả, người đứng ra chia tiền không nhận đủ tiền
  - **Phần đã có bằng chứng / phần còn là giả thuyết:** "thông tin đến muộn" và "thanh toán chậm" đã thấy ở 3/3 phỏng vấn ngày 17. "Bị lãng quên", "bỏ sót" và "người chia không nhận đủ tiền" chưa có bằng chứng (0/3 kể) — đây là phần buổi test ngày 19 phải kiểm chứng.
- **Liên hệ với solution gốc (Case 3, ô "Nói hoặc gõ"):** giữ nguyên case và user. Solution gốc giả định chỗ vướng ở thao tác chuyển; ngày 17 nhóm đã Refine sang khâu thông tin đến muộn. Ba option ngày 19 vẫn nằm trong ví/app chuyển tiền và có thể tái dùng ý tưởng ô "Nói hoặc gõ" làm một cơ chế.
- **Bằng chứng từ ngày 17 (trích Insight Summary / Chặng 3):**
  - Insight: "Chỗ chậm phụ thuộc vào người trả hộ (gửi bill, chia tiền, gửi QR hoặc số tài khoản), không phải trí nhớ hay thao tác của người chuyển" (3/3 phỏng vấn).
  - P01 Khánh Linh: *"Chắc phải sau đấy phải hai ba hôm đấy."* (chờ người trả hộ gửi bill, chuyển chậm 2–3 hôm)
  - P02 Hiếu: *"Có người trả hộ rồi cứ việc đợi rồi nó báo tiền cho mình chuyển thôi."*
  - P03 Đoàn: *"Tầm 2 tiếng sau thì bạn ấy gửi hóa đơn vào nhóm Zalo."* (chờ ~2 tiếng + ~15 phút lấy số tài khoản)
  - Khi có QR kèm số tiền: *"mình chuyển ngay tại quán và mình không có phải chờ hay là hỏi gì thêm."* (P03)
- **Insight làm điểm tựa:** Insight mới ở Chặng 3 ngày 17 — thông tin chia tiền đến muộn từ phía người trả hộ là nguyên nhân chính khiến trả chậm (hướng Pivot/Refine).
- **Ẩn số then chốt chưa được chứng minh:** Ngày 17 chỉ thấy *chờ muộn*; insight còn ghi chỗ chậm "không phải do trí nhớ". Vế *lãng quên → bỏ sót → người chia thiếu tiền* trong hypothesis vì vậy là giả định mạnh nhất và chưa được chứng minh (0/3 kể sai sót hay người chia thiếu tiền). Buổi test cần trả lời: khi bảng chia tiền đến muộn, người dùng có thật sự quên/để trôi không, và cái gì giúp họ trả đúng lúc: có sẵn QR kèm số tiền, một lời nhắc, hay việc nhập lệnh nhanh?

## 3. Three Solution Options

Chi tiết xem [three-option-design-sheet.md](three-option-design-sheet.md). Link trải nghiệm xem [prototype-link.md](prototype-link.md).

| Option | Cơ chế hoạt động (ngắn gọn) | Mức tự trị Người–AI | Link prototype |
|---|---|---|---|
| A | Người dùng tự mở app, gõ đủ câu lệnh (người nhận + số tiền + nội dung); AI chỉ khớp tên với danh bạ/lịch sử chuyển tiền và đưa danh sách để người dùng tự chọn; chuyển sau khi xác nhận PIN/vân tay | Thấp (User-led / Copilot) | [Chuyển tiền bằng một câu](https://claude.ai/artifact/5wfEH6D4YHQXbjUJV7E2ix) · [mã nguồn](prototype/prototype-A/index.html) |
| B | ……… | Trung bình (Co-creation) | ……… |
| C | ……… | Cao (AI-initiated with review) | ……… |

## 4. Đóng góp của từng thành viên

### Đặng Việt Anh — 2A202603685
- **Option phụ trách:** ………
- **Đóng góp vào Human–AI Decision Table:** ………
- **Hỗ trợ đồng đội:** ………
- **Phiên test chủ trì:** [prototype-feedback-2A202603685.md](prototype-feedback-2A202603685.md)

### Vũ Đức Anh — 2A202603714
- **Option phụ trách:** **Option B — Khớp Nhóm** ([prototype HTML](prototype/prototype-B/index.html)) — https://chia-tien-khop-nhom.optimisticglade17.chatgpt.site
- **Đóng góp vào Human–AI Decision Table:** Thiết kế cơ chế hệ thống khớp sẵn danh tính, chi tiết món, số tiền và mã QR điền sẵn nội dung chuyển khoản cho từng người; giữ quyền kiểm soát cho người dùng qua nút *Cần chỉnh lại*, *Đây không phải phần của tôi* và bước tự xác nhận chuyển khoản.
- **Hỗ trợ đồng đội:** Dựng prototype HTML tương tác và triển khai Private Site để nhóm dùng thử.
- **Phiên test chủ trì:** [prototype-feedback-2A202603714.md](prototype-feedback-2A202603714.md)

### Nguyễn Văn Ngọc Sơn — 2A202603600
- **Option phụ trách:** **Option A — Chuyển tiền bằng một câu** (tự trị thấp) · [prototype](https://claude.ai/artifact/5wfEH6D4YHQXbjUJV7E2ix) · [mã nguồn](prototype/prototype-A/index.html)
- **Đóng góp vào Human–AI Decision Table:** ………
- **Hỗ trợ đồng đội:** ………
- **Phiên test chủ trì:** [prototype-feedback-2A202603600.md](prototype-feedback-2A202603600.md)

## 5. Dữ liệu kiểm thử & Bài học

### 5.1 Dữ kiện quan sát từng phiên
- **Phiên 1 (Đặng Việt Anh):** ………
- **Phiên 2 (Vũ Đức Anh):** ………
- **Phiên 3 (Nguyễn Văn Ngọc Sơn):** ………

### 5.2 Bảng tổng hợp 3 phiên

| Nội dung | Feedback 1 | Feedback 2 | Feedback 3 | Pattern / Đối lập |
|---|---|---|---|---|
| First Action | ……… | ……… | ……… | ……… |
| Major Breakdown | ……… | ……… | ……… | ……… |
| Control Taken | ……… | ……… | ……… | ……… |
| Selected Option | ……… | ……… | ……… | ……… |
| Key Trade-off | ……… | ……… | ……… | ……… |

Chi tiết: [group-feedback-synthesis.md](group-feedback-synthesis.md)

### 5.3 Next Change (duy nhất)
………

### 5.4 Still Unproven
………

## 6. AI Support Log

Chi tiết: [ai-support-log.md](ai-support-log.md)

- **Công cụ AI đã dùng (ai dùng):** ………
- **AI hỗ trợ hiệu quả ở khâu:** ………
- **Điểm sai sót của AI nhóm đã tự sửa:** ………
