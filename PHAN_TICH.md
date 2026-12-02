# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

- Vì sao largest([]) gây IndexError: Hàm cũ chỉ đặt điều kiện dừng khi len(transactions) == 1. Khi truyền vào danh sách rỗng [], độ dài bằng 0 không khớp điều kiện dừng nên hàm chạy tiếp xuống dòng if transactions[0] > ... và cố truy cập phần tử đầu tiên của danh sách rỗng, dẫn tới lỗi IndexError: list index out of range.
- Sửa trường hợp cơ sở: Thêm kiểm tra if not transactions: return None (hoặc if len(transactions) == 0: return None) ngay đầu hàm để xử lý danh sách rỗng, và giữ nguyên nhánh if len(transactions) == 1: return transactions[0] ngay bên dưới nên vẫn chạy đúng với danh sách một phần tử.

## 2. Cây lời gọi

- Cây lời gọi của mã cũ với [1, 2, 3]:
  - largest([1, 2, 3])
    - largest([2, 3]) (ở nhánh if)
      - largest([3]) -> trả 3
      - largest([3]) -> trả 3 (gọi lại lần 2 ở nhánh return)
    - largest([2, 3]) (gọi lại lần 2 ở nhánh return)
      - largest([3]) -> trả 3
      - largest([3]) -> trả 3
- Cây lời gọi của mã cũ với [3, 2, 1]:
  - largest([3, 2, 1])
    - largest([2, 1]) (ở nhánh if, vì 3 > 2 nên dừng ở đây không gọi lại nhánh return)
      - largest([1]) -> trả 1

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1023 |
| 15 | 32767 |
| 20 | 1048575 |

Vì sao list giảm dần nhanh: Với danh sách giảm dần, phần tử đầu tiên transactions[0] luôn lớn hơn phần còn lại nên điều kiện if transactions[0] > largest(transactions[1:]) luôn đúng và hàm trả về kết quả ngay, bỏ qua lệnh gọi đệ quy thứ hai ở dòng return cuối. Nhờ vậy mỗi tầng chỉ gọi đệ quy đúng 1 lần nên chỉ tốn n lời gọi thay vì nhân đôi số lời gọi qua từng tầng như ở danh sách tăng dần.

## 4. Phần ghép mới; số lời gọi; Big-O

- Sửa phần ghép: Lưu kết quả tìm giá trị lớn nhất của phần còn lại vào một biến tạm rest_max = largest(transactions[1:]) rồi mới đem so sánh với transactions[0] để mỗi tầng chỉ gọi đệ quy duy nhất 1 lần.
- Số lời gọi sau khi sửa: Với danh sách dài n phần tử (n >= 1), hàm chỉ gọi đệ quy đúng n lần (và 1 lần nếu danh sách rỗng).
- Độ phức tạp thời gian: Big-O là O(n) (nếu chỉ tính số lần gọi đệ quy), còn tính cả việc cắt lát danh sách ở mỗi tầng thì tổng số bước sao chép là O(n^2).

## 5. Chi phí sao chép lát cắt

- Mỗi lần gọi ở tầng có độ dài k, phép cắt transactions[1:] tạo ra một danh sách con mới dài k - 1 phần tử.
- Với danh sách ban đầu dài n phần tử, tổng số phần tử được sao chép qua tất cả các tầng là (n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2 phần tử.
- Khi n chỉ khoảng vài trăm giao dịch mỗi tháng (ví dụ n = 300), tổng số phần tử sao chép khoảng 44.850 phần tử, Python xử lý trong chưa tới vài mili-giây nên không gây ảnh hưởng đáng kể tới hiệu năng thực tế.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | None | None |
| [75000] | 75000 | 75000 |
| [10000, 20000, 30000, 40000, 50000] | 50000 | 50000 |
| [50000, 250000, 120000, 250000, 90000] | 250000 | 250000 |