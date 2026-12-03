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
| A — Chuyển tiền bằng một câu | Người dùng gõ tên người nhận, số tiền và lời nhắn. Ví gợi ý người nhận từ danh bạ và lịch sử chuyển tiền. Người dùng chọn người, kiểm tra lệnh rồi xác nhận bằng PIN hoặc vân tay. Ở tình huống có QR, người dùng còn có thể chạm QR của Minh trong Zalo để mở “Ngân hàng demo” đã điền người nhận và tự nhập số tiền. | Thấp (User-led / Copilot) | [Mở bản A](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/) · [Mã nguồn](prototype/prototype-A/index.html) |
| B — Khớp Nhóm | Ví hiển thị các món đã tính vào phần của Chi. Chi có thể bỏ món để ví tính lại số tiền, mở QR đã điền sẵn rồi bấm “Tôi đã chuyển khoản”. | Trung bình (Co-creation) | [Mở bản B](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-B/) · [Mã nguồn](prototype/prototype-B/index.html) |
| C — Gợi ý khoản cần trả | Từ tin chia tiền trong nhóm, ví chủ động đề xuất trả cho Minh Anh. Người dùng có thể bỏ qua, để sau hoặc mở đề xuất, kiểm tra số tiền, chọn tài khoản nhận rồi xác nhận bằng PIN hoặc vân tay. | Cao (AI-initiated with review) | [Mở bản C](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-C/) · [Mã nguồn](prototype/prototype-C/index.html) |

**Dữ liệu trong các bản hiện tại.** A dùng dữ liệu trong bảng 70% của design sheet: bữa lẩu 6 người, tổng 1.200.000đ, Minh trả hộ nhưng chưa chia tiền, phần đúng của tester là 210.000đ, danh bạ có hai người tên Minh. A có hai tình huống do người điều phối chọn trước phiên: “Chưa có QR” (`?qr=0`, đúng contract, Minh chưa gửi số tài khoản) và “Có QR trong Zalo” (`?qr=1`, mặc định, Minh gửi thêm QR chỉ có tài khoản, không có số tiền). C dùng đoạn chat bữa bún chả, trong đó Minh Anh báo mỗi người trả 65.000đ và gửi số tài khoản. B dùng bữa lẩu do An trả hộ, với phần của Chi ban đầu là 247.000đ. Nhóm cần thống nhất dữ liệu trước khi dùng ba bản để so sánh ảnh hưởng của mức tự trị.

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
- **Option phụ trách:** **Option A — Chuyển tiền bằng một câu** (tự trị thấp) · [prototype](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/) · [mã nguồn](prototype/prototype-A/index.html)
- **Đóng góp vào Human–AI Decision Table:** Ở cột A, mình mô tả cách ví dùng danh bạ và lịch sử chuyển tiền để gợi ý người nhận. Người dùng tự nhập số tiền, chọn đúng người dù chỉ có một gợi ý và duyệt bằng PIN hoặc vân tay. Nếu gợi ý sai, người dùng có thể đổi người nhận, nhập tài khoản thủ công hoặc huỷ lệnh. Mình thêm tình huống có QR: người dùng chạm QR của Minh trong Zalo, ngân hàng chỉ điền sẵn người nhận, số tiền vẫn để trống để A giữ mức tự trị thấp. [Bảng quyết định Người–AI](three-option-design-sheet.md#5-humanai-decision-table)
- **Hỗ trợ đồng đội:** Mình chuẩn bị bản nháp bảng 70%/30% và phần Distance Check để nhóm đối chiếu ai khởi động giao dịch và ai chọn người nhận ở từng phương án. Mình dựng A theo đúng dữ liệu trong bảng 70% (hoá đơn lẩu 1.200.000đ, phần 210.000đ, hai người tên Minh). Giao diện ví của A là kiểu chat, khác hẳn C: người dùng nhắn một câu lệnh, ví trả lời bằng danh sách người khớp rồi phiếu lệnh. Trước buổi test, mình thêm lựa chọn "Có QR" / "Chưa có QR" cho người điều phối và sửa A để chạy được trên điện thoại. Sau buổi test, mình điền cột Feedback 3 vào bảng tổng hợp.
- **Phiên test chủ trì:** Mình phụ trách phiên với P01 — Nguyễn Xuân Khánh Linh (03/12/2026, khoảng 10 phút). Tester chọn A vì hiểu được flow, nhưng không tự tính được phần tiền của mình. Mình đã đưa số tiền giúp tester nên dữ liệu phiên này yếu ở khâu tính tiền. [Phiếu ghi chép của phiên](prototype-feedback-2A202603600.md)

## 5. Dữ liệu kiểm thử & Bài học

### 5.1 Dữ kiện quan sát từng phiên
- **Phiên 1 (Đặng Việt Anh):** Test với P02 Hiếu ngày 03/12/2026, 15 phút. Ở A, tester đọc Zalo từng dòng rồi vào app ngân hàng, ấn mà không cần đọc. Ở B, tester không chắc đó có đúng khoản phải chuyển nên không ấn gì rồi bỏ cuộc. Ở C, tester hiểu nhầm là ấn luôn là chuyển và bỏ qua bước PIN. Tester chọn C vì có tin xác nhận gửi lại trong Zalo. Tester muốn tự xác nhận, chỉ giao AI đọc và so sánh, và lo không biết AI đúng hay sai. Chi tiết: [phiếu feedback](prototype-feedback-2A202603685.md)
- **Phiên 2 (Vũ Đức Anh):** Test với P03 Đoàn ngày 03/12/2026, 10 phút. Ở A, tester khó tìm nút bấm, kéo thanh 3 lần rồi nhấn “Tiếp tục”. B bị chê nhiều bước, C bị chê nhiều chữ. Tester chọn A vì dễ dùng. Tester muốn tự xác nhận chuyển khoản, để AI tìm và điền thông tin, và lo về bảo mật và độ chính xác của AI. Chi tiết: [phiếu feedback](prototype-feedback-2A202603714.md)
- **Phiên 3 (Nguyễn Văn Ngọc Sơn):** Test với P01 ngày 03/12/2026, khoảng 10 phút. Ở câu hỏi bối cảnh, tester kể nhóm phải khoảng một tuần sau mới quyết toán xong, và mình từng quên trả vì QR đến đúng lúc đang bận. Ở A, tester không tự tính được phần của mình mà hỏi người điều phối, rồi chọn Trần Đức Minh, đọc lại số tài khoản, xác nhận bằng vân tay và gửi biên lai. Tester chọn A vì hiểu được flow, không thích C vì ví phải đọc tin nhắn Zalo, và muốn phần chia tiền được tự động. Người điều phối đã chỉ đường và đưa số tiền, nên dữ liệu First Action và cách tính tiền của phiên này yếu. Chi tiết: [phiếu feedback](prototype-feedback-2A202603600.md)

### 5.2 Bảng tổng hợp 3 phiên

| Nội dung | Feedback 1 | Feedback 2 | Feedback 3 | Pattern / Đối lập |
|---|---|---|---|---|
| First Action | A: vào Zalo trước, đọc từng dòng. B: đọc xong rồi không biết làm gì tiếp. C: đọc Zalo từng dòng rồi dừng lại | A: thanh kéo app. B: thông báo. C: thông báo | A: hỏi *“bây giờ mình cần làm gì với mấy cái app này nhỉ?”*; người điều phối đã chỉ QR và đưa sang Ví demo trước khi tester làm (không tự phát) | Cả ba tester đều đọc tin trong Zalo hoặc thông báo trước, chưa ai tự đi thẳng vào thao tác chuyển. Ở P02 và P01, tester dừng lại vì không biết bước tiếp theo |
| Major Breakdown | B: không chắc đó có đúng khoản phải chuyển không nên không ấn gì, rồi bỏ cuộc. C: hiểu nhầm là ấn luôn là chuyển, bỏ qua bước xác nhận PIN. A: vào app ngân hàng ấn mà không cần đọc | A: khó tìm nút bấm. B: nhiều bước. C: nhiều chữ | A: không biết phải trả bao nhiêu (*“làm thế nào để biết mình chuyển bao nhiêu?”*), người điều phối đưa số (600.000đ rồi 200.000đ; đúng là 210.000đ). B: *“không hiểu cái bill này ở đâu ra”* | B làm cả ba tester vướng (không hiểu bill từ đâu ra, không chắc đúng khoản, nhiều bước). Chỗ vướng nằm ở khâu hiểu và biết số tiền, không nằm ở thao tác chuyển |
| Control Taken | Cả ba option: thoát bằng cách thoát app. Phiếu không ghi việc dùng Sửa, Huỷ hay Hoàn tác. Hỏi người điều phối: A 1 lần, B 0 lần, C 2 lần | A: tự kéo thanh (kéo 3 lần rồi nhấn “Tiếp tục”). B: tự mở thông báo. C: bấm loạn nút | A: đọc lại số tài khoản, hỏi người điều phối để xác nhận Trần Đức Minh, xác nhận bằng vân tay, gửi biên lai vào Zalo; không dùng Sửa/Huỷ/Hoàn tác | Không phiếu nào ghi tester dùng Sửa, Huỷ hay Hoàn tác. Tester lấy lại quyền kiểm soát bằng cách đọc lại, hỏi người điều phối hoặc thoát app |
| Selected Option | Option C: *“Tôi chọn C vì nó có thể gửi lại tin nhắn confirm trong Zalo”* | Option A: *“Chọn A vì dễ dùng”* | Option A: *“mình hiểu được cái flow của nó”*, có *“mấy cái để mình bấm”* | P01 và P03 chọn A vì hiểu được flow và dễ dùng. P02 chọn C vì có tin xác nhận trong Zalo |
| Key Trade-off | Chịu đọc ít hơn để đổi lấy ít thao tác hơn. Muốn tự xác nhận chuyển tiền, chỉ giao AI đọc và so sánh đúng sai | Chọn dễ dùng hơn giao diện đẹp. Muốn tự xác nhận chuyển khoản, để AI tự tìm và điền thông tin | Chấp nhận tự chia tiền để có flow dễ hiểu và ví không đọc tin nhắn Zalo (*“hơi ảnh hưởng tới cái mức độ bảo mật”*), nhưng muốn phần chia tiền được tự động | Cả ba muốn tự xác nhận chuyển tiền và để AI tìm, điền hoặc so sánh thông tin. Đối lập: P02 muốn AI làm ngay trong Zalo, còn P01 không thích ví đọc tin nhắn Zalo |

Chi tiết: [group-feedback-synthesis.md](group-feedback-synthesis.md)

### 5.3 Next Change (duy nhất)
*(Đề xuất, nhóm cần chốt)* Giữ A ở mức tự trị thấp và thêm một bước “Tính phần của tôi” do người dùng **tự mở** từ bill trong Zalo. Ví đề xuất số tiền kèm căn cứ (tổng bill, số người, món nếu có). Người dùng sửa được số tiền, rồi vẫn tự kiểm tra và xác nhận bằng PIN hoặc vân tay. Ví không tự đọc nhóm Zalo. Lý do và các phương án bị loại: [group-feedback-synthesis.md](group-feedback-synthesis.md#3-quyết-định-next-change-đúng-một)

### 5.4 Still Unproven
- Vế “lãng quên → bỏ sót → người chia thiếu tiền”: chỉ P01 kể từng quên, chưa ai kể bỏ sót hay người chia thiếu tiền.
- Tester có tự tính được phần của mình không nếu không ai đưa số.
- Người dùng còn lo bảo mật không nếu AI chỉ tính trên bill do họ tự chọn.
- Ba option chưa dùng chung một bộ dữ liệu, và mỗi phiên chỉ có một tester có người điều phối dẫn dắt.

## 6. AI Support Log

Chi tiết: [ai-support-log.md](ai-support-log.md)

- **Công cụ AI đã dùng.** Nguyễn Văn Ngọc Sơn dùng Claude Code cho Option A và Codex để rà soát repo. Vũ Đức Anh dùng ChatGPT (Private Site) cho Option B.
- **Khâu AI hỗ trợ.** Với A, Claude Code giúp Sơn phác thảo bảng so sánh, dựng bản HTML và kiểm tra cách ví đọc số tiền, tên người nhận. Với B, ChatGPT giúp dựng luồng tương tác từ kiểm tra phần ăn đến mở QR và ghi nhận đã trả.
- **Đợt sửa A cho bản test trên điện thoại.** Claude Code giúp Sơn thêm tin QR demo và màn “Ngân hàng demo”, thêm lựa chọn tình huống có QR / chưa có QR, sửa lỗi xác thực, đọc câu lệnh, biên lai, số dư và bố cục, rồi chạy 110 ca kiểm thử trên trình duyệt (chưa thử trên điện thoại thật). AI cũng xếp bản ghi âm phiên P01 vào phiếu feedback, chỉ dùng lời và thao tác có trong bản ghi; Sơn bổ sung ngày test và thời lượng.
- **Điểm nhóm đã chỉnh sửa.** Sơn bác bỏ đề xuất để người dùng tự đặt nhắc vì khi hoá đơn đến muộn, họ vẫn thiếu dữ kiện để trả. Ở A, quá trình kiểm thử cũng phát hiện lỗi đọc số tiền dạng `0,065tr` và lỗi lấy tên trong lời nhắn làm người nhận.
