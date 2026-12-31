# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:** Mai Đình Long Bình
- **Lớp:*CNTT2*
- **Link repository:*https://github.com/binhbinh87200/HN_k26_CNTT2_GDWeb_HACKATHON1/tree/main*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:*https://claude.ai/share/2c54c6e9-896b-4b6c-809e-05558bb201cb*

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng, ảnh bị ép cao 300px nên méo tỉ lệ. Ví dụ banner ở 390px là 343×300 (đúng ra khoảng 343×114), ở 1280px là 1100×300 (đúng ra khoảng 1100×367). | `img { max-width: 100%; height: auto; }` |
| 2 | `.card { flex-direction: row; }` (quy tắc gốc) | Viết ngược mobile-first: dưới 768px thẻ vẫn nằm ngang. Ở 390px ảnh chỉ còn rộng khoảng 124px, chữ bị dồn sang cột hẹp bên phải. | Quy tắc gốc dùng `flex-direction: column;`, trong `@media (min-width: 768px)` dùng `flex-direction: row;` |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên điều kiện không hợp lệ, cả khối bị bỏ qua: từ 768px trở lên quy tắc `.card` bên trong không bao giờ chạy. | `@media (min-width: 768px)` (phải sửa cùng lỗi 2, nếu chỉ thêm `px` thì từ 768px thẻ lại thành dọc) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 343,19 | Không |
| 768px | 1 | 675,83 | Không |
| 1280px | 1 | 1100 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo khớp yêu cầu ở Mục 4.7: mỗi hàng 1 thẻ và trang không cuộn ngang ở cả ba bề rộng.
