# C1 — Việc đến hạn hôm nay

## Các dòng sai trong diff và hậu quả

Diff được áp dụng:

```js
function dueToday(tasks, now) {
  const today = now.toISOString().slice(0, 10);
  return tasks.filter(t => t.due === today);
}
```

### 1. `const today = now.toISOString().slice(0, 10);`

- **Sai:** `toISOString()` chuyển thời điểm sang ngày theo giờ UTC, không phải "ngày hôm nay theo giờ máy" như định nghĩa yêu cầu.
- **Hậu quả:** Kết quả lệch ở các múi giờ không phải UTC. Ví dụ ở múi giờ Việt Nam (UTC+7), lúc 06:30 ngày 08/12 giờ máy thì `toISOString()` vẫn cho `2026-12-07` (vì UTC mới là 23:30 ngày 07/12), nên hàm trả về T2 thay vì T4, T6. Ngược lại, gần nửa đêm giờ máy ở múi giờ âm UTC cũng có thể bị lệch sang ngày hôm sau theo UTC.

### 2. `return tasks.filter(t => t.due === today);`

- **Sai:** Chỉ so sánh hạn với ngày hôm nay, bỏ sót điều kiện "chưa xong" trong định nghĩa ("việc đến hạn hôm nay là việc **chưa xong** và có hạn đúng bằng ngày hôm nay theo giờ máy").
- **Hậu quả:** Các việc đã hoàn thành nhưng có hạn đúng hôm nay vẫn bị trả về. Ví dụ lúc 09:00 ngày 07/12, hàm sẽ trả về cả T2 và T5, trong khi T5 (`Đặt phòng họp`, `done: true`) không được coi là "cần xong".

## Cách sửa

- Lấy ngày hôm nay bằng `todayLocal(now)` (hàm nền đã có), dùng `getFullYear/getMonth/getDate` theo giờ máy.
- Lọc thêm điều kiện `!t.done` để chỉ lấy việc chưa xong.

```js
function dueToday(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter(t => !t.done && t.due === today);
}
```
