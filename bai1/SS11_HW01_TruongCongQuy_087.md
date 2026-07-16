# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

- **Phương án được chọn: Phương án B**

- **Lý do lựa chọn theo cấu trúc 5 thành phần của Prompt:**
	- **Vai trò:** Prompt chỉ rõ AI phải đóng vai **Senior Java Developer**, giúp định hướng mức độ chuyên môn, cách đặt tên, cách xử lý ngoại lệ và phong cách viết code theo chuẩn dự án.
	- **Nhiệm vụ:** Nhiệm vụ được xác định rất cụ thể là viết class **PaymentValidator** để kiểm tra tính hợp lệ của thẻ tín dụng bằng thuật toán **Luhn**. Điều này giúp AI không lan man sang chức năng khác.
	- **Ngữ cảnh:** Prompt nêu rõ bối cảnh **hệ thống E-commerce** và mục đích **validate trước khi gửi API thanh toán**. Nhờ đó AI hiểu code này thuộc lớp kiểm tra đầu vào cho nghiệp vụ thanh toán, không phải chức năng lưu trữ hay xử lý giao dịch.
	- **Ràng buộc:** Prompt đặt ra các giới hạn rõ ràng: dùng **Java 17**, áp dụng **thuật toán Luhn**, và ném **IllegalArgumentException** khi thẻ rỗng hoặc chứa chữ cái. Đây là phần quan trọng nhất để giảm sai lệch và buộc AI tạo ra code đúng yêu cầu kỹ thuật.
	- **Định dạng đầu ra:** Prompt yêu cầu **chỉ trả về mã nguồn Java trong một code block, không giải thích**. Quy định này giúp đầu ra sạch, dễ dùng trực tiếp trong dự án và tránh phần mô tả thừa làm nhiễu kết quả.

- **Kết luận về hiệu quả:**
	- Phương án B cân bằng tốt giữa **vai trò, nhiệm vụ, ngữ cảnh, ràng buộc và định dạng**.
	- Cấu trúc này giúp AI hiểu chính xác vấn đề cần giải quyết, giảm nguy cơ sinh code thiếu yêu cầu, sai chuẩn hoặc lẫn sang nội dung ngoài phạm vi.
	- Đây là lựa chọn tối ưu nhất vì phù hợp với môi trường dự án thật, nơi code phải đúng chức năng, đúng công nghệ và đúng quy ước đầu ra.

- **Phân tích phương án A - bị loại:**
	- Prompt quá ngắn và thiếu bối cảnh, nên AI chỉ hiểu ở mức “viết class kiểm tra Luhn” mà không biết cần tuân theo chuẩn nào của dự án.
	- Không có ràng buộc về phiên bản Java, cách xử lý lỗi, định dạng đầu ra hay quy ước nghiệp vụ.
	- Rủi ro hallucination cao hơn vì AI có thể tự suy đoán cách viết theo thói quen, dẫn đến code không đồng nhất với chuẩn TechShop.
	- Cụm “Code ngắn gọn thôi nhé” còn có thể khiến AI lược bỏ kiểm tra đầu vào hoặc xử lý ngoại lệ cần thiết, làm giảm chất lượng và độ an toàn.

- **Phân tích phương án C - bị loại:**
	- Prompt bị lệch mục tiêu vì ngoài yêu cầu viết code kiểm tra thẻ tín dụng còn đòi sinh thêm **SQL database**, hướng dẫn cài đặt database và kết nối **JDBC**.
	- Điều này làm nhiệm vụ bị phình to, không còn tập trung vào class **PaymentValidator** như đề bài yêu cầu.
	- Nguy cơ hallucination rất cao vì AI có thể sinh ra nhiều nội dung không liên quan, thậm chí thiết kế lưu trữ dữ liệu thẻ theo hướng không an toàn.
	- Với dữ liệu thẻ tín dụng, việc yêu cầu lưu vào database còn làm phát sinh rủi ro bảo mật và sai lệch ngữ cảnh nghiệp vụ.

- **Tóm tắt cuối cùng:**
	- **Chọn Phương án B** vì đây là prompt có cấu trúc rõ ràng nhất, đủ ngữ cảnh và đủ ràng buộc để AI sinh ra mã nguồn đúng yêu cầu, hạn chế tối đa sai lệch và ảo tưởng.
