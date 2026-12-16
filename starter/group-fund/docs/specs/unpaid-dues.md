# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
1. Tháng có người chưa nộp đủ (cộng dồn nhiều lần nộp trong tháng, so tên bằng samePerson, bỏ qua khoản chi số âm và thành viên có active bằng false, in theo thứ tự trong data/members.json): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ mức quỹ 100.000 đ (bỏ qua khoản chi số âm): `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Thiếu đối số tháng khi gọi lệnh: `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. Đối số tháng sai khoảng 01 đến 12: `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Đối số tháng sai định dạng YYYY-MM: `node src/app.js unpaid 11/2026` → `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
7. Không ảnh hưởng phần cũ: `npm test` qua toàn bộ 6 test → mã thoát 0; `node src/app.js total 2026-10` → `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)` → mã thoát 0.
8. `git status --short data/` → không có thay đổi trong thư mục data → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc.
- Ghi hay sửa sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
