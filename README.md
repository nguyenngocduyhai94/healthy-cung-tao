# Healthy cùng Táo – Thực đơn eat clean

Web app (PWA) lên thực đơn eat clean cho gia đình và tiệm Healthy cùng Táo, cài được lên màn hình chính iPhone.

- Hồ sơ người (gia đình / khách) có lịch sử đo, tự tính BMI, BMR (Mifflin-St Jeor), TDEE, calo mục tiêu, đạm / tinh bột / béo.
- Thư viện món: nguyên liệu + số gam, calo và macro mỗi phần, ảnh món, giá vốn, giá bán, lãi.
- Nguyên liệu & giá chợ (đ/kg), dinh dưỡng trên 100g có ghi nguồn.
- Thực đơn tuần: tự động hoặc chọn tay, cho tiệm hoặc từng người.
- Poster menu tuần (lưu ảnh) và bài đăng hằng ngày / cả tuần (sao chép), bài hằng ngày chọn được kiểu (mảng `KINDS` trong `index.html`).

## Lưu dữ liệu
Hiện lưu ngay trong máy (localStorage + IndexedDB cho ảnh). Chuyển sang máy khác bằng file sao lưu trong Cài đặt tiệm.
Bản dự phòng trong máy: `-lan-truoc` (lần mở trước), `-truoc-nhap` (trước khi nhập file), `-hong` (bản bị hỏng), đều nối sau khoá `hct-data-v1`. `put / del` trả về `true` chỉ khi đã lưu thật.
Sau này nối kho dữ liệu chung: thay các hàm `persist / loadAll / put / del / idbPut` trong `index.html`.

## Cập nhật
Sửa `index.html`, tăng `VERSION` trong `sw.js` để máy tải bản mới.
