# Tạp Hóa Protein — Telegram Mini App (Host miễn phí trên GitHub Pages)

Giao diện Dark Mode (Mẫu 3) phối màu nhận diện Đỏ thương hiệu + Xanh Mint + Cam Lalamove kèm logo chính thức của shop, kết nối trực tiếp với Google Apps Script (`Code.gs`) và đồng bộ real-time với Admin Page (`Index.html`).

## 4 bước triển khai miễn phí trên GitHub Pages

### Bước 1: Cập nhật Backend Apps Script (`Code.gs`)
1. Dán đè tệp `Code.gs` mới nhất vào dự án Apps Script.
2. Chọn **Triển khai → Quản lý các bản triển khai → biểu tượng bút chì → Phiên bản mới → Triển khai** và sao chép URL đuôi `/exec`.

### Bước 2: Điền URL Apps Script vào `config.js`
1. Giải nén tệp `taphoa-protein-miniapp.zip`.
2. Mở tệp `config.js`, thay `GAS_WEBAPP_URL` bằng URL đuôi `/exec` bạn vừa copy.

### Bước 3: Bật GitHub Pages (miễn phí, HTTPS tự động)
1. Tạo 1 repository mới trên GitHub (ví dụ `taphoa-protein-miniapp`, để chế độ **Public** để dùng GitHub Pages miễn phí; mã frontend không chứa bất kỳ token hay mật khẩu nào nên hoàn toàn an toàn).
2. Tải 4 tệp (`index.html`, `config.js`, `logo.jpg`, `README.md`) lên nhánh `main`.
3. Vào **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Chờ ~1 phút để nhận link HTTPS dạng: `https://<username>.github.io/taphoa-protein-miniapp/`.

### Bước 4: Gắn nút "Mở App Chốt Đơn" vào Bot Telegram
1. Quay lại Google Apps Script → **Cài đặt dự án → Script Properties**, thêm khóa:
   - `MINIAPP_URL`: dán link GitHub Pages ở Bước 3.
2. Chọn hàm `setMiniAppMenuButton` trên thanh công cụ Apps Script và bấm **Chạy (Run)**.
3. Mở Telegram vào bot **Tạp Hóa Protein**, bấm nút **Mở App Chốt Đơn** ở góc trái khung chat để sử dụng ngay (nhân viên có ID trong bảng `Nhan_Vien` tự động đăng nhập không cần nhập mật khẩu).
