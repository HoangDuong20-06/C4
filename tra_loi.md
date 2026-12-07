# C4 - Quay lui mà giữ dòng của mình

## 1. Dựng repo

```text
$ node tao_repo.js
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Xem agent đã đổi những gì

```text
$ git status --short
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```text
$ git diff
```

Tóm tắt diff:

- `src/app.js`: thêm dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` — **đây là dòng của Nam, phải giữ**.
- `src/tasks.js`: đổi `due` thành `dueDate` — **phần agent làm, phải bỏ**.
- `test/filters.test.js`: sửa mong đợi của test từ `'T1'` thành `''` — **phần agent làm, phải bỏ**.

Vì vậy **không dùng `git restore .`**, vì lệnh đó sẽ khôi phục cả `src/app.js` và làm mất dòng của Nam.

## 3. Các lệnh đã gõ

```text
$ git restore src/tasks.js test/filters.test.js
$ git add src/app.js
$ git commit -m "In thời điểm cập nhật"
[main 3cdda0a] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

Chỉ khôi phục đúng hai tệp agent sửa, giữ nguyên `src/app.js`, rồi commit riêng dòng của Nam.

## 4. Kết quả kiểm tra

### `git log --oneline`

```text
3cdda0a In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

Hai dòng, dòng trên cùng là `In thời điểm cập nhật`.

### `git status --short`

```text
(không in gì)
```

Cây làm việc sạch.

### `npm test`

```text
# tests 4
# suites 0
# pass 4
# fail 0
```

Bốn test đều qua.

## 5. Kiểm commit mới

```text
$ git show --stat --oneline HEAD
3cdda0a In thời điểm cập nhật
 src/app.js | 1 +
 1 file changed, 1 insertion(+)
```

Commit mới chỉ đổi `src/app.js`; `src/tasks.js` và `test/filters.test.js` đã về đúng bản của commit gốc.

Bài này không viết test tự động; chỉ chạy bộ test có sẵn của ứng dụng Todo.

## Bài học

Lần sau trước khi giao việc nên commit thay đổi của mình trước, để có mốc quay về. Khi cần bỏ phần agent làm, chỉ `git restore` đúng những tệp agent đã sửa; không dùng `git restore .` khi trong cây còn thay đổi của mình.
