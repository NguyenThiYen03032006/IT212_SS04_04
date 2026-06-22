# BÀI 4: Phân tích & Lựa chọn - Kỹ thuật Prompt lặp tối ưu hóa thuật toán Fibonacci

## 1. Đáp án lựa chọn: **Phương án B**

Phương án **B** là lựa chọn tối ưu nhất vì đây là một Prompt lặp (Iterative Prompting) có tính cụ thể cao, cung cấp đầy đủ thông tin về vấn đề hiệu năng hiện tại, nguyên nhân gây ra lỗi, hướng tối ưu mong muốn và các ràng buộc kỹ thuật cần tuân theo.

Prompt:

> "Hàm fib đệ quy trên có độ phức tạp O(2ⁿ), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

---

# 2. Phân tích lý do phương án B tối ưu nhất

## 2.1 Xác định chính xác vấn đề hiệu năng

Prompt đã chỉ rõ nguyên nhân khiến chương trình chạy chậm:

* Thuật toán đệ quy Fibonacci cổ điển có độ phức tạp thời gian **O(2ⁿ)** do tính toán lặp lại cùng một giá trị Fibonacci nhiều lần.
* Khi giá trị `n` lớn như `n = 50`, số lượng lời gọi hàm tăng theo cấp số nhân, khiến chương trình chạy rất chậm hoặc có thể bị treo.

Việc chỉ ra nguyên nhân giúp AI không phải suy đoán vấn đề nằm ở đâu.

---

## 2.2 Chỉ định rõ kỹ thuật tối ưu cần sử dụng

Prompt yêu cầu cụ thể:

* Sử dụng **Dynamic Programming**.
* Cho phép lựa chọn giữa:

  * **Tabulation (Bottom-up)**.
  * **Memoization (Top-down)**.

Điều này giúp AI tập trung vào giải pháp phù hợp thay vì tự lựa chọn các thuật toán khác không tối ưu.

---

## 2.3 Đưa ra mục tiêu về độ phức tạp thuật toán

Prompt đưa ra các yêu cầu đo lường cụ thể:

* Độ phức tạp thời gian cần giảm từ **O(2ⁿ)** xuống **O(N)**.
* Độ phức tạp bộ nhớ cần đạt **O(1)** hoặc **O(N)**.

Đây là một ràng buộc quan trọng trong việc tối ưu thuật toán, giúp AI tạo ra giải pháp đạt hiệu suất mong muốn.

---

## 2.4 Giữ nguyên ràng buộc kỹ thuật của chương trình

Prompt yêu cầu:

* Giữ nguyên kiểu trả về `long`.

Điều này giúp phiên bản tối ưu vẫn tương thích với các phần khác của chương trình đã sử dụng phương thức `fib()` trước đó.

---

# 3. Phân tích nhược điểm của các phương án còn lại

## 3.1 Phương án A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Nhược điểm:

* Không xác định nguyên nhân gốc rễ gây chậm.
* Không chỉ rõ thuật toán tối ưu cần áp dụng.
* Không đưa ra yêu cầu về độ phức tạp thời gian và bộ nhớ.
* Không có ràng buộc giữ nguyên kiểu dữ liệu hoặc giao diện hàm.

Do đó, AI có thể:

* Chỉ thực hiện các thay đổi nhỏ nhưng không giải quyết triệt để vấn đề.
* Chọn một phương pháp tối ưu không đúng mong muốn.
* Thay đổi cấu trúc hàm làm ảnh hưởng đến khả năng tích hợp với hệ thống hiện có.

**Kết luận:** Prompt quá mơ hồ, dễ tạo ra kết quả không ổn định.

---

## 3.2 Phương án C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

### Nhược điểm:

* Hiểu sai bản chất của vấn đề hiệu năng.

Nguyên nhân chương trình chậm không nằm ở việc thiếu xử lý song song, mà nằm ở bản chất thuật toán đệ quy có độ phức tạp **O(2ⁿ)**.

* Sử dụng `Parallel Stream` không loại bỏ việc tính toán lặp lại các giá trị Fibonacci giống nhau, nên độ phức tạp thuật toán vẫn rất lớn.
* Việc tạo nhiều luồng còn làm tăng chi phí quản lý tài nguyên (thread overhead), thậm chí có thể khiến chương trình chạy chậm hơn với các giá trị `n` không quá lớn.
* Không có yêu cầu giữ nguyên kiểu trả về `long` hoặc đảm bảo tính tương thích với mã nguồn hiện tại.

**Kết luận:** Phương án C áp dụng sai kỹ thuật tối ưu, tập trung vào tối ưu mức thực thi thay vì cải thiện thuật toán gốc.

---

# 4. Bảng so sánh các phương án

| Tiêu chí                          | Phương án A | Phương án B           | Phương án C                |
| --------------------------------- | ----------- | --------------------- | -------------------------- |
| Xác định nguyên nhân chậm         | ❌ Không     | ✅ Có                  |                            |
| Chỉ rõ kỹ thuật tối ưu            | ❌ Không     | ✅ Dynamic Programming | ❌ Stream API không phù hợp |
| Yêu cầu độ phức tạp thuật toán    | ❌ Không     | ✅ O(N)                |                            |
| Ràng buộc kỹ thuật                | ❌ Không     | ✅ Giữ kiểu `long`     |                            |
| Đảm bảo giải quyết tận gốc vấn đề | ❌ Không     | ✅ Có                  |                            |
| Phù hợp với Iterative Prompting   | ❌ Thấp      | ✅ Cao                 | ❌ Thấp                     |

---

# Kết luận cuối cùng

**Phương án B là lựa chọn tốt nhất** vì cung cấp đầy đủ thông tin về vấn đề hiện tại, chỉ rõ hướng tối ưu bằng Dynamic Programming, đưa ra mục tiêu cụ thể về độ phức tạp thuật toán và giữ nguyên các ràng buộc kỹ thuật của chương trình.

Đây là một ví dụ điển hình của kỹ thuật **Iterative Prompting**, trong đó người dùng phản hồi lại kết quả AI sinh ra ban đầu bằng các yêu cầu chi tiết hơn để dần cải thiện chất lượng mã nguồn.
