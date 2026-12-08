# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

largest([]) thì có index = 0 nhưng trường hợp cơ sở lại là if len(transactions) == 1 hàm đi tiếp đến transaction[0] trên list
rỗng nên ném lỗi IndexError: list index out of range

Sửa: Thêm cơ sở cho list rỗng roi return None

## 2. Cây lời gọi

Tăng dần [1, 2, 3]: điều kiện `transactions[0] > largest(rest)` luôn sai
nên mỗi tầng gọi thêm lần hai.

Giảm dần [3, 2, 1]: điều kiện đúng ngay nên return luôn, cây là một đường thẳng:
largest([3,2,1]) -> largest([2,1]) -> largest([1])

| List      | Số lời gọi |
| --------- | ---------- |
| [1, 2, 3] | 7          |
| [3, 2, 1] | 3          |

## 3. Số lời gọi đo được với list tăng dần

Truy hồi: C(1) = 1, C(n) = 1 + 2·C(n-1), suy ra C(n) = 2^n - 1.

| Độ dài | Số lời gọi |
| ------ | ---------- |
| 10     | 1.023      |
| 15     | 32.767     |
| 20     | 1.048.575  |

Vì sao list giảm dần nhanh:
Vì phần tử đầu luôn luôn lớn hơn max phần còn lại nên sẽ roi vào trường hợp đúng và hàm return ngay
C(n) = 1 + C(n-1) = n lời gọi.

## 4. Phần ghép mới; số lời gọi; Big-O

Gọi đệ quy một lần, lưu vào biến `rest_largest`
rồi so sánh `transactions[0]`với biến đó (không gọi lại)
List dài n (n ≥ 1) cần đúng n lời gọi với mọi
dạng dữ liệu: O(n) lời gọi (giảm từ O(2^n)). Tính cả chi phí cắt lát thì
thời gian là O(n²).

## 5. Chi phí sao chép lát cắt

Lời gọi nhận list dài m thì `transactions[1:]` dài m - 1
Tổng phần tử sao chép: (n-1) + (n-2) + ... + 1 = n(n-1)/2, tức O(n²) phần tử.
Khi n chỉ vài trăm thì không đáng kể (n = 300 khoảng 44.850 phần tử).

## 6. Bộ dữ liệu thử

| Đầu vào         | Kết quả mong đợi | Kết quả sau khi sửa |
| --------------- | ---------------- | ------------------- |
| []              | None             | None                |
| [75000]         | 75000            | 75000               |
| [1, 2, 3, 4, 5] | 5                | 5                   |
| [7, 9, 3, 9]    | 9                | 9                   |
