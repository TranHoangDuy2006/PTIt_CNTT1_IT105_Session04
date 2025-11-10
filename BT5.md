# Lớp: Sách (Book)

## Thuộc tính

| Tên thuộc tính     | Kiểu dữ liệu   | Mô tả                                      |
|---------------------|----------------|--------------------------------------------|
| `id`               | `String`       | Mã định danh duy nhất của sách.            |
| `title`            | `String`       | Tên của sách.                              |
| `author`           | `String`       | Tác giả của sách.                          |
| `publicationYear`  | `int`          | Năm xuất bản của sách.                     |
| `genre`            | `String`       | Thể loại của sách.                         |

## Phương thức

| Tên phương thức     | Kiểu trả về    | Mô tả                                      |
|----------------------|----------------|--------------------------------------------|
| `getDetails()`      | `String`       | Trả về thông tin chi tiết của sách.        |
| `updateTitle(String newTitle)` | `void` | Cập nhật tiêu đề mới cho sách.             |
| `isAvailable()`     | `boolean`      | Kiểm tra xem sách có sẵn để mượn hay không.|
| `borrow()`          | `void`         | Đánh dấu sách là đã được mượn.             |
