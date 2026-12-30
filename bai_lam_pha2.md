# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Copilot (VS Code)
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 39: `.hero-img { width: 45%; }` | Từ 768px, `.hero-img` đang có `flex-basis: 50%`, nên `width: 45%` không điều khiển kích thước flex như dự định. | Đặt `flex-basis: 45%` hoặc `flex: 0 1 45%`. |
| 2 | Dòng 47: `.movie-card { flex-basis: 48%; }` | Chừa đúng 4% cho khoảng cách; nếu gap lớn hơn phần còn lại, thẻ phim sẽ rớt xuống hàng kế tiếp. | Tính kích thước theo gap, ví dụ `calc((100% - 1.25rem) / 2)`. |
| 3 | Dòng 58: `.movie-card { flex-basis: 33.33%; }` | Từ 1024px, ba thẻ chiếm gần 100% trước khi tính hai khoảng gap, nên thẻ thứ ba có thể rớt hàng. | Dùng `calc((100% - 2.5rem) / 3)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 343 | bên dưới | Không |
| 768px | 2 | 350 | bên dưới | Không |
| 1280px | 3 | 256 | bên phải | Không |

Số đo khớp yêu cầu ở Mục 4.7: ở 390px có một thẻ mỗi hàng; 768px có hai; 1280px có ba. Sidebar chuyển từ dưới nội dung sang bên phải tại breakpoint 1024px và trang không cuộn ngang ở các kích thước đã kiểm tra.
