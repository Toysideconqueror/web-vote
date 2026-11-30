# Web Vote – AI Thực Chiến

Trang bình chọn team làm tốt nhất, gồm **1 file `index.html`**, không cần backend, dữ liệu lưu trong `localStorage`.

## Cách dùng
Mở `index.html` bằng trình duyệt (double-click là chạy).

1. Nhập **Họ và tên**, **MSSV**, **Email**.
2. Chọn 1 team (mỗi team 4–5 thành viên, lấy từ file `NHOM_AI_THUC_CHIEN.xlsx`).
3. Gửi vote. Sau khi vote chỉ có nút **Sửa vote** (không có "Người tiếp theo"). Tab **Kết quả** hiển thị số vote của từng team và danh sách người đã vote.

## Cơ chế chống gian lận
| # | Quy tắc |
|---|---------|
| 1 | MSSV phải có trong danh sách nhóm (mảng `TEAMS` trong file). |
| 2 | Họ tên phải khớp với MSSV (không phân biệt hoa thường, có dấu hay không dấu). |
| 3 | Mỗi MSSV chỉ có **1 phiếu**; vote lại = **sửa vote** (có hộp xác nhận "Bạn đã vote, có muốn sửa không?"), không tạo phiếu mới. |
| 4 | Muốn sửa vote phải nhập đúng email đã dùng lần đầu. |
| 5 | Một email không được dùng cho nhiều MSSV. |
| 6 | Không được vote cho chính team mình (đổi `ALLOW_SELF_VOTE = true` nếu muốn cho phép). |
| 7 | Xoá toàn bộ dữ liệu cần mã quản trị (`ADMIN_PIN`, mặc định `admin123`, nhớ đổi). |

## Giới hạn cần biết
- `localStorage` chỉ nằm trong **một trình duyệt trên một máy**. Mỗi máy có bộ dữ liệu riêng, nên nên dùng 1 máy làm "điểm bỏ phiếu" (VD: laptop của lớp trưởng).
- Ai mở DevTools vẫn có thể sửa `localStorage`. Đây là giới hạn của việc không có backend.

## Dữ liệu cần kiểm tra lại trong file Excel
- **Ngô Thị Kim Ngân** (VETERAN) chưa có MSSV nên hiện chưa vote được.
- **Nguyễn Gia Thắng** (TopDev) có MSSV `SS204050`, có thể là `SE204050`.
- Có 2 khối cùng ghi "Nhóm 4" (NuGit và FreeFive); trang dùng tên team để phân biệt.

Sửa danh sách: chỉnh mảng `TEAMS` ở đầu thẻ `<script>` trong `index.html`.
