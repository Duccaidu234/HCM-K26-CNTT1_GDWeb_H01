# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Trần Kim Đức
- **Lớp:** HCM-K26-CNTT1
- **Link repository:** https://github.com/Duccaidu234/HCM-K26-CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://gemini.google.com/app/96bc83b71914eb3c

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

```css
/* ===== Mục 4.7 (Pha 2): Responsive, mobile-first ===== */
img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
}

.header-inner {
  flex-direction: column;
  align-items: center;
}

.card {
  flex: 0 0 100%;
  max-width: 100%;
}

@media (min-width: 768px) {
  .header-inner {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }

  .card {
    flex: 0 0 calc((100% - 1.5rem) / 2);
    max-width: calc((100% - 1.5rem) / 2);
  }
}

@media (min-width: 1024px) {
  .card {
    flex: 0 0 calc((100% - 3rem) / 3);
    max-width: calc((100% - 3rem) / 3);
  }
}
```

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px;` trong khối `img` (dòng 4) | Ở mọi bề rộng khi ảnh co giãn theo `width: 100%`, chiều cao bị khóa cứng `300px` làm ảnh bị méo, kéo giãn hoặc mất tỷ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` (hoặc dùng `aspect-ratio` kết hợp `object-fit: cover` nếu cần khung cố định). |
| 2 | `@media (min-width: 768)` thiếu đơn vị `px` (dòng 16) | Media query không hợp lệ nên toàn bộ khối bên trong bị bỏ qua: từ `768px` trở lên (như `768px` và `1280px`), `.header-inner` vẫn xếp dọc (`column`) thay vì một hàng và `.card` không áp dụng `flex-basis: 48%`. | Sửa thành `@media (min-width: 768px)` và đặt đúng quy tắc `flex-direction: row` cho `.header-inner` cùng độ rộng thẻ 2 cột. |
| 3 | `flex-basis: 31%;` trong `@media (min-width: 1024px)` (dòng 12-14) | Từ `1024px` trở lên (như `1280px`), phần trăm lẻ `31%` không khớp với khoảng cách `gap` (`1.5rem` = `24px`) của `.card-list`, dễ làm lệch mép hàng hoặc rớt dòng nếu tổng kích thước vượt `100%`. | Dùng `flex: 0 0 calc((100% - 3rem) / 3);` (trừ đi `2 * 1.5rem` gap) để chia đều 3 thẻ mỗi hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 *(kỳ vọng)* |351px | không cuộn ngang |
| 768px | 2 *(kỳ vọng)* |691.2px | không cuộn ngang |
| 1280px | 3 *(kỳ vọng)* |1152px | không cuộn ngang|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Nếu số thẻ hoặc chiều rộng thẻ khác kỳ vọng ở `390px`, `768px` hoặc `1280px`, hãy kiểm tra quy tắc ghi đè `flex-basis` / `max-width` trên `.card` (như `.card { flex-basis: 100%; }` ở phần "Có sẵn" trong `style.css`) hoặc phần tử con vượt chiều ngang khung chứa gây cuộn ngang.

