# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

`prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`.

Mã cũ tính `prefix[5] - prefix[3] = 266 - 131 = 135`, tức là chỉ cộng ngày 4 và 5. Doanh thu ngày 3 đã nằm trong tổng bị trừ.

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| Ngày 3 đến 5 | `revenue[2:5]` | `prefix[5] - prefix[2] = 266 - 80 = 186` |
| Ngày `first_day` đến `last_day` | `revenue[first_day - 1:last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

Ngày đầu nằm ở vị trí `lo = first_day - 1`. Ngày cuối nằm ở vị trí `last_day - 1`, nên cận phải của lát cắt là `hi = last_day`.

## 3. Khoảng một ngày

Khi hai ngày trùng nhau, mã cũ lấy `prefix[d] - prefix[d]` nên luôn ra 0. Sau khi sửa, `period_total(prefix, 1, 1)` tính `prefix[1] - prefix[0] = 42 - 0 = 42`.

## 4. Không truy cập ngoài mảng

Mảng `prefix` có `n + 1` phần tử, với chỉ số hợp lệ từ 0 đến `n`. Từ `1 <= first_day <= last_day <= n` suy ra `0 <= first_day - 1 < last_day <= n`, nên cả hai chỉ số đều hợp lệ. Khi `first_day = 1`, phép trừ dùng `prefix[0] = 0`.

## 5. Vì sao chậm

Dòng `prefix = build_prefix(revenue)` nằm trong vòng lặp câu hỏi của mã cũ. Với 20.000 ngày và 20.000 câu hỏi, việc dựng mảng thực hiện 20.000 × 20.000 = 400.000.000 phép cộng. Sau khi đưa dòng này ra trước vòng lặp, chỉ còn 20.000 phép cộng để dựng mảng, kèm một phép trừ cho mỗi câu hỏi.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu ngày `d` thay đổi, các giá trị `prefix[k]` với `k >= d` trở nên lỗi thời. Các câu hỏi chứa ngày `d` vẫn trả về tổng cũ. Những khoảng nằm ngoài ngày đó vẫn cho kết quả đúng vì giá trị cũ hoặc vắng mặt ở cả hai vế, hoặc bị triệt tiêu khi trừ. Cần dựng lại mảng cộng dồn từ dữ liệu mới trước khi trả lời các truy vấn tiếp theo.

## 7. Độ phức tạp trước và sau khi sửa

- Trước khi sửa, `answer_all` mất O(q(n + 1)) thời gian vì mỗi câu hỏi dựng lại mảng trong O(n) rồi tính tổng trong O(1). Với `n >= 1`, có thể viết là O(nq). Nếu `q = 0`, hàm trả về ngay trong O(1).
- Sau khi sửa, `answer_all` mất O(n + q) thời gian. Hàm dựng mảng một lần trong O(n), sau đó xử lý mỗi câu hỏi trong O(1).

## 8. Bộ dữ liệu thử

Dùng cùng mảng doanh thu `[42, 38, 51, 60, 75, 80, 47, 39, 55, 63]` cho cả năm lần gọi `answer_all`.

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu, `[(1, 1)]` | 42 triệu đồng | `['Ngày 1 đến 1: 42 triệu đồng']` |
| Một ngày cuối, `[(10, 10)]` | 63 triệu đồng | `['Ngày 10 đến 10: 63 triệu đồng']` |
| Cả kỳ, `[(1, 10)]` | 42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550 triệu đồng | `['Ngày 1 đến 10: 550 triệu đồng']` |
| Hai ngày liền nhau, `[(4, 5)]` | 60 + 75 = 135 triệu đồng | `['Ngày 4 đến 5: 135 triệu đồng']` |
| Danh sách câu hỏi rỗng, `[]` | `[]` | `[]` |
