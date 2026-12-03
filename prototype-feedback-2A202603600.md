# Prototype Feedback Note — Nguyễn Văn Ngọc Sơn (2A202603600)

**Họ tên người phỏng vấn:** Nguyễn Văn Ngọc Sơn · **Mã học viên:** 2A202603600
**Tester / Bối cảnh:** P01 — Nguyễn Xuân Khánh Linh (phỏng vấn ngày 17)
**Ngày test:** 03/12/2026 · **Thời lượng:** khoảng 10 phút
**Relevant Context Question:** “Gần đây bạn có lần nào đi ăn hay đi chơi với nhóm, một người khác trả hộ, mà về sau bạn phải trả lại không?” → Trả lời: Có. Lần gần nhất là nhóm 4 bạn cấp hai đi ăn, đi karaoke box, rồi 3 người đi Grab về chung. *“bọn tớ chắc cũng phải khoảng một tuần sau đấy mới quyết toán xong ấy”*: người chi tiền *“cứ quên gửi QR”*, còn người phải trả thì *“trong lúc mà bạn ấy gửi QR có thể đang bận việc gì đấy chẳng hạn, thế xong rồi cũng quên bẵng đi mất”*. Tester cũng từng tự trả muộn: *“Mình đang rảnh… mình nhắn lên trên nhóm là ‘Gửi QR đi’ thì nó mãi không gửi. Và đến lúc mà nó gửi QR lúc đấy mình lại bận rồi… mình lại quên mất… lúc mình lại rảnh nữa thì mình mới trả lại cho họ.”*

> Ghi chú về nguồn: điền từ bản ghi âm chuyển thành chữ. Nhãn người nói trong bản chuyển chữ bị lẫn ở vài chỗ, nên người nói được xác định theo nội dung câu. Câu nào không chắc ai nói thì không ghi là lời tester.

## 1. Ghi chép hành vi (Fact-First) — lần lượt cho A / B / C

| Tiêu điểm quan sát | Option A | Option B | Option C |
|---|---|---|---|
| First Action | Hỏi người điều phối: *“bây giờ mình cần làm gì với mấy cái app này nhỉ?”*. Trước khi tester thao tác, người điều phối đã giới thiệu bill trong Zalo, chỉ vào QR (*“dưới này là có phần QR để mình quét”*) rồi đưa sang Ví demo. Vì vậy hành động đầu tiên **không tự phát** | Đọc nút *“Kiểm tra phần của tôi”* rồi hỏi *“Phần đấy lúc này là sao ta?”* | Người điều phối hướng dẫn về màn hình chính (*“ở dưới dưới dưới ấy”*), chỉ ra Zalo và ngân hàng. Tester đọc *“Xem và chuyển…”* |
| Hesitation / hiểu sai (>3s) | Không biết phải chuyển bao nhiêu: *“mình đang chưa biết mình phải chuyển bao nhiêu ấy. Bây giờ làm thế nào để biết mình chuyển bao nhiêu?”*, rồi *“Sao mình lại biết được?”*. Người điều phối trả lời *“600.000”*, sau đó sửa thành *“1,2 triệu chia 6… 200.000”*. Tester không tự tính phần của mình | *“đang không hiểu cái bill này ở đâu ra nhé”*. Người điều phối xác nhận bill chỉ bấm được một lần, *“bị lỗi một chút giao diện”* | Hỏi *“Cái thế là… làm xong rồi đúng không?”*. Không rõ đã hoàn tất hay chưa |
| Evidence checking (đọc hay bỏ qua) | Có đọc lại: *“Mình check lại thông tin nhé, xem là đã đúng chưa nào. 0451… 5826. Ờ, chuẩn rồi.”* (tài khoản trong demo là 0451 0003 8826; chưa rõ tester đọc nhầm hay bản chuyển chữ ghi sai). Hỏi người điều phối để xác nhận người nhận: *“Bạn Minh đúng không?”* | Không thấy trong ghi âm | Đọc dòng ngân hàng hỏi *“có phải bạn nợ người này bao nhiêu không”* (nêu lại ở câu hỏi so sánh) |
| Control & Recovery | Không thấy dùng Sửa, Đổi, Huỷ hay Hoàn tác. Xác nhận bằng vân tay (*“Mình có vân tay”*). Bấm gửi biên lai sau khi hỏi *“Gửi biên lai vào Zalo à?”* | Người điều phối nói *“Phần combo bạn không ăn thì bạn có thể tích ra ngoài”*. Ghi âm không xác nhận tester có bỏ món nào | Không thấy trong ghi âm |
| Help Needed (số lần hỏi người điều phối) | Khoảng 5 lần: cần làm gì, chuyển bao nhiêu, sao biết được, có phải Minh không, có gửi biên lai không. Người điều phối còn **đưa sẵn số tiền** | Khoảng 2 lần (phần của tôi là sao, bill ở đâu ra), cộng một lần người điều phối chủ động chỉ cách bỏ món | Khoảng 1–2 lần, cộng phần người điều phối dẫn đường về màn hình chính |

**Selected Option:** Option A
**Trade-offs (sẵn sàng hy sinh gì):** Tester chọn A dù ở A vẫn phải tự chia tiền. Đổi lại, tester được một flow mình hiểu và ví không đọc tin nhắn Zalo. Tuy vậy, tester nói rõ là muốn phần chia tiền được tự động (xem câu 3).
**Counter-evidence (điều làm nhóm “vỡ mộng”):**
- Giả định của A là người dùng tự biết số tiền. Trong phiên này tester không tự tính mà hỏi người điều phối. Người điều phối đưa số sai (600.000đ, rồi 200.000đ; đáp án đúng là 210.000đ), nên phiên này không kiểm chứng được việc tự tính đúng phần của mình.
- Insight ngày 17 nói chỗ chậm *“không phải trí nhớ”*, nhưng ở câu hỏi bối cảnh tester kể mình **quên** vì QR đến đúng lúc đang bận, và phải khoảng một tuần sau mới quyết toán xong.
- Tester muốn hệ thống tự chia tiền như C, nhưng lại không thích C vì ví phải đọc tin nhắn Zalo.

## 2. Câu hỏi so sánh — trả lời nguyên văn của tester
1. Chọn A/B/C, vì sao? → “chắc là cái này ok nhất… bởi vì là mình hiểu được cái flow của nó ấy. Còn cái ví này mình thực ra không hiểu tại sao nó tự dưng hiện cái bill này lên… nó không được rõ ràng… Cái này thì ok, nó là ở trong cái app Zalo trước, xong rồi mình có thể back lại màn hình chính, xong rồi vào ví, rồi mình chuyển đúng không? Cái đó thì mình thấy nó tiện hơn. Còn cái app này thực ra nó cũng có cái flow đấy nhưng mà… nó không có mấy cái để mình bấm… bấm bấm như ở cái option A này… bấm bấm option A thì mình thấy nó sẽ dễ dùng hơn ấy.”
2. Muốn tự làm khâu nào, giao AI khâu nào? → “cái phần tự tay kiểu quét QR rồi là nhập… nhập cái nội dung nó hơi lâu ấy. Nên là… mình sẽ muốn là hệ thống có thể giúp mình đến cái đoạn mà… để mình có thể kiểm tra lại đúng không, kiểu mình soát lại một lượt. Nếu chẳng hạn như số tài khoản thì cái đấy hơi khó check thủ công thì… hệ thống có thể nó báo lại cho mình là cái này có ở trong cái lưu của mình không, tức là mình đã từng chuyển cho người này chưa ấy.”
3. Còn lấn cấn / lo lắng điều gì? → B: “vì nó không hiểu cái bill tự dưng nó nhảy từ đâu ra ấy… Mình không hiểu cái flow của cái B này.” C: “ở trong ngân hàng này ghi là có phải bạn nợ người này bao nhiêu không ấy, tức là họ phải truy cập vào tin nhắn Zalo của mình à? Mình thấy như thế nó hơi ảnh hưởng tới cái mức độ bảo mật ấy. Mình không thích.” A (khi nào không phù hợp): “ở đây là mình vẫn phải tự chia cái số tiền trong đầu ấy, thì mình muốn là có cách nào đấy để mà nó tự động hóa cái phần đấy đi.” Sau khi người điều phối gợi ý gộp với C, tester đồng ý: “giống như option C thì mình có thể được tự chia… tức là họ tự chia tiền cho mình ấy.”

## 3. Bóc tách 4 tầng
- **OBSERVED** (nguyên văn / thao tác thật, không suy đoán):
  - Câu chuyện bối cảnh: khoảng một tuần sau mới quyết toán xong. Người chi tiền quên gửi QR, người trả quên vì QR đến lúc đang bận.
  - Ở A, tester hỏi *“làm thế nào để biết mình chuyển bao nhiêu?”* và nhận số tiền từ người điều phối (600.000đ, rồi 200.000đ). Tester xác nhận Trần Đức Minh với người điều phối, đọc lại số tài khoản, xác nhận bằng vân tay và gửi biên lai vào Zalo.
  - Ở B, tester nói *“không hiểu cái bill này ở đâu ra”*, và bill bị lỗi chỉ bấm được một lần.
  - Ở C, tester hỏi *“làm xong rồi đúng không?”*.
  - Tester chọn A vì *“hiểu được cái flow”* và có *“mấy cái để mình bấm”*. Tester muốn hệ thống làm đến bước để mình *“soát lại một lượt”*, muốn được báo *“đã từng chuyển cho người này chưa”*, và không thích C vì phải *“truy cập vào tin nhắn Zalo”*.
  - Người điều phối đã chỉ vào QR, đưa sang Ví demo, đưa số tiền và chỉ cách bỏ món ở B trước khi tester tự làm.
- **INTERPRETED** (nhóm diễn giải nguyên nhân):
  - Với tester này, chỗ khó của A nằm ở khâu biết mình phải trả bao nhiêu, không phải ở thao tác chuyển.
  - Lý do chọn A gắn với việc hiểu được từng bước và giữ quyền riêng tư, hơn là với tốc độ.
  - Lời kể về việc quên (QR đến lúc đang bận) gợi ý rằng thời điểm thông tin đến quan trọng ngang với việc thông tin đến muộn.
  - Vì người điều phối dẫn dắt nhiều, dữ liệu First Action và Help Needed của phiên này yếu.
- **DECIDED — NEXT CHANGE:** *(Đề xuất, nhóm cần chốt)* Giữ A ở mức tự trị thấp, thêm một bước giúp tính phần tiền từ hoá đơn mà người dùng **tự mở hoặc tự chọn**, rồi để người dùng kiểm tra và sửa. Ví không tự đọc nhóm Zalo.
- **STILL UNPROVEN:**
  - Tester có tự tính được 210.000đ nếu không ai đưa số không.
  - Nếu không được chỉ đường, ở chế độ có QR tester sẽ chạm QR hay tự mở Ví.
  - Mối lo bảo mật còn không nếu việc tính tiền chỉ chạy trên bill do người dùng tự đưa vào.
  - Đọc số tài khoản “5826” là tester đọc nhầm hay lỗi chuyển chữ.
  - Một lời nhắc có giúp trường hợp “QR đến lúc đang bận” hay không.

> Lưu ý: Không dùng AI để bịa/chuốt lại phản hồi của tester. Giữ ranh giới giữa lời thật và diễn giải.
