# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Võ Hoàng Thuận
- **Lớp:** Cntt02
- **Link repository:** 
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/1b33cded-5765-41d7-96d0-88701bf586d6

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px;` trong quy tắc `img` | Mọi bề rộng, ảnh bị méo | `height: auto;` |
| 2 | `flex-direction: row;` (mobile) và `flex-direction: column;` (`@media` 768) | Dưới 768px header bị chật, từ 768px lại xếp dọc | Mobile dùng `column`, từ 768px dùng `row` |
| 3 | `@media (min-width: 768)` | Từ 768px đến 1023px, thẻ vẫn 1 cột | `@media (min-width: 768px)` |


## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
