Function Volatility Categories là một phần quan trọng để Query Optimizer quyết định cách thức và thời điểm thực thi hàm

# VOLATILE (Mặc định)

PostgreSQL giả định rằng hàm có thể thay đổi dữ liệu hoặc trả về kết quả khác nhau ngay cả khi tham số đầu vào giống hệt nhau trong cùng một câu lệnh.

Đặc điểm:
- Optimizer không thể tối ưu hóa.
- Hàm sẽ được gọi lại cho mọi dòng dữ liệu trong truy vấn.

Khi nào sử dụng:
- Hàm có tác dụng phụ (Side effects) như INSERT, UPDATE, DELETE.
- Hàm dựa trên các giá trị ngẫu nhiên (ví dụ: random()).
- Hàm dựa trên các giá trị thời gian thực tế (ví dụ: timeofday()).
- Ví dụ: Một hàm sinh mã số ngẫu nhiên cho mỗi khách hàng trong danh sách.

# STABLE

Mức độ này đảm bảo rằng trong phạm vi một lần quét bảng (single table scan), hàm sẽ trả về cùng một kết quả cho cùng một bộ tham số đầu vào.

Đặc điểm:
- Optimizer có thể tối ưu hóa bằng cách gom nhóm các lần gọi hàm.
- Trong một câu truy vấn phức tạp, hàm STABLE sẽ không thay đổi giá trị giữa các dòng dữ liệu nếu tham số truyền vào là cố định.

Khi nào sử dụng:
- Hàm thực hiện tra cứu dữ liệu (SELECT) từ database.
- Hàm sử dụng các biến môi trường hoặc thời gian của giao dịch như current_timestamp, now().
- Lưu ý: Không dùng STABLE nếu hàm có thay đổi dữ liệu.

# IMMUTABLE

PostgreSQL tin tưởng tuyệt đối rằng hàm luôn luôn trả về một kết quả duy nhất cho một bộ tham số đầu vào, mãi mãi.

Đặc điểm:
- * Pre-evaluation: Nếu bạn gọi func(10) và func là IMMUTABLE, Optimizer có thể tính toán kết quả ngay lúc lập kế hoạch (planning time) và thay thế lời gọi hàm bằng một hằng số.
- Index usage: Chỉ có các hàm IMMUTABLE mới có thể được sử dụng để tạo Function-based Indexes (Chỉ mục dựa trên hàm).

Khi nào sử dụng:
- Các phép toán thuần túy: 2 + 2, nối chuỗi, chuyển đổi kiểu dữ liệu.
- Hàm không truy cập database và không phụ thuộc vào bất kỳ cài đặt cấu hình nào.
- Ví dụ: Một hàm đổi độ C sang độ F.
