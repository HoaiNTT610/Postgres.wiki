<img width="769" height="485" alt="image" src="https://github.com/user-attachments/assets/0cd6c3ac-915e-4b59-912e-df01292f81fc" />

# **Shared Buffers**

**what is the role of BGWriter in PostgreSQL**

It actually writes the dirty buffers to OS cache and then a separate system call is made to flush the pages to disk from OS cache.

<img width="546" height="383" alt="image" src="https://github.com/user-attachments/assets/f63bf23f-de23-4641-a8c1-a5b93d04d0ff" />


**Khi một tiến trình backend cần một hàng dữ liệu, nó sẽ xác định xem khối dữ liệu (page) chứa hàng đó đã có mặt trong Shared buffers hay chưa.**

Buffer Hit: Nếu khối dữ liệu có trong Shared buffers, tiến trình sẽ đọc trực tiếp từ Shared buffers. Thao tác này cực kỳ nhanh chóng.

Buffer Miss: 
- Nếu khối dữ liệu không có trong Shared buffers, tiến trình phải thực hiện thao tác I/O để đọc khối đó từ disk và tải nó vào một vùng trống trong Shared buffers.
- Sau đó sẽ đọc trực tiếp từ Shared buffers trả kết quả cho người dùng

Shared buffers có kích thước cố định. 
- Khi cần tải một khối mới nhưng tất cả các vùng đệm đã đầy, PostgreSQL sử dụng một thuật toán thay thế để chọn một khối "ít được sử dụng nhất" hoặc "cũ nhất" để loại bỏ (evict) và thay thế bằng khối mới. 
- PostgreSQL thường sử dụng một biến thể của thuật toán Clock Sweep.

Khi một khối dữ liệu trong Shared buffers được sửa đổi (ví dụ: qua lệnh UPDATE hoặc INSERT), khối đó được đánh dấu là "dirty".
- Các tiến trình writer chạy nền (bgwriter và checkpointer) có trách nhiệm định kỳ ghi các khối "dirty" này xuống đĩa để đảm bảo tính bền vững của dữ liệu và giải phóng không gian trong Shared buffers.

