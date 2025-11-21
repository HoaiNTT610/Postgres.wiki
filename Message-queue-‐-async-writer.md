Async Writer là một process hoặc thread chuyên đọc dữ liệu từ queue (bảng trong PostgreSQL) và ghi ra đích một cách bất đồng bộ.

PostgreSQL không phải một message broker chuyên dụng như RabbitMQ hay Kafka, nhưng bạn vẫn có thể dùng nó làm persistent queue
'
Sử dụng FOR UPDATE SKIP LOCKED + LISTEN/NOTIFY để Async Writer chạy hiệu quả mà không cần polling quá nhiều