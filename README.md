# Kính Ngắm

App máy ảnh phong cách rangefinder cho Android 10 trở lên: màu phim và màu mô phỏng theo hãng xem trực tiếp, nhập LUT (.cube, .png, .jpg), style pad, gợi ý bố cục, tự cân khung, hậu kỳ nâng nét. Chỉ chụp ảnh (đã bỏ quay video).

- Giao diện: `app/src/main/assets/index.html` (cũng chạy được trên trình duyệt qua HTTPS/localhost)
- Vỏ Android: `app/src/main/java/com/kinhngam/camera/MainActivity.java`

## Lấy APK
Tab **Actions** → lượt **Build APK** mới nhất → mục **Artifacts** → `KinhNgam-apk` (file zip, giải nén để cài).

Đây là bản debug: mỗi lần build ký bằng khoá khác nhau, nên muốn cập nhật phải gỡ bản cũ trước.
Ảnh đã lưu trong `Pictures/KinhNgam` vẫn còn.

## Màu, LUT và preset
- 270 màu (thêm 100 look mới) chia theo nhóm: Phim, Đơn sắc, Điện ảnh… và các nhóm Hasselblad, Leica, Zeiss, Fujifilm, ARRI, Máy ảnh, Hãng phim, Flagship.
- **Các màu theo hãng chỉ là mô phỏng gần đúng bằng tham số, không phải profile chính thức và không liên kết với hãng nào.**
- 100 look bổ sung gồm các bộ Leica II, Hasselblad II, Zeiss II, Fujifilm II, ARRI II, Kodak II, Vivo Zeiss II, Oppo Hasselblad II, Xiaomi Leica II và Cinema II.\n- Nhóm **LUT**: nhập `.cube` 3D (tối đa 65 điểm) hoặc 1D, và ảnh LUT `.png`/`.jpg` (dải ngang/dọc, ô vuông, Hald CLUT), nhiều file một lúc. JPG có nén nên màu lệch nhẹ; ưu tiên PNG. LUT được lưu trong máy; chỉnh độ đậm bằng thanh "Cường độ LUT" trong mục Chỉnh.
- Nhóm **Của tôi**: lưu màu hoặc LUT đang dùng cùng các thanh chỉnh thành preset.

## Style pad
Các style thuộc nhóm "Phong cách" có bảng chạm 2 chiều: ngang = tương phản/tông, dọc = độ đậm màu, thanh dưới = ấm/lạnh. Nhấp đúp để về giữa.

## AI bố cục, cân khung, hậu kỳ
Đây là thuật toán thị giác máy tính cổ điển, **không phải mạng nơ-ron** và không tương đương ISP/NPU của flagship.
- **AI bố cục**: tìm vùng nổi bật, chấm điểm theo quy tắc 1/3, gợi ý hướng lia và khung crop (nút áp dụng).
- **Tự cân khung**: đo độ nghiêng từ các đường ngang/dọc trong ảnh (không dùng con quay hồi chuyển) rồi xoay và cắt bớt cho thẳng.
- **Tự crop**: khi chụp, dùng khung crop do AI gợi ý.
- **Hậu kỳ** (Tắt/Nhẹ/Vừa/Mạnh): khử nhiễu theo nhiễu ước lượng, nâng vùng tối, kéo vùng sáng, clarity, nét hoá, vibrance. Chụp một khung, chưa ghép nhiều khung. Trong thư viện có nút **Tăng cường** cho ảnh đã chụp.
- Chưa kiểm thử trên máy Android thật.
