### BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

**1. Nội dung Prompt sau khi tối ưu:**

> "Hãy viết một class `VNPayPaymentService` bằng Java để xử lý tác vụ thanh toán trực tuyến. Ràng buộc bảo mật là ưu tiên hàng đầu: Tuyệt đối KHÔNG được hardcode API Key (khóa bí mật) vào trong mã nguồn. Thay vào đó, hãy sử dụng cơ chế biến môi trường (Environment Variable) để nạp khóa thông qua `System.getenv("VNPAY_HASH_SECRET")`. Đồng thời, bổ sung logic kiểm tra ngay khi khởi tạo: nếu phát hiện biến môi trường này bị thiếu (null hoặc rỗng) thì phải ném ra ngoại lệ `IllegalStateException` cùng thông báo rõ ràng nhằm ngăn chặn hệ thống vận hành với khóa trắng."

**2. Đoạn mã nguồn Java an toàn do AI sinh ra:**

```java
public class VNPayPaymentService {

    // Khóa bí mật được lưu trữ nội bộ ở cấp độ đối tượng và không gắn cứng (hardcode)
    private final String hashSecret;
    private static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    public VNPayPaymentService() {
        // Lấy API Key từ biến môi trường hệ thống một cách an toàn
        this.hashSecret = System.getenv("VNPAY_HASH_SECRET");

        // Kiểm tra tính hợp lệ của khóa bí mật tránh rủi ro thiếu thông số
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            throw new IllegalStateException(
                "LỖI BẢO MẬT NGHIÊM TRỌNG: Thiếu biến môi trường 'VNPAY_HASH_SECRET'. " +
                "Vui lòng thiết lập biến môi trường này trước khi khởi động ứng dụng!"
            );
        }
    }

    public String generatePaymentUrl(double amount, String txRef) {
        // ... Logic tạo URL VNPay bảo mật tích hợp mã băm (Hash) với khóa this.hashSecret
        // Đây chỉ là một ví dụ tóm tắt của quá trình tạo link thanh toán.
        return VNP_URL + "?vnp_Amount=" + (amount * 100) + "&vnp_TxnRef=" + txRef;
    }
}
```
