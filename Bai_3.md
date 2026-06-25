# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân Tích Các Điểm Vi Phạm Clean Code Của Đoạn Mã Thô Ban Đầu

Đoạn mã gốc của lớp `LedgerBalanceCalculator` mắc nhiều lỗi thiết kế và vi phạm các nguyên tắc Clean Code cốt lõi:

```java
public class LedgerBalanceCalculator {
    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}
```

### Các vi phạm chi tiết:
1. **Lỗi chống cấu trúc (Arrow Anti-Pattern / Deep Nesting)**:
   - Các câu lệnh `if` lồng nhau tới 6 cấp độ (`if (list != null)` -> `for` -> `if (a != null)` -> `if (a.getBranch().equals(branch))` -> `if (activeOnly)` -> `if (a.getStatus().equals("ACTIVE"))` -> `if (a.getBalance() > 0)`). 
   - Điều này làm giảm nghiêm trọng tính dễ đọc (readability) và gây khó khăn khi gỡ lỗi hoặc bảo trì.
2. **Trùng lặp mã nguồn (Code Duplication)**:
   - Khối logic cộng dồn số dư `if (a.getBalance() > 0) { total += a.getBalance(); }` bị lặp lại ở cả nhánh `if (activeOnly)` và nhánh `else`. Đây là sự vi phạm nguyên tắc DRY (Don't Repeat Yourself).
3. **Đặt tên biến vô nghĩa và viết tắt (Poor Naming Conventions)**:
   - Tên phương thức `calc` quá chung chung, không thể hiện rõ mục đích nghiệp vụ là tính tổng số dư chi nhánh.
   - Các biến: `list` (nên đổi thành `accounts`), `a` (nên đổi thành `account`), `total` (nên đổi thành `totalBalance` hoặc `branchTotalBalance`).
4. **Nguy cơ lỗi thời gian chạy (Potential NullPointerException)**:
   - Câu lệnh `a.getBranch().equals(branch)` sẽ ném ra `NullPointerException` nếu thuộc tính `branch` của tài khoản là null. Cần sử dụng so sánh an toàn: `branch.equals(a.getBranch())`.
   - Tương tự, `a.getStatus().equals("ACTIVE")` cũng có nguy cơ sập nếu trạng thái tài khoản là null.
5. **Thiếu Logging ghi nhận tiến trình và ngoại lệ số học**:
   - Hệ thống hoàn toàn không ghi log khi duyệt qua danh sách tài khoản, khi phát hiện số dư âm (bất thường về số học trong tài khoản) hoặc ghi nhận tổng kết tiền sau tính toán.
6. **Thiếu chuẩn hóa doanh nghiệp (Production-ready & Spring Boot Integration)**:
   - Lớp này tính toán dữ liệu tài chính từ danh sách tài khoản (thường được nạp từ database). Việc thiếu các cấu hình như Transaction Management (`@Transactional(readOnly = true)`) có thể dẫn đến việc đọc dữ liệu không tối ưu hoặc mất nhất quán khi liên kết với Lazy Loading trong JPA.

---

## 2. Chi Tiết Chuỗi Prompt Cải Tiến 3 Vòng (Refinement Chain)

Dưới đây là chuỗi 3 prompt được thiết kế để dẫn dắt AI cải tiến mã nguồn từng bước theo mô hình gia tăng:

### VÒNG 1: Robustness & Clean Code (Tập trung cấu trúc và đặt tên)
```text
Bạn là một chuyên gia Clean Code. Hãy refactor lớp `LedgerBalanceCalculator` dưới đây để giải quyết các vấn đề về cấu trúc và quy ước đặt tên:

Mã nguồn đầu vào:
[Chèn mã nguồn chưa tối ưu]

Yêu cầu cụ thể cho Vòng 1:
1. Loại bỏ cấu trúc if-else lồng nhau sâu (Arrow Anti-Pattern) bằng cách sử dụng kỹ thuật Guard Clauses (Return Early) ở đầu hàm và lệnh `continue` trong vòng lặp để thoát sớm khi dữ liệu không khớp.
2. Thay đổi tên phương thức thành `calculateBranchTotalBalance`. Thay đổi tên các biến: `list` thành `accounts`, `a` thành `account`, `total` thành `totalBalance`.
3. Khắc phục nguy cơ NullPointerException bằng cách đảo ngược chuỗi so sánh: so sánh biến `branch` được truyền vào với thuộc tính của tài khoản, hoặc kiểm tra null trước khi so sánh.
4. Loại bỏ phần code trùng lặp tính tổng số dư (`total += a.getBalance()`).
```

### VÒNG 2: Maintainability & OOP (Tập trung công nghệ Java 17 và Spring)
```text
Hãy tiếp tục cải tiến mã nguồn Java đã refactor ở Vòng 1.

Yêu cầu cụ thể cho Vòng 2:
1. Chuyển đổi toàn bộ cấu trúc vòng lặp `for` và các câu lệnh kiểm tra điều kiện sang Java 17 Stream API để mã nguồn ngắn gọn, mang tính khai báo (declarative) và dễ bảo trì hơn. Sử dụng các hàm như `.filter()`, `.mapToDouble()`, `.sum()`.
2. Giả sử lớp này là một Spring Service trong hệ thống SecureBank, hãy thêm các Annotation cần thiết của Spring Boot như `@Service` và `@Transactional(readOnly = true)` để tối ưu hóa hiệu năng đọc cơ sở dữ liệu.
```

### VÒNG 3: Logging & Context Tuning (Tập trung giám sát sản xuất)
```text
Hãy thực hiện bước cải tiến cuối cùng cho lớp `LedgerBalanceCalculator` từ Vòng 2.

Yêu cầu cụ thể cho Vòng 3:
1. Sử dụng thư viện Lombok bằng cách thêm annotation `@Slf4j` vào cấp độ Class.
2. Thêm logic ghi log ở cấp độ `log.info` để ghi nhận:
   - Thông tin bắt đầu tính toán (tên chi nhánh, số lượng tài khoản đầu vào đầu nhận được).
   - Cảnh báo số học (`log.warn`) nếu phát hiện bất kỳ tài khoản nào thuộc chi nhánh có số dư bị âm (bất thường tài chính).
   - Thông tin kết quả tính toán cuối cùng (tổng số dư chi nhánh tính được).
3. Đảm bảo mã nguồn đầu ra là mã nguồn Java 17 hoàn chỉnh, đạt chuẩn doanh nghiệp (Production-ready).
```

---

## 3. Minh Chứng Chạy Thực Tế Vòng 3 (Phản Hồi Lượt Chat Cuối Cùng)

Dưới đây là phản hồi thực tế của AI ở lượt chat thứ 3, chứa mã nguồn hoàn chỉnh của lớp `LedgerBalanceCalculator`:

***

### [AI Response Log - Round 3]

Chào bạn, dựa trên các yêu cầu cải tiến ở Vòng 3 về việc tích hợp Logging, giám sát dữ liệu bất thường và hoàn thiện cấu trúc Spring Service, tôi xin cung cấp mã nguồn Java 17 hoàn chỉnh và tối ưu nhất của lớp `LedgerBalanceCalculator`:

```java
package com.securebank.service;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

/**
 * Service chịu trách nhiệm tính toán tổng số dư tài khoản của từng chi nhánh ngân hàng.
 * Được tối ưu hóa bằng Java 17 Stream API, bảo vệ giao dịch đọc và tích hợp SLF4J logging.
 */
@Slf4j
@Service
public class LedgerBalanceCalculator {

    /**
     * Tính tổng số dư của một chi nhánh cụ thể dựa trên danh sách tài khoản cung cấp.
     *
     * @param accounts   Danh sách tài khoản đầu vào cần quét
     * @param branch     Tên chi nhánh đích cần tính số dư
     * @param activeOnly true nếu chỉ muốn tính các tài khoản đang hoạt động (ACTIVE)
     * @return Tổng số dư hợp lệ (luôn >= 0.0) của chi nhánh
     */
    @Transactional(readOnly = true)
    public double calculateBranchTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        // Guard Clause: Kiểm tra nhanh đầu vào trống
        if (accounts == null || accounts.isEmpty() || branch == null) {
            log.info("Ledger calculation bypassed: accounts list is null/empty or target branch is null.");
            return 0.0;
        }

        log.info("Starting ledger balance calculation for branch: '{}' (Filter Active Only: {}). Scanning {} accounts...", 
                branch, activeOnly, accounts.size());

        // Sử dụng Java 17 Stream API để xử lý tính toán an toàn và khai báo rõ ràng
        double totalBalance = accounts.stream()
                .filter(Objects::nonNull) // Loại bỏ phần tử null trong list
                .filter(account -> branch.equals(account.getBranch())) // So sánh an toàn tránh NullPointerException
                .filter(account -> !activeOnly || "ACTIVE".equalsIgnoreCase(account.getStatus())) // Lọc theo trạng thái
                .mapToDouble(account -> {
                    double balance = account.getBalance();
                    
                    // Cảnh báo số học: Ghi nhận cảnh báo khi phát hiện tài khoản có số dư âm bất thường
                    if (balance < 0) {
                        log.warn("Arithmetic anomaly detected: Account [ID: {}] in branch '{}' has negative balance: {}", 
                                account.getId(), branch, balance);
                        return 0.0; // Bỏ qua số dư âm khỏi tổng số dư lũy kế
                    }
                    return balance;
                })
                .sum();

        log.info("Ledger balance calculation completed successfully. Branch: '{}', Total Sum: {}", branch, totalBalance);
        return totalBalance;
    }
}
```

### Các điểm nổi bật của mã nguồn refactor hoàn chỉnh:
1. **Stream API tối ưu**: Sử dụng `mapToDouble` kết hợp kiểm tra dữ liệu biên bất thường trực tiếp trong luồng map dữ liệu. Điều này giữ cho code ngắn gọn mà vẫn cho phép ghi log cảnh báo chi tiết từng dòng tài khoản lỗi số học.
2. **Spring Integration**: Thêm `@Service` để đăng ký Bean với Spring Context và `@Transactional(readOnly = true)` để tối ưu hóa hiệu năng đọc của Hibernate/JPA khi truy xuất dữ liệu từ Database.
3. **Mức độ Logging rõ ràng**:
   - `log.info` ghi nhận điểm bắt đầu và kết thúc tiến trình kèm theo ngữ cảnh (branch, size, total sum).
   - `log.warn` chỉ ra mã tài khoản và chi tiết số dư âm để đội ngũ vận hành dễ dàng đối soát dữ liệu lỗi số học mà không làm dừng luồng tính toán.
4. **An toàn kiểu dữ liệu**: Sử dụng `Objects::nonNull` và so sánh chuỗi đảo ngược (`branch.equals(...)`, `"ACTIVE".equalsIgnoreCase(...)`) để bảo vệ mã nguồn khỏi lỗi `NullPointerException` phổ biến.

***
