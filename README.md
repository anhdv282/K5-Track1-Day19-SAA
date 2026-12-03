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
| A — Chuyển tiền bằng một câu | Người dùng gõ tên người nhận, số tiền và lời nhắn. Ví gợi ý người nhận từ danh bạ và lịch sử chuyển tiền. Người dùng chọn người, kiểm tra lệnh rồi xác nhận bằng PIN hoặc vân tay. | Thấp (User-led / Copilot) | [Mở bản A](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/) · [Mã nguồn](prototype/prototype-A/index.html) |
| B — Khớp Nhóm | Ví hiển thị các món đã tính vào phần của Chi. Chi có thể bỏ món để ví tính lại số tiền, mở QR đã điền sẵn rồi bấm “Tôi đã chuyển khoản”. | Trung bình (Co-creation) | [Mở bản B](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-B/) · [Mã nguồn](prototype/prototype-B/index.html) |
| C — Gợi ý khoản cần trả | Từ tin chia tiền trong nhóm, ví chủ động đề xuất trả cho Minh Anh. Người dùng có thể bỏ qua, để sau hoặc mở đề xuất, kiểm tra số tiền, chọn tài khoản nhận rồi xác nhận bằng PIN hoặc vân tay. | Cao (AI-initiated with review) | [Mở bản C](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-C/) · [Mã nguồn](prototype/prototype-C/index.html) |

**Dữ liệu trong các bản hiện tại.** A dùng đúng dữ liệu trong bảng 70% của design sheet: bữa lẩu 6 người, tổng 1.200.000đ, Minh trả hộ nhưng chưa chia tiền và chưa gửi số tài khoản, phần đúng của tester là 210.000đ, danh bạ có hai người tên Minh. C dùng đoạn chat bữa bún chả, trong đó Minh Anh báo mỗi người trả 65.000đ và gửi số tài khoản. B dùng bữa lẩu do An trả hộ, với phần của Chi ban đầu là 247.000đ. Nhóm cần thống nhất dữ liệu trước khi dùng ba bản để so sánh ảnh hưởng của mức tự trị.

## 4. Đóng góp của từng thành viên

### Đặng Việt Anh — 2A202603685
- **Option phụ trách:** **Option C**
- **Đóng góp vào Human–AI Decision Table:** ở C AI tự phát hiện khoản nợ, điền sẵn và nhắn chuyển tiền.
- **Hỗ trợ đồng đội:** hỗ trợ bản nháp để lên kịch bản phỏng vấn tester
- **Phiên test chủ trì:** [prototype-feedback-2A202603685.md](prototype-feedback-2A202603685.md)

### Vũ Đức Anh — 2A202603714
- **Option phụ trách:** **Option B — Khớp Nhóm** ([prototype HTML](prototype/prototype-B/index.html)) — https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-B/index.html
- **Đóng góp vào Human–AI Decision Table:** Thiết kế cơ chế hệ thống khớp sẵn danh tính, chi tiết món, số tiền và mã QR điền sẵn nội dung chuyển khoản cho từng người; giữ quyền kiểm soát cho người dùng qua nút *Cần chỉnh lại*, *Đây không phải phần của tôi* và bước tự xác nhận chuyển khoản.
- **Hỗ trợ đồng đội:** Dựng prototype HTML tương tác và triển khai Private Site để nhóm dùng thử.
- **Phiên test chủ trì:** [prototype-feedback-2A202603714.md](prototype-feedback-2A202603714.md)

### Nguyễn Văn Ngọc Sơn — 2A202603600
- **Option phụ trách:** **Option A — Chuyển tiền bằng một câu** (tự trị thấp) · [prototype](https://claude.ai/artifact/5wfEH6D4YHQXbjUJV7E2ix) · [mã nguồn](prototype/prototype-A/index.html)
- **Đóng góp vào Human–AI Decision Table:** Ở cột A, mình mô tả cách ví dùng danh bạ và lịch sử chuyển tiền để gợi ý người nhận. Người dùng tự nhập số tiền, chọn đúng người dù chỉ có một gợi ý và duyệt bằng PIN hoặc vân tay. Nếu gợi ý sai, người dùng có thể đổi người nhận, nhập tài khoản thủ công hoặc huỷ lệnh. [Bảng quyết định Người–AI](three-option-design-sheet.md#5-humanai-decision-table)
- **Hỗ trợ đồng đội:** Mình chuẩn bị bản nháp bảng 70%/30% và phần Distance Check để nhóm đối chiếu ai khởi động giao dịch và ai chọn người nhận ở từng phương án. Mình dựng A theo đúng dữ liệu trong bảng 70% (hoá đơn lẩu 1.200.000đ, phần 210.000đ, hai người tên Minh). Giao diện ví của A khác hẳn C: giao diện kiểu chat, người dùng nhắn một câu lệnh và ví trả lời bằng danh sách người khớp rồi phiếu lệnh; không có thẻ gợi ý hay thông báo.
- **Phiên test chủ trì:** Mình phụ trách phiên với P01 — Nguyễn Xuân Khánh Linh. [Phiếu ghi chép của phiên](prototype-feedback-2A202603600.md)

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

- **Công cụ AI đã dùng.** Nguyễn Văn Ngọc Sơn dùng Claude Code cho Option A và Codex để rà soát repo. Vũ Đức Anh dùng ChatGPT (Private Site) cho Option B.
- **Khâu AI hỗ trợ.** Với A, Claude Code giúp Sơn phác thảo bảng so sánh, dựng bản HTML và kiểm tra cách ví đọc số tiền, tên người nhận. Với B, ChatGPT giúp dựng luồng tương tác từ kiểm tra phần ăn đến mở QR và ghi nhận đã trả.
- **Điểm nhóm đã chỉnh sửa.** Sơn bác bỏ đề xuất để người dùng tự đặt nhắc vì khi hoá đơn đến muộn, họ vẫn thiếu dữ kiện để trả. Ở A, quá trình kiểm thử cũng phát hiện lỗi đọc số tiền dạng `0,065tr` và lỗi lấy tên trong lời nhắn làm người nhận.
