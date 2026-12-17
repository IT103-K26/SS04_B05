# Phiếu ghi kết quả kiểm

Họ tên: Phan Gia Hien
Lớp: CNTT1 
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Microsoft Edge 159.0.4402.55 (chạy ở chế độ headless)

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa xác minh|
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Họ tên (`ho-ten`). |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Mật khẩu (`mat-khau`), khi gõ `may2026` bằng bàn phím tự động. |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | Khi thử qua máy chủ cục bộ, URL là `/dat-mua`; không có dữ liệu biểu mẫu trên thanh địa chỉ. Yêu cầu gửi là `POST`. |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | Khi thử qua máy chủ cục bộ, URL bắt đầu `/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26...`; có mật khẩu `maytrang26` trên thanh địa chỉ. Tệp nộp đã giữ lại `method="post"`. |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: `banner` (header), `navigation` (nav), `main` (main), `complementary` (aside), `contentinfo` (footer). |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không ở cả hai bề rộng; `scrollWidth` lần lượt là 390 px và 1265 px. |

Một điều tôi phải sửa sau khi kiểm (nếu có): Bổ sung `required` và `minlength="8"` cho ô Mật khẩu để mật khẩu trống hoặc 7 ký tự bị chặn.
