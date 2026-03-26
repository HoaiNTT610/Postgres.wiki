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

# Cơ chế nội tại của Optimizer với từng mức độ

IMMUTABLE và "Constant Folding"
Khi một hàm được đánh dấu là IMMUTABLE, PostgreSQL thực hiện một kỹ thuật gọi là Constant Folding (Gom hằng số).

Cơ chế: Nếu tất cả các đối số truyền vào hàm là hằng số (ví dụ: select_data(10)), Optimizer sẽ thực thi hàm đó ngay trong giai đoạn lập kế hoạch (Planning time). Kết quả của hàm được thay thế trực tiếp vào cây truy vấn dưới dạng một giá trị cố định.

Hệ quả: Nếu bạn viết một hàm tính toán phức tạp nhưng đánh dấu IMMUTABLE, chi phí thực thi hàm đó đối với 1 triệu dòng dữ liệu gần như bằng 0, vì nó chỉ chạy đúng 1 lần duy nhất.

STABLE và "Snapshot Isolation"
Hàm STABLE được thiết kế để hoạt động hoàn hảo với cơ chế MVCC (Multi-Version Concurrency Control) của Postgres.

Cơ chế: Trong một truy vấn, Postgres giữ một "snapshot" dữ liệu. Hàm STABLE hứa rằng nó sẽ không nhìn thấy các thay đổi dữ liệu xảy ra sau khi truy vấn bắt đầu.

Tối ưu hóa: Optimizer có thể thực hiện Scan-level caching. Nếu hàm được gọi nhiều lần với cùng một giá trị trong cùng một câu lệnh SELECT, Postgres có thể dùng lại kết quả cũ thay vì tính toán lại, giúp giảm tải CPU.

Rủi ro khi "Nói dối" Optimizer (Mislabeling)
Đây là phần quan trọng nhất trong kiến thức chuyên sâu. Nếu bạn đánh dấu sai mức độ, hệ thống sẽ gặp lỗi logic nghiêm trọng:

Đánh dấu VOLATILE thành IMMUTABLE:
Giả sử bạn có hàm get_exchange_rate('USD') (lấy tỷ giá) và đánh dấu nó là IMMUTABLE. Postgres sẽ lưu kết quả này vào Index hoặc Cache. Khi tỷ giá thực tế thay đổi, hàm của bạn vẫn trả về giá trị cũ từ 1 năm trước vì Postgres nghĩ rằng nó "không bao giờ thay đổi".

Đánh dấu IMMUTABLE thành VOLATILE:
Hệ thống vẫn chạy đúng về mặt kết quả, nhưng hiệu năng cực thấp. Postgres sẽ từ chối sử dụng Index cho hàm này và buộc phải quét toàn bộ bảng (Full Table Scan).

Function-Based Indexes (Chỉ mục dựa trên hàm)
Chỉ có hàm IMMUTABLE mới được phép nằm trong CREATE INDEX. Tại sao?

Tính nhất quán của cây B-Tree: Index là một cấu trúc dữ liệu vật lý lưu trên đĩa cứng. Nếu giá trị trả về của hàm thay đổi (như STABLE hay VOLATILE), cấu trúc B-Tree sẽ bị hỏng vì vị trí của các node không còn chính xác.

Hiệu suất truy vấn: Khi bạn thực hiện WHERE my_func(column) = 'value', Postgres sẽ không tính toán my_func cho từng dòng mà chỉ việc tra cứu trong Index đã tính sẵn.

Sự khác biệt giữa NOW() và CLOCK_TIMESTAMP()
Đây là ví dụ kinh điển để phân biệt STABLE và VOLATILE:

now() (hoặc transaction_timestamp()): Là hàm STABLE. Trong một giao dịch dài 10 phút, mọi lần gọi now() đều trả về cùng một thời điểm (lúc giao dịch bắt đầu). Điều này giúp dữ liệu nhất quán.

clock_timestamp(): Là hàm VOLATILE. Mỗi lần bạn gọi nó, nó trả về thời gian thực tại thời điểm đó (tính theo micro giây). Nếu bạn dùng nó trong câu lệnh INSERT cho 100 dòng, bạn sẽ thấy 100 giá trị thời gian khác nhau li ti.