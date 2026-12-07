# Vono — Roadtrip miền Trung 2026–2027

Ứng dụng lập lịch trình tự túc cho chuyến Hà Nội → Đà Nẵng → Hội An → Huế → Phong Nha → Đồng Hới → Vũng Chùa → Nam Đàn → Vinh → Ninh Bình → Hà Nội, khởi hành 26/12/2026.

## Tính năng
- Tăng/giảm số đêm ở từng điểm; tự cập nhật ngày những chặng sau.
- Thêm, sửa, xóa, di chuyển ngày và hoạt động; tự cập nhật timeline theo thời lượng.
- Cảnh báo lái xe quá ~150–200 km không nghỉ; lưu các điểm viếng Vũng Chùa và quê Bác.
- Cảnh báo nếu lịch thay đổi khiến Countdown Vinh không rơi vào ngày 31/12.
- Lưu tự động trên thiết bị, xuất/nhập JSON, xuất HTML để chia sẻ, in PDF.
- Responsive cho iPhone và desktop; có service worker hỗ trợ offline sau khi mở trực tuyến.

## Chạy trang
Mở `docs/index.html` trong trình duyệt, hoặc GitHub Pages tại:
https://nhduong29.github.io/vono/ (chỉ hoạt động khi GitHub Pages được bật và deploy thành công).

## Deploy
Workflow: `.github/workflows/roadtrip-pages.yml`. Trong GitHub chọn
**Settings → Pages → Build and deployment → Source: GitHub Actions**.
Xem kết quả trong tab **Actions** của repository.

**Lưu ý:** repo hiện có thể là Private. GitHub Pages từ repo Private cần gói GitHub hỗ trợ; tuyệt đối không cần công khai repository nếu không muốn. Website GitHub Pages thông thường là công khai dù mã nguồn ở repo Private.

Dữ liệu bạn chỉnh sửa được lưu trong `localStorage` của từng thiết bị/trình duyệt, không đồng bộ giữa các máy. Hãy xuất JSON để sao lưu trước khi đổi thiết bị hoặc xóa dữ liệu trình duyệt.

Các giờ chạy xe, khoảng cách, lịch lễ hội/Countdown và điều kiện hang động là dự kiến, cần xác nhận thực tế sát ngày đi.
