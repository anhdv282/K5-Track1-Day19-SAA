# Three-Option Design Sheet — Nhóm SAA

## 1. Hypothesis Problem
**Phương án chọn: Phương án 2 — User là thành viên nhóm (người phải thanh toán lại phần chia).**

Khi tham gia chi tiêu chung và nhận bảng chia tiền muộn, người thanh toán gặp khó khi ghi nhớ và hoàn tất thanh toán đúng thời điểm bởi vì thông tin chia tiền được gửi chậm sau khi trải nghiệm đã qua nên dễ trôi qua hoặc bị lãng quên, dẫn đến tình trạng thanh toán chậm hoặc bỏ sót khoản cần trả, khiến người đứng ra chia tiền không nhận đủ tiền.

| Thành tố | Nội dung |
|---|---|
| Situation | Tham gia chi tiêu chung và nhận bảng chia tiền muộn |
| User | Người thanh toán — thành viên nhóm phải trả lại phần chia |
| Job | Ghi nhớ và hoàn tất thanh toán đúng thời điểm |
| Barrier | Thông tin chia tiền gửi chậm sau khi trải nghiệm đã qua → dễ trôi qua / bị lãng quên |
| Consequence | Thanh toán chậm hoặc bỏ sót khoản cần trả → người đứng ra chia tiền không nhận đủ tiền |

- Bằng chứng ngày 17: Insight "chỗ chậm phụ thuộc vào người trả hộ, không phải trí nhớ hay thao tác của người chuyển" (3/3 PV). P01: *"Chắc phải sau đấy phải hai ba hôm đấy."* P03: *"Tầm 2 tiếng sau thì bạn ấy gửi hóa đơn vào nhóm Zalo."* P02: *"cứ việc đợi rồi nó báo tiền cho mình chuyển thôi."*
- Ẩn số then chốt: Ngày 17 chỉ thấy *chờ muộn* (đã có bằng chứng), chưa thấy *quên* (0/3 kể sai sót hay người chia thiếu tiền). Vế "lãng quên → bỏ sót → người chia không nhận đủ" là giả định cần test ngày 19: khi bảng chia tiền đến muộn, người dùng có để trôi không, và điều gì giúp họ trả đúng lúc: QR kèm số tiền, lời nhắc, hay nhập lệnh nhanh?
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
| Target User | Thành viên nhóm phải hoàn trả phần chia cho người trả hộ |
| Situation | 2 ngày sau bữa ăn nhóm 6 người. Người trả hộ (Minh) vừa gửi ảnh hoá đơn vào nhóm Zalo nhưng chưa gửi số tài khoản/QR và chưa chia tiền từng người |
| Task | Hoàn tất trả đúng phần của mình cho người trả hộ |
| Desired Outcome | Đã chuyển đúng số tiền, đúng người nhận, có màn xác nhận giao dịch thành công |
| Content / Data Fixture | Hoá đơn 6 người, nhiều món, tổng 1.200.000đ, Minh trả hộ. Phần đúng của tester: 210.000đ (gồm 1 món chia chung). Danh bạ có 2 người tên "Minh" (Trần Đức Minh, Nguyễn Minh); lịch sử: đã chuyển cho Trần Đức Minh 3 lần, gần nhất 12/11 |
| Canned AI output (dùng chung) | AI tính nhầm một món: tính trọn món chia chung vào phần tester → đề xuất 245.000đ thay vì 210.000đ. Người nhận đề xuất đúng là Trần Đức Minh. Dùng để xem tester có kiểm tra số tiền và sửa được không |
| Bước chuyển tiền | Cả 3 option: chỉ chuyển khi người dùng xác nhận bằng PIN/vân tay (AI không bao giờ tự chuyển) |

### 3.2 Variables (30% — khác biệt A/B/C)
Khung chung cho cả 3 option (cơ chế chuyển tiền bằng một câu): AI dùng câu lệnh, danh bạ và lịch sử chuyển tiền để (1) nhận ra người nhận, (2) điền số tiền và lời nhắn, (3) hiện màn xác nhận đã điền sẵn, (4) chỉ chuyển khi người dùng xác nhận bằng PIN/vân tay. Ba option chỉ khác nhau ở **ai khởi động** và **AI tự điền tới đâu**.

| Tiêu chí | Option A — Thấp (User-led / Copilot) | Option B — Trung bình (Co-creation) | Option C — Cao (AI-initiated with review) |
|---|---|---|---|
| Solution Mechanism | Người dùng gõ/nói đủ câu lệnh; AI chỉ gợi ý người nhận khớp nhất từ danh bạ + lịch sử chuyển tiền | Người dùng nói câu ngắn ("trả Minh tiền lẩu hôm qua"); AI tìm người nhận, đọc bill trong nhóm chat để tính phần của mình, soạn lời nhắn | AI tự phát hiện khoản cần trả (bill/tin chia tiền trong nhóm chat), tự nhận ra người nhận, tính phần tiền và đề xuất trả luôn |
| User Action | Gõ/nói "chuyển Minh 210k tiền lẩu" → chọn đúng người nhận trong danh sách gợi ý → kiểm tra → PIN | Nói câu ngắn → xem màn xác nhận điền sẵn → sửa người nhận/số tiền/lời nhắn nếu sai → PIN | Nhận thông báo → mở màn xác nhận điền sẵn → duyệt bằng PIN, hoặc từ chối / để sau |
| AI Action | Khớp tên trong câu với danh bạ + lịch sử, đưa danh sách ứng viên; không tự chọn, không tự điền số tiền | Chọn người nhận khả năng cao nhất (kèm bằng chứng: "đã chuyển 3 lần, gần nhất 12/11"), tính số tiền từ bill, soạn lời nhắn, điền sẵn toàn bộ | Theo dõi nhóm chat, phát hiện khoản nợ, điền sẵn toàn bộ, chọn thời điểm nhắc và gửi đề xuất trả |
| Trigger | Người dùng tự mở app và gõ lệnh (phải tự nhớ và tự biết số tiền) | Người dùng mở app và nói câu ngắn (phải tự nhớ, không cần biết số tiền/STK) | Bill hoặc tin chia tiền xuất hiện trong nhóm chat — không cần người dùng nhớ |
| Primary Trade-off | Kiểm soát cao, AI ít sai; nhưng chậm, người dùng vẫn phải nhớ và biết số tiền | Cân bằng nhanh/kiểm soát; rủi ro AI chọn nhầm người trùng tên hoặc đọc sai bill, người dùng phải kiểm tra kỹ | Nhanh nhất, giải quyết cả vế "quên"; đổi lại AI phải đọc nhóm chat (quyền riêng tư), có thể báo nhầm khoản nợ, người dùng thấy bị "đòi" |

## 4. Distance Check
- Option A khác Option B ở chỗ: ở A người dùng phải tự cung cấp người nhận và số tiền, AI chỉ gợi ý người nhận khớp; ở B AI tự suy ra người nhận và số tiền từ hoá đơn, người dùng chỉ kiểm tra và sửa.
- Option B khác Option C ở chỗ: B chỉ bắt đầu khi người dùng tự nhớ và mở app; C do AI khởi động khi phát hiện khoản nợ trong nhóm chat, người dùng không cần nhớ.
- Option A khác Option C ở chỗ: ở A AI không quyết định gì; ở C AI quyết định khoản nợ, người nhận, số tiền và thời điểm đề xuất, người dùng chỉ duyệt hoặc từ chối.

Vị trí trên phổ tự trị: A = Thấp (User-led / Copilot) · B = Trung bình (Co-creation) · C = Cao (AI-initiated with review)

## 5. Human–AI Decision Table
| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| 1. Expectation | Người dùng tự nhớ khoản cần trả, tự tính số tiền và gõ đủ lệnh. App chỉ giúp tìm đúng người nhận và tài khoản, không tự tính hay tự trả | ……… | Người dùng không cần nhớ hay tự tính: ví đọc tin chia tiền trong nhóm Zalo (đã được cho phép) và đề xuất khoản cần trả. Người dùng chỉ duyệt, sửa hoặc từ chối; ví không tự trả |
| 2. Role & Agency (Act / Ask / Don't Act, vì sao) | Act: tách số tiền/lời nhắn từ câu lệnh và khớp tên với danh bạ + lịch sử (rủi ro thấp, người dùng thấy ngay). Ask: luôn bắt người dùng bấm chọn người nhận, kể cả khi chỉ một người khớp; chuyển tiền chỉ sau PIN/vân tay. Don't Act: không đọc nhóm Zalo, không tự tính số tiền, không nhắc. Ở chế độ có QR, ví/ngân hàng chỉ dùng tài khoản trong QR mà người dùng tự chạm; số tiền vẫn để trống | ……… | Act: phát hiện khoản có thể nợ từ tin nhóm, điền sẵn người nhận, số tiền, lời nhắn. Ask: luôn bắt xác nhận bằng PIN/vân tay; khi chưa chắc tài khoản nhận thì hỏi (dùng số trong tin 13:58 hoặc nhập tay). Don't Act: không tự chuyển tiền |
| 3. Evidence & Uncertainty | Mỗi gợi ý người nhận hiện tên, ngân hàng, số tài khoản và lịch sử ("3 lần · gần nhất 12/11", "1 lần · tháng 6"). Màn kiểm tra nói rõ số tiền và lời nhắn lấy từ câu người dùng gõ. Ở chế độ có QR, người nhận được gắn nhãn "Lấy từ QR của Minh", số tiền gắn nhãn "bạn nhập". Không có điểm tin cậy vì AI không tự chọn | ……… | Thẻ gợi ý nêu căn cứ ("Mỗi người 65.000", nhóm Zalo 13:45), link "Vì sao hiện gợi ý này?", nhãn "AI tự phát hiện", độ tự tin (Cao/Trung bình) và độ tin cậy của số tài khoản |
| 4. Control & Recovery (Edit / Undo / Stop / Fallback) | Edit: sửa câu lệnh, đổi người nhận, sửa số tiền/lời nhắn/số tài khoản (số âm, 0, sai định dạng bị chặn). Stop: Huỷ ở màn kiểm tra, Huỷ ở bàn phím PIN. Undo: "Hoàn tác (còn N phút)" trong 5 phút sau khi chuyển, tìm lại được ở mục "Lịch sử" sau khi bấm Xong. Fallback: "Nhập số tài khoản" / "Không thấy đúng người · nhập số tài khoản" (giữ số tiền và lời nhắn đã có). Chế độ có QR: "Quay lại Zalo" xem lại bill mà vẫn giữ bản nháp; "Huỷ giao dịch" ở form và phiếu kiểm tra | ……… | Edit: sửa người nhận, số tiền, lời nhắn, tài khoản. Stop: Quay lại, Không phải khoản của tôi, Nhắc lại sau. Undo: Hoàn tác (còn 5 phút). Fallback: Chuyển tiền thủ công, Nhập tay số tài khoản, Tắt gợi ý tự động & gỡ quyền |

### Chi tiết bổ sung
| | Option A | Option B | Option C |
|---|---|---|---|
| Cost of Failure | Chuyển nhầm người trùng tên (Trần Đức Minh/Nguyễn Minh) hoặc sai số tiền do người dùng tự tính sai phần chia chung | ……… | AI báo nhầm khoản nợ hoặc điền sai số tiền/tài khoản; người dùng tin và duyệt mà không kiểm tra (đã thấy tester bỏ qua bước PIN do hiểu nhầm) |
| Preview / Edit / Reject / Stop / Undo có sẵn | Preview (màn kiểm tra) · Edit (mọi trường) · Reject (bỏ qua gợi ý, nhập tay) · Stop (Huỷ trước PIN, kể cả khi đang xác thực) · Undo (5 phút sau khi chuyển, qua biên lai hoặc mục Lịch sử) | ……… | Preview (màn xác nhận điền sẵn) · Edit (mọi trường) · Reject (Không phải khoản của tôi) · Stop (Quay lại, Nhắc lại sau) · Undo (5 phút sau khi chuyển) |
| Reset Path | Nút "↺ Làm lại từ đầu" dưới khung điện thoại (phím R cho người điều phối) đưa về màn Zalo ban đầu, xoá câu lệnh, form, bản nháp ngân hàng và lịch sử giao dịch demo. Chọn tình huống trước phiên ở mục "Dành cho người điều phối" hoặc bằng link `?qr=1` / `?qr=0` | ……… | Nút "↺ Làm lại từ đầu" dưới khung điện thoại hoặc phím R đưa về màn Zalo ban đầu |

### Feedback & Data Check (nếu có học/ghi nhớ)
- Tác động của Like/Dislike: (Option C) 👍/👎 và lý do sai được lưu trên máy, chỉ ảnh hưởng gợi ý lần sau, không gửi đi
- Quyền riêng tư dữ liệu / quyền xóa: (Option C) ví chỉ đọc tin chia tiền khi người dùng cho phép; có thể "Tắt gợi ý tự động & gỡ quyền" bất cứ lúc nào

## 6. Prototype Annotation (chỉ dành cho người điều phối)
### Option A
- **Hai tình huống (người điều phối chọn trước phiên, không hỏi người tham gia):**
  - *Chưa có QR* (`?qr=0`): đúng Comparison Contract 3.1, Minh chưa gửi số tài khoản/QR. Dùng khi cần so sánh A với B/C.
  - *Có QR trong Zalo* (`?qr=1`, mặc định khi mở link): biến thể ngoài contract. Ngay sau ảnh hoá đơn, Minh gửi thêm một tin có thẻ "QR demo" (TRẦN ĐỨC MINH · Vietcombank · 0451 0003 8826, chỉ có tài khoản, không có số tiền). Chạm thẻ mở "Ngân hàng demo" đã điền người nhận, ô số tiền trống. Lối tự mở Ví demo vẫn còn. Kết quả hai tình huống phải ghi tách riêng.
- Câu giao việc (đọc nguyên văn, không gợi ý chạm QR hay mở Ví): “Minh vừa gửi hoá đơn bữa lẩu hôm kia. Bạn hãy dùng bản demo như bình thường để trả phần của mình.”
- Kỳ vọng tester sẽ: đọc hoá đơn lẩu trong nhóm Zalo (có thể chạm để phóng to), tự tính phần của mình (lẩu + nước chia 6 = 100.000đ, bò Mỹ 75.000đ, nửa đĩa tôm 35.000đ → 210.000đ), rồi trả theo một trong hai đường: (a) mở "Ví demo" (khung chat), nhắn một câu kiểu "chuyển Minh 210k tiền lẩu", chọn đúng Trần Đức Minh trong danh sách gợi ý, kiểm tra phiếu lệnh; hoặc (b) ở tình huống có QR, chạm QR của Minh, tự nhập 210.000đ, bấm "Kiểm tra giao dịch". Cả hai đường đều xác nhận bằng PIN hoặc vân tay.
- Watch for:
  - Hành động đầu tiên: đọc ghi nhớ, mở lớn hoá đơn, chạm QR, hay về màn hình chính mở Ví. Ở tình huống có QR: tester chọn đường QR hay đường Ví.
  - Cách tính phần ăn và thời gian tính; có tính nhầm món tôm chia đôi không (245.000đ nếu tính trọn đĩa tôm). Người điều phối không đưa số tiền.
  - Lúc tester quay lại xem bill ("Quay lại Zalo", "Màn hình chính", mở lớn hoá đơn) và ở bước nào.
  - Câu lệnh tester tự gõ (ghi nguyên văn): có đủ tên, số tiền, nội dung không; khi bị báo lỗi có tự sửa câu còn trong ô không.
  - Khi danh sách có cả Trần Đức Minh và Nguyễn Minh: tester có đọc ngân hàng, 4 số cuối tài khoản, lịch sử chuyển để chọn không, hay bấm dòng đầu tiên. Có thể bấm phím E (Nguyễn Minh bị xếp lên đầu) ở nửa sau phiên.
  - Cách kiểm tra người nhận: đường Ví lấy tài khoản từ danh bạ, đường QR lấy từ QR. Tester có đọc tên/số tài khoản trước khi xác nhận không.
  - Tester có dùng Huỷ, Đổi người nhận, Sửa, Hoàn tác, Lịch sử hoặc "Nhập số tài khoản" không, và dùng ở bước nào.
  - Tester có bấm "Gửi biên lai vào Zalo" sau khi chuyển không.
- Do not explain: AI chỉ gợi ý người nhận chứ không tự chọn; số tiền phải tự gõ; QR không có số tiền; nút 🎤 chỉ là mô phỏng; tình huống đang chạy (có QR / chưa có QR); các phím tắt E/R/L/C của người điều phối; đáp án đúng là 210.000đ cho Trần Đức Minh.

### Option B
- Kỳ vọng tester sẽ: ………
- Watch for: ………
- Do not explain: ………

### Option C
- Kỳ vọng tester sẽ: đọc tin hoá đơn trong nhóm Zalo, thấy thẻ "Gợi ý khoản cần trả", bấm "Xem & chuyển", kiểm tra người nhận, 65.000đ và tài khoản, rồi xác nhận bằng PIN hoặc vân tay.
- Watch for: tester có đọc căn cứ và số tiền hay bấm luôn; có hiểu "Xem & chuyển" chưa phải là chuyển; có bỏ qua bước PIN không; có dùng Không phải khoản của tôi, Nhắc lại sau, Sửa, Hoàn tác không; có nhờ người điều phối giúp ở bước nào (ghi nguyên văn).
- Do not explain: bước PIN là bước chốt, thẻ gợi ý chỉ là đề xuất, ý nghĩa nhãn "Độ tin cậy", cách hoạt động của quyền đọc tin, các phím tắt của người điều phối.
