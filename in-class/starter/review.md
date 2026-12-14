# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` |
| `npm run check` | 11/11 test qua, `scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng `_` | Tin nhắn 6 | Chạy `npm run check` (`scripts/check_names.js`) và `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng `_` | Tin nhắn 6 | Chạy `npm run check` (`scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng `-` | Tin nhắn 7 | Chạy `npm run check` (`scripts/check_names.js`) và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` | Tin nhắn 8 | Chạy `npm run check` (`scripts/check_names.js`), đọc `src/routes/checkList.js` và `src/server.js` |
| Hàm `cleanCode` viết lại trùng chức năng với hàm `normalizeCode` đã có | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` viết lại trùng chức năng với hàm `compareCode` đã có | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Bản làm của agent không đạt `npm run check` vì mắc 4 lỗi đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`). Ngoài ra agent còn tự viết lại `cleanCode` và `codeOrder` trùng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
