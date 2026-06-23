Prompt mới do bạn thiết kế
"Đoạn code Java tính thuế VAT (10%) dưới đây không có lỗi cú pháp nhưng đang thiếu logic kiểm tra điều kiện biên. Cụ thể, hàm sẽ trả về giá trị sai (hoặc số âm) nếu giá trị hóa đơn đầu vào (amount) nhỏ hơn hoặc bằng 0. Hãy sửa lại đoạn code này bằng cách thêm logic kiểm tra amount <= 0 và ném ra ngoại lệ (Exception) phù hợp để chặn lỗi này nhé:

Java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```**"**

---

### Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra điều kiện biên: ném ngoại lệ nếu hóa đơn <= 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
        }
        return amount * 0.1;
    }
}
