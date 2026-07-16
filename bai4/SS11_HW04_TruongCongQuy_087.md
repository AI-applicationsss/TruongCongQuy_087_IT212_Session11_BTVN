# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

- **Mega-Prompt duy nhất đã sử dụng:**

```text
Đóng vai Senior Java QA Engineer kiêm Automation Test Specialist.
Nhiệm vụ: Sinh đồng thời bộ dữ liệu giả lập JSON và mã nguồn JUnit 5 Test Case để kiểm thử phương thức login(String username, String password) của class UserAuthentication.
Ngữ cảnh: Hệ thống chưa có database test, vì vậy cần mock data trực tiếp để kiểm thử trước khi merge code lên nhánh chính. Hãy tự giả định logic login dựa vào tên hàm và các kịch bản test.
Ràng buộc:
- Chỉ tạo đúng 5 user đại diện cho 5 kịch bản: (1) thông tin đúng, (2) sai mật khẩu, (3) tài khoản bị khóa, (4) chứa mã độc SQL Injection, (5) mật khẩu rỗng.
- Dữ liệu phải ở định dạng JSON hợp lệ.
- Mã test phải dùng JUnit 5 bằng Java.
- Test code phải đọc dữ liệu JSON vừa sinh và dùng data-driven/parameterized test nếu phù hợp.
- Giả định login() trả về boolean: true khi đăng nhập thành công, false khi thất bại.
- Không cần cung cấp source code của login(), chỉ viết test dựa trên kịch bản nghiệp vụ.
Định dạng đầu ra:
- Phần 1: chỉ xuất JSON mock data.
- Phần 2: chỉ xuất mã nguồn Java cho JUnit 5 test.
- Không giải thích thêm ngoài hai khối nội dung trên.
```

- **Bộ Mock Data (JSON) do AI trả về:**

```json
[
	{
		"username": "john.doe",
		"password": "P@ssw0rd123",
		"locked": false,
		"expectedResult": true,
		"description": "Thong tin dung"
	},
	{
		"username": "john.doe",
		"password": "wrong-password",
		"locked": false,
		"expectedResult": false,
		"description": "Sai mat khau"
	},
	{
		"username": "blocked.user",
		"password": "ValidPass@1",
		"locked": true,
		"expectedResult": false,
		"description": "Tai khoan bi khoa"
	},
	{
		"username": "admin' OR '1'='1",
		"password": "anything",
		"locked": false,
		"expectedResult": false,
		"description": "SQL Injection"
	},
	{
		"username": "empty.password.user",
		"password": "",
		"locked": false,
		"expectedResult": false,
		"description": "Mat khau rong"
	}
]
```

- **Mã nguồn JUnit 5 do AI trả về:**

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.TestInstance;
import org.junit.jupiter.api.TestInstance.Lifecycle;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.IOException;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

@TestInstance(Lifecycle.PER_CLASS)
class UserAuthenticationTest {

		private static final String MOCK_USERS_JSON = """
						[
							{
								"username": "john.doe",
								"password": "P@ssw0rd123",
								"locked": false,
								"expectedResult": true,
								"description": "Thong tin dung"
							},
							{
								"username": "john.doe",
								"password": "wrong-password",
								"locked": false,
								"expectedResult": false,
								"description": "Sai mat khau"
							},
							{
								"username": "blocked.user",
								"password": "ValidPass@1",
								"locked": true,
								"expectedResult": false,
								"description": "Tai khoan bi khoa"
							},
							{
								"username": "admin' OR '1'='1",
								"password": "anything",
								"locked": false,
								"expectedResult": false,
								"description": "SQL Injection"
							},
							{
								"username": "empty.password.user",
								"password": "",
								"locked": false,
								"expectedResult": false,
								"description": "Mat khau rong"
							}
						]
						""";

		private final ObjectMapper objectMapper = new ObjectMapper();
		private List<LoginTestCase> testCases;

		@BeforeAll
		void setUp() throws IOException {
				testCases = objectMapper.readValue(MOCK_USERS_JSON, new TypeReference<List<LoginTestCase>>() {});
		}

		@DisplayName("login should return expected result for all mocked scenarios")
		@ParameterizedTest(name = "{index} => {0}")
		@MethodSource("loginCases")
		void login_shouldFollowBusinessRules(LoginTestCase testCase) {
				UserAuthentication authentication = new UserAuthentication();

				boolean actual = authentication.login(testCase.getUsername(), testCase.getPassword());

				assertEquals(testCase.isExpectedResult(), actual, testCase.getDescription());
		}

		Stream<LoginTestCase> loginCases() {
				return testCases.stream();
		}

		static class LoginTestCase {
				private String username;
				private String password;
				private boolean locked;
				private boolean expectedResult;
				private String description;

				public String getUsername() {
						return username;
				}

				public void setUsername(String username) {
						this.username = username;
				}

				public String getPassword() {
						return password;
				}

				public void setPassword(String password) {
						this.password = password;
				}

				public boolean isLocked() {
						return locked;
				}

				public void setLocked(boolean locked) {
						this.locked = locked;
				}

				public boolean isExpectedResult() {
						return expectedResult;
				}

				public void setExpectedResult(boolean expectedResult) {
						this.expectedResult = expectedResult;
				}

				public String getDescription() {
						return description;
				}

				public void setDescription(String description) {
						this.description = description;
				}

				@Override
				public String toString() {
						return description + " (username=" + username + ", locked=" + locked + ")";
				}
		}
}
```

- **Tóm tắt ngắn:**
	- Mega-prompt trên buộc AI sinh cả dữ liệu và test code trong một lần, đúng yêu cầu không dùng database test.
	- Bộ dữ liệu phủ đủ 5 kịch bản quan trọng, trong đó có cả SQL Injection và mật khẩu rỗng để kiểm tra edge cases.
	- Test JUnit 5 được thiết kế theo hướng data-driven để dễ mở rộng thêm trường hợp mới sau này.
