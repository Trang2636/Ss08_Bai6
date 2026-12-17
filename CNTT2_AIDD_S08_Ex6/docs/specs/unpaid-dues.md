# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt (Nam sửa tay)
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là chị Linh, người giữ quỹ của nhóm, mình muốn in ra màn hình danh sách người đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ, theo thứ tự → mã thoát.
1. Dạng in khi có người còn thiếu (quyết định 5, 6; thứ tự theo danh sách thành viên): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Người nộp thiếu vẫn được in, kèm số còn thiếu so với mức 100.000 đ (quyết định 2; Hà nộp 50.000 đ): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Nộp nhiều lần thì cộng dồn, tên viết thường hay thừa khoảng trắng vẫn là cùng người (quyết định 3; Bình nộp hai lần 50.000 đ, một lần ghi tên "bình " nên không bị in): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Khoản chi không trừ vào phần đã nộp của người chi (quyết định 3; tháng 10 Linh nộp 100.000 đ và chi 80.000 đ, tháng 11 nộp 150.000 đ và chi 120.000 đ, cả hai tháng Linh không bị in): `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
5. Chỉ tính người đang trong nhóm (quyết định 4; An đã rời nhóm, tháng 11 không nộp nhưng không bị in): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
6. Mọi người đang trong nhóm đã nộp đủ (quyết định 6): `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
7. Tháng chưa có khoản nộp nào trong sổ (quyết định 8; chị Linh ghi sổ dồn cuối tháng, không in cả nhóm): `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
8. Tháng sai dạng, tháng 13 (quyết định 7, báo như lệnh total): `node src/app.js unpaid 2026-13` → in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
9. Tháng sai dạng, gõ kiểu MM/YYYY (quyết định 7): `node src/app.js unpaid 11/2026` → in `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
10. Thiếu tháng (quyết định 7, câu cách dùng đổi total thành unpaid): `node src/app.js unpaid` → in `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
11. Lệnh chỉ đọc, không ghi gì vào sổ (quyết định 1): chạy xong các lệnh unpaid ở trên rồi chạy `git status --short data/` → không in gì, mã thoát 0.
12. Phần cũ không đổi: `npm test` → qua hết, dòng tổng kết có `fail 0`, mã thoát 0; `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0; `git status --short data/` không in gì.

## Ngoài phạm vi
- Gửi tin nhắn nhắc (chị Linh tự nhắn, lệnh chỉ in ra màn hình).
- Ghi hay sửa sổ quỹ: lệnh chỉ đọc `data/`.
- Chuyển tiền nộp dư sang tháng sau (Linh nộp dư 50.000 đ tháng 11 không tính cho tháng 12).
- Tính theo ngày vào, ngày rời nhóm: chỉ xét `active` lúc chạy lệnh.
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
