# AI Support Log — Nhóm SAA

> Ghi đầy đủ mọi lần dùng AI. Không dùng AI để bịa trích dẫn/hành vi/phản hồi tester, hay viết thay phần đóng góp cá nhân và reflection.

| # | Người dùng | Công cụ AI | Mục đích sử dụng | Kết quả AI tạo ra | Phần nhóm tự chỉnh sửa / bác bỏ |
|---|---|---|---|---|---|
| 1 | Đặng Việt Anh | Claude Code | Kiểm tra tiến độ repo; soạn kịch bản phỏng vấn tester (rà câu hỏi tránh dẫn dắt); sắp xếp ghi chép phiên test vào phiếu feedback | Danh sách việc còn lại; kịch bản phỏng vấn; bảng Fact-First | Ghi chép hành vi, lời tester và Counter-evidence do Việt Anh quan sát và cung cấp; AI chỉ sắp xếp vào ô, không thêm dữ kiện.|
| 2 | Vũ Đức Anh | ChatGPT (Private Site) | Dựng prototype HTML tương tác (Khớp Nhóm) và xuất bản link test online | [Option B](prototype/prototype-B/index.html) gồm 5 màn hình từ link cá nhân, khớp phần ăn, QR điền sẵn đến xác nhận đã trả và tiến độ nhóm. Bản test tại https://chia-tien-khop-nhom.optimisticglade17.chatgpt.site | Loại bỏ phương án Bill Nhanh và chọn Khớp Nhóm để tập trung vào người thanh toán lại phần chia |
| 3 | Nguyễn Văn Ngọc Sơn | Claude Code (Claude Opus 5.5) | (1) Tách Hypothesis Phương án 2 thành 5 thành tố, nháp bảng 70%/30%, Distance Check, cột A của Decision Table và Prototype Annotation A; (2) dựng prototype HTML Option A trên khung giao diện của Option C; (3) kiểm thử prototype A trên trình duyệt; (4) soạn prompt để Codex review | Bản nháp các mục trong design sheet và README; [prototype A](prototype/prototype-A/index.html) (gõ đủ lệnh → AI gợi ý người nhận → kiểm tra → PIN); 38 ca kiểm thử tự động, phát hiện và sửa lỗi đọc số tiền ("0,065tr", số âm, số 0) và lỗi nhận tên trong lời nhắn thành người nhận | Bác bỏ bảng 30% đầu tiên của AI, vốn dựa trên "người dùng tự đặt nhắc": người dùng chưa có thông tin để trả thì không thể tự đặt nhắc, nên đổi sang cơ chế AI tìm người nhận, điền số tiền, chuyển sau PIN. Đổi tên người trả hộ trong fixture để không trùng tên tester P01. Chọn dựng lại A theo dữ liệu và khung của C để giữ 70% giống nhau. Đoạn đóng góp cá nhân ở README mục 4 tự viết, không dùng AI |
| 4 | ……… | ……… | ……… | ……… | ……… |

## Tóm tắt
- **Công cụ đã dùng (ai dùng):** Claude Code (Việt Anh, Ngọc Sơn), ChatGPT Private Site (Đức Anh), Codex để review (Ngọc Sơn).
- **Khâu AI hỗ trợ hiệu quả:** Dựng prototype HTML, nháp design sheet, soạn kịch bản phỏng vấn, kiểm thử prototype.
- **Sai sót của AI nhóm đã tự sửa:** Bảng 30% dựa trên "người dùng tự đặt nhắc" bị bác; lỗi đọc số tiền ("0,065tr", số âm, số 0) và lỗi nhận tên trong lời nhắn làm người nhận ở Option A.
- **Việc nhóm cố ý KHÔNG dùng AI:** Phần đóng góp cá nhân, reflection, và việc ghi lại hành vi, lời tester (AI không bịa hay chuốt phản hồi).
