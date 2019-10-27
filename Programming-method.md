# Phương pháp lập trình cấu trúc
- Tư tưởng chính của lập trình cấu trúc là tổ chức chương trình thành các chương trình con.
- Hàm là một đơn vị chương trình độc lập dùng để thực hiện một phần việc nào đó như: Nhập số liệu, in kết quả hay thực hiện một số tính toán. Hàm cần có đối và các biến, mảng cục bộ dùng riêng cho hàm.
- Việc trao đổi dữ liệu giữa các hàm thực hiện thông qua các đối và các biến toàn bộ.
- Một chương trình cấu trúc gồm các cấu trúc dữ liệu (như biến, mảng, bản ghi) và các hàm, thủ tục.
Nhiệm vụ chính của việc tổ chức thiết kế chương trình cấu trúc là tổ chức chương trình thành các hàm, thủ tục: Chương trình sẽ bao gồm các hàm, thủ tục nào.

**Ví dụ xét yêu cầu sau**: Viết chương trình nhập toạ độ (x,y) của một dãy điểm, sau đó tìm một cặp điểm cách xa nhau nhất.
Trên tư tưởng của lập trình cấu trúc có thể tổ chức chương trình như sau:
- Sử dụng 2 mảng thực toàn bộ x và y để chứa toạ độ dãy điểm.
- Xây dựng 2 hàm:
> Hàm **inputPoints** dùng để nhập toạ độ n điểm, hàm này có một đối là biến nguyên n và được khai báo như sau:
> > function inputPoints(int n);

> Hàm **distance** dùng để tính độ dài đoạn thẳng đi qua 2 điểm có chỉ số là i và j , nó được khai báo như sau:
> > function distance(int i, int j);

# Phương pháp lập trình hướng đối tượng