# Group Feedback Synthesis — Nhóm SAA

## 1. Bảng tổng hợp 3 phiên
| Nội dung đối chiếu | Feedback 1 (Đặng Việt Anh – 2A202603685) | Feedback 2 (Vũ Đức Anh – 2A202603714) | Feedback 3 (Nguyễn Văn Ngọc Sơn – 2A202603600) | Pattern lặp lại / Điểm đối lập |
|---|---|---|---|---|
| First Action | A: vào Zalo trước, đọc từng dòng. B: đọc xong rồi không biết làm gì tiếp. C: đọc Zalo từng dòng rồi dừng lại | A: thanh kéo app. B: thông báo. C: thông báo | A: hỏi *“bây giờ mình cần làm gì với mấy cái app này nhỉ?”*; người điều phối đã chỉ QR và đưa sang Ví demo trước khi tester làm (không tự phát) | Cả ba tester đều đọc tin trong Zalo hoặc thông báo trước, chưa ai tự đi thẳng vào thao tác chuyển. Ở P02 và P01, tester dừng lại vì không biết bước tiếp theo |
| Major Breakdown | B: không chắc đó có đúng khoản phải chuyển không nên không ấn gì, rồi bỏ cuộc. C: hiểu nhầm là ấn luôn là chuyển, bỏ qua bước xác nhận PIN. A: vào app ngân hàng ấn mà không cần đọc | A: khó tìm nút bấm. B: nhiều bước. C: nhiều chữ | A: không biết phải trả bao nhiêu (*“làm thế nào để biết mình chuyển bao nhiêu?”*), người điều phối đưa số (600.000đ rồi 200.000đ; đúng là 210.000đ). B: *“không hiểu cái bill này ở đâu ra”* | B làm cả ba tester vướng (không hiểu bill từ đâu ra, không chắc đúng khoản, nhiều bước). Chỗ vướng nằm ở khâu hiểu và biết số tiền, không nằm ở thao tác chuyển |
| Control Taken | Cả ba option: thoát bằng cách thoát app. Phiếu không ghi việc dùng Sửa, Huỷ hay Hoàn tác. Hỏi người điều phối: A 1 lần, B 0 lần, C 2 lần | A: tự kéo thanh (kéo 3 lần rồi nhấn “Tiếp tục”). B: tự mở thông báo. C: bấm loạn nút | A: đọc lại số tài khoản, hỏi người điều phối để xác nhận Trần Đức Minh, xác nhận bằng vân tay, gửi biên lai vào Zalo; không dùng Sửa/Huỷ/Hoàn tác | Không phiếu nào ghi tester dùng Sửa, Huỷ hay Hoàn tác. Tester lấy lại quyền kiểm soát bằng cách đọc lại, hỏi người điều phối hoặc thoát app |
| Selected Option | Option C: *“Tôi chọn C vì nó có thể gửi lại tin nhắn confirm trong Zalo”* | Option A: *“Chọn A vì dễ dùng”* | Option A: *“mình hiểu được cái flow của nó”*, có *“mấy cái để mình bấm”* | P01 và P03 chọn A vì hiểu được flow và dễ dùng. P02 chọn C vì có tin xác nhận trong Zalo |
| Key Trade-off | Chịu đọc ít hơn để đổi lấy ít thao tác hơn. Muốn tự xác nhận chuyển tiền, chỉ giao AI đọc và so sánh đúng sai | Chọn dễ dùng hơn giao diện đẹp. Muốn tự xác nhận chuyển khoản, để AI tự tìm và điền thông tin | Chấp nhận tự chia tiền để có flow dễ hiểu và ví không đọc tin nhắn Zalo (*“hơi ảnh hưởng tới cái mức độ bảo mật”*), nhưng muốn phần chia tiền được tự động | Cả ba muốn tự xác nhận chuyển tiền và để AI tìm, điền hoặc so sánh thông tin. Đối lập: P02 muốn AI làm ngay trong Zalo, còn P01 không thích ví đọc tin nhắn Zalo |

## 2. Quy luật hành vi (Behavior Patterns)
1. Tester muốn tự bấm xác nhận chuyển tiền, chỉ giao AI phần tìm, điền và so sánh thông tin. P02: *“Muốn tự xác nhận chuyển tiền, chỉ giao AI đọc và so sánh xem đúng hay sai”*. P03: *“Tự xác nhạn chuyển khoản, AI tự tìm và điền thông tin”*. P01 muốn hệ thống giúp đến bước để mình *“soát lại một lượt”*. (bằng chứng: phiên 1, 2, 3)
2. Tester lo AI sai hoặc AI đọc quá nhiều dữ liệu. P02: *“Lo lắng là không biết AI có đúng hay sai”*. P03: *“Lo lắng về bảo mật và độ chính xác khi dùng AI”*. P01 không thích C vì ví phải *“truy cập vào tin nhắn Zalo”*. (bằng chứng: phiên 1, 2, 3)
3. Không tester nào đi hết B một cách trơn tru, và lý do đều là không hiểu số tiền hay bill từ đâu ra. P02 không chắc đúng khoản nên bỏ cuộc, P01 nói *“không hiểu cái bill này ở đâu ra”*, P03 thấy B nhiều bước. (bằng chứng: phiên 1, 2, 3)
4. Ở A, chỗ khó là biết mình phải trả bao nhiêu chứ không phải thao tác chuyển. P01 hỏi *“làm thế nào để biết mình chuyển bao nhiêu?”* và nhận số từ người điều phối. P01 cũng muốn phần chia tiền được tự động. (bằng chứng: phiên 3; phiếu phiên 1 và 2 không ghi tester tự tính tiền ở A)
5. Mâu thuẫn giữa các tester: P02 chọn C và muốn AI được tích hợp luôn vào Zalo. P01 từ chối C chính vì ví đọc tin nhắn Zalo. P01 và P03 chọn A vì hiểu được flow và dễ dùng, dù A là option ít tự động nhất.

## 3. Quyết định Next Change (đúng MỘT)
- **Next Change:** *(Đề xuất, nhóm cần chốt)* Giữ A ở mức tự trị thấp và thêm một bước “Tính phần của tôi” do người dùng **tự mở** từ bill trong Zalo. Ví đề xuất số tiền kèm căn cứ (tổng bill, số người, món nếu có). Người dùng sửa được số tiền, rồi vẫn tự kiểm tra và xác nhận bằng PIN hoặc vân tay. Ví không tự đọc nhóm Zalo.
- **Dữ kiện từ 3 phiên dẫn tới quyết định:**
  - P01 và P03 chọn A vì hiểu được flow và dễ dùng.
  - Chỗ vướng lớn nhất ở A của P01 là không biết phải trả bao nhiêu, và P01 muốn phần chia tiền được tự động.
  - Cả ba tester muốn tự xác nhận và để AI chỉ tìm, điền hoặc so sánh (pattern 1).
  - P01 và P03 lo về bảo mật hoặc việc AI đọc tin (pattern 2). Vì vậy việc tính tiền chỉ chạy khi người dùng tự chọn bill.
- **Vì sao không chọn các thay đổi khác:**
  - *Làm rõ B:* B vướng ở cả ba phiên, nhưng chưa tách được lỗi do nội dung hay do cách trình bày. Sửa B cũng không trả lời được câu hỏi tester cần AI giúp tới đâu.
  - *Đưa C vào Zalo theo ý P02:* chỉ một tester muốn vậy, và nó đi ngược mối lo bảo mật của P01 và P03. Ở phiên P02, tester còn bỏ qua bước PIN ở C, nên tăng tự động lúc này là rủi ro.
  - *Tối giản giao diện (đề xuất của phiên 2):* quá rộng để kiểm chứng bằng một lần test.

## 4. Still Unproven
- Vế “lãng quên → bỏ sót → người chia thiếu tiền” của hypothesis. Chỉ P01 kể từng quên vì QR đến lúc đang bận, P02 và P03 không có dữ kiện.
- Tester có tự tính được phần của mình (210.000đ) không nếu người điều phối không đưa số. Ở P01, người điều phối đã đưa số.
- Người dùng còn lo bảo mật không nếu AI chỉ tính trên bill do chính họ chọn.
- B bị bỏ cuộc vì nội dung hay vì cách trình bày. Tester bỏ qua bước PIN ở C vì thiết kế nút hay vì hiểu nhầm.
- Ba option chưa dùng chung một bộ dữ liệu (A: lẩu 1.200.000đ; B: lẩu do An trả; C: bún chả 65.000đ). Khác biệt giữa các option có thể đến từ dữ liệu chứ không chỉ từ mức tự trị.
- Mỗi phiên chỉ có một tester, và người điều phối có dẫn dắt (rõ nhất ở P01).
- Cần thử thêm:
  - Test lại A có bước “Tính phần của tôi” với 2–3 tester mới, không đưa số tiền và không chỉ đường.
  - Đo xem tester có tự mở bước này không, có sửa số tiền không, và có còn nêu lo ngại bảo mật không.
  - Dùng chung một bộ dữ liệu cho cả ba option.

## 5. Đối chiếu với Hypothesis Problem
- **Giả thuyết được ủng hộ / bị lung lay ở điểm nào:**
  - Vế “thông tin chia tiền đến muộn khiến trả chậm” tiếp tục được ủng hộ. P01 kể nhóm phải khoảng một tuần sau mới quyết toán xong vì người chi quên gửi QR.
  - Vế “lãng quên” có một bằng chứng từ P01: QR đến đúng lúc đang bận rồi quên. Điều này lung lay insight ngày 17 (“không phải trí nhớ”).
  - Vế “bỏ sót khoản” và “người chia không nhận đủ tiền” vẫn chưa có bằng chứng.
- **Counter-evidence đáng chú ý:**
  - Trong buổi test, chỗ vướng không nằm ở việc nhớ hay thao tác chuyển, mà ở việc biết mình phải trả bao nhiêu và hiểu số tiền từ đâu ra (A ở P01, B ở cả ba phiên).
  - Tester nghiêng về option ít tự động (2/3 chọn A), dù P01 muốn phần chia tiền được tự động.

> Không dùng kiểu “3 người thích B” hay tuyên bố sẵn sàng thương mại hóa; luôn giải thích bằng hành vi và lý do.
