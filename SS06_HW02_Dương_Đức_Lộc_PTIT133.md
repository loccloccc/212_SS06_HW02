## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính

Trong các hệ thống thương mại điện tử, ERP, POS hoặc phần mềm kế toán, **thứ tự áp dụng khuyến mãi, chiết khấu, thuế và phí vận chuyển** là yếu tố cực kỳ quan trọng.

Nếu thực hiện sai thứ tự:

* Khách hàng có thể được giảm giá nhiều hơn quy định.
* Doanh nghiệp bị thất thoát doanh thu.
* Thuế VAT bị tính sai dẫn đến sai lệch báo cáo tài chính.
* Phát sinh tranh chấp với khách hàng.
* Kết quả giữa các hệ thống (Website, Mobile App, Kế toán) không đồng nhất.

Ví dụ:

```text
VAT trước giảm giá:
1.000.000 × 10% = 100.000

VAT sau giảm giá:
(1.000.000 - 100.000) × 10% = 90.000
```

Sai lệch:

```text
100.000 - 90.000 = 10.000 VND
```

Với hàng triệu đơn hàng mỗi tháng, sai lệch này có thể gây thiệt hại rất lớn.

Do đó cần áp dụng kỹ thuật **Chain-of-Thought (CoT)** để AI suy luận từng bước theo đúng thứ tự nghiệp vụ trước khi sinh thuật toán và mã nguồn.

---

## 2. Prompt CoT được thiết kế

# ROLE

Bạn là Senior Solution Architect và Financial Software Expert với hơn 15 năm kinh nghiệm xây dựng hệ thống thanh toán, thương mại điện tử và kế toán tài chính bằng Java Spring Boot.

# CONTEXT

Hệ thống SpeedyCart cần xây dựng thuật toán tính tiền cuối cùng của đơn hàng.

Các quy tắc nghiệp vụ:

1. Tính tổng tiền gốc của các sản phẩm.
2. Áp dụng Product Discount.
3. Áp dụng Coupon Discount.
4. Áp dụng Loyalty Discount.
5. Tính Shipping Fee.
6. Tính VAT.
7. Tính Final Total.

Lưu ý:

* Thứ tự thực hiện ảnh hưởng trực tiếp đến kết quả.
* Không được bỏ qua bất kỳ bước nào.
* Phải giải thích lý do nghiệp vụ của từng bước.

# CHAIN OF THOUGHT REQUIREMENT

Hãy suy luận từng bước rõ ràng theo trình tự sau:

Bước 1:
Xác định tất cả biến đầu vào.

Bước 2:
Phân tích phụ thuộc giữa các quy tắc.

Bước 3:
Xác định thứ tự thực hiện đúng.

Bước 4:
Giải thích vì sao không thể đổi vị trí các bước.

Bước 5:
Viết công thức toán học cho từng bước.

Bước 6:
Thực hiện Dry-run chi tiết bằng văn bản.

Bước 7:
Tổng hợp thành thuật toán hoàn chỉnh.

Bước 8:
Sinh mã Java.

# BUSINESS RULES

## Product Discount

Áp dụng trước tiên cho từng sản phẩm.

## Coupon

* Giảm 10% tổng đơn hàng.
* Tối đa 100.000 VND.
* Chỉ áp dụng nếu giá trị đơn hàng sau Product Discount >= 500.000 VND.

## Loyalty Discount

* Gold giảm 5%
* Platinum giảm 10%

Tính trên số tiền sau Coupon.

## VAT

10%

Tính trên tổng tiền sau tất cả giảm giá.

## Shipping

* Dưới hoặc bằng 10km: 30.000 VND
* Mỗi km vượt quá 10km: cộng 5.000 VND

Ví dụ:

12km

= 30.000 + (2 × 5.000)

= 40.000

Miễn phí vận chuyển nếu:

Tổng tiền sau giảm giá và trước VAT > 1.000.000 VND

# DRY RUN TEST CASE

Giỏ hàng:

* Product A:

  * Giá gốc: 400.000
  * Số lượng: 2
  * Product Discount: 10%

* Product B:

  * Giá gốc: 300.000
  * Số lượng: 1
  * Product Discount: 0%

Coupon:

* Giảm cố định 50.000
* Điều kiện tối thiểu đơn hàng 500.000

Customer:

* Gold Member

Shipping Distance:

* 12 km

# IMPLEMENTATION

Sinh class Java:

OrderCalculator

Yêu cầu:

* Method:
  calculateTotal(Order order)

* Dùng BigDecimal.

* Không dùng double.

* Có comment giải thích.

* Tuân thủ Java 17.

* Code production-ready.

# OUTPUT FORMAT

1. Phân tích nghiệp vụ
2. Thứ tự thực hiện
3. Công thức
4. Dry-run
5. Thuật toán
6. Java Code
7. Kết luận

---

# 3. Minh chứng chạy thực tế (Ví dụ phản hồi AI)

## Phân tích nghiệp vụ

### Bước 1 - Tổng tiền gốc

Product A:

```text
400.000 × 2 = 800.000
```

Product B:

```text
300.000 × 1 = 300.000
```

Tổng tiền gốc:

```text
800.000 + 300.000
= 1.100.000
```

---

### Bước 2 - Product Discount

Product A giảm 10%

```text
800.000 × 10%
= 80.000
```

Giá sau giảm:

```text
800.000 - 80.000
= 720.000
```

Product B:

```text
300.000
```

Tổng sau Product Discount:

```text
720.000 + 300.000
= 1.020.000
```

---

### Bước 3 - Coupon Discount

Điều kiện:

```text
1.020.000 >= 500.000
```

Đạt điều kiện.

Coupon:

```text
50.000
```

Sau Coupon:

```text
1.020.000 - 50.000
= 970.000
```

---

### Bước 4 - Loyalty Discount

Khách hàng Gold:

```text
970.000 × 5%
= 48.500
```

Sau Loyalty:

```text
970.000 - 48.500
= 921.500
```

---

### Bước 5 - Shipping Fee

Khoảng cách:

```text
12 km
```

Công thức:

```text
30.000 + (12 - 10) × 5.000
```

```text
30.000 + 10.000
= 40.000
```

Kiểm tra miễn phí ship:

```text
921.500 < 1.000.000
```

Không được miễn phí.

---

### Bước 6 - VAT

VAT tính trên:

```text
921.500
```

VAT:

```text
921.500 × 10%
= 92.150
```

---

### Bước 7 - Tổng tiền cuối cùng

```text
921.500
+ 92.150
+ 40.000
```

```text
= 1.053.650 VND
```

---

# Kết quả cuối cùng

```text
FINAL TOTAL = 1.053.650 VND
```

---

## Thuật toán tổng quát

```text
1. Tính tổng tiền gốc.
2. Trừ Product Discount.
3. Kiểm tra điều kiện Coupon.
4. Trừ Coupon.
5. Trừ Loyalty Discount.
6. Tính Shipping.
7. Tính VAT.
8. Tổng tiền cuối cùng.
```

---

## Java Class OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_RATE =
            new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                calculateSubtotalAfterProductDiscount(order);

        // Coupon
        if (subtotal.compareTo(
                new BigDecimal("500000")) >= 0) {

            subtotal =
                    subtotal.subtract(
                            order.getCouponAmount());
        }

        // Loyalty
        if ("GOLD".equals(order.getMemberLevel())) {

            subtotal =
                    subtotal.subtract(
                            subtotal.multiply(GOLD_RATE));

        } else if ("PLATINUM"
                .equals(order.getMemberLevel())) {

            subtotal =
                    subtotal.subtract(
                            subtotal.multiply(
                                    PLATINUM_RATE));
        }

        BigDecimal shipping =
                calculateShipping(
                        subtotal,
                        order.getDistanceKm());

        BigDecimal vat =
                subtotal.multiply(VAT_RATE);

        return subtotal
                .add(vat)
                .add(shipping)
                .setScale(
                        0,
                        RoundingMode.HALF_UP);
    }

    private BigDecimal calculateSubtotalAfterProductDiscount(
            Order order) {

        BigDecimal total = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {

            BigDecimal itemTotal =
                    item.getPrice()
                            .multiply(
                                    BigDecimal.valueOf(
                                            item.getQuantity()));

            BigDecimal discount =
                    itemTotal.multiply(
                            item.getDiscountRate());

            total =
                    total.add(
                            itemTotal.subtract(discount));
        }

        return total;
    }

    private BigDecimal calculateShipping(
            BigDecimal subtotal,
            int distanceKm) {

        if (subtotal.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        BigDecimal shipping =
                new BigDecimal("30000");

        if (distanceKm > 10) {

            shipping =
                    shipping.add(
                            BigDecimal.valueOf(
                                    distanceKm - 10)
                                    .multiply(
                                            new BigDecimal("5000")));
        }

        return shipping;
    }
}
```

