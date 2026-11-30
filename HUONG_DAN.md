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

## v1.1 – Sao lưu lên SharePoint (Cài đặt → ☁ Sao lưu lên SharePoint)
Cấu hình một lần (IT):
1. portal.azure.com → Microsoft Entra ID → App registrations → New registration ("Camera WRAP", single tenant).
2. Redirect URI: nền tảng **Single-page application (SPA)**, nhập đúng địa chỉ app, vd `https://<tên>.github.io/camera-wrap/` (app cũng hiển thị sẵn địa chỉ này ở phần hướng dẫn).
3. API permissions → Microsoft Graph → Delegated → **Files.ReadWrite.All** (Grant admin consent nếu tenant yêu cầu).
4. Dán Application (client) ID và Tenant ID vào app.
5. Tạo thư mục trên SharePoint → Chia sẻ → Sao chép liên kết (quyền chỉnh sửa) → dán vào ô "Link thư mục".
6. Bấm **Đăng nhập Microsoft**, rồi **Sao lưu lên SharePoint ngay** để thử.

Sau đó: tự động sao lưu ~25 giây sau mỗi thay đổi (file `CameraWRAP_data.json`, SharePoint giữ lịch sử phiên bản); khi Xuất Excel, bản báo cáo cũng được lưu vào thư mục con `BaoCao`. Đổi máy: đăng nhập rồi **Khôi phục từ SharePoint**.

## v1.2 – Bảo trì thiết bị & Biên bản (tab "Bảo trì")
Có 3 loại biên bản, mỗi biên bản có số tự động (BB-BT/SV/KP-năm-STT), chọn nhiều thiết bị (camera, NVR/HDD, hoặc thiết bị khác như UPS/switch), in A4 dọc có khung ký tên (chọn "Lưu dạng PDF" nếu cần file):
- **🛠 Bảo trì định kỳ**: checklist 12 hạng mục (vệ sinh, nguồn/PoE, góc quay, hồng ngoại, giờ hệ thống, ghi hình, HDD, UPS...), phát hiện tồn tại, vật tư thay thế, kết luận. Khi để trạng thái **Hoàn thành**, thiết bị được tính vào **Lịch bảo trì định kỳ** (chu kỳ mặc định 3 tháng, đổi ở Cài đặt) – app báo *quá hạn / sắp đến hạn / chưa bảo trì* và có nút lập nhanh biên bản cho các thiết bị đến hạn.
- **📄 Ghi nhận sự việc** (khi thiết bị hư hỏng / có vấn đề): thời điểm phát hiện, người phát hiện, mức độ, mô tả, ảnh hưởng, nguyên nhân sơ bộ, biện pháp tạm thời, đề xuất.
- **🔧 Khắc phục sự cố**: nguyên nhân, hành động sửa chữa, vật tư, thời gian bắt đầu/hoàn thành (tự tính thời gian, cảnh báo **quá 24h theo WRAP**), kiểm tra sau sửa, nghiệm thu, phòng ngừa.

Liên kết với tab **Sự cố**: mỗi sự cố có nút **📄 BB sự việc / 🔧 BB khắc phục** – tự điền camera, mô tả. Khi biên bản khắc phục chuyển sang Hoàn thành + nghiệm thu Đạt, app hỏi có đóng sự cố trong Nhật ký (Đạt, ngày hoàn thành, hành động khắc phục) không.

Báo cáo tháng: **Xuất Excel** có thêm sheet thứ 3 `Nhat_Ky_Bao_Tri_Thiet_Bi`; **In / PDF** tháng có thêm trang nhật ký bảo trì. Mã hiệu các biểu mẫu (mặc định BM-AN-WRAP-02/03/04) sửa ở Cài đặt. Dữ liệu cũ (v1.0/1.1) tự được nâng cấp, sao lưu JSON / SharePoint đã gồm biên bản.

**Quên kiểm tra nhiều ngày?** Tab *Theo ngày* → **📅 Đạt nhiều ngày…** → chọn Từ ngày / Đến ngày (có thể bỏ qua Chủ nhật, điền ký hiệu người kiểm tra) → app tick ✓ Đạt các ô còn trống (không ghi đè ô đã tick/lỗi, không tick ngày chưa tới). Camera nào lỗi thì mở đúng ngày đó bấm ✗.

## v1.3 – Tab "Pháp lý" (tuân thủ camera tại nơi làm việc – NĐ 330/2026/NĐ-CP, hiệu lực 19/8/2026)
Căn cứ theo bài LuatVietnam: phạt **50–70 triệu** nếu dùng camera thu thập dữ liệu người lao động mà không bảo đảm họ biết rõ (Điều 61.2.c; có thể bị buộc hủy, xóa dữ liệu – Điều 61.4.a); phạt **10–20 triệu** (tổ chức) nếu ghi hình ở khu công cộng / khu dịch vụ khách hàng mà không có biển báo vật lý hoặc điện tử (Điều 71.1.a). *Đây là tóm tắt, không phải tư vấn pháp lý – hãy đối chiếu văn bản gốc.*

Tab **Pháp lý** có 6 mục:
- **Tổng quan**: điểm tuân thủ %, danh sách kiểm tra (8 mục app tự đánh giá + 7 mục bạn tự xác nhận kèm ghi chú / bằng chứng). Tab hiện số đỏ khi còn mục cần xử lý.
- **Đăng ký camera**: phân loại khu vực từng camera (gợi ý tự động theo tên vị trí – hãy kiểm tra lại), đánh dấu có ghi âm, loại biển báo + ngày gắn. App cảnh báo: thiếu biển báo ở khu công cộng, camera ở khu riêng tư (nhà ăn, thay đồ, vệ sinh…), có ghi âm.
- **Thông báo NLĐ**: tạo **Thông báo lắp đặt & sử dụng camera** (A4, 8 mục + phụ lục danh sách vị trí camera) để ban hành cho người lao động. Điền số, ngày, người ký rồi In / PDF. Nếu sau đó thêm/bớt camera, app nhắc cập nhật lại thông báo.
- **Danh sách NLĐ đã được thông báo**: bằng chứng "người lao động đã biết rõ". Dán hàng loạt từ Excel (Họ tên; Mã NV; Bộ phận) hoặc nạp file .csv/.txt, tự bỏ mã trùng; in danh sách có cột ký tên.
- **Biển báo**: in biển "Khu vực đang được giám sát bằng camera" (A4 ngang, Việt hoặc Việt–Anh), chung hoặc riêng từng camera (nút 🖨 Biển ở tab Đăng ký camera).
- **Nhật ký truy xuất dữ liệu**: ghi mỗi lần xem lại / trích xuất / cung cấp / hủy dữ liệu camera (ai yêu cầu, ai làm, ai duyệt, mục đích). In được.

Báo cáo tháng: **Xuất Excel** có thêm 2 sheet `Dang_Ky_Camera_Phap_Ly` và `Nhat_Ky_Truy_Xuat_Du_Lieu`; **In / PDF** tháng có thêm trang nhật ký truy xuất (nếu có bản ghi). Mã hiệu 3 biểu mẫu mới (mặc định BM-AN-WRAP-05/06/07) sửa ở Cài đặt. Dữ liệu cũ tự nâng cấp lên v1.3; sao lưu JSON / SharePoint đã gồm dữ liệu pháp lý.
