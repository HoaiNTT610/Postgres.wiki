<pre>
MVCC cho phép nhiều giao dịch thực thi đồng thời mà không gây xung đột lẫn nhau, 
đồng thời vẫn đảm bảo tính nhất quán và tính cô lập của dữ liệu.

MVCC hoạt động bằng cách lưu trữ nhiều phiên bản của mỗi dòng dữ liệu trong cơ sở dữ liệu. 
Khi một giao dịch bắt đầu, nó sẽ thao tác trên một bản sao dữ liệu (snapshot) tại thời điểm đó.
</pre>