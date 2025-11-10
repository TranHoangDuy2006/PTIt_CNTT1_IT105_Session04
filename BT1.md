# Danh sách các lớp trong hệ thống quản lý thư viện

## 1. Lớp `Book`

**Vai trò:** Đại diện cho thông tin của một cuốn sách trong thư viện.

**Thuộc tính:**

- `id` (String): Mã sách.
- `title` (String): Tên sách.
- `author` (String): Tác giả của sách.
- `publicationYear` (int): Năm xuất bản.

**Phương thức:**

- `getDetails()`: Lấy thông tin chi tiết của sách.

---

## 2. Lớp `Reader`

**Vai trò:** Đại diện cho độc giả của thư viện.

**Thuộc tính:**

- `id` (String): Mã độc giả.
- `name` (String): Tên độc giả.
- `borrowedBooks` (List\<Book\>): Danh sách các sách mà độc giả đã mượn.

**Phương thức:**

- `borrowBook(Book book)`: Mượn một cuốn sách.
- `returnBook(Book book)`: Trả một cuốn sách.

---

## 3. Lớp `Librarian`

**Vai trò:** Đại diện cho nhân viên thư viện, quản lý các hoạt động trong thư viện.

**Thuộc tính:**

- `id` (String): Mã nhân viên.
- `name` (String): Tên nhân viên.

**Phương thức:**

- `addBook(Book book)`: Thêm sách vào thư viện.
- `removeBook(Book book)`: Xóa sách khỏi thư viện.
- `manageReader(Reader reader)`: Quản lý thông tin độc giả.

---

## 4. Lớp `Library`

**Vai trò:** Đại diện cho thư viện, quản lý tổng thể các sách và độc giả.

**Thuộc tính:**

- `books` (List\<Book\>): Danh sách các sách trong thư viện.
- `readers` (List\<Reader\>): Danh sách các độc giả của thư viện.
- `librarians` (List\<Librarian\>): Danh sách các nhân viên thư viện.

**Phương thức:**

- `findBookById(String id)`: Tìm sách theo mã.
- `findReaderById(String id)`: Tìm độc giả theo mã.
- `listAllBooks()`: Liệt kê tất cả các sách trong thư viện.
- `listAllReaders()`: Liệt kê tất cả các độc giả trong thư viện.
