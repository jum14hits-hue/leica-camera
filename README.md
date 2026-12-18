# Kính Ngắm

App máy ảnh phong cách rangefinder cho Android 10 trở lên: 100 màu phim xem trực tiếp, nhập LUT .cube, preset riêng, chụp ảnh, quay video.

- Giao diện: `app/src/main/assets/index.html` (cũng chạy được trên trình duyệt qua HTTPS/localhost)
- Vỏ Android: `app/src/main/java/com/kinhngam/camera/MainActivity.java`

## Lấy APK
Tab **Actions** → lượt **Build APK** mới nhất → mục **Artifacts** → `KinhNgam-apk` (file zip, giải nén để cài).

Đây là bản debug: mỗi lần build ký bằng khoá khác nhau, nên muốn cập nhật phải gỡ bản cũ trước.
Ảnh đã lưu trong `Pictures/KinhNgam` và `Movies/KinhNgam` vẫn còn.

## Màu, LUT và preset
- 100 màu chia theo nhóm (Phim, Đơn sắc, Điện ảnh, Cổ điển, Rực rỡ, Trầm, Pastel, Sáng tạo) cùng bản gốc.
- Nhóm **LUT**: nhập file `.cube` 3D (tối đa 65 điểm) hoặc 1D, nhiều file một lúc. LUT được lưu trong máy; chỉnh độ đậm bằng thanh "Cường độ LUT" trong mục Chỉnh.
- Nhóm **Của tôi**: lưu màu hoặc LUT đang dùng cùng các thanh chỉnh thành preset.
