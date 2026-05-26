1. Lỗi tính cân nặng số lẻ

Code hiện tại:

weightFee = 50000 + (Math.floor(weightKg - 1) * 10000);

Sai ở Math.floor().

Theo đề bài:

Mỗi kg tiếp theo hoặc phân số của kg tính thêm 10.000 VND.

Nghĩa là nếu vượt quá 1kg, phần dư dù chỉ 0.1kg cũng phải làm tròn lên thành 1kg.

Ví dụ:

1.5kg

Đúng phải là:

1kg đầu = 50.000
0.5kg tiếp theo làm tròn lên = 10.000
Tổng = 60.000

Nhưng code hiện tại:

Math.floor(1.5 - 1) = Math.floor(0.5) = 0

Nên chỉ tính:

50.000

=> Sai, thiếu 10.000.

Phải sửa thành:

Math.ceil(weightKg - 1)
2. Logic khoảng cách tại ngưỡng biên

Code hiện tại:

if (distanceKm < 10) {
    distanceFee = 0;
} else if (distanceKm < 50) {
    distanceFee = distanceKm * 5000;
} else {
    distanceFee = distanceKm * 4000;
}

Theo nghiệp vụ:

Dưới 10km: không tính thêm phí
Từ 10km đến dưới 50km: 5.000/km
Từ 50km trở lên: 4.000/km

Với điều kiện trên:

9.9km  -> 0
10km   -> 10 * 5000
49km   -> 49 * 5000
50km   -> 50 * 4000

Về mặt ranh giới thì code đang đúng.

Tuy nhiên cần test kỹ các điểm biên 10km, 49km, 50km để đảm bảo không viết nhầm thành:

distanceKm <= 10
distanceKm <= 50