# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với tuần mẫu `[800, 800, 950, 1200, 1200, 800, 750]`:
- Mã hiện tại ra: `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (7 phần tử).
- Mảng đúng là: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (8 phần tử).

Hai mảng khác nhau ở chỗ mảng hiện tại thiếu số `0` ở đầu nên ngắn hơn 1 phần tử và mọi giá trị bị lệch trái 1 chỉ số (`prefix[k]` thành tổng `k + 1` đêm đầu thay vì `k` đêm đầu).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng hiện tại, `prefix[5] = 5750` (tổng đêm 0..5) và `prefix[2] = 2550` (tổng đêm 0..2), nên `prefix[5] - prefix[2] = 5750 - 2550 = 3200`.

Phép trừ này thực chất cộng các đêm 3, 4, 5 (`1200 + 1200 + 800 = 3200`), bị lệch sang phải 1 đêm so với đúng là đêm 2, 3, 4 (`950 + 1200 + 1200 = 3350`).

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- Nhận 0, trả 7 gây `IndexError` vì mảng hiện tại chỉ có 7 phần tử (chỉ số `0..6`), truy cập `prefix[7]` vượt ngoài phạm vi mảng.
- Nhận 0, trả 1 tính `prefix[1] - prefix[0] = 1600 - 800 = 800`, thực chất lấy giá đêm 1 chứ không phải đêm 0; ra đúng 800 chỉ vì đêm 0 và đêm 1 cùng giá.
- Nếu đêm 1 có giá 950 thì `prefix[1] - prefix[0] = 1750 - 800 = 950`, dòng đó sẽ in: `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`.

## 4. Lỗi số đêm

Dòng `nights = checkout - checkin + 1` trong `report` làm số đêm thừa 1 (vì đêm trả phòng không tính, cần sửa thành `checkout - checkin`).

Khách nhận 2, trả 5 ở 3 đêm: đêm 2, đêm 3 và đêm 4.

## 5. Chạy tay sau khi sửa

Với mảng đúng `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`:
- `stay_total(prefix, 5, 6)`: `prefix[6] - prefix[5] = 5750 - 4950 = 800`.
- `stay_total(prefix, 0, 7)`: `prefix[7] - prefix[0] = 6500 - 0 = 6500`.

## 6. 10.000 lượt báo giá trên 365 đêm

- Cộng lại từ đầu mỗi lượt (trường hợp xấu nhất đặt cả 365 đêm): mỗi lượt cần khoảng 365 phép cộng, 10.000 lượt cần khoảng `3.650.000` phép cộng.
- Dùng mảng cộng dồn: dựng mảng 1 lần tốn `365` phép cộng, 10.000 lượt sau chỉ tốn `10.000` phép trừ (tổng khoảng `10.365` phép tính).

## 7. Độ phức tạp

Với `n` là số đêm:
- `build_prefix`: thời gian `O(n)`.
- `stay_total`: thời gian `O(1)`.
- Bộ nhớ phụ của mảng cộng dồn: `O(n)` (lưu `n + 1` phần tử).

## 8. Bộ dữ liệu thử

Trên tuần mẫu `[800, 800, 950, 1200, 1200, 800, 750]`:

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một đêm đầu tuần (nhận 0, trả 1) | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` (`800`) | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| Một đêm cuối tuần (nhận 3, trả 4) | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` (`1200`) | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| Cả tuần (nhận 0, trả 7) | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` (`800+800+950+1200+1200+800+750`) | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| Đêm cuối cùng (nhận 6, trả 7) | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` (`750`) | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| Hai đêm khác giá (nhận 1, trả 3) | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` (`800+950`) | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` |
