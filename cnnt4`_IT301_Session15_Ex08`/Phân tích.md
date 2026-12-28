# **Phân tích lỗi: chọn cách xếp**

## **1\. Chạy tay count\_out\_of\_order**

**Với list \[75, 99, 99, 129, 149\]:**

| k | Cặp | Kết quả so sánh |
| ----- | ----- | ----- |
| **0** | **75 và 99** | **Sai (không tăng) \= False** |
| **1** | **99 và 99** | **Sai (không tăng) \= True** |
| **2** | **99 và 129** | **Sai (không tăng) \= False** |
| **3** | **129 và 149** | **Sai (không tăng) \= False** |
| **4** | **149 và không có phần tử tiếp theo** | **IndexError** |

**Lỗi xảy ra tại k \= 4 vì truy cập prices\[k \+ 1\] vượt phạm vi list.**

## **2\. Lỗi với giá bằng nhau**

**Code cũ dùng \>= nên hai giá bằng nhau cũng bị tính là sai thứ tự.**

**Sau khi sửa phạm vi vòng lặp, list trên đếm được 1 cặp lệch thay vì 0\.**

**Dòng gây lỗi:**

```
if prices[k] >= prices[k + 1]:
```

**Sửa thành:**

```
if prices[k] > prices[k + 1]:
```

## **3\. Lỗi với list một phần tử**

**Với \[120\]:**

**bad \= 0**

**len(prices) \- 1 \= 0**

**Điều kiện đảo list được kiểm tra trước nên chương trình trả về "Xếp ngược: đảo list".**

**Cách sửa: kiểm tra bad \== 0 trước điều kiện đảo list.**

## **4\. Danh sách lỗi và dữ liệu làm lộ**

| Lỗi | Dòng | Dữ liệu làm lộ |
| ----- | ----- | ----- |
| **Vượt phạm vi list** | **range(len(prices))** | **\[5\]** |
| **Giá bằng nhau bị tính lệch** | **\>=** | **\[5, 5\]** |
| **List một phần tử bị nhận nhầm là xếp ngược** | **Kiểm tra đảo list trước** | **\[120\]** |

**Có 3 lỗi chính.**

## **5\. List xếp ngược**

**List xếp ngược có n \- 1 cặp lệch vì mọi phần tử đứng trước đều lớn hơn phần tử đứng sau.**

**Với Bubble sort, số phép so sánh là:**

**n × (n \- 1\) / 2**

**Với n \= 1.000:**

**1000 × 999 / 2 \= 499.500 phép so sánh.**

**Chỉ cần đảo list bằng reverse() sẽ nhanh và đơn giản hơn.**

## **6\. Chi phí đo trước**

**Hàm count\_out\_of\_order cần tối đa n \- 1 phép so sánh, độ phức tạp O(n).**

**Insertion sort trên list gần xếp xong thường chỉ tốn khoảng O(n) phép so sánh.**

**Việc đo trước vẫn đáng vì giúp chọn thuật toán phù hợp, tránh xếp lại list đã có thứ tự.**

## **7\. Một cặp lệch mà vẫn tốn nhiều**

**Ví dụ: \[2, 3, 4, 5, 6, 1\].**

**Chỉ có 1 cặp lệch là (6, 1).**

**Insertion sort cần 5 phép so sánh để đưa số 1 về đầu list.**

## **8\. Bộ dữ liệu thử**

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| ----- | ----- | ----- |
| **\[\]** | **0 \- Đã xếp** | **0 \- Đã xếp** |
| **\[120\]** | **0 \- Đã xếp** | **0 \- Đã xếp** |
| **\[5, 5\]** | **0 \- Đã xếp** | **0 \- Đã xếp** |
| **\[20, 10\]** | **1 \- Xếp ngược** | **1 \- Xếp ngược** |
| **\[75, 99, 99, 129\]** | **0 \- Đã xếp** | **0 \- Đã xếp** |
| **\[9, 1, 8, 2, 7, 3\]** | **3 \- Xáo trộn** | **3 \- Xáo trộn** |

**Kết luận: Đã sửa 3 lỗi chính, chương trình chạy đúng và vượt qua 5 bài kiểm thử pytest.**

