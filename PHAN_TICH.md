# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Lỗi / edge case |
|---|---|---|---|
| 1. Xem bưu cục | Không | In số thứ tự, tên và số bưu phẩm mỗi bưu cục | Bưu cục rỗng vẫn hiển thị 0 |
| 2. Nhận bưu phẩm | Số bưu cục, mã VPdddd, giờ HH:MM | Thêm cuối danh sách đã xếp; in mã chuẩn hóa và tên bưu cục | Kiểm tra lần lượt: bưu cục; định dạng mã; mã trùng (không phân biệt hoa thường); định dạng giờ; giờ nhỏ hơn giờ cuối. Báo `Lỗi: ...`, không dừng CLI |
| 3. Bảng kê chung | Không | Danh sách theo giờ và tổng số bưu phẩm/phép so sánh | Không có bưu cục/bưu phẩm: danh sách rỗng, 0 so sánh. Không sửa danh sách nguồn. |
| 4. Khung giờ | Giờ bắt đầu, kết thúc | Các dòng trong khoảng đóng [bắt đầu, kết thúc] | Giờ sai báo lỗi giờ; khoảng ngược báo `Giờ bắt đầu không được muộn hơn giờ kết thúc`; rỗng in câu quy định |
| 5. Thoát | Lựa chọn 5 | In `Tạm biệt!`, kết thúc | Lựa chọn khác 1–5 báo lỗi lựa chọn và tiếp tục menu |

Mã bưu phẩm được chuẩn hóa thành chữ hoa khi lưu. Bưu cục được đánh số từ 1. Hàm nghiệp vụ không đọc input và không in output; lỗi dữ liệu được ném `ValueError` để CLI xử lý.

## 2. Luồng chương trình

1. Khởi tạo dữ liệu với `make_offices()`.
2. Lặp: in menu, đọc lựa chọn.
3. Với 1: duyệt bưu cục và in số lượng. Với 2: đọc ba trường, gọi `add_parcel`, in thành công hoặc bắt `ValueError` và in `Lỗi:`. Với 3: gọi `merge_all`, in bảng và tổng. Với 4: đọc hai giờ, gọi `in_window`, in các dòng hoặc thông báo rỗng, bắt lỗi. Với 5: in lời chào và thoát. Lựa chọn không hợp lệ chỉ báo lỗi, không kết thúc chương trình.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

`merge_two(left, right)` dùng hai chỉ số đầu danh sách. Khi cả hai còn phần tử, so sánh giờ, chép phần tử nhỏ hơn vào list kết quả và tăng chỉ số tương ứng. Mỗi lần so sánh hai phần tử đầu còn lại được tính 1. Khi một phía hết, chép phần còn lại mà không phát sinh so sánh. Kết quả luôn là list mới.

`merge_all(offices)` khởi tạo `result = []`, `count = 0`; lần lượt lấy danh sách từng bưu cục, gọi `merge_two(result, parcels)`, thay result bằng list mới và cộng số so sánh. Không thay đổi list của bưu cục.

Lưu đồ dạng chữ:

```text
Bắt đầu -> result rỗng, count=0
  -> Với từng bưu cục theo thứ tự:
       trộn result và list bưu cục -> list mới, số compare
       cập nhật result; cộng compare vào count
  -> Hết bưu cục? -> trả result, count -> Kết thúc
```

Chạy tay dữ liệu mẫu:

| Bước | Kết quả theo giờ (mã) | So sánh bước | Lũy kế |
|---|---|---:|---:|
| Ban đầu + Cầu Giấy | 07:10 VP1001, 08:40 VP1004, 10:05 VP1007 | 0 | 0 |
| Trộn Hà Đông | 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007 | 4 | 4 |
| Trộn Long Biên | 06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008 | 7 | 11 |

## 4. Quy định cùng giờ

Trong `merge_two`, điều kiện `left[i][0] <= right[j][0]` chọn phần tử bên trái khi giờ bằng nhau. `merge_all` trộn các bưu cục theo thứ tự ban đầu; phần kết quả đã trộn (các bưu cục trước) luôn nằm bên trái bưu cục mới. Vì vậy bưu cục đứng trước được ưu tiên khi cùng giờ. Tính chất này giữ ổn định qua các lần trộn.

## 5. Chi phí khi có k bưu cục

Nếu mỗi bưu cục có m bưu phẩm, lần trộn thứ 2 có thể chép khoảng 2m phần tử, lần thứ 3 khoảng 3m, ..., lần thứ k khoảng km. Tổng số phần tử được chép xấp xỉ `m(2+3+...+k)`, tức cỡ `k²·m/2`; phép trộn tuần tự có thể tốn nhiều công chép dữ liệu khi k lớn. Cách khác: trộn theo cặp bưu cục thành từng vòng (merge theo tầng/balanced merge), giảm độ sâu trộn xuống khoảng log₂(k), và mô tả chi phí tổng phần tử chép cỡ `k·m·log₂(k)`.
