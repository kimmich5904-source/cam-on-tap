# Hướng dẫn đưa Cam Ôn Tập lên mạng bằng GitHub Pages (miễn phí, có HTTPS)

Trình duyệt chỉ cho web dùng camera khi trang được mở qua `https://` (hoặc `localhost`). GitHub Pages cho bạn một link HTTPS miễn phí dạng:

```
https://<tên-github-của-bạn>.github.io/cam-on-tap/
```

Có 2 cách, chọn một.

## Cách 1: Làm hoàn toàn trên trình duyệt (dễ nhất)

1. Đăng nhập [github.com](https://github.com). Chưa có tài khoản thì bấm **Sign up** để tạo.
2. Bấm dấu **+** ở góc trên bên phải, chọn **New repository**.
   - **Repository name:** `cam-on-tap`
   - Chọn **Public** (GitHub Pages miễn phí cần repo Public; file không chứa API key nên vẫn an toàn).
   - Bấm **Create repository**.
3. Trong repo vừa tạo, bấm **uploading an existing file** (hoặc **Add file → Upload files**).
   Kéo thả 3 file: `index.html`, `README.md`, `HUONG_DAN_GITHUB_PAGES.md`. Bấm **Commit changes**.
4. Vào **Settings → Pages** (menu bên trái).
   - **Source:** chọn **Deploy from a branch**.
   - **Branch:** chọn `main` và thư mục `/ (root)`, bấm **Save**.
5. Chờ 1 đến 2 phút rồi tải lại trang Settings → Pages. Khi thấy dòng **Your site is live at …** là xong. Link đó chính là link app.

## Cách 2: Dùng git (nếu đã có sẵn thư mục `cam-on-tap` được tạo bằng git)

1. Tạo repo trống tên `cam-on-tap` trên GitHub như bước 2 ở trên (không tích thêm README).
2. Mở terminal trong thư mục `cam-on-tap` và chạy:

   ```bash
   git remote add origin https://github.com/<tên-github-của-bạn>/cam-on-tap.git
   git push -u origin main
   ```

   Lần đầu push, GitHub sẽ hỏi đăng nhập. Hãy đăng nhập trên cửa sổ trình duyệt hiện ra.
3. Bật GitHub Pages như bước 4 và 5 ở Cách 1.

## Mở trên điện thoại

- **iPhone:** mở link bằng **Safari**. Đừng mở bên trong Zalo hay Messenger vì các app này thường chặn camera. Muốn mở nhanh như một app: bấm nút Chia sẻ, chọn **Thêm vào MH chính**.
- **Android:** mở bằng **Chrome**.
- Lần đầu bấm **Bật camera**, trình duyệt sẽ hỏi quyền camera: chọn **Cho phép**.
- Dán API key ở cuối trang rồi bấm **Lưu key**. Key chỉ lưu trên máy đó, nên mỗi máy phải dán lại một lần.

## Cập nhật app về sau

- **Cách 1:** vào repo, bấm vào `index.html`, bấm biểu tượng bút chì để sửa, hoặc upload đè file mới. Bấm **Commit changes**.
- **Cách 2:** sửa file rồi chạy `git add . && git commit -m "Cập nhật" && git push`.

Khoảng 1 phút sau, trang tự cập nhật. Nếu điện thoại vẫn hiện bản cũ, tải lại trang (trên iPhone có thể phải đóng tab rồi mở lại).

## Lỗi hay gặp

| Hiện tượng | Cách xử lý |
|---|---|
| "Trình duyệt chặn camera" | Link phải bắt đầu bằng `https://` và mở bằng Safari/Chrome, không mở trong app chat |
| Link báo 404 | Chờ thêm vài phút; kiểm tra file tên đúng là `index.html` (chữ thường) và nằm ở thư mục gốc của repo |
| Đã từ chối quyền camera | iPhone: Cài đặt → Safari → Camera → Hỏi/Cho phép. Android: bấm biểu tượng ổ khoá cạnh thanh địa chỉ → Quyền → Camera |
| Báo lỗi key / quota | Kiểm tra key tại platform.openai.com và số dư tài khoản, rồi lưu key lại |
