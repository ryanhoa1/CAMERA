# Camera WRAP – App kiểm tra camera hàng ngày (BM-AN-WRAP-01)

## Đưa lên GitHub Pages
1. Tạo repo GitHub mới (vd `camera-wrap`), **Add file → Upload files**, kéo thả TOÀN BỘ 5 file: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
2. **Settings → Pages → Branch: main / (root) → Save**. Sau ~1 phút app chạy tại `https://<tên>.github.io/camera-wrap/`.
3. Mở trên điện thoại/máy tính → "Thêm vào màn hình chính" để dùng như app. Cập nhật bản mới: upload đè `index.html`, rồi Ctrl+Shift+R.

## Dùng hàng ngày
- **Theo ngày** (dành cho bảo vệ/IT, dùng tốt trên điện thoại): bấm ✓ / ✗ từng camera; hoặc "Đạt tất cả mục còn trống" rồi chỉ bấm ✗ camera lỗi. Bấm ✗ sẽ hỏi hạng mục lỗi và tự tạo dòng trong tab **Sự cố**.
- **Bảng tháng**: giống file Excel – bấm ô: trống → ✓ → X → trống. Không tick được ngày chưa tới.
- **Sự cố**: cập nhật hành động khắc phục, ngày hoàn thành, trạng thái. Quá 24h chưa đạt sẽ báo đỏ (WRAP).
- **Camera**: thêm/sửa/xóa/sắp xếp camera, chọn hạng mục áp dụng.
- **Cài đặt**: tên công ty, mã hiệu, NVR số, người xác nhận tháng…
- Khi cần báo cáo: chọn tháng → **Xuất Excel** (2 sheet đúng mẫu: Kiem_Tra_Camera_Hang_Ngay + Nhat_Ky_Su_Co_Camera) hoặc **In / PDF** (A3 ngang, chọn "Lưu dạng PDF").

## Lưu ý dữ liệu
Dữ liệu lưu trong trình duyệt của từng thiết bị (không lên GitHub, không gửi đi đâu). Dùng 1 máy cố định để tick, và **Cài đặt → Sao lưu (.json)** định kỳ; đổi máy thì **Khôi phục**.
