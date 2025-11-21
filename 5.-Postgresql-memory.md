<img width="769" height="485" alt="image" src="https://github.com/user-attachments/assets/0cd6c3ac-915e-4b59-912e-df01292f81fc" />

# **Shared Buffers**

**what is the role of BGWriter in PostgreSQL**

It actually writes the dirty buffers to OS cache and then a separate system call is made to flush the pages to disk from OS cache.

<img width="546" height="383" alt="image" src="https://github.com/user-attachments/assets/f63bf23f-de23-4641-a8c1-a5b93d04d0ff" />

<img width="1542" height="620" alt="image" src="https://github.com/user-attachments/assets/030448c7-e979-467b-b951-09f777e280d7" />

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

## **Thuật toán Quản lý Buffer: Clock Sweep**

Mỗi khối (buffer) trong Shared buffers được liên kết với một biến cờ (flag) gọi là Usage Count

Khi cần một buffer trống: Tiến trình tìm kiếm sẽ bắt đầu quét vòng qua tất cả các buffer.
- Nếu một buffer có Usage Count > 0: Điều này có nghĩa là buffer đó đã được sử dụng gần đây. Tiến trình sẽ giảm Usage Count xuống 1 và tiếp tục quét sang buffer tiếp theo. 
- Nếu một buffer có Usage Count = 0: Buffer này được coi là ứng cử viên tốt nhất để thay thế (evict).

Buffer "Dirty" (Bẩn): 
- Nếu buffer có Usage Count = 0 nhưng nó đã bị sửa đổi (dirty), tiến trình không thể ngay lập tức sử dụng nó. 
- Thay vào đó, nó sẽ yêu cầu một tiến trình ghi nền (bgwriter) ghi khối đó ra đĩa, sau đó tiến trình đó sẽ tiếp tục tìm kiếm một buffer khác.

**Usage Count tăng trong trường hợp sau:**
- Lần tải đầu tiên: Khi một khối dữ liệu được tải vào Shared buffers lần đầu tiên (từ đĩa), Usage Count của nó được đặt thành 1.
- Truy cập lại (Buffer Hit): Khi một tiến trình backend truy cập một khối dữ liệu đã có trong Shared buffers (Buffer Hit), Usage Count của buffer đó sẽ được tăng lên 1 (nếu nó chưa đạt mức tối đa). Việc này đánh dấu buffer là "được sử dụng thường xuyên" và khó bị loại bỏ hơn.

<img width="707" height="228" alt="image" src="https://github.com/user-attachments/assets/97de65d3-0e9b-418f-bdff-81eb32d56d4d" />

## **Buffer Pinning**

Khi một tiến trình backend cần sử dụng một khối dữ liệu (buffer) để đọc hoặc sửa đổi, nó phải "ghim" (pin) buffer đó.

Mục đích: Khi một buffer bị ghim, nó không thể bị bất kỳ tiến trình nào khác tái sử dụng hoặc bị Clock Sweep loại bỏ (evict), ngay cả khi Usage Count của nó là 0

Hoạt động:
- Trước khi tiến trình đọc hoặc ghi vào buffer, nó tăng Pin Count (số lần ghim) của buffer đó lên.
- Sau khi hoàn thành thao tác, tiến trình phải "bỏ ghim" (unpin) bằng cách giảm Pin Count xuống.

## **Free List**

Khi một tiến trình cần một buffer mới, nó không bắt đầu quét Clock Sweep ngay lập tức. 

Thay vào đó, nó sẽ kiểm tra Free List (Danh sách Buffer trống) trước.

**Free List là một danh sách liên kết (linked list) chứa tất cả các buffer hiện đang không chứa dữ liệu hợp lệ hoặc đã được làm sạch và sẵn sàng để tái sử dụng.**
- Tiến trình đầu tiên sẽ cố gắng lấy một buffer từ Free List. Đây là cách nhanh nhất để có được một buffer mới.
- Nếu Free List trống, tiến trình mới bắt đầu sử dụng thuật toán Clock Sweep để tìm kiếm một buffer "nạn nhân" có thể thay thế (Usage Count = 0 và không bị ghim).

## **Latching**

Latch là một cơ chế khóa nhẹ (lightweight lock) được sử dụng để bảo vệ cấu trúc dữ liệu (metadata) của buffer (ví dụ: Buffer Descriptor) khỏi bị truy cập đồng thời.

Khi một tiến trình cần đọc hoặc thay đổi các trường metadata của Buffer Descriptor (như Usage Count, Dirty Flag, hay Buffer Tag), nó phải giữ Buffer Latch tương ứng.

Pinning vs. Latching:
- Pinning: Bảo vệ nội dung dữ liệu (data content) của khối 8KB bên trong buffer khỏi bị thay thế (eviction) hoặc thay đổi bởi các tiến trình khác.
- Latching: Bảo vệ siêu dữ liệu (metadata) của buffer khỏi bị sửa đổi đồng thời.

Trong các hệ thống có tần suất truy cập cao, đặc biệt là vào các bảng nhỏ thường xuyên được truy cập (hot tables), Buffer Latch Contention (tranh chấp khóa độ trễ buffer) có thể trở thành điểm nghẽn hiệu suất đáng kể

# **wal_buffers**

wal_buffers là một vùng bộ nhớ dùng chung (shared memory) được dành riêng để lưu trữ bản ghi WAL (Write-Ahead Log) trước khi chúng được ghi xuống đĩa vật lý (vào các tệp WAL).

**Write-Ahead Log (WAL)**
- WAL là cơ chế đảm bảo tính nguyên tố (Atomicity) và bền vững (Durability) của cơ sở dữ liệu (theo tiêu chuẩn ACID). 
- Mọi thay đổi dữ liệu (INSERT, UPDATE, DELETE, CREATE TABLE,...) phải được ghi lại vào tệp log trước khi thay đổi đó được áp dụng vào các khối dữ liệu thực tế (data pages) trong Shared Buffers và được ghi ra đĩa.
- Vị trí: Các bản ghi WAL cuối cùng được lưu trữ trên đĩa trong thư mục pg_wal.

**wal_buffers**
- Thay vì ghi trực tiếp từng bản ghi WAL nhỏ ra đĩa (rất tốn kém I/O), 
- PostgreSQL sẽ tập hợp (batch) các bản ghi WAL của nhiều giao dịch khác nhau vào wal_buffers.

**Cơ chế hoạt động của wal_buffers**

Quá trình chuyển đổi bản ghi WAL từ bộ nhớ ra đĩa là một quá trình được điều khiển chặt chẽ:

Ghi vào Buffer: 
- Khi một tiến trình backend thực hiện thay đổi dữ liệu, nó sẽ tạo ra một bản ghi WAL và ghi nó vào wal_buffers. 
- Tiến trình này phải giữ một WALInsertLock (khóa chèn WAL) nhẹ để đảm bảo đồng bộ hóa.

Kích hoạt Ghi xuống Đĩa (WAL Flush): Bản ghi WAL trong wal_buffers sẽ được buộc ghi (flush) xuống đĩa (hành động này bao gồm cả write và fsync) khi một trong các điều kiện sau xảy ra:
- COMMIT Giao dịch: Khi một giao dịch được COMMIT, theo yêu cầu của tính bền vững (Durability), các bản ghi WAL của giao dịch đó phải được ghi xuống đĩa. (Trừ khi người dùng thiết lập synchronous_commit = off).
- Buffer Đầy: wal_buffers sắp đầy (ví dụ: khoảng 1/3 kích thước).
- Khoảng thời gian: Cứ sau mỗi wal_writer_delay (mặc định 200ms), tiến trình nền WAL Writer sẽ thức dậy và ghi bất kỳ bản ghi WAL nào có trong buffer ra đĩa.
- Checkpoint: Trong quá trình Checkpoint, các bản ghi WAL cũng được buộc ghi.

