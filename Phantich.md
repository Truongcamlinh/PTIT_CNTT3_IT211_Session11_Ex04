Một dự án có thể đạt 90% Line Coverage nhưng vẫn còn nhiều bug logic vì Line Coverage chỉ đo dòng code đã được chạy, không đo xem logic đúng hay sai, cũng không đảm bảo mọi nhánh xử lý đã được kiểm thử.

Ví dụ, một test có thể gọi được method và chạy qua nhiều dòng code, nhưng chỉ chạy trường hợp thành công. Các trường hợp lỗi như đơn hàng không tồn tại, số lượng âm, giảm giá sai điều kiện, trạng thái đơn hàng không hợp lệ vẫn chưa được kiểm tra.

1. Line Coverage là gì?

Line Coverage đo tỷ lệ số dòng code được thực thi khi chạy test.

Ví dụ:

Có 100 dòng code.
Test chạy qua 90 dòng.
=> Line Coverage = 90%.

Nhưng Line Coverage không biết:

Điều kiện if đã test cả true và false chưa?
Exception có được test chưa?
Vòng lặp có test trường hợp rỗng chưa?
Switch-case đã đi qua đủ case chưa?
Logic tính toán có đúng nghiệp vụ không?

Vì vậy, Line Coverage cao không đồng nghĩa với test tốt.

2. Branch Coverage là gì?

Branch Coverage đo xem các nhánh logic đã được kiểm thử đủ chưa.

Các nhánh thường gặp:

if / else
switch / case
try / catch
for / while
toán tử 3 ngôi ? :
điều kiện &&, ||

Ví dụ:

if (orderTotal >= 1000000) {
    discount = 100000;
} else {
    discount = 0;
}

Ở đây có 2 nhánh:

Nhánh true: orderTotal >= 1000000
Nhánh false: orderTotal < 1000000

Muốn Branch Coverage tốt thì test phải kiểm tra cả 2 trường hợp.

3. Khác nhau giữa Line Coverage và Branch Coverage
Tiêu chí	Line Coverage	Branch Coverage
Đo cái gì?	Dòng code đã chạy	Nhánh logic đã chạy
Tập trung vào	Có chạy dòng đó không	Có kiểm tra đủ đường đi logic không
Phát hiện lỗi if/else	Yếu	Tốt hơn
Phát hiện lỗi case thiếu	Yếu	Tốt hơn
Có thể cao nhưng vẫn bug?	Có	Ít hơn
Phù hợp để đánh giá logic nghiệp vụ?	Chưa đủ	Quan trọng hơn
4. Vì sao Branch Coverage quan trọng hơn trong bài này?

Trong hệ thống Quản lý Đơn hàng, bug thường nằm ở các điều kiện nghiệp vụ:

Đơn hàng tồn tại hay không tồn tại?
Sản phẩm còn hàng hay hết hàng?
Mã giảm giá hợp lệ hay hết hạn?
Đơn hàng đã thanh toán hay chưa?
Đơn hàng có được hủy không?
Số lượng mua có vượt tồn kho không?

Những lỗi này thường nằm trong:

if
else
switch
try-catch

Nếu chỉ đo Line Coverage, team có thể tưởng rằng code đã được test nhiều. Nhưng thực tế test chỉ chạy qua các dòng ở happy path, chưa test đủ unhappy path.

Branch Coverage giúp phát hiện câu hỏi quan trọng hơn:

Mỗi điều kiện nghiệp vụ đã được test cả đúng và sai chưa?
5. Ví dụ 1 — Line Coverage cao nhưng bỏ sót nhánh lỗi
public class OrderService {

    public String cancelOrder(Order order) {
        if (order.isPaid()) {
            return "Cannot cancel paid order";
        }

        order.setStatus("CANCELLED");
        return "Order cancelled";
    }
}

Test hiện tại:

@Test
void cancelOrder_unpaidOrder_shouldCancelSuccessfully() {
    Order order = new Order(false);

    String result = orderService.cancelOrder(order);

    assertThat(result).isEqualTo("Order cancelled");
}

Test này chạy được các dòng:

if (order.isPaid())
order.setStatus("CANCELLED")
return "Order cancelled"

Line Coverage có thể khá cao.

Nhưng thiếu test cho nhánh:

if (order.isPaid()) {
    return "Cannot cancel paid order";
}

Tức là chưa kiểm tra trường hợp đơn hàng đã thanh toán.

Test cần bổ sung:

@Test
void cancelOrder_paidOrder_shouldNotCancel() {
    Order order = new Order(true);

    String result = orderService.cancelOrder(order);

    assertThat(result).isEqualTo("Cannot cancel paid order");
}

Branch Coverage sẽ phát hiện rằng nhánh order.isPaid() == true chưa được test.

6. Ví dụ 2 — Line Coverage cao nhưng bỏ sót điều kiện biên
public class DiscountService {

    public int calculateDiscount(int totalAmount) {
        if (totalAmount > 1000000) {
            return 100000;
        }

        return 0;
    }
}

Nghiệp vụ đúng là:

Đơn hàng từ 1.000.000 VND trở lên được giảm 100.000 VND.

Nhưng code đang viết sai:

totalAmount > 1000000

Đúng ra phải là:

totalAmount >= 1000000

Test hiện tại:

@Test
void calculateDiscount_largeOrder_shouldReturnDiscount() {
    int discount = discountService.calculateDiscount(1500000);

    assertThat(discount).isEqualTo(100000);
}

Test này vẫn pass.

Line Coverage cũng có thể cao vì method đã được gọi và nhánh giảm giá đã chạy.

Nhưng vẫn bỏ sót case biên:

totalAmount = 1.000.000

Test cần bổ sung:

@Test
void calculateDiscount_equalOneMillion_shouldReturnDiscount() {
    int discount = discountService.calculateDiscount(1000000);

    assertThat(discount).isEqualTo(100000);
}

Khi chạy test này, test sẽ fail và phát hiện lỗi logic.

Branch Coverage giúp nhắc team rằng cần kiểm tra cả:

totalAmount > 1000000
totalAmount <= 1000000

Nhưng để bắt lỗi biên tốt hơn, cần kết hợp thêm Boundary Value Testing.