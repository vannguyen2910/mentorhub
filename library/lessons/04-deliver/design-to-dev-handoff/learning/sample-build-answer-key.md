# Đáp án: bản build mẫu (chỉ dành cho người dạy)

File này nằm trong `learning/` nên không lên site. Trang mẫu: `assets/sample-build.html`. Spec: mục "Spec của bản build mẫu" trong lesson.

## Ba lỗi cài sẵn

| # | Lỗi | Spec yêu cầu | Bản build làm | Cách phát hiện | Layer gợi ý |
|---|---|---|---|---|---|
| 1 | Thiếu state loading | "Đang tải lịch hẹn…" và ba thẻ giữ chỗ | Vùng nội dung trống | Mở `?state=loading` | Rule: mọi danh sách phải có state loading |
| 2 | Vùng chạm quá nhỏ | Tối thiểu 44 × 44 px | Nút Sửa và Hủy 18 × 18 px, cách nhau 2 px | Đo bằng công cụ inspect của trình duyệt | Template: component nút icon |
| 3 | Thứ tự focus sai | "Đặt lịch mới" đứng đầu | Nút nằm cuối thứ tự Tab dù hiển thị ở trên cùng | Bấm Tab từ đầu trang | Template: thứ tự phần tử trong layout |

Lỗi 2 không đạt cả WCAG 2.2 mục 2.5.8: mục tiêu nhỏ hơn 24 px và hai nút quá sát nhau nên không được hưởng ngoại lệ về khoảng cách.

Layer là gợi ý. Học viên chọn layer khác vẫn đúng nếu giải thích được.

## Những chỗ đúng spec

Breakpoint 600 px, padding 16 và 24 px, khoảng cách giữa thẻ 12 px, màu chữ, contrast, tiêu đề dài được rút gọn, focus nhìn thấy rõ, state empty và error.
