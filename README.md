# Cam Ôn Tập: AI đọc câu hỏi và giải thích

Web app dùng camera điện thoại hoặc máy tính để đọc câu hỏi ôn tập bằng tiếng Anh, chủ yếu là **verbal reasoning** và **critical thinking**. App gửi ảnh tới OpenAI và hiện đáp án kèm giải thích bằng tiếng Việt ngay bên dưới camera. Bạn không cần chụp hay bấm gì: khi chuyển sang câu mới, app tự nhận ra và giải tiếp.

Toàn bộ app nằm trong một file `index.html`, không có server và không cần cài đặt gì.

## Tính năng

- **Tự phát hiện câu mới:** app quét khung hình 2,5 lần mỗi giây. Khi hình đứng yên khoảng 1,2 giây và khác câu đã gửi trước đó, app mới gửi ảnh đi. Câu cũ không bị gửi lại, nên đỡ tốn tiền API.
- **Hiểu đúng dạng bài:**
  - True / False / Cannot Say: chỉ dựa vào đoạn văn, không dùng kiến thức ngoài.
  - Inference (5 mức), Assumption (made / not made), Deduction, Interpretation.
  - Đánh giá Argument mạnh hay yếu.
- **Kết quả gồm:** loại câu hỏi, câu hỏi chép lại, đáp án, câu trích trong đoạn văn làm bằng chứng, giải thích từng bước (kể cả vì sao lựa chọn dễ nhầm lại sai) và một mẹo cho dạng bài đó.
- **Chế độ tự luyện:** bật "Che đáp án, bấm mới xem" để tự nghĩ trước rồi mới xem đáp án.
- **Bố cục cho điện thoại:** đáp án nằm ngay dưới camera. Ô API key và Cài đặt nâng cao nằm ở cuối trang. Khi camera đang bật, màn hình được giữ sáng, không tự tắt.
- **Camera:** đổi camera trước/sau, chọn ống kính trong danh sách, có nút 0.5x (góc siêu rộng) và thanh zoom nếu máy hỗ trợ.
- **Tiện ích khác:** nút Tạm dừng, nút "Hỏi ngay" để gửi thủ công, và lịch sử các câu đã giải trong phiên.
- **Khi gặp lỗi:**
  - Key sai hoặc hết tiền: app dừng gửi cho đến khi bạn lưu key mới.
  - Lỗi khác: app chờ 8 giây rồi mới thử lại.

## Cách dùng

1. Mở app qua một link HTTPS. Xem [HUONG_DAN_GITHUB_PAGES.md](HUONG_DAN_GITHUB_PAGES.md) để tự tạo link miễn phí.
2. Kéo xuống cuối trang, dán OpenAI API key (lấy tại platform.openai.com, mục API keys) rồi bấm **Lưu key**.
3. Bấm **Bật camera** và cho phép trình duyệt dùng camera.
4. Hướng camera vào câu hỏi và giữ yên khoảng 1 giây. Đáp án sẽ hiện sau 2 đến 5 giây.
5. Chuyển sang câu tiếp theo, app tự làm tiếp.

## Cài đặt nâng cao

| Mục | Ý nghĩa |
|---|---|
| Model | `gpt-4.1` (mặc định), `gpt-4.1-mini` (rẻ hơn), `gpt-5-mini` / `gpt-5` (suy luận kỹ hơn nhưng chậm hơn) |
| Độ nhạy đổi câu | **Cao** nếu app bỏ sót câu mới, **Thấp** nếu app gửi lại cùng một câu nhiều lần |
| Che đáp án | Ẩn đáp án cho tới khi bấm "Xem đáp án" |
| Ngôn ngữ giải thích | Tiếng Việt hoặc English |

## Mẹo để đọc chính xác

- Dùng giá đỡ điện thoại cho khung hình đứng yên. Rung tay có thể làm app tưởng là câu mới và gửi lại cùng một câu.
- Khi soi màn hình, giảm độ sáng màn hình để bớt chói và cho chữ chiếm phần lớn khung hình.
- Ống 0.5x không lấy nét gần được. Với chữ nhỏ, dùng 1x sẽ chính xác hơn.
- AI vẫn có thể sai, nên hãy đọc phần bằng chứng và giải thích để tự kiểm tra lại.

## Bảo mật và chi phí

- API key chỉ lưu trong trình duyệt của bạn (localStorage) và chỉ gửi tới `api.openai.com`. File `index.html` không chứa key nên để repo Public vẫn an toàn. Tuy vậy, đừng đưa máy cho người khác dùng khi key đang được lưu.
- Mỗi lần gửi là một ảnh khoảng 1280px ở chế độ chi tiết cao. Chi phí tùy model, xem bảng giá trên trang OpenAI. Có thể đặt giới hạn chi tiêu trong tài khoản OpenAI cho yên tâm.

## Cấu trúc code (`index.html`)

| Phần | Vai trò |
|---|---|
| `startCam`, `listCams`, `setupZoom` | Mở camera, liệt kê ống kính, zoom |
| `sampleThumb`, `diff`, `changedRatio` | Ảnh xám 128×96 dùng để phát hiện chuyển động và câu mới |
| Vòng `setInterval` (400 ms) | Đứng yên 3 lần liên tiếp và đủ khác ảnh đã gửi thì gọi `analyze` |
| `analyze` | Gửi ảnh JPEG tới Chat Completions với `response_format: json_object` và đọc kết quả JSON |
| `showAnswer` | Hiện đáp án và lưu vào lịch sử |

Đã chạy thử bằng Chrome headless ở khổ màn hình iPhone 13, với camera giả hiển thị 2 câu luân phiên và API giả lập. Các trường hợp đã kiểm tra:

- Mỗi lần đổi câu, app gửi đúng 1 lần.
- Câu đứng yên thì không gửi lặp.
- Key sai: gửi 1 lần rồi dừng.
- Mất mạng: chờ 8 giây rồi thử lại.
- Ảnh không có câu hỏi: hiện cảnh báo.
- Che đáp án và bấm xem đáp án hoạt động đúng.
