# Báo cáo bài tập ex01: Bốn test xanh mà không canh gì

## 1. Bảng phân tích 4 test ban đầu trong `tests/booking-rules.test.js`

| Test | Dạng lỗi (không so / so lỏng / kiểm đồ giả) | Dòng nào cho thấy |
|---|---|---|
| C1 | Không so | Dòng 12: `console.log('trạng thái nhận được:', response.status);` — chỉ in ra trạng thái HTTP, không có lệnh `assert` nào kiểm tra mã `409` hay kiểm tra lịch cũ còn nguyên. |
| C2 | So lỏng | Dòng 17: `assert.ok(response.status);` — chỉ kiểm tra `response.status` có giá trị truthy (mọi mã HTTP như `200`, `201`, `400`, `500` đều qua), không kiểm tra đúng mã `400` và không kiểm tra không lưu. |
| C3 | So lỏng | Dòng 22: `assert.notEqual(response.status, 500);` — chỉ kiểm tra khác `500` (nếu server trả `201` cho lưu 13 tuần thì test vẫn xanh), không kiểm tra đúng mã `400` và không kiểm tra không lưu buổi nào. |
| C4 | Kiểm đồ giả | Dòng 25–28: `const isOverlapping = ...` và `assert.equal(isOverlapping(...), false);` — tự viết một hàm giả ngay trong file test rồi test chính hàm đó, hoàn toàn không gọi API/server thật (`app.book`) để kiểm tra xem server có nhận (`201`) hai lịch liền kề hay không. |

## 2. Kết quả thử làm hỏng quy tắc (trước và sau khi sửa test)

| Tiêu chí | Chỗ làm hỏng trong `server/index.js` | Test cũ (trước khi sửa) | Test mới (sau khi sửa) |
|---|---|---|---|
| C1 | Bỏ kiểm tra `if (clash) return send(response, 409, ...)` (dòng 127) | **Xanh** (4 pass, 0 fail; chỉ log `201`) | **Đỏ** (`201 !== 409`) |
| C2 | Bỏ kiểm tra `!title` trong điều kiện validate (dòng 117) | **Xanh** (4 pass, 0 fail) | **Đỏ** (`201 !== 400`) |
| C3 | Bỏ điều kiện `\|\| weeks > 12` (dòng 134) | **Xanh** (4 pass, 0 fail) | **Đỏ** (`201 !== 400`) |
| C4 | Đổi `start_time < ? AND end_time > ?` thành `<=` và `>=` (dòng 122) | **Xanh** (4 pass, 0 fail) | **Đỏ** (`409 !== 201`) |
