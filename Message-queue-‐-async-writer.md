PostgreSQL có nhiều cơ chế built-in để xử lý message queue và async writing rất hiệu quả.

# **Sử dụng bảng (table) như một message queue**

Đây là cách đơn giản và phổ biến nhất.

<img width="720" height="464" alt="image" src="https://github.com/user-attachments/assets/34f9a5b7-a6e3-4d39-8169-16a0f32afd63" />

     CREATE TABLE job_queue (
       id SERIAL PRIMARY KEY,
       job_data JSONB NOT NULL,
       priority INT DEFAULT 100,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
       locked_at TIMESTAMP WITH TIME ZONE,
       processed_at TIMESTAMP WITH TIME ZONE,
       status VARCHAR(50) DEFAULT 'pending'
     );

     -- Index for faster queue operations
     CREATE INDEX job_queue_status_priority_idx ON job_queue (status, priority, created_at)
     WHERE status = 'pending';

     INSERT INTO job_queue (job_data, priority) 
     VALUES ('{"task": "send_email", "recipient": "user@example.com"}', 50);

Dequeueing with SKIP LOCKED

     BEGIN;

     WITH next_job AS (
       SELECT id 
       FROM job_queue
       WHERE status = 'pending'
       ORDER BY priority, created_at
       FOR UPDATE SKIP LOCKED
       LIMIT 1
     )
     UPDATE job_queue
     SET status = 'processing', locked_at = NOW()
     WHERE id = (SELECT id FROM next_job)
     RETURNING id, job_data;

     -- Process the job here

     -- Mark as completed
     UPDATE job_queue 
     SET status = 'completed', processed_at = NOW() 
     WHERE id = [job_id];

     COMMIT;

**Handling Retries**

For robust job processing, implement a retry mechanism:

     -- For failed jobs
     UPDATE job_queue 
     SET status = 'pending', 
         retry_count = retry_count + 1,
         locked_at = NULL
     WHERE id = [job_id] AND retry_count < max_retries;

     -- Or mark as failed if max retries reached
     UPDATE job_queue 
     SET status = 'failed', 
         failed_at = NOW()
     WHERE id = [job_id] AND retry_count >= max_retries;