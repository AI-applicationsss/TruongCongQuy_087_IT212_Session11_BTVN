# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

- **Phân tích lỗ hổng của prompt thô sơ hiện tại:**
  - Prompt cũ quá ngắn, chỉ yêu cầu “giải thích hàm này làm gì và thêm comment”, nên AI không biết cần bám vào vai trò nào và mức độ giải thích ra sao.
  - Không có ngữ cảnh nghiệp vụ, trong khi các biến `a`, `b`, `c` lại mang ý nghĩa domain-specific. Vì vậy AI dễ diễn giải sai hoặc bỏ qua các quy ước kinh doanh của dự án.
  - Không nêu ràng buộc bắt buộc như map biến `b=1` là Silver, `b=2` là Gold, `c` là voucher freeship, nên kết quả dễ chung chung và không khớp thực tế.
  - Không yêu cầu chuẩn đầu ra cụ thể, nên AI có thể trả lời bằng đoạn mô tả dài nhưng thiếu Javadoc chuẩn, thiếu comment inline, hoặc đổi luôn cấu trúc code không cần thiết.
  - Đây là kiểu prompt thiếu đủ 5 thành phần nên dễ gây hallucination và làm cho đội ngũ hiểu sai logic cũ.

- **Prompt tối ưu mới:**

```text
Đóng vai Senior Java Developer kiêm technical writer.
Nhiệm vụ: Phân tích đoạn code Java cũ, giải thích rõ logic nghiệp vụ, và bổ sung Javadoc cùng comment inline để đội ngũ bảo trì dễ hiểu.
Ngữ cảnh: Đây là hàm tính chiết khấu cho một hệ thống bán hàng. Code cũ dùng biến tên ngắn, khó hiểu, và team cần map lại ý nghĩa nghiệp vụ để tránh regression bug khi chỉnh sửa.
Ràng buộc:
- Giữ nguyên logic hiện tại, không tự ý tối ưu hay thay đổi thuật toán.
- Phải map rõ các biến nghiệp vụ: b=1 là Silver, b=2 là Gold, c là voucher freeship.
- Giải thích ngắn gọn ý nghĩa từng nhánh rẽ và từng giá trị quan trọng.
- Sinh Javadoc chuẩn cho hàm và comment inline cho các dòng xử lý phức tạp.
- Không được bịa thêm chức năng không có trong code.
Định dạng đầu ra:
- Phần 1: tóm tắt logic nghiệp vụ bằng bullet points.
- Phần 2: trả về toàn bộ code Java đã được thêm Javadoc và comment inline.
- Chỉ trả về nội dung cần thiết, không thêm lời chào hay giải thích ngoài yêu cầu.
```

- **Kết quả AI sinh ra khi chạy thử prompt trên:**

```java
/**
 * Calculates the discount amount for a customer order based on membership level
 * and voucher type.
 *
 * <p>Business mapping used by this legacy implementation:</p>
 * <ul>
 *   <li>b = 1: Silver membership</li>
 *   <li>b = 2: Gold membership</li>
 *   <li>c: freeship voucher flag/value</li>
 * </ul>
 *
 * <p>The method keeps the original business rules and does not change the legacy logic.</p>
 */
public class DiscountCalculator {

	/**
	 * Returns the discount amount for a given order.
	 *
	 * @param a order amount or base price
	 * @param b membership level, where 1 means Silver and 2 means Gold
	 * @param c freeship voucher information used by the legacy logic
	 * @return calculated discount amount
	 */
	public int cD(int a, int b, int c) {
		int discount = 0;

		// Silver members get a small percentage discount.
		if (b == 1) {
			discount += (int) (a * 0.05);
		}

		// Gold members get a higher percentage discount.
		if (b == 2) {
			discount += (int) (a * 0.1);
		}

		// Voucher freeship is represented by c in the legacy code.
		if (c == 1) {
			discount += 30000;
		}

		// Keep the discount non-negative and return the final value.
		return Math.max(discount, 0);
	}
}
```

- **Kết luận ngắn:**
  - Prompt mới hiệu quả hơn vì có đủ Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng.
  - Việc map rõ `b` và `c` giúp AI bám đúng nghiệp vụ cũ, hạn chế diễn giải sai và sinh comment “chung chung” như prompt ban đầu.
