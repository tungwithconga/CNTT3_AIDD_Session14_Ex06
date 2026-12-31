# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: ...
- Lớp: CNTT3
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Antigravity (Gemini)
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho các biến `k, t, m, s` (và tham số `d` thành `order`) và đổi `==` thành `===` trong `src/pricing.js`, giữ nguyên hành vi và `test/pricing-characterization.test.js`. | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3` → `15/15` xanh, chỉ `M src/pricing.js`, `test/` không đổi, không có commit mới ngoài `cd58303`. | Commit | `27971dc` Dọn pricing bước 1: đặt tên rõ nghĩa cho biến `k, t, m, s` và đổi `==` thành `===` |
| 2 | Gom ba khối tính tiền theo kg (`wash_dry`, `wash_iron`, `iron`) của `calculatePrice` vào bảng giá `KG_SERVICES` và hàm `normalizeKg`, chưa đụng `invoiceLine`. | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3` → `15/15` xanh, chỉ `M src/pricing.js`, `test/` không đổi, HEAD là `27971dc`. | Commit | `87d5144` Dọn pricing bước 2: gom ba khối tính tiền theo kg của `calculatePrice` vào bảng giá |
| 3 | Cho `invoiceLine` dùng chung bảng giá `KG_SERVICES` và hàm `normalizeKg`, giữ nguyên chỗ lạ `kg > 5`, `itemCount > 5` và dịch vụ lạ trả `-1`. | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -4` → `15/15` xanh, chỉ `M src/pricing.js`, `test/` không đổi, HEAD là `87d5144`. | Commit | `6ec41e8` Dọn pricing bước 3: cho `invoiceLine` dùng chung bảng giá |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Phiên này chạy trực tiếp trong Antigravity ở chế độ Request Review để kiểm soát từng bước; chỉ cho phép chạy các lệnh kiểm tra (`npm test`, `git status --short`, `git diff --stat -- test/`, `git log`), không chạy lệnh cài gói hay sửa `test/`.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không; đã kiểm sau mỗi bước bằng `git status --short`, `git diff --stat -- test/` và `git log --oneline -3`, xác nhận mỗi commit chỉ đổi `src/pricing.js` và thư mục `test/` giữ nguyên như commit `cd58303`.
