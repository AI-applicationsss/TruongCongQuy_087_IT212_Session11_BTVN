# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

- **Vì sao prompt cũ thất bại:**
	- Prompt “Tìm lỗi và sửa code giúp tôi” quá chung chung, nên AI không có đủ ngữ cảnh để phân biệt đâu là lỗi cú pháp và đâu là lỗi nghiệp vụ.
	- Trong bài này, lỗi thật nằm ở toán tử so sánh `>` thay vì `>=`, nhưng nếu không nêu rõ Business Rule thì AI dễ bỏ sót và chỉ tối ưu hình thức bằng cách rút gọn cấu trúc `if-else`.
	- Khi thiếu luật nghiệp vụ, AI thường suy đoán theo mẫu code phổ biến thay vì đối chiếu đúng yêu cầu của hệ thống, dẫn đến kết quả sửa sai trọng tâm.
	- Vì vậy, giao phó hoàn toàn cho AI mà không cung cấp Context nghiệp vụ sẽ làm tăng nguy cơ sửa code “đúng cú pháp nhưng sai logic”.

- **Prompt nâng cao đã thiết kế:**

```text
Đóng vai Senior Java Developer và Software Refactoring Specialist.
Nhiệm vụ: Phân tích đoạn code kiểm tra freeship của hệ thống TechShop, chỉ ra lỗi logic ẩn, và refactor lại hàm theo chuẩn Clean Code.
Ngữ cảnh: Tính năng freeship đang gây khiếu nại vì đơn hàng đúng 500.000 VNĐ vẫn bị tính phí.
Business Rule: Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) mới được freeship.
Ràng buộc:
- Đối chiếu trực tiếp Business Rule với điều kiện trong code.
- Chỉ ra rõ lỗi sai toán tử nếu có.
- Refactor toàn bộ hàm để loại bỏ if-else thừa, ưu tiên cách viết ngắn gọn, dễ đọc, nhưng không thay đổi hành vi đúng theo Business Rule.
- Không thêm chức năng ngoài phạm vi kiểm tra freeship.
Định dạng đầu ra:
- Phần 1: giải thích ngắn gọn lỗi logic đã phát hiện.
- Phần 2: trả về code Java đã refactor hoàn chỉnh.
- Chỉ xuất nội dung cần thiết, không thêm giải thích lan man.
```

- **Kết quả Refactor của AI:**

```java
public class FreeShipService {

		private static final long FREE_SHIP_THRESHOLD = 500_000L;

		/**
		 * @param order the order to evaluate
		 * @return true if the order total amount is at least 500,000 VND; otherwise false
		 */
		public boolean isEligibleForFreeShip(Order order) {
				if (order == null) {
						return false;
				}

				return order.getTotalAmount() >= FREE_SHIP_THRESHOLD;
		}
}
```

- **Kết luận ngắn:**
	- Prompt nâng cao hiệu quả hơn vì AI có thể đối chiếu trực tiếp Business Rule với điều kiện `>=` để phát hiện lỗi logic ẩn.
	- Cách refactor trên loại bỏ `if-else` thừa, giữ code ngắn gọn, rõ ràng và đúng chuẩn Clean Code.
