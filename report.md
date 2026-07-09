# Báo cáo hiệu năng

## 1. N+1 query khi load quan hệ `Author.books` / `Book.author`

- Vấn đề: hai entity đang có quan hệ lazy hai chiều. Khi query danh sách `Author` rồi lặp qua `author.getBooks()`, Hibernate có thể chạy 1 query lấy authors và N query tiếp theo để lấy books cho từng author. Tương tự, khi query danh sách `Book` rồi đọc `book.getAuthor()`, Hibernate có thể phát sinh N query lấy author.
- Cách xác định: phân tích mapping trong `Author` và `Book`. Chưa có repository/service/log SQL trong project, nên đây là kết luận dựa trên cấu trúc JPA mapping và hành vi mặc định của lazy association trong Hibernate. Ngoài ra `@Data` của Lombok sinh `toString`, `equals`, `hashCode` trên field entity, có nguy cơ chạm vào lazy association và làm phát sinh query ngoài ý muốn.
- Giải pháp đã áp dụng:
  - Thêm `@BatchSize(size = 50)` cho `Author.books` và `Book.author` để Hibernate gom các lazy load theo lô thay vì load từng dòng.
  - Thêm `@Fetch(FetchMode.SUBSELECT)` cho `Author.books` để khi load collection cho nhiều author, Hibernate có thể dùng subselect thay vì N query riêng lẻ.
  - Thay `@Data` bằng `@Getter`, `@Setter`, `@EqualsAndHashCode(onlyExplicitlyIncluded = true)` và `@ToString(onlyExplicitlyIncluded = true)` để không đưa association lazy vào `equals/hashCode/toString`.
- So sánh trước/sau:
  - Trước: với 100 authors, việc truy cập `books` có thể thành 1 + 100 câu SQL.
  - Sau: Hibernate có thể giảm xuống khoảng 2 câu SQL với `SUBSELECT`, hoặc theo batch size nếu dùng batch fetching.

## 2. Query theo `book.author_id` thiếu index

- Vấn đề: `Book.author` dùng FK `author_id`, nhưng bảng `book` chưa khai báo index trên cột này. Các query phổ biến như join `book` với `author`, filter sách theo author, hoặc load collection `Author.books` sẽ phải scan bảng `book` khi database không tự tạo index cho FK.
- Cách xác định: kiểm tra mapping `@JoinColumn(name = "author_id")` trong `Book`; không thấy `@Table(indexes = ...)` hay migration tạo index tương ứng.
- Giải pháp đã áp dụng: thêm `@Table(indexes = @Index(name = "idx_book_author_id", columnList = "author_id"))` vào entity `Book`.
- So sánh trước/sau:
  - Trước: filter/join theo `author_id` có nguy cơ full table scan, độ phức tạp gần O(n) theo số dòng `book`.
  - Sau: database có thể dùng index `idx_book_author_id`, giảm chi phí lookup/join theo FK, thường về O(log n) + số dòng match.

## Kiểm chứng

- Mốc so sánh trước khi sửa: `cmd /c mvnw.cmd test` pass, tổng thời gian Maven 18.934s.
- Sau khi sửa: `cmd /c mvnw.cmd test` pass. Lần chạy sau khi sửa đầu tiên mất 27.393s; lần kiểm chứng lại gần nhất mất 14.964s.
- Lưu ý: số liệu trên là thời gian build/test smoke, không phải benchmark query. Project hiện tại chưa có repository, datasource, sample data hoặc SQL log/Hibernate statistics, nên phần so sánh query count ở trên là ước lượng dựa trên mapping và cách Hibernate fetch association.
