# Nhật ký lệnh và kết quả bài C4

## 1. Dựng repo luyện tập (trong `C4/starter`)

```bash
node tao_repo.js
```

Kết quả:
```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Xem trạng thái và các thay đổi (trong `C4/todo-c4`)

```bash
git status --short
```

Kết quả:
```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```bash
git diff
```

Kết quả cho thấy:
- `src/app.js`: chỉ có dòng của Nam thêm (`console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`).
- `src/tasks.js`: agent đổi tên trường `due` thành `dueDate`.
- `test/filters.test.js`: agent sửa kết quả mong đợi từ `'T1'` thành `''`.

## 3. Bỏ phần agent sửa và commit dòng của Nam

```bash
git restore src/tasks.js test/filters.test.js
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:
```text
[main 4b75f9b] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 4. Kiểm tra kết quả cuối cùng

```bash
git log --oneline
```

Kết quả:
```text
4b75f9b In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```

Kết quả: không in gì (working tree sạch).

```bash
npm test
```

Kết quả:
```text
# tests 4
# suites 0
# pass 4
# fail 0
```
