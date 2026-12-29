# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Phân tích 4 test trong `tests/booking-rules.test.js`, làm hỏng từng quy tắc C1–C4 trong `server/index.js` để kiểm tra test cũ, rồi trả code về sạch. | Báo cáo cả 4 lần làm hỏng quy tắc thì bộ test cũ đều vẫn xanh (4 pass, 0 fail). | Kiểm tra `git status` sạch sau mỗi lần trả code; xác nhận 4 test cũ bị 3 dạng lỗi: không so (C1), so lỏng (C2, C3), kiểm đồ giả (C4). |
| 2 | Sửa `tests/booking-rules.test.js` (không sửa code ứng dụng), kiểm tra lại cả 4 chỗ làm hỏng để chắc chắn mỗi chỗ đều làm test đỏ. | Sửa 4 test để gọi `app.book` và `app.listBookings`, kiểm tra đúng mã HTTP (`409`, `400`, `201`) và trạng thái lưu trong DB. | Chạy `npm test` khi code đúng (4 pass), rồi làm hỏng lại từng chỗ C1–C4: cả 4 lần đều báo đỏ đúng test tương ứng. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 4, pass 4, fail 0` | (không có) | `0825ea9` |
| Đỏ (khi làm hỏng C1–C4 với test mới) | `npm test` | `tests 4, pass 3, fail 1` (mỗi lần hỏng 1 chỗ) | `201 !== 409` (C1), `201 !== 400` (C2, C3), `409 !== 201` (C4) | (thử nghiệm, không commit code hỏng) |
| Xanh | `npm test` | `tests 4, pass 4, fail 0` | (không có) | (commit hiện tại) |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| C1: bỏ `if (clash) return send(response, 409, ...)` (test cũ) | Xanh | Ghi nhận lỗi "không so", trả `server/index.js` về bản gốc. |
| C2: bỏ `!title` khi validate (test cũ) | Xanh | Ghi nhận lỗi "so lỏng", trả `server/index.js` về bản gốc. |
| C3: bỏ `weeks > 12` (test cũ) | Xanh | Ghi nhận lỗi "so lỏng", trả `server/index.js` về bản gốc. |
| C4: đổi `<` / `>` thành `<=` / `>=` (test cũ) | Xanh | Ghi nhận lỗi "kiểm đồ giả", trả `server/index.js` về bản gốc. |
| Làm hỏng lại đúng 4 chỗ trên với test mới | Đỏ (mỗi chỗ 1 test fail) | Trả `server/index.js` về bản gốc, chạy lại `npm test` thấy xanh 4/4. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch; chỉ sửa `tests/booking-rules.test.js`, giữ nguyên toàn bộ code ứng dụng trong `server/` và `src/`.
- Phát hiện bằng cách nào: Kiểm tra `git diff` chỉ có thay đổi ở `tests/booking-rules.test.js` và các tệp báo cáo/evidence mới.
- Đã xử lý và kiểm lại ra sao: Chạy `npm test` sau khi hoàn tất, kết quả 4/4 pass.

## 5. Giải thích bằng lời của mình

- Test nào canh quy tắc, nó gửi gì và mong gì?
  - **C1**: Gửi đặt lịch `09:00–10:00` rồi đặt tiếp `09:30–10:30` cùng ngày/phòng; mong nhận `409` và danh sách lịch ngày đó vẫn chỉ có 1 lịch cũ `09:00–10:00`.
  - **C2**: Gửi đặt lịch với `title: ''`; mong nhận `400` và không có lịch nào được lưu.
  - **C3**: Gửi đặt lịch lặp hằng tuần với `weeks: 13`; mong nhận `400` và không có buổi nào được lưu.
  - **C4**: Gửi đặt lịch `09:00–10:00` rồi đặt tiếp `10:00–11:00` cùng ngày/phòng; mong cả hai đều nhận `201` và danh sách lịch ngày đó có đủ 2 lịch.
- Bộ test còn chưa canh điều gì?
  - Chưa kiểm tra giao diện frontend (`src/`) và các trường hợp biên khác (ví dụ đặt khác phòng cùng giờ, hoặc lặp 12 tuần hợp lệ).
