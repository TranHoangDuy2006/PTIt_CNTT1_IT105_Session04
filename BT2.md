# Nhận diện mối quan hệ trong UML

| Mối quan hệ                              | Loại            | Giải thích                                                                 | Ký hiệu UML          |
|------------------------------------------|-----------------|----------------------------------------------------------------------------|----------------------|
| Một giáo viên giảng dạy nhiều lớp học.   | Association     | Đây là mối quan hệ giữa hai đối tượng độc lập (giáo viên và lớp học). Một giáo viên có thể giảng dạy nhiều lớp học, nhưng lớp học vẫn tồn tại độc lập với giáo viên. | Đường nối với mũi tên |
| Một đơn hàng gồm nhiều sản phẩm.         | Aggregation     | Đây là mối quan hệ "tập hợp". Một đơn hàng bao gồm nhiều sản phẩm, nhưng sản phẩm có thể tồn tại độc lập với đơn hàng. | Đường nối với hình thoi rỗng |
| Một cơ thể gồm nhiều bộ phận không thể tách rời. | Composition     | Đây là mối quan hệ "thành phần". Các bộ phận là một phần không thể tách rời của cơ thể. Nếu cơ thể bị phá hủy, các bộ phận cũng không thể tồn tại. | Đường nối với hình thoi đặc |
