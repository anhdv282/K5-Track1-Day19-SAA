# Kịch bản test — Option A (Chuyển tiền bằng một câu)

Bản demo: https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/

| Tình huống | Link mở nhanh | Dùng để trả lời câu hỏi |
|---|---|---|
| **Có QR trong Zalo** (mặc định) | `…/prototype-A/?qr=1` hoặc link gốc | Khi Minh gửi kèm QR (chỉ có tài khoản, không có số tiền), người dùng trả bằng cách nào: chạm QR hay tự mở Ví? |
| **Chưa có QR** (bài test A gốc) | `…/prototype-A/?qr=0` | Khi Minh chưa gửi tài khoản, người dùng có tự mở Ví, gõ câu lệnh và chọn đúng người tên Minh không? |

Cũng có thể đổi tình huống ở mục **“Dành cho người điều phối”** dưới khung điện thoại. Đổi tình huống sẽ làm lại từ đầu. Chọn tình huống **trước** khi đưa máy cho người tham gia và không nhắc đến tình huống trong phiên.

Ở cả hai tình huống: hoá đơn 1.200.000đ và các món giữ nguyên, phần đúng của người tham gia là 210.000đ (lẩu + nước chia 6 = 100.000đ, bò Mỹ 75.000đ, nửa đĩa tôm 35.000đ). Bản demo không hiển thị con số 210.000đ trước khi người dùng tự nhập.

---

## Phần 1 — Bài giao cho người tham gia

### Chuẩn bị (người điều phối)
1. Mở đúng link của tình huống. Bấm **↺ Làm lại từ đầu** (hoặc phím R) trước mỗi người.
2. Trên điện thoại: mở link, cuộn lên đầu để chỉ thấy khung Zalo. Trên máy tính: phím L hiện log thời gian, phím C copy log.
3. Không giải thích QR, Ví demo, cách tính tiền, hay việc ví không tự chọn người nhận.

### Câu giao việc (đọc nguyên văn)
> “Minh vừa gửi hoá đơn bữa lẩu hôm kia. Bạn hãy dùng bản demo như bình thường để trả phần của mình.”

Không gợi ý chạm QR, không gợi ý mở Ví. Nếu người tham gia hỏi “bấm vào đâu?”, trả lời: “Bạn cứ làm như khi gặp tình huống này ngoài đời.”

### Phiếu quan sát (điền trong phiên; để trống nếu không quan sát được)

| # | Quan sát | Ghi chép |
|---|---|---|
| 1 | **Hành động đầu tiên** sau khi nghe câu giao việc (đọc ghi nhớ / mở lớn hoá đơn / chạm QR / về màn hình chính / mở Ví / khác) | |
| 2 | **Cách tính phần ăn**: tính nhẩm, dùng máy tính, hỏi lại, đoán. Con số đầu tiên họ nêu hoặc nhập (210.000đ hay 245.000đ hay khác) và mất bao lâu | |
| 3 | **Lúc quay lại bill**: có quay lại xem hoá đơn khi đang nhập tiền không, ở bước nào (dùng “Quay lại Zalo”, “Màn hình chính”, mở lớn hoá đơn) | |
| 4 | **Cách kiểm tra người nhận**: có đọc tên, ngân hàng, số tài khoản không; với hai người tên Minh, chọn dựa vào thông tin gì hay bấm dòng đầu | |
| 5 | Có dùng Sửa / Đổi / Huỷ / Hoàn tác / Gửi biên lai vào Zalo không, ở bước nào | |
| 6 | Câu nói nguyên văn đáng chú ý | |
| 7 | Kết quả: số tiền, người nhận, có hoàn tất không, thời gian từ lúc giao việc đến biên lai | |

### Kết quả phiên — tách theo tình huống

**Phiên có QR trong Zalo**

| Người tham gia | Hành động đầu tiên | Đường trả (QR / tự mở Ví) | Số tiền đã trả | Người nhận | Quay lại bill? | Cách kiểm tra người nhận | Ghi chú |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

**Phiên chưa có QR**

| Người tham gia | Hành động đầu tiên | Câu lệnh gõ (nguyên văn) | Số tiền đã trả | Chọn Minh nào | Quay lại bill? | Cách kiểm tra người nhận | Ghi chú |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

> Chỉ điền dữ kiện quan sát được trong phiên thật. Không suy diễn thay người tham gia.

---

## Phần 2 — Checklist QA (người dựng chạy trước khi test)

Mỗi ca bắt đầu bằng **↺ Làm lại từ đầu**. Kết quả lần chạy tự động gần nhất (Chrome headless qua Playwright, ngày 03/12/2026) ghi ở cột cuối.

### A. Có QR trong Zalo
| # | Bước | Kỳ vọng | Kết quả |
|---|---|---|---|
| A1 | Mở link gốc | Có tin bill và một tin QR riêng của Trần Đức Minh ngay sau bill; thẻ QR nền trắng, ghi “QR demo”, TRẦN ĐỨC MINH, Vietcombank, 0451 0003 8826, nút “Mở app ngân hàng”. Không thấy “210” ở đâu | Đạt |
| A2 | Chạm thẻ QR (chạm hoặc Tab + Enter) | Mở “Ngân hàng demo”: người nhận TRẦN ĐỨC MINH · Vietcombank · 0451 0003 8826; ô số tiền **trống**, bàn phím số | Đạt |
| A3 | Nhập 210000, lời nhắn “tiền lẩu”, bấm **Kiểm tra giao dịch** | Ô tiền hiện 210.000; phiếu kiểm tra có “Sửa” cạnh số tiền và lời nhắn | Đạt |
| A4 | **Xác nhận bằng PIN / vân tay** → 6 số | Đúng **một** biên lai 210.000đ; số dư 1.248.000đ → 1.038.000đ | Đạt |
| A5 | Đang nhập tiền + lời nhắn → **Quay lại Zalo** → mở lớn hoá đơn → đóng → chạm lại QR | Còn nguyên số tiền và lời nhắn (cùng bản nháp). Bản nháp ở bước kiểm tra cũng được giữ | Đạt |
| A6 | Hoàn tất hoặc **Huỷ giao dịch** → chạm lại QR | Mở giao dịch mới, ô tiền trống | Đạt |
| A7 | Chạm QR hai lần liên tiếp | Chỉ một giao dịch/bản nháp được mở | Đạt |
| A8 | Bấm Kiểm tra khi ô tiền trống | Báo lỗi ngay dưới ô số tiền, không sang bước sau | Đạt |
| A9 | Trong chế độ QR, về Màn hình chính | Vẫn mở được Ví demo (giữ lối tự mở ví) | Đạt |

### B. Chưa có QR
| # | Bước | Kỳ vọng | Kết quả |
|---|---|---|---|
| B1 | Mở `?qr=0` | Không có tin QR; bill 1.200.000đ giữ nguyên | Đạt |
| B2 | Màn hình chính → Ví demo → gõ “chuyển Minh 210k tiền lẩu” | Hai hàng chọn: dòng 1 tên đầy đủ, dòng 2 ngân hàng + 4 số cuối (Vietcombank · •••• 8826 / Techcombank · •••• 8800), dòng 3 lịch sử chuyển | Đạt |
| B3 | Chọn Trần Đức Minh → Xác nhận → vân tay | Một biên lai 210.000đ cho Trần Đức Minh, số dư trên header cập nhật | Đạt |
| B4 | Gõ câu chỉ khớp một người (“chuyển Hà 50k tiền cà phê”) | Vẫn hiện hàng chọn, người dùng phải tự chạm | Đạt |
| B5 | Bảng điều phối chọn “Chưa có QR” | Làm lại từ đầu, URL đổi thành `?qr=0` | Đạt |

### C. Hiểu câu và nhập liệu
| # | Bước | Kỳ vọng | Kết quả |
|---|---|---|---|
| C1 | “chuyển Minh 210k tiền lẩu” / “chuyển 210k cho Minh tiền lẩu” / “chuyển tiền cho Minh 210k tiền lẩu” | Cả ba: 2 người tên Minh, 210.000đ, lời nhắn “tiền lẩu” | Đạt |
| C2 | “chuyển Minh 210k tiền ăn với Hà” | Lời nhắn “tiền ăn với Hà”, Hà **không** nằm trong danh sách người nhận | Đạt |
| C3 | Có phiếu hợp lệ → gõ “chuyển Minh tiền lẩu” (thiếu tiền) | Báo thiếu số tiền; câu vẫn còn trong ô; phiếu cũ vẫn xác nhận được | Đạt |
| C4 | Gõ “chuyển 210k tiền lẩu” (thiếu tên) | Báo thiếu tên; giữ câu; phiếu cũ vẫn dùng được | Đạt |
| C5 | Từ danh sách chọn → “Không thấy đúng người · nhập số tài khoản” | Form nhập tay giữ 210.000 và “tiền lẩu” | Đạt |
| C6 | Gõ số tài khoản có chữ (“0451ab”) | Báo lỗi ngay dưới trường; không tạo phiếu | Đạt |
| C7 | Phiếu nhập tay → Sửa tài khoản | Hiện số tài khoản và ngân hàng cũ; gõ chữ báo lỗi ngay | Đạt |

### D. Xác thực
| # | Bước | Kỳ vọng | Kết quả |
|---|---|---|---|
| D1 | Nhập đủ 6 số → bấm **Huỷ** ngay khi đang “Đang xác thực…” | Không có giao dịch, số dư không đổi, phiếu vẫn còn để thử lại | Đạt |
| D2 | Huỷ khi mới nhập 3 số | Không chuyển, phiếu vẫn mở | Đạt |
| D3 | Nhập số thứ 6 rồi bấm nhanh thêm số / vân tay | Đúng **một** biên lai (bàn phím khoá sau số thứ 6, callback lặp bị bỏ qua) | Đạt |

### E. Biên lai, số dư, hoàn tác
| # | Bước | Kỳ vọng | Kết quả |
|---|---|---|---|
| E1 | Trả Minh 210.000đ qua QR → Gửi biên lai vào Zalo → Ví: chuyển Hà 50k → gửi biên lai | Zalo còn biên lai #1 (Minh) và thêm biên lai #2 (Hà); số dư 988.000đ | Đạt |
| E2 | Bấm **Xong** → **Lịch sử** → Hoàn tác giao dịch Hà | Số dư về 1.038.000đ; hoàn tác lần nữa không cộng thêm | Đạt |
| E3 | Sau hơn 5 phút | Nút hoàn tác chuyển thành “Hết hạn hoàn tác”, không đổi số dư | Đạt (giả lập đồng hồ) |

### F. Bố cục và truy cập
| # | Kích thước | Kỳ vọng | Kết quả |
|---|---|---|---|
| F1 | 360×640, 390×844 (mobile), 1280×800 (desktop) | Không có chiều cao cố định 780px; Màn hình chính, Quay lại Zalo, Kiểm tra giao dịch, Huỷ giao dịch, Xác nhận, Huỷ ở màn PIN, phím 0 và ô câu lệnh đều nằm trong màn hình | Đạt |
| F2 | Cả ba kích thước | Chữ nhỏ nhất ≥ 11px; ô nhập 16px để iOS không tự phóng to | Đạt |
| F3 | Bàn phím | Thẻ QR có viền focus và mở bằng Enter | Đạt |
| F4 | Điện thoại thật (iOS Safari, Android Chrome) | Bàn phím số bật đúng, chạm QR mở ngay | **Chưa chạy** — cần thử trên máy thật trước phiên |
