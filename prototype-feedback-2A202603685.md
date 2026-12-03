# Prototype Feedback Note — Đặng Việt Anh (2A202603685)

**Họ tên người phỏng vấn:** Đặng Việt Anh · **Mã học viên:** 2A202603685
**Tester / Bối cảnh:** P02 — Hiếu (phỏng vấn ngày 17)
**Ngày test:** 03/12/2026 · **Thời lượng:** 15 phút
**Relevant Context Question:** "Gần đây bạn có lần nào đi ăn hay đi chơi nhóm mà người khác trả hộ, sau đó bạn phải trả lại không?" → Trả lời: Có

## 1. Ghi chép hành vi (Fact-First) — lần lượt cho A / B / C

| Tiêu điểm quan sát | Option A | Option B | Option C |
|---|---|---|---|
| First Action | User vào Zalo trước, đọc từng dòng của Zalo | User đọc xong rồi không biết phải làm gì tiếp | User đọc Zalo từng dòng rồi dừng lại |
| Hesitation / hiểu sai (>3s) | User vào app ngân hàng, ấn mà không cần đọc, sau đó ấn nút chuyển và chắc chắn mình đã chuyển rồi dừng lại | Không có thao tác nào: user đọc không hiểu mình có đúng khoản phải chuyển không nên ngập ngừng, không ấn | User hiểu nhầm là phải ấn luôn là chuyển, bỏ qua bước xác nhận PIN để chuyển |
| Evidence checking (đọc hay bỏ qua) | Đọc hết | Bỏ qua | Đọc 1 phần |
| Control & Recovery | Kiểm soát được; thoát bằng cách thoát app | Kiểm soát được; thoát bằng cách thoát app | Kiểm soát được; thoát bằng cách thoát app |
| Help Needed (số lần hỏi người điều phối) | 1 lần | 0 lần (user bỏ cuộc luôn, không muốn dùng) | 2 lần |

**Selected Option:** Option C
**Trade-offs (sẵn sàng hy sinh gì):** Chịu đọc ít hơn để đổi lấy ít thao tác hơn
**Counter-evidence (điều làm nhóm “vỡ mộng”):** User sẽ luôn vào ứng dụng sau khi đọc tin nhắn từ zalo, họ mong muốn tích hợp luôn phần AI vào zalo

## 2. Câu hỏi so sánh — trả lời nguyên văn của tester
1. Chọn A/B/C, vì sao? → “Tôi chọn C vì nó có thể gửi lại tin nhắn confirm trong Zalo”
2. Muốn tự làm khâu nào, giao AI khâu nào? → “Muốn tự xác nhận chuyển tiền, chỉ giao AI đọc và so sánh xem đúng hay sai”
3. Còn lấn cấn / lo lắng điều gì? → “Lo lắng là không biết AI có đúng hay sai”

## 3. Bóc tách 4 tầng
- **OBSERVED** (nguyên văn / thao tác thật, không suy đoán):
  - Quan sát thấy tester khá là hoang mang khi không biết phải làm gì tiếp, hoặc không biết AI nhận diện đúng hay sai để so sánh.
  - A: tester vào Zalo trước, đọc từng dòng, rồi vào app ngân hàng, ấn mà không cần đọc, ấn nút chuyển và chắc chắn mình đã chuyển. Hỏi người điều phối 1 lần.
  - B: tester đọc xong không biết phải làm gì tiếp, không chắc có đúng khoản phải chuyển không nên không ấn gì, rồi bỏ cuộc, không muốn dùng. Hỏi người điều phối 0 lần.
  - C: tester đọc Zalo từng dòng rồi dừng lại, hiểu nhầm là phải ấn luôn là chuyển, bỏ qua bước xác nhận PIN. Hỏi người điều phối 2 lần.
  - Ở cả ba option, tester thoát bằng cách thoát app.
  - Tester chọn C: “Tôi chọn C vì nó có thể gửi lại tin nhắn confirm trong Zalo”. Tester muốn tự xác nhận chuyển tiền, chỉ giao AI đọc và so sánh, và lo “không biết AI có đúng hay sai”.
- **INTERPRETED** (nhóm diễn giải nguyên nhân):
  - Do UX hơi kém.
  - Ở B, tester dừng vì không có căn cứ để chắc đó là khoản của mình, không phải vì thao tác khó.
  - Ở C, nút mở đề xuất có thể bị hiểu là nút chuyển tiền luôn, nên bước PIN bị bỏ qua.
  - Tester chọn C vì có tin xác nhận quay lại Zalo, nơi tester bắt đầu. Điều này gợi ý tester muốn kết quả hiện lại ở nơi cả nhóm cùng thấy.
- **DECIDED — NEXT CHANGE:** *(Đề xuất theo bản tổng hợp nhóm, Việt Anh cần chốt)* Không tách thành nhiều thay đổi. Nhóm chọn một thay đổi chung: giữ A và thêm bước “Tính phần của tôi” do người dùng tự mở từ bill, có căn cứ số tiền để tester biết đó đúng là khoản của mình rồi mới xác nhận bằng PIN. Ghi chú ban đầu của Việt Anh: “Sửa lại luồng, hoặc phải guide user cách”.
- **STILL UNPROVEN:**
  - Vế "lãng quên → bỏ sót khoản cần trả" của hypothesis: phiên này chỉ ghi tester từng phải trả lại tiền (trả lời "Có"), chưa ghi nhận tester quên hay bỏ sót.
  - Option B bị bỏ cuộc do nội dung (không chắc đúng khoản phải chuyển) hay do cách trình bày: chưa tách được, chỉ có 1 tester.
  - Option C bị bỏ qua bước PIN do thiết kế nút hay do tester hiểu nhầm: chưa biết, cần thêm tester.
  - Mong muốn tích hợp AI vào Zalo: mới nghe từ 1 tester, chưa biết có phổ biến không.

> Lưu ý: Không dùng AI để bịa/chuốt lại phản hồi của tester. Giữ ranh giới giữa lời thật và diễn giải.
