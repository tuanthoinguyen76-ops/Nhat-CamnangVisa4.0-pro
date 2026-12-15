# Nhật-Visa – Cẩm nang hồ sơ Visa (PWA)

## Cấu trúc
- `index.html` – trang **Cài đặt ứng dụng** (trang đầu tiên khi mở link GitHub Pages)
- `manifest.json`, `service-worker.js` – đặt ở **gốc repo** để phủ cả trang cài đặt lẫn ứng dụng
- `github/index.html` – ứng dụng chính (`start_url` của PWA)
- `github/icons/` – icon PWA (72 → 512px, `apple-touch-icon.png` cho iOS)
- `github/stickers/` – sticker quốc gia; `github/stickers/continents/` – sticker châu lục

## Deploy
Push lên nhánh `main` → workflow `.github/workflows/static.yml` tự deploy GitHub Pages.

## Khi thêm / đổi sticker hoặc icon
1. Đặt file vào đúng thư mục (tên chữ thường, trùng id quốc gia, ví dụ `japan.png`).
2. Với quốc gia mới, thêm id vào danh sách `ST` trong `github/index.html`.
3. Thêm đường dẫn file vào mảng `ASSETS` trong `service-worker.js` và **tăng `VERSION`** để máy người dùng tải bản mới.
