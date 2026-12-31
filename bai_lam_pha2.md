# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 13
- **Họ tên:** Đặng Bá Chung
- **Lớp:** CNTT1
- **Link repository:** [Dán link GitHub repository của bạn tại đây]
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**chatgpt
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://chatgpt.com/share/6b360a81-2b28-83e9-b95c-63b57d47c67e


## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file xuyenviet/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng (rõ nhất ở 390px và 1280px), ảnh bị ép cứng chiều cao `300px` và rộng `100%`, làm ảnh banner và ảnh tour bị méo, sai tỉ lệ khung hình gốc (ví dụ banner 1200×400 trên màn 390px bị kéo dãn cao bất thường, trên màn lớn ảnh tour 600×400 bị bóp lùn). | Thay bằng `img { max-width: 100%; height: auto; }` để ảnh không vượt quá khung chứa và vẫn giữ đúng tỉ lệ gốc. |
| 2 | `.header-inner { flex-direction: row; align-items: stretch; }` (dòng 7–10) và trong `@media (min-width: 768px)` lại đặt `.header-inner { flex-direction: column; align-items: center; }` (dòng 21–24) | Bị viết ngược hướng xếp giữa mobile và tablet/desktop: dưới `768px` (như `390px`), logo, menu và số hotline lại xếp ngang gây chật chội, dễ tràn ngang hoặc vỡ bố cục; còn từ `768px` trở lên (như `768px`, `1280px`), header lại xếp dọc và căn giữa thay vì nằm cùng một hàng ngang như Mục 4.6. | Đảo lại theo đúng mobile-first: quy tắc gốc `.header-inner` đặt `flex-direction: column; align-items: stretch;`, còn trong `@media (min-width: 768px)` đặt `flex-direction: row; align-items: center;`. |
| 3 | `.card { flex-basis: 50%; }` trong `@media (min-width: 768px)` (dòng 26–28) | Từ `768px` trở lên (như `768px` và `1280px`), do `.card-list` có `gap: 1.5rem` (`24px`), hai thẻ rộng `50%` cộng thêm khoảng cách `24px` sẽ vượt quá `100%` chiều rộng khung chứa (`flex-wrap: wrap`), khiến thẻ thứ 2 bị đẩy xuống dòng nên vẫn chỉ hiển thị 1 thẻ mỗi hàng thay vì 2 thẻ mỗi hàng. | Đổi thành `.card { flex-basis: 48%; }` trong `@media (min-width: 768px)` (đúng yêu cầu Mục 4.7) để 2 thẻ + khoảng cách `1.5rem` vừa trong một hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 2 | 331.77px | Không |
| 1280px | 2 | 552.95px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch so với yêu cầu Mục 4.7: màn 390px hiển thị 1 thẻ/hàng (351px), màn 768px và 1280px đều hiển thị 2 thẻ/hàng (331.77px và 552.95px), không có cuộn ngang ở cả 3 mức đo (đã kiểm tra thêm từ 320px đến 1400px đều không cuộn ngang).
