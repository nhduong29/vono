# Vono — Roadtrip Planner

Ứng dụng HTML tĩnh cho chuyến roadtrip gia đình miền Trung (26/12/2026 – 02/01/2027).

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
