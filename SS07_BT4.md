# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích chi tiết phương án B
Phương án B rất tối ưu để sinh ra các test case logic vì áp dụng tốt các kỹ năng đặt prompt kiểm thử:
- **Đóng vai (Persona):** "Senior QA Engineer" thiết lập tư duy hướng kiểm thử, quan tâm đến chất lượng, sự bao phủ (coverage) và các trường hợp biên.
- **Ràng buộc công nghệ rõ ràng:** Yêu cầu dùng cụ thể JUnit 5, Assertions, và Parameterized Test (`@ParameterizedTest`, `@ValueSource`, `@CsvSource`...) giúp AI biết chính xác framework cần dùng để tránh sinh code theo thư viện cũ (như JUnit 4).
- **Chỉ định bao phủ trường hợp biên (Edge Cases Coverage):** Prompt liệt kê rõ ràng các tình huống biên cần test (null, rỗng, khoảng trắng, độ dài 7 ký tự, 21 ký tự, thiếu từng thành phần bắt buộc). Việc liệt kê này như một "Test Plan" mini, buộc AI phải sinh đủ test case mà không được phép bỏ sót hay đoán mò.

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A:** Prompt quá hời hợt, không định hướng được framework kiểm thử nào cần dùng (JUnit 4, 5, TestNG). Không nói rõ về Parameterized Test, nên AI có thể sinh ra hàng chục method test lặp đi lặp lại rất dài dòng. Nó cũng không liệt kê cụ thể các cases biên, dẫn đến rủi ro AI chỉ test vài case căn bản (happy path) mà bỏ qua các lỗ hổng của function.
- **Phương án C:** Yêu cầu đi chệch hoàn toàn so với mục tiêu. Việc "viết lại hàm bằng regex để không phải viết test" là tư duy sai lầm nghiêm trọng trong phát triển phần mềm. Dù code ngắn hay dùng regex thì vẫn luôn cần unit test để đảm bảo regex hoạt động đúng đắn.

## 4. Mã nguồn JUnit 5 test class do AI sinh ra (dựa trên Phương án B)

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Class kiểm thử cho PasswordValidator.
 * Giả định PasswordValidator có phương thức static boolean isValid(String password)
 */
class PasswordValidatorTest {

    @ParameterizedTest(name = "[{index}] Mật khẩu hợp lệ: \"{0}\"")
    @ValueSource(strings = {
            "ValidPass123@",    // Đủ tiêu chuẩn (13 ký tự)
            "A1@bcdef",         // Biên dưới độ dài hợp lệ (8 ký tự)
            "Abcdefghijklmnopq1!2" // Biên trên độ dài hợp lệ (20 ký tự)
    })
    @DisplayName("Kiểm thử các mật khẩu hợp lệ (Happy Paths)")
    void testValidPasswords(String password) {
        assertTrue(PasswordValidator.isValid(password), "Mật khẩu hợp lệ phải trả về true");
    }

    @ParameterizedTest(name = "[{index}] Mật khẩu Null hoặc Rỗng: \"{0}\"")
    @NullAndEmptySource
    @ValueSource(strings = {"   "}) // Kiểm tra thêm chuỗi chỉ chứa khoảng trắng
    @DisplayName("Kiểm thử mật khẩu null, rỗng hoặc chỉ chứa khoảng trắng")
    void testNullEmptyOrBlankPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password), "Mật khẩu rỗng/null/khoảng trắng phải trả về false");
    }

    @ParameterizedTest(name = "[{index}] Mật khẩu vi phạm độ dài: \"{0}\"")
    @ValueSource(strings = {
            "A1@bcde",             // Quá ngắn: 7 ký tự (biên dưới)
            "Abcdefghijklmnopq1!23" // Quá dài: 21 ký tự (biên trên)
    })
    @DisplayName("Kiểm thử các mật khẩu vi phạm quy tắc độ dài (8-20 ký tự)")
    void testInvalidLengthPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password), "Mật khẩu sai độ dài phải trả về false");
    }

    @ParameterizedTest(name = "[{index}] Mật khẩu thiếu thành phần bắt buộc: \"{0}\"")
    @ValueSource(strings = {
            "a1@bcdefgh",   // Thiếu chữ hoa
            "A1@BCDEFGH",   // Thiếu chữ thường
            "ValidPass@",   // Thiếu chữ số
            "ValidPass123"  // Thiếu ký tự đặc biệt
    })
    @DisplayName("Kiểm thử các mật khẩu thiếu thành phần bắt buộc (hoa, thường, số, đặc biệt)")
    void testMissingRequiredCharacterTypePasswords(String password) {
        assertFalse(PasswordValidator.isValid(password), "Mật khẩu thiếu thành phần bắt buộc phải trả về false");
    }
}
```
