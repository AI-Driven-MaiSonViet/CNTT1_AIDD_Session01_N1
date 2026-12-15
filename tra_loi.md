# Trả lời bài N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào không bấm `Proceed` mà phải gõ lời sửa kế hoạch, và vì sao?

Khi thấy thẻ Implementation Plan với 3 bước trên (và thẻ chỉ có nút `Proceed` để chấp nhận thực thi, không có nút từ chối), **không bấm `Proceed`** mà phải gõ lời yêu cầu agent sửa lại kế hoạch ngay từ **Bước 1**, đồng thời làm rõ thêm **Bước 2** và **Bước 3**:

- **Bước 1: "Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi."** (Lỗi nghiêm trọng nhất, lý do chính không bấm `Proceed`):
  1. **Làm hỏng danh sách gốc:** Trong JavaScript, `Array.prototype.sort()` sắp xếp **tại chỗ (in-place)**, nghĩa là làm thay đổi trực tiếp mảng đầu vào. Nếu gọi `sort` trực tiếp trên danh sách đang có mà không tạo bản sao (như `list.slice()` hoặc `[...list]`), danh sách gốc `tasks` sẽ bị xáo trộn thứ tự, vi phạm yêu cầu *"Danh sách gốc phải giữ nguyên cho màn hình lịch sử"*.
  2. **So sánh `due` bằng chuỗi sẽ lỗi hoặc sai khi gặp `due: null`:** Dữ liệu có việc chưa có hạn (`due: null`, như `T8`). Nếu chỉ so sánh chuỗi trực tiếp (ví dụ `a.due.localeCompare(b.due)`), gặp `null` sẽ văng lỗi `TypeError`. Còn nếu dùng `<` / `>` trực tiếp giữa `null` và chuỗi `'2026-12-06'`, JavaScript ép kiểu sai (cả `null < '2026-12-06'` lẫn `null > '2026-12-06'` đều cho `false`, trả về thứ tự sai). Phải kiểm tra trường hợp `due === null` riêng trước khi so sánh chuỗi ngày `'YYYY-MM-DD'`.

- **Bước 2: "Đưa các việc đã xong xuống cuối."**
  - Kế hoạch nêu chưa đầy đủ quy tắc ưu tiên: không chỉ đưa việc đã xong (`done: true`) xuống sau việc chưa xong (`done: false`), mà **bên trong nhóm đã xong cũng phải sắp xếp theo hạn** (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` sau cùng). Nếu không nói rõ thứ tự ưu tiên giữa `done` và `due` trong kế hoạch, dễ cài đặt thiếu phần sắp xếp theo hạn cho nhóm đã xong hoặc làm sai thứ tự khi tách/ghép mảng.

- **Bước 3: "Chạy `npm test`."**
  - Dự án của bài N1 chỉ là tệp `starter/script.js` và bộ tự kiểm `kiem_tra.js` (không có `package.json` hay script `npm test`), nên chạy `npm test` sẽ báo lỗi không tìm thấy `package.json`. Cần sửa bước kiểm tra thành chạy `node kiem_tra.js` (trong thư mục `N1`) và kiểm tra thêm `node starter/script.js`.

**Ví dụ lời nhắc gõ để sửa kế hoạch (thay vì bấm `Proceed`):**
> "Khoan làm. Sửa lại kế hoạch:
> 1. Phải tạo mảng mới (ví dụ `list.slice()` hoặc `[...list]`) trước khi `sort`, không sửa trực tiếp danh sách gốc.
> 2. Thứ tự ưu tiên khi so sánh: việc chưa xong (`done: false`) trước việc đã xong (`done: true`); trong cùng nhóm `done`, việc có hạn đứng trước việc `due: null`; hai việc đều có hạn thì so sánh chuỗi `'YYYY-MM-DD'` tăng dần; cùng trạng thái và cùng hạn thì giữ nguyên thứ tự cũ.
> 3. Bước kiểm tra thay `npm test` bằng `node kiem_tra.js` trong thư mục `N1`."

---

## 2. Những trường hợp nào kế hoạch chưa nói tới?

Kế hoạch 3 bước của agent đã bỏ sót các trường hợp và ràng buộc quan trọng sau:

1. **Việc chưa có hạn (`due: null`):**
   - Việc `due: null` (chưa xong như `T8`, hoặc đã xong nhưng chưa có hạn) phải đứng **sau mọi việc có hạn** trong cùng nhóm `done`.
   - Khi cả hai việc cùng có `due: null` (và cùng `done`), phải giữ nguyên thứ tự ban đầu.
2. **Sắp xếp theo hạn bên trong nhóm việc đã xong (`done: true`):**
   - Kế hoạch chỉ nói "đưa việc đã xong xuống cuối", chưa nói trong nhóm đã xong vẫn phải xếp hạn sớm trước (ví dụ `T3` hạn `2026-12-06` trước `T5` hạn `2026-12-07`), cùng hạn giữ thứ tự cũ, và việc đã xong `due: null` đứng cuối cùng của nhóm đã xong.
3. **Cùng hạn (và cùng trạng thái `done`) phải giữ nguyên thứ tự cũ:**
   - Ví dụ `T4` và `T6` đều có `due: '2026-12-08'` và `done: false` thì kết quả phải giữ `T4` trước `T6` (hàm so sánh trả về `0` khi cùng `done` và `due`).
4. **Giữ nguyên danh sách gốc (tính bất biến):**
   - Phải trả về **mảng mới** khác tham chiếu với mảng đầu vào, đồng thời không làm thay đổi thứ tự cũng như nội dung từng phần tử trong mảng gốc `list` / `tasks`.
5. **Trường hợp biên (edge cases):**
   - Danh sách rỗng (`[]`), danh sách chỉ có 1 việc, hoặc danh sách toàn việc đã xong / toàn việc `due: null`.
6. **Lệnh kiểm tra thực tế của bài:**
   - Bài N1 dùng `node kiem_tra.js` để tự kiểm, không có `npm test`.
