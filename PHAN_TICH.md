# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

Ban đầu `mine` có node `ZM003` riêng, còn `shared` có node `ZM003` khác. Nối `mine.tail.next = shared.head` tạo cấu trúc:

```text
mine:   ZM001 -> ZM002 -> ZM003(a) -> ZM003(b) -> ZM004 -> ZM005 -> None
shared:                           ZM003(b) -> ZM004 -> ZM005 -> None
```

Node `ZM003(b)`, `ZM004` và `ZM005` được cả hai danh sách cùng tham chiếu; chúng không còn độc lập.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

`shared.tail` trỏ tới node `ZM005`, node này cũng nằm trên đường đi từ `mine.head`. Khi `shared.add_last("ZM006")` gán `shared.tail.next` tới node mới, liên kết từ node `ZM005` được cập nhật trực tiếp. Vì `mine` cũng đi qua chính node `ZM005`, khi duyệt `mine` cũng sẽ thấy `ZM006`.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

Lệnh nối chỉ sửa `mine.tail.next`, không cập nhật `mine.tail`, nên `mine.tail` vẫn trỏ tới node `ZM003(a)` ban đầu. Gọi `mine.add_last("ZM007")` sẽ gán `ZM003(a).next` thành node mới `ZM007`, ghi đè liên kết tới `ZM003(b)`. Khi đó:

```text
mine:   ZM001 -> ZM002 -> ZM003(a) -> ZM007 -> None
shared:                           ZM003(b) -> ZM004 -> ZM005 -> ZM006 -> None
```

`ZM003(b)`, `ZM004` và `ZM005` không còn nằm trên đường đi từ `mine.head`, nhưng vẫn còn trong danh sách của bạn.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt `source` bằng một biến `current`. Với mỗi mã bài chưa có trong `target`, gọi `target.add_last(current.value)`. Phương thức này tạo node mới và tự cập nhật `tail`, `size`, nên không chia sẻ node với `source`. Không cần sửa lớp `Playlist`.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng `target.find(current.value)`: kết quả khác `None` nghĩa là mã đã có. Chỉ tăng biến `added` sau khi `target.add_last(current.value)` được gọi thành công, tức là khi bài đó thực sự được thêm.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Khi `target` rỗng, `target.tail` là `None`; vì vậy lệnh `target.tail.next = source.head` cố truy cập `.next` trên `None` và gây `AttributeError`. Cách mới không truy cập trực tiếp `tail`; `target.add_last()` đã xử lý cả danh sách rỗng lẫn danh sách có bài, nên không cần nhánh riêng.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Với `n` bài ban đầu trong `target` và `m` bài trong `source`, thuật toán duyệt `source` một lần. Mỗi lần gọi `target.find()` có thể phải quét tối đa `n + m` node vì `target` tăng dần; do đó thời gian xấu nhất là O(m(n + m)), tương đương O(mn + m²). Phần tốn nhất là tìm kiếm tuyến tính bằng `find`; mỗi `add_last` chỉ tốn O(1). Thuật toán chỉ dùng O(1) bộ nhớ phụ.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Nối thẳng có thể chấp nhận khi nghiệp vụ chủ ý chuyển quyền sở hữu phần node của `source` sang `target` (không cần giữ hai danh sách độc lập), hai danh sách không được dùng riêng sau đó, và mã nối xử lý đúng `target` rỗng, cập nhật `tail` và `size` (đồng thời bảo đảm không tạo chu trình). Nếu cần giữ nguyên `source` hoặc tránh trùng bài, phải chép từng giá trị thành node mới như cách trên.
