# BÁO CÁO THIẾT KẾ THUẬT TOÁN TÍNH TOÁN KHUYẾN MÃI PHỨC TẠP
## BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

---

## 1. Giải thích tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính

Trong các hệ thống phần mềm tài chính, kế toán và thương mại điện tử (E-commerce), **thứ tự ưu tiên thực hiện các phép tính chiết khấu và thuế** là yếu tố cốt lõi quyết định tính sống còn của doanh nghiệp và tính hợp pháp của hóa đơn. Việc sai lệch thứ tự, dù chỉ một bước, sẽ dẫn đến những hệ lụy nghiêm trọng:

* **Rủi ro pháp lý và sai lệch nghĩa vụ Thuế:** Thuế giá trị gia tăng (VAT) theo luật định phải được tính trên số tiền thực tế mà khách hàng phải trả cho hàng hóa/dịch vụ sau khi đã trừ đi tất cả các khoản giảm giá, chiết khấu thương mại hợp pháp. Nếu tính thuế VAT trước rồi mới trừ giảm giá, doanh nghiệp sẽ vô tình khai khống số thuế phải nộp, gây thiệt hại cho khách hàng hoặc vi phạm pháp luật về quản lý thuế.
* **Thất thoát tài chính của doanh nghiệp (Margin Erosion):** Các khoản chiết khấu như Mã giảm giá (Coupon) hay Hạng thành viên (Loyalty) nếu áp dụng sai thứ tự hoặc tính chồng lấn trên tổng tiền gốc ban đầu (thay vì tính trên số tiền đã giảm giảm theo tầng lũy tiến) sẽ khiến mức giảm giá sâu hơn dự kiến, gây thâm hụt biên lợi nhuận của sản phẩm.
* **Tính nhất quán và minh bạch (Audit Trail):** Một thuật toán tài chính chuẩn mực phải có các bước rạch ròi, có khả năng kiểm toán ngược từ số tiền cuối cùng ra tiền gốc ban đầu. Việc thiết lập một quy trình tuần tự, chặt chẽ giúp hệ thống tránh được các lỗi làm tròn số khi áp dụng nhiều tầng giảm giá liên tiếp.

---

## 2. Nội dung Prompt CoT thiết kế mẫu (Áp dụng cấu trúc 5 thành phần)

> **[ROLE]** Bạn là một Senior Backend Developer kiêm Chuyên gia Phân tích Nghiệp vụ Tài chính (Financial Business Analyst) trong ngành Thương mại điện tử.
>
> **[CONTEXT]** Chúng tôi đang xây dựng mô-đun thanh toán cho nền tảng SpeedyCart. Hệ thống có nhiều tầng khuyến mãi đan xen bao gồm: Giảm giá trực tiếp trên sản phẩm, Mã giảm giá toàn đơn (Coupon), Chiết khấu hạng thành viên (Loyalty), Phí vận chuyển theo khoảng cách và Thuế VAT 10%. 
>
> **[TASK & CONSTRAINTS]** Đừng viết mã nguồn ngay lập tức. Hãy áp dụng kỹ thuật suy luận từng bước Chain-of-thought (CoT) để hoàn thành các yêu cầu nghiêm ngặt sau:
> 1. **(Phân tích quy trình):** Xác định và giải thích thứ tự logic đúng của các bước tính toán đơn hàng để đảm bảo tính hợp pháp về thuế và không gây thất thoát tài chính.
> 2. **(Công thức chi tiết):** Liệt kê công thức toán học rõ ràng cho từng bước.
> 3. **(Dry-run bằng tay):** Thực hiện chạy thử thuật toán bằng văn bản với dữ liệu cụ thể sau:
>    * Giỏ hàng: 2 sản phẩm A (Giá gốc 400,000 VND/SP, giảm giá trực tiếp 10%) và 1 sản phẩm B (Giá gốc 300,000 VND, không giảm giá).
>    * Mã Coupon nhập vào: Giảm 10% tổng đơn, tối đa 100,000 VND. Điều kiện áp dụng: Tổng tiền đơn hàng sau khi giảm giá sản phẩm phải đạt tối thiểu 500,000 VND.
>    * Khách hàng: Hạng Gold (Giảm 5% tính trên tổng tiền sau khi trừ coupon).
>    * Vận chuyển: Khoảng cách giao hàng là 12km. Phí mặc định dưới 10km là 30,000 VND, mỗi km tiếp theo cộng 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau chiết khấu thành viên và trước thuế lớn hơn 1,000,000 VND.
>    * Thuế VAT: 10% tính trên tổng tiền sau tất cả các chiết khấu (Trước khi cộng phí ship).
> 4. **(Implementation):** Từ các bước lập luận trên, sinh lớp Java `OrderCalculator` chứa phương thức `calculateTotal(Order order)`. Bắt buộc dùng kiểu dữ liệu `BigDecimal` với chế độ làm tròn `RoundingMode.HALF_UP` cho tất cả các phép tính tài chính.
>
> **[OUTPUT FORMAT]** Cấu trúc câu trả lời thành 4 phần rõ ràng tương ứng với các nhiệm vụ trên. Chú thích mã nguồn đầy đủ bằng tiếng Việt.

---

## 3. Minh chứng chạy thực tế (Toàn bộ phản hồi của AI)

### 3.1. Phân tích thứ tự logic và Công thức tính toán

Để đảm bảo tính chính xác và tuân thủ đúng luật thuế, quy trình tính toán giá trị đơn hàng trên SpeedyCart bắt buộc phải tuân theo thứ tự phân tầng từ gốc đến ngọn như sau:

* **Bước 1: Tính Tổng tiền gốc ban đầu (Gross Subtotal)**
  * *Ý nghĩa:* Thu thập giá niêm yết ban đầu của toàn bộ mặt hàng trong giỏ.
  * *Công thức:* $Tổng\_Tiền\_Gốc = \sum (Giá\_Gốc_{i} \times Số\_Lượng_{i})$
* **Bước 2: Áp dụng Giảm giá trực tiếp trên từng Sản phẩm (Product Discount)**
  * *Ý nghĩa:* Giá trị sản phẩm phải được giảm ngay tại tầng giỏ hàng trước khi tính toán các chương trình khuyến mãi ở cấp độ toàn đơn hàng.
  * *Công thức:* $Tổng\_Sau\_Giảm\_SP = \sum [(Giá\_Gốc_{i} - Mức\_Giảm\_SP_{i}) \times Số\_Lượng_{i}]$
* **Bước 3: Áp dụng Mã giảm giá toàn đơn (Coupon Code)**
  * *Ý nghĩa:* Coupon chỉ được kích hoạt nếu giá trị đơn hàng thực tế sau khi giảm giá sản phẩm đạt ngưỡng tối thiểu theo quy định của Coupon đó.
  * *Công thức:* Nếu $Tổng\_Sau\_Giảm\_SP \ge Ngưỡng\_Tối\_Thiểu$:
    * $Mức\_Giảm\_Coupon = \min(Tổng\_Sau\_Giảm\_SP \times Tỷ\_Lệ\_Coupon, Mức\_Tối\_Đa)$
    * $Tổng\_Sau\_Coupon = Tổng\_Sau\_Giảm\_SP - Mức\_Giảm\_Coupon$
* **Bước 4: Áp dụng Chiết khấu thành viên (Loyalty Discount)**
  * *Ý nghĩa:* Ưu đãi thành viên tri ân dựa trên số tiền người dùng thực tế phải trả sau khi đã hưởng các ưu đãi chung của hệ thống (Coupon).
  * *Công thức:* $Mức\_Giảm\_Loyalty = Tổng\_Sau\_Coupon \times Tỷ\_Lệ\_Hạng\_Thành\_Viên$
    * $Tổng\_Sau\_Chiết\_Khấu = Tổng\_Sau\_Coupon - Mức\_Giảm\_Loyalty$
* **Bước 5: Tính Phí vận chuyển (Shipping Fee) và Xét duyệt Miễn phí (Free Ship)**
  * *Ý nghĩa:* Phí vận chuyển là dịch vụ giá trị gia tăng ngoại vi. Việc xét duyệt Free ship phải dựa trên số tiền ròng của hàng hóa sau khi trừ sạch chiết khấu và trước khi cộng thuế.
  * *Công thức Khoảng cách:* Nếu $Khoảng\_Cách \le 10km \Rightarrow Phí\_Gốc = 30,000$ VND. Nếu $Khoảng\_Cách > 10km \Rightarrow Phí\_Gốc = 30,000 + (Khoảng\_Cách - 10) \times 5,000$ VND.
  * *Điều kiện Free Ship:* Nếu $Tổng\_Sau\_Chiết\_Khấu > 1,000,000$ VND $\Rightarrow Phí\_Ship = 0$ VND. Ngược lại $\Rightarrow Phí\_Ship = Phí\_Gốc$.
* **Bước 6: Tính thuế VAT và Tổng số tiền cuối cùng phải thanh toán (Grand Total)**
  * *Ý nghĩa:* Thuế VAT 10% tính trên giá trị ròng của hàng hóa sau giảm giá, sau đó cộng thêm phí ship để ra tổng tiền thanh toán cuối cùng.
  * *Công thức:* $Thuế\_VAT = Tổng\_Sau\_Chiết\_Khấu \times 10\%$
    * $Tổng\_Thanh\_Toán = Tổng\_Sau\_Chiết\_Khấu + Thuế\_VAT + Phí\_Ship$

---

### 3.2. Quy trình chạy thử bằng tay (Dry-run)

**Thông tin đầu vào của Ca kiểm thử (Test case):**
* Giỏ hàng: 2 Sản phẩm A (400,000 VND, giảm 10%) + 1 Sản phẩm B (300,000 VND, không giảm).
* Coupon: Giảm 10%, tối đa 100,000 VND, đơn tối thiểu 500,000 VND.
* Khách hàng: Hạng Gold (Giảm 5%).
* Vận chuyển: Khoảng cách 12km.

**Thực thi từng bước tính toán:**

* **Bước 1: Tổng tiền gốc ban đầu**
  * Tiền sản phẩm A = $400,000 \times 2 = 800,000$ VND
  * Tiền sản phẩm B = $300,000 \times 1 = 300,000$ VND
  * $\Rightarrow Tổng\_Tiền\_Gốc = 800,000 + 300,000 = 1,100,000$ VND
* **Bước 2: Tổng sau khi áp dụng giảm giá trực tiếp trên sản phẩm**
  * Sản phẩm A giảm 10%: Giá mới = $400,000 \times (1 - 0.10) = 360,000$ VND $\Rightarrow$ Tổng tiền 2 SP A = $360,000 \times 2 = 720,000$ VND
  * Sản phẩm B giảm 0%: Tổng tiền SP B = 300,000 VND
  * $\Rightarrow Tổng\_Sau\_Giảm\_SP = 720,000 + 300,000 = 1,020,000$ VND
* **Bước 3: Áp dụng Mã giảm giá (Coupon)**
  * Kiểm tra điều kiện đơn tối thiểu: $1,020,000 \ge 500,000$ VND $\Rightarrow$ **Hợp lệ để áp dụng Coupon**.
  * Tính số tiền giảm theo tỷ lệ: $1,020,000 \times 10\% = 102,000$ VND.
  * So sánh với mức tối đa (100,000 VND): Do $102,000 > 100,000$ $\Rightarrow$ **Mức giảm coupon bị chặn ở 100,000 VND**.
  * $\Rightarrow Tổng\_Sau\_Coupon = 1,020,000 - 100,000 = 920,000$ VND
* **Bước 4: Áp dụng Chiết khấu thành viên Gold (Giảm 5%)**
  * Mức giảm hạng Gold = $920,000 \times 5\% = 46,000$ VND.
  * $\Rightarrow Tổng\_Sau\_Chiết\_Khấu = 920,000 - 46,000 = 874,000$ VND
* **Bước 5: Tính Phí vận chuyển (Shipping Fee)**
  * Khoảng cách = 12km (Vượt quá 10km là 2km).
  * Phí gốc tính toán = $30,000 + (12 - 10) \times 5,000 = 30,000 + 10,000 = 40,000$ VND.
  * Xét điều kiện Free Ship: Tổng đơn sau chiết khấu hàng hóa là $874,000$ VND. Do $874,000 \le 1,000,000$ VND $\Rightarrow$ **Không được miễn phí vận chuyển**.
  * $\Rightarrow Phí\_Ship = 40,000$ VND
* **Bước 6: Tính Thuế VAT và Tổng tiền cuối cùng (Grand Total)**
  * Thuế VAT (10%) = $874,000 \times 10\% = 87,400$ VND.
  * Tổng tiền cuối cùng = $Tổng\_Sau\_Chiết\_Khấu + Thuế\_VAT + Phí\_Ship$
  * $\Rightarrow Grand\_Total = 874,000 + 87,400 + 40,000 = \mathbf{1,001,400}$ VND

---

### 3.3. Mã nguồn triển khai cấu trúc lõi (Java - OrderCalculator)

Dưới đây là mã nguồn Java Enterprise sử dụng `BigDecimal` để triệt tiêu hoàn toàn lỗi làm tròn số thực, đảm bảo tính toán chính xác tuyệt đối cho SpeedyCart:

```java
package com.speedycart.checkout;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10"); // Thuế VAT 10%
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000"); // Phí ship dưới 10km
    private static final BigDecimal EXTRA_SHIPPING_FEE_PER_KM = new BigDecimal("5000"); // Phí thêm mỗi km
    private static final BigDecimal FREE_SHIP_THRESHOLD = new BigDecimal("1000000"); // Ngưỡng miễn phí vận chuyển

    public TransactionResult calculateTotal(Order order) {
        // --- BƯỚC 1 & 2: TÍNH TỔNG TIỀN SAU GIẢM GIÁ TRỰC TIẾP TRÊN SẢN PHẨM ---
        BigDecimal totalAfterProductDiscount = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            BigDecimal originalPrice = item.getOriginalPrice();
            BigDecimal productDiscountRate = item.getProductDiscountRate(); // Ví dụ: 0.10 cho 10%
            
            // Giá sau khi giảm trực tiếp của 1 sản phẩm
            BigDecimal discountedPrice = originalPrice.subtract(originalPrice.multiply(productDiscountRate));
            // Tổng tiền của nhóm sản phẩm này theo số lượng
            BigDecimal itemTotal = discountedPrice.multiply(BigDecimal.valueOf(item.getQuantity()));
            
            totalAfterProductDiscount = totalAfterProductDiscount.add(itemTotal);
        }

        // --- BƯỚC 3: ÁP DỤNG MÃ GIẢM GIÁ (COUPON CODE) ---
        BigDecimal couponDiscount = BigDecimal.ZERO;
        Coupon coupon = order.getCoupon();
        
        if (coupon != null) {
            // Kiểm tra điều kiện đơn hàng tối thiểu để áp dụng coupon
            if (totalAfterProductDiscount.compareTo(coupon.getMinOrderThreshold()) >= 0) {
                // Số tiền giảm theo tỷ lệ của coupon
                BigDecimal calculatedCouponDiscount = totalAfterProductDiscount.multiply(coupon.getDiscountRate());
                // Chặn mức giảm tối đa nếu vượt ngưỡng quy định của coupon
                couponDiscount = calculatedCouponDiscount.min(coupon.getMaxDiscountLimit());
            }
        }
        BigDecimal totalAfterCoupon = totalAfterProductDiscount.subtract(couponDiscount);

        // --- BƯỚC 4: ÁP DỤNG CHIẾT KHẤU THÀNH VIÊN (LOYALTY DISCOUNT) ---
        BigDecimal loyaltyDiscountRate = order.getCustomerLoyaltyRate(); // Ví dụ: Gold = 0.05, Platinum = 0.10
        BigDecimal loyaltyDiscount = totalAfterCoupon.multiply(loyaltyDiscountRate);
        
        // Tổng tiền ròng của phần hàng hóa sau khi đã trừ sạch tất cả các chiết khấu
        BigDecimal netProductTotal = totalAfterCoupon.subtract(loyaltyDiscount);

        // --- BƯỚC 5: TÍNH PHÍ VẬN CHUYỂN (SHIPPING FEE) ---
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (netProductTotal.compareTo(FREE_SHIP_THRESHOLD) <= 0) {
            double distance = order.getShippingDistanceKm();
            if (distance <= 10.0) {
                shippingFee = BASE_SHIPPING_FEE;
            } else {
                double extraKm = Math.ceil(distance - 10.0);
                BigDecimal extraFee = EXTRA_SHIPPING_FEE_PER_KM.multiply(BigDecimal.valueOf(extraKm));
                shippingFee = BASE_SHIPPING_FEE.add(extraFee);
            }
        }

        // --- BƯỚC 6: TÍNH THUẾ VAT VÀ TỔNG TIỀN THANH TOÁN CUỐI CÙNG ---
        BigDecimal vatTax = netProductTotal.multiply(VAT_RATE);
        BigDecimal grandTotal = netProductTotal.add(vatTax).add(shippingFee);

        // Đóng gói kết quả và làm tròn số về hàng đơn vị VND theo nguyên tắc HALF_UP chuẩn kế toán
        return TransactionResult.builder()
                .totalAfterProductDiscount(totalAfterProductDiscount.setScale(0, RoundingMode.HALF_UP))
                .couponDiscountAmount(couponDiscount.setScale(0, RoundingMode.HALF_UP))
                .loyaltyDiscountAmount(loyaltyDiscount.setScale(0, RoundingMode.HALF_UP))
                .netProductTotal(netProductTotal.setScale(0, RoundingMode.HALF_UP))
                .shippingFee(shippingFee.setScale(0, RoundingMode.HALF_UP))
                .vatTaxAmount(vatTax.setScale(0, RoundingMode.HALF_UP))
                .grandTotal(grandTotal.setScale(0, RoundingMode.HALF_UP))
                .build();
    }
}

// --- CÁC ĐỐI TƯỢNG DỮ LIỆU ĐI KÈM (DTOs / ENTITIES MOCKUP) ---

class Order {
    private List<OrderItem> items;
    private Coupon coupon;
    private BigDecimal customerLoyaltyRate;
    private double shippingDistanceKm;

    public List<OrderItem> getItems() { return items; }
    public Coupon getCoupon() { return coupon; }
    public BigDecimal getCustomerLoyaltyRate() { return customerLoyaltyRate; }
    public double getShippingDistanceKm() { return shippingDistanceKm; }
}

class OrderItem {
    private BigDecimal originalPrice;
    private BigDecimal productDiscountRate;
    private int quantity;

    public BigDecimal getOriginalPrice() { return originalPrice; }
    public BigDecimal getProductDiscountRate() { return productDiscountRate; }
    public int getQuantity() { return quantity; }
}

class Coupon {
    private BigDecimal minOrderThreshold; // Ngưỡng tối thiểu của đơn hàng
    private BigDecimal discountRate;       // Tỷ lệ giảm (0.10)
    private BigDecimal maxDiscountLimit;   // Mức giảm tối đa (100000)

    public BigDecimal getMinOrderThreshold() { return minOrderThreshold; }
    public BigDecimal getDiscountRate() { return discountRate; }
    public BigDecimal getMaxDiscountLimit() { return maxDiscountLimit; }
}

class TransactionResult {
    private BigDecimal totalAfterProductDiscount;
    private BigDecimal couponDiscountAmount;
    private BigDecimal loyaltyDiscountAmount;
    private BigDecimal netProductTotal;
    private BigDecimal shippingFee;
    private BigDecimal vatTaxAmount;
    private BigDecimal grandTotal;

    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private TransactionResult result = new TransactionResult();
        public Builder totalAfterProductDiscount(BigDecimal val) { result.totalAfterProductDiscount = val; return this; }
        public Builder couponDiscountAmount(BigDecimal val) { result.couponDiscountAmount = val; return this; }
        public Builder loyaltyDiscountAmount(BigDecimal val) { result.loyaltyDiscountAmount = val; return this; }
        public Builder netProductTotal(BigDecimal val) { result.netProductTotal = val; return this; }
        public Builder shippingFee(BigDecimal val) { result.shippingFee = val; return this; }
        public Builder vatTaxAmount(BigDecimal val) { result.vatTaxAmount = val; return this; }
        public Builder grandTotal(BigDecimal val) { result.grandTotal = val; return this; }
        public TransactionResult build() { return result; }
    }
}