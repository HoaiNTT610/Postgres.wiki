PostgreSQL sử dụng process-based architecture (không phải thread-based).

1. Postmaster (postgres)

Là process cha của toàn bộ hệ thống PostgreSQL

Lắng nghe kết nối từ client

Với mỗi connection mới, fork ra một backend process riêng

Quản lý vòng đời các process con và shutdown/restart hệ thống

2. Backend Process

Mỗi client connection tương ứng 1 backend process

Thực thi SQL: parse → planner → executor

Đọc/ghi dữ liệu vào shared buffer

Ghi WAL record khi có thay đổi dữ liệu

Tham gia lock, transaction, MVCC

3. WAL Writer

Chịu trách nhiệm flush WAL buffer xuống WAL file trên disk

Giảm số lần backend phải tự flush WAL

Đảm bảo durability (liên quan đến synchronous_commit)

4. Checkpointer

Thực hiện checkpoint

Ghi toàn bộ dirty page trong shared buffer xuống data file

Đảm bảo recovery không phải replay WAL quá dài

Chịu ảnh hưởng bởi:

checkpoint_timeout

checkpoint_completion_target

5. Background Writer

Ghi dirty buffer dần dần trong background

Giảm spike I/O khi checkpoint xảy ra

Tối ưu latency cho backend process