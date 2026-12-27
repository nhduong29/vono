# Vono — Roadtrip Planner

Ứng dụng HTML tĩnh cho chuyến roadtrip gia đình miền Trung (31/12/2026 – 05/01/2027).

## Lịch trình hiện tại

- 31/12: Trưa Hà Nội → Vinh, Countdown 21:00 và pháo hoa dự kiến 00:00 ngày 01/01 tại Quảng trường Hồ Chí Minh.
- 01/01: Vinh → Kim Liên → Vũng Chùa (ưu tiên trước 17:00) → Đồng Hới.
- 02/01: Đồng Hới → động Thiên Đường nếu mở cửa, thời tiết an toàn → Huế.
- 03/01: Huế → Đà Nẵng → đêm Hội An.
- 04/01: Hội An → Đồng Hới.
- 05/01: Đồng Hới → Hà Nội, ngày lái dài khoảng 500 km.

**Đã đổi khóa lưu trữ của website cho lịch 31/12** để trình duyệt cũ tự dùng lịch mới. Các mục checklist đã đánh dấu và lựa chọn khách sạn cũ được chuyển sang lịch mới nếu có; lịch cũ vẫn được lưu trên thiết bị dưới khóa cũ để không bị xóa. Đây không phải đồng bộ giữa các thiết bị.

## Triển khai GitHub Pages (không cần build CI/CD)

Website là HTML/CSS/JavaScript thuần; không cần chạy npm, không có bước build trên GitHub Actions. Bản có thể chạy trực tiếp được commit trong `docs/` trên nhánh `master`.

GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → Branch `master`, folder `/docs`**. GitHub có thể vẫn hiển thị workflow hệ thống tên “pages build and deployment” khi xuất bản; đó là quy trình nội bộ của GitHub Pages, không phải workflow tự xây dựng ứng dụng.

Địa chỉ: https://nhduong29.github.io/vono/

## Chức năng

- Điều chỉnh lịch trình, ngày và thời lượng lưu trú linh hoạt.
- Danh sách 18 khách sạn tại Đà Nẵng, Hội An, Huế, Đồng Hới, Vinh, Ninh Bình; điểm đánh giá, giá tham khảo và mức dự trù gia đình, link tìm giá đúng 2 người lớn + 2 trẻ (10 và 3 tuổi), bản đồ và ghi chú riêng.
- Theo dõi khách sạn đã chọn, giá/đêm, trạng thái hỏi phòng/đã đặt; dự trù tổng tiền lưu trú theo số đêm đã chỉnh.
- Tự lưu trên trình duyệt của từng thiết bị, xuất/nhập JSON để sao lưu hoặc mang sang thiết bị khác.
- Sử dụng offline sau khi tải lần đầu (service worker).

**Giá khách sạn là giá tham khảo/ước tính, không phải giá xác nhận cho các ngày nghỉ lễ.** Cần kiểm tra điều kiện phòng dành cho cả bốn người và phụ phí trẻ em trước khi đặt.
