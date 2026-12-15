# Bài S01-C4: Quay lui mà giữ dòng của mình

## 1. Hiện trạng sau khi dựng repo (`node tao_repo.js`)

Chạy `git status --short` và `git diff` trong `todo-c4`:
- `src/app.js`: có đúng 1 dòng của Nam thêm vào (`console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`) → **Giữ**.
- `src/tasks.js`: agent tự đổi `due` thành `dueDate` mà không đổi `src/filters.js`, làm hỏng test → **Bỏ**.
- `test/filters.test.js`: agent sửa kết quả mong đợi của test đầu từ `'T1'` thành `''` để che lỗi → **Bỏ**.

Không dùng `git restore .` vì lệnh này sẽ xóa cả dòng `console.log('Cập nhật lúc', ...)` của Nam trong `src/app.js` (chưa được commit nên Git không khôi phục lại được).

## 2. Các lệnh Git đã chạy

```bash
# 1. Xem trạng thái và diff từng tệp
git status --short
git diff

# 2. Chỉ khôi phục 2 tệp agent làm hỏng, giữ nguyên src/app.js của Nam
git restore src/tasks.js test/filters.test.js

# 3. Đưa dòng của Nam vào đúng 1 commit mới
git add src/app.js
git commit -m "In thời điểm cập nhật"

# 4. Kiểm tra kết quả
git log --oneline
git status --short
npm test
```

## 3. Kết quả kiểm chứng thật trên `todo-c4`

### `git log --oneline`
```text
b759559 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

### `git diff --name-only HEAD~1 HEAD`
```text
src/app.js
```

### `git status --short`
*(không in gì — working tree clean)*

### `npm test`
```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
# tests 4
# pass 4
# fail 0
```

### `node kiem_tra.js` (chạy trong thư mục `C4`)
```text
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
```

## 4. Bài học quy trình
Trước khi giao việc cho agent, luôn commit phần code mình vừa viết xong để tạo điểm quay lui sạch.

## 5. Cách kiểm tra repo `todo-c4` có đủ `.git`
Do GitHub không lưu trực tiếp thư mục `.git` lồng nhau, repo nộp bài cung cấp đủ cả 3 dạng:
1. Thư mục `todo-c4/` (xem trực tiếp mã nguồn đã xử lý trên GitHub).
2. Tệp nén `todo-c4.zip` (chứa nguyên vẹn `todo-c4/` gồm cả `.git/` — giải nén và chạy `node kiem_tra.js` đạt **9/9**).
3. Nhánh Git `todo-c4` trên chính repository này (chứa đúng 2 commit `96ea9bb` → `b759559`, có thể `git clone -b todo-c4` và chạy `node kiem_tra.js` đạt **9/9**).
