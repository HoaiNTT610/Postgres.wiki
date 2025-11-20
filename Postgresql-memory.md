<img width="769" height="485" alt="image" src="https://github.com/user-attachments/assets/0cd6c3ac-915e-4b59-912e-df01292f81fc" />

# **Shared Buffers**

**what is the role of BGWriter in PostgreSQL**

It actually writes the dirty buffers to OS cache and then a separate system call is made to flush the pages to disk from OS cache.

<img width="546" height="383" alt="image" src="https://github.com/user-attachments/assets/f63bf23f-de23-4641-a8c1-a5b93d04d0ff" />

