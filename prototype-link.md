# Prototype Links — Nhóm SAA

> Tất cả link phải để chế độ **Anyone with the link can view**.

| Option | Người dựng | Công cụ (Figma / HTML / Paper) | Link | Đã mở public? |
|---|---|---|---|---|
| A | Nguyễn Văn Ngọc Sơn | HTML (GitHub Pages) | [Chuyển tiền bằng một câu](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/) · tình huống có QR: [`?qr=1`](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/?qr=1) · chưa có QR: [`?qr=0`](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-A/?qr=0) | ☑ |
| B | Vũ Đức Anh | HTML | [Khớp Nhóm](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-B/) | ☑ |
| C | Đặng Việt Anh | HTML/CSS/JS (GitHub Pages) | [Gợi ý khoản cần trả](https://anhdv282.github.io/K5-Track1-Day19-SAA/prototype/prototype-C/) | ☑ |

## Điểm bắt đầu chung / Reset
- Màn bối cảnh chung (Common Context) theo contract: nhóm Zalo "Hội ăn trưa" — tin hoá đơn bún chả 13:45 ("Mỗi người 65.000") và tin 13:58 có số tài khoản. Cả ba option phải bắt đầu từ màn này.
- **Hạn chế đã biết:** hiện chỉ C bắt đầu từ màn này. A bắt đầu từ nhóm Zalo "Lẩu cuối tuần" (hoá đơn 1.200.000đ, phần đúng 210.000đ cho Trần Đức Minh), B từ bữa lẩu do An trả (phần của Chi 247.000đ). Khác biệt giữa ba option trong buổi test có thể đến từ dữ liệu chứ không chỉ từ mức tự trị.
- Cách reset về trạng thái ban đầu (Option C): bấm "↺ Làm lại từ đầu" dưới khung điện thoại, hoặc phím `R`.

## Nhiệm vụ mẫu cho tester
“Trong tình huống này, bạn hãy thử sử dụng từng phương án thiết kế để hoàn tất việc trả phần tiền ăn của bạn cho Minh Anh.”

## Checklist Test-ready
- [ ] Người lạ tự mở link và hoàn thành task qua A, B, C không cần mớm lời — *chưa đạt: P01 cần người điều phối chỉ đường và đưa số tiền; P02 bỏ cuộc ở B*
- [ ] Cùng data fixture, cùng UI style (70%) — *chưa đạt: A dùng lẩu 1.200.000đ, B dùng lẩu do An trả, C dùng bún chả 65.000đ*
- [x] Có nút Edit/Undo/Cancel nhìn thấy được
- [x] Có nút Reset về đầu (A, B, C)
- [ ] Không option nào được trau chuốt vượt trội — *nhóm cần tự đánh giá: A được sửa và kiểm thử nhiều nhất*
