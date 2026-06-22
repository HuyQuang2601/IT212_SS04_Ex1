# BÀI 1: Phân tích & Lựa chọn  
## Thực hành thiết kế prompt tối ưu hóa mã nguồn

## 1. Đáp án lựa chọn

**Đáp án đúng: Phương án B**

> "Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

---

## 2. Lý do lựa chọn phương án B

Phương án B là prompt tối ưu nhất vì nó mô tả rõ ràng vai trò của AI, mục tiêu cần thực hiện, ngữ cảnh của bài toán, các ràng buộc kỹ thuật và định dạng đầu ra mong muốn. Đây là một prompt đầy đủ, giúp AI hiểu chính xác yêu cầu và giảm nguy cơ sinh ra kết quả sai logic.

### 2.1. Vai trò

Phương án B yêu cầu AI **đóng vai trò là một Java Senior Developer**.

Điều này giúp AI phản hồi theo góc nhìn của một lập trình viên có kinh nghiệm, ưu tiên các tiêu chí như:

- Clean Code.
- Dễ đọc, dễ bảo trì.
- Tái cấu trúc an toàn.
- Không làm thay đổi nghiệp vụ cũ.

Việc xác định vai trò rõ ràng giúp câu trả lời có chất lượng chuyên môn cao hơn so với một yêu cầu chung chung.

### 2.2. Mục tiêu

Prompt nêu rõ nhiệm vụ là **tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ**.

Mục tiêu này rất cụ thể vì bài toán yêu cầu xử lý vấn đề nested conditions. AI không phải tự đoán cần tối ưu theo hướng nào, mà được chỉ dẫn rõ ràng phải dùng **guard clauses / return sớm**.

### 2.3. Ngữ cảnh

Phương án B đặt AI vào đúng ngữ cảnh: class `DiscountService` đang có logic rẽ nhánh lồng nhau phức tạp và cần được refactor.

Ngữ cảnh này giúp AI hiểu rằng vấn đề chính không phải là thay đổi thuật toán tính chiết khấu, mà là cải thiện cấu trúc mã nguồn để dễ đọc và dễ bảo trì hơn.

### 2.4. Ràng buộc

Phương án B đưa ra các ràng buộc rất quan trọng:

- Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu.
- Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
- Sử dụng Java 11.

Các ràng buộc này giúp tránh những lỗi nghiêm trọng như:

- Thay đổi kết quả tính chiết khấu.
- Đổi chữ ký phương thức `calculateDiscount`.
- Sử dụng cú pháp hoặc thư viện không phù hợp với Java 11.
- Tối ưu quá mức làm mất ý nghĩa nghiệp vụ ban đầu.

### 2.5. Định dạng đầu ra

Phương án B yêu cầu AI trình bày kết quả dưới dạng:

- Khối mã nguồn Java hoàn chỉnh.
- Giải thích ngắn bằng tiếng Việt.

Định dạng này rất phù hợp với yêu cầu học tập vì người đọc vừa có thể xem code sau khi refactor, vừa hiểu được lý do tại sao cách viết đó tốt hơn.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

## 3.1. Loại trừ phương án A

**Phương án A:**  
> "Tái cấu trúc code Java trên để nó đẹp hơn."

Phương án A không tối ưu vì quá chung chung và thiếu hầu hết các thành phần quan trọng của một prompt hiệu quả.

### Nhược điểm của phương án A

Thứ nhất, phương án A không có vai trò cụ thể. AI không được yêu cầu đóng vai Java Senior Developer hay Clean Code Reviewer, nên chất lượng phản hồi có thể không nhất quán.

Thứ hai, mục tiêu “đẹp hơn” rất mơ hồ. AI có thể hiểu “đẹp hơn” theo nhiều cách khác nhau như đổi tên biến, tách hàm, dùng switch-case, dùng enum, dùng map hoặc thay đổi cấu trúc logic. Điều này không đảm bảo đúng yêu cầu sử dụng guard clauses.

Thứ ba, phương án A không nêu rõ ràng buộc giữ nguyên logic nghiệp vụ. Đây là điểm nguy hiểm vì khi refactor code tính toán chiết khấu, nếu AI thay đổi điều kiện hoặc tỷ lệ chiết khấu thì kết quả nghiệp vụ sẽ bị sai.

Thứ tư, phương án A không quy định định dạng đầu ra. AI có thể chỉ giải thích mà không đưa code hoàn chỉnh, hoặc đưa code nhưng thiếu phần phân tích.

Vì vậy, phương án A có nguy cơ tạo ra kết quả thiếu chính xác, không đúng trọng tâm và khó kiểm chứng.

---

## 3.2. Loại trừ phương án C

**Phương án C:**  
> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Phương án C không phù hợp vì nó định hướng AI sử dụng Java Stream API trong một bài toán không cần thiết phải dùng Stream.

### Nhược điểm của phương án C

Thứ nhất, yêu cầu dùng Stream API không phù hợp với bản chất bài toán. Đoạn code hiện tại là logic điều kiện tính chiết khấu, không phải thao tác trên tập hợp dữ liệu như List, Set hay Map. Stream API thường phù hợp để xử lý collection, lọc, map, reduce dữ liệu, chứ không phải lựa chọn nhánh điều kiện đơn giản.

Thứ hai, phương án C nhấn mạnh “viết ngắn gọn nhất có thể”. Đây là một rủi ro vì code ngắn không đồng nghĩa với code sạch. Trong Clean Code, điều quan trọng là code phải dễ hiểu, dễ bảo trì và bảo toàn đúng nghiệp vụ.

Thứ ba, phương án C không nêu rõ ràng buộc phải giữ nguyên logic tính chiết khấu ban đầu. Khi cố ép dùng Stream API, AI có thể thay đổi cấu trúc quá mức, làm code khó đọc hơn hoặc gây sai logic.

Thứ tư, phương án C không yêu cầu sử dụng guard clauses, trong khi đây là yêu cầu chính của đề bài. Vì vậy, dù có thể giảm if-else, kết quả vẫn có thể không đúng kỹ thuật được yêu cầu.

Vì các lý do trên, phương án C không phải lựa chọn tối ưu cho bài toán refactor này.

---

## 4. Kết luận

Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ 5 thành phần quan trọng của một prompt hiệu quả: **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng**. Prompt này giúp AI hiểu rõ cần refactor class `DiscountService` theo hướng sử dụng guard clauses, đồng thời vẫn bảo toàn logic nghiệp vụ tính chiết khấu ban đầu.

Trong khi đó, phương án A quá mơ hồ, thiếu ràng buộc và dễ tạo ra kết quả không đúng trọng tâm. Phương án C lại định hướng sai kỹ thuật khi yêu cầu dùng Java Stream API cho một bài toán điều kiện đơn giản, đồng thời có nguy cơ làm code ngắn nhưng khó hiểu hoặc sai nghiệp vụ.
