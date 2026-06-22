# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

**Sinh viên:** Nguyễn Đăng Dương  
**Mã SV:** PTIT-HN-092  
**Lớp:** SS05

---

## 1. Phân tích lỗ hổng của mã nguồn ban đầu

```java
public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {

        Account from = accountRepository.findById(fromAccountId).orElse(null);

        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);

        accountRepository.save(to);

    }
}
```

### Các lỗ hổng nghiêm trọng ở cấp độ dự án lớn:

| # | Lỗ hổng | Chi tiết | Hậu quả trong Production |
|---|---------|----------|--------------------------|
| 1 | **❌ Không có Transaction** | Mỗi lần `save()` là một transaction riêng | Nếu `accountRepository.save(to)` thất bại, `from` đã trừ tiền nhưng `to` không nhận được → **Mất tiền oan** |
| 2 | **❌ Không kiểm tra null** | `findById().orElse(null)` → `from.setBalance()` gây **NullPointerException** | Crash API, không trả về lỗi có ý nghĩa, 500 Internal Server Error |
| 3 | **❌ Không validate số tiền** | `amount` có thể âm, bằng 0, hoặc null | Người dùng tự chuyển 0 VND hoặc âm → lách luật |
| 4 | **❌ Không kiểm tra số dư** | Trừ thẳng không check `from.getBalance() >= amount` | **Thấu chi (overdraft)** — người dùng chuyển tiền dù không đủ |
| 5 | **❌ Sai kiểu dữ liệu** | `double amount` — floating-point sai số | 0.1 + 0.2 = 0.30000000000000004 → mất tiền do rounding |
| 6 | **❌ Không bắt Exception** | Không try-catch → toàn bộ lỗi là 500 | Không thể debug, không thể trả về thông báo thân thiện |
| 7 | **❌ Không logging** | Không ghi log gì cả | Khi có lỗi không thể trace được ai đã làm gì |
| 8 | **❌ Không idempotency key** | Có thể gửi request trùng lặp | Người dùng bị trừ tiền 2 lần |
| 9 | **❌ Transfer về cùng tài khoản** | `fromAccountId == toAccountId` | Tiền tự dưng tăng gấp đôi do trừ rồi cộng |

---

## 2. Chuỗi 3 vòng Prompt cải tiến

### Vòng 1: Robustness — Xử lý lỗi và validation

````
Tôi có đoạn code Java xử lý chuyển tiền giữa 2 tài khoản ngân hàng cần refactor để tăng độ robust:

```java
public class AccountService {
    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {
        Account from = accountRepository.findById(fromAccountId).orElse(null);
        Account to = accountRepository.findById(toAccountId).orElse(null);
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);
        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

Yêu cầu bổ sung các validation sau:
1. Kiểm tra null: nếu `from` hoặc `to` không tồn tại → throw `AccountNotFoundException` (custom exception)
2. Kiểm tra số tiền: amount phải > 0 → nếu không throw `InvalidAmountException`
3. Kiểm tra số dư: `from.getBalance() >= amount` → nếu không throw `InsufficientBalanceException`
4. Kiểm tra chuyển tiền vào cùng tài khoản (fromId == toId) → throw `SameAccountTransferException`

Mỗi exception là một class Java riêng (RuntimeException), có message cụ thể bằng tiếng Việt.
Sử dụng BigDecimal thay vì double để tránh sai số làm tròn.
````

### Vòng 2: Maintainability — Transaction & Logging

````
Dựa trên code đã refactor ở vòng 1, hãy bổ sung thêm:

1. **Spring @Transactional**: Đảm bảo toàn bộ operation chuyển tiền là 1 transaction duy nhất. 
   Nếu bất kỳ bước nào thất bại (ví dụ save 'to' account fail), tất cả thay đổi phải rollback.
   Sử dụng `rollbackFor = Exception.class`.

2. **Lombok**: 
   - Thêm `@Slf4j` ở cấp class
   - Log thông tin: 
     - DEBUG: "Bắt đầu chuyển {amount} từ tài khoản {fromId} sang {toId}"
     - INFO: "Chuyển tiền thành công: {amount} từ {fromId} sang {toId}, số dư mới from={balance}, to={balance}"
     - ERROR: "Chuyển tiền thất bại: {amount} từ {fromId} sang {toId} — lý do: {exception message}"

3. **Optimistic Locking**: 
   - Thêm `@Version` vào entity Account
   - Xử lý `OptimisticLockException` → retry message hợp lý

4. Cấu trúc lại code theo Clean Code:
   - Tách method `validateTransfer()`, `executeTransfer()`
   - Sử dụng hằng số cho message lỗi
````

### Vòng 3: Context-specific Tuning — Response chuẩn & Unit Test

````
Tiếp tục refactor code từ vòng 2, bổ sung:

1. **TransactionResult DTO**: Thay vì `void`, method transfer trả về đối tượng `TransactionResult`:
```java
public class TransactionResult {
    private String transactionId;       // UUID
    private String status;              // SUCCESS / FAILED
    private BigDecimal amount;
    private BigDecimal fromOldBalance;
    private BigDecimal fromNewBalance;
    private BigDecimal toOldBalance;
    private BigDecimal toNewBalance;
    private String message;
    private LocalDateTime timestamp;
}
```

2. **Viết JUnit Test** bằng JUnit 5 + Mockito cho trường hợp **chuyển tiền thất bại do không đủ số dư**:
   - Mock AccountRepository
   - Tạo tài khoản from với số dư 100,000 VND
   - Gọi transfer với amount = 200,000 VND
   - Expect: InsufficientBalanceException
   - Verify: không gọi accountRepository.save() lần nào
   - Kiểm tra: số dư không thay đổi

3. Viết thêm test case thành công:
   - Tài khoản từ: 500,000 VND, tài khoản đến: 300,000 VND
   - Chuyển 200,000 VND
   - Expect: TransactionResult với status = SUCCESS
   - Số dư kết quả: from = 300,000, to = 500,000
````

---

## 3. Mã nguồn Java hoàn chỉnh sau 3 vòng tối ưu

### 3.1. Custom Exceptions

```java
// AccountNotFoundException.java
public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(Long accountId) {
        super("Không tìm thấy tài khoản với ID: " + accountId);
    }
}

// InvalidAmountException.java
public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(BigDecimal amount) {
        super("Số tiền không hợp lệ: " + amount + " — số tiền phải lớn hơn 0");
    }
}

// InsufficientBalanceException.java
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(BigDecimal balance, BigDecimal amount) {
        super("Số dư không đủ: số dư hiện tại " + balance
            + " VND, yêu cầu chuyển " + amount + " VND");
    }
}

// SameAccountTransferException.java
public class SameAccountTransferException extends RuntimeException {
    public SameAccountTransferException(Long accountId) {
        super("Không thể chuyển tiền vào cùng tài khoản: " + accountId);
    }
}
```

### 3.2. TransactionResult DTO

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

public class TransactionResult {
    private String transactionId;
    private String status;
    private BigDecimal amount;
    private BigDecimal fromOldBalance;
    private BigDecimal fromNewBalance;
    private BigDecimal toOldBalance;
    private BigDecimal toNewBalance;
    private String message;
    private LocalDateTime timestamp;

    private TransactionResult(Builder builder) {
        this.transactionId = builder.transactionId;
        this.status = builder.status;
        this.amount = builder.amount;
        this.fromOldBalance = builder.fromOldBalance;
        this.fromNewBalance = builder.fromNewBalance;
        this.toOldBalance = builder.toOldBalance;
        this.toNewBalance = builder.toNewBalance;
        this.message = builder.message;
        this.timestamp = builder.timestamp;
    }

    // --- Getters ---
    public String getTransactionId() { return transactionId; }
    public String getStatus() { return status; }
    public BigDecimal getAmount() { return amount; }
    public BigDecimal getFromOldBalance() { return fromOldBalance; }
    public BigDecimal getFromNewBalance() { return fromNewBalance; }
    public BigDecimal getToOldBalance() { return toOldBalance; }
    public BigDecimal getToNewBalance() { return toNewBalance; }
    public String getMessage() { return message; }
    public LocalDateTime getTimestamp() { return timestamp; }

    public static Builder successBuilder() {
        return new Builder().status("SUCCESS")
            .transactionId(UUID.randomUUID().toString())
            .timestamp(LocalDateTime.now());
    }

    public static Builder failedBuilder(String message) {
        return new Builder().status("FAILED")
            .transactionId(UUID.randomUUID().toString())
            .message(message)
            .timestamp(LocalDateTime.now());
    }

    // --- Builder ---
    public static class Builder {
        private String transactionId;
        private String status;
        private BigDecimal amount;
        private BigDecimal fromOldBalance;
        private BigDecimal fromNewBalance;
        private BigDecimal toOldBalance;
        private BigDecimal toNewBalance;
        private String message;
        private LocalDateTime timestamp;

        public Builder transactionId(String val) { this.transactionId = val; return this; }
        public Builder status(String val) { this.status = val; return this; }
        public Builder amount(BigDecimal val) { this.amount = val; return this; }
        public Builder fromOldBalance(BigDecimal val) { this.fromOldBalance = val; return this; }
        public Builder fromNewBalance(BigDecimal val) { this.fromNewBalance = val; return this; }
        public Builder toOldBalance(BigDecimal val) { this.toOldBalance = val; return this; }
        public Builder toNewBalance(BigDecimal val) { this.toNewBalance = val; return this; }
        public Builder message(String val) { this.message = val; return this; }
        public Builder timestamp(LocalDateTime val) { this.timestamp = val; return this; }
        public TransactionResult build() { return new TransactionResult(this); }
    }
}
```

### 3.3. AccountService hoàn chỉnh

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    // Hằng số
    private static final String LOG_START = "Bắt đầu chuyển {} VND từ tài khoản {} sang {}";
    private static final String LOG_SUCCESS = "Chuyển tiền thành công: {} VND từ {} sang {}, số dư mới: from={}, to={}";
    private static final String LOG_ERROR = "Chuyển tiền thất bại: {} VND từ {} sang {} — lý do: {}";

    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        log.debug(LOG_START, amount, fromAccountId, toAccountId);

        try {
            // 1. Validate
            validateTransfer(fromAccountId, toAccountId, amount);

            // 2. Lấy thông tin tài khoản
            Account from = findAccountById(fromAccountId);
            Account to = findAccountById(toAccountId);

            // 3. Kiểm tra số dư
            if (from.getBalance().compareTo(amount) < 0) {
                throw new InsufficientBalanceException(from.getBalance(), amount);
            }

            // 4. Lưu số dư cũ
            BigDecimal fromOldBalance = from.getBalance();
            BigDecimal toOldBalance = to.getBalance();

            // 5. Thực hiện chuyển tiền
            from.setBalance(from.getBalance().subtract(amount));
            to.setBalance(to.getBalance().add(amount));

            // 6. Lưu (trong cùng transaction)
            accountRepository.save(from);
            accountRepository.save(to);

            // 7. Log & trả về kết quả
            log.info(LOG_SUCCESS, amount, fromAccountId, toAccountId,
                from.getBalance(), to.getBalance());

            return TransactionResult.successBuilder()
                .amount(amount)
                .fromOldBalance(fromOldBalance)
                .fromNewBalance(from.getBalance())
                .toOldBalance(toOldBalance)
                .toNewBalance(to.getBalance())
                .message("Chuyển tiền thành công")
                .build();

        } catch (ObjectOptimisticLockingFailureException e) {
            log.error(LOG_ERROR, amount, fromAccountId, toAccountId,
                "Xung đột dữ liệu: " + e.getMessage());
            throw new RuntimeException("Giao dịch thất bại do xung đột dữ liệu, vui lòng thử lại", e);
        } catch (RuntimeException e) {
            log.error(LOG_ERROR, amount, fromAccountId, toAccountId, e.getMessage());
            throw e; // Rollback transaction
        }
    }

    /**
     * Validate đầu vào
     */
    private void validateTransfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        if (fromAccountId == null || toAccountId == null) {
            throw new IllegalArgumentException("Mã tài khoản không được để trống");
        }
        if (fromAccountId.equals(toAccountId)) {
            throw new SameAccountTransferException(fromAccountId);
        }
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidAmountException(amount);
        }
    }

    /**
     * Tìm tài khoản theo ID, throw exception nếu không tìm thấy
     */
    private Account findAccountById(Long accountId) {
        return accountRepository.findById(accountId)
            .orElseThrow(() -> new AccountNotFoundException(accountId));
    }
}
```

### 3.4. Entity Account (có Optimistic Locking)

```java
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "accounts")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String accountHolderName;

    @Column(nullable = false, precision = 15, scale = 0)
    private BigDecimal balance;

    @Version
    private Long version; // Optimistic locking
}
```

### 3.5. JUnit Test — Chuyển tiền thất bại do không đủ số dư

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account fromAccount;
    private Account toAccount;

    @BeforeEach
    void setUp() {
        fromAccount = Account.builder()
            .id(1L)
            .accountHolderName("Nguyễn Văn A")
            .balance(new BigDecimal("100_000"))
            .version(0L)
            .build();

        toAccount = Account.builder()
            .id(2L)
            .accountHolderName("Trần Thị B")
            .balance(new BigDecimal("50_000"))
            .version(0L)
            .build();
    }

    @Test
    void transfer_WhenInsufficientBalance_ShouldThrowExceptionAndNotSave() {
        // Given
        BigDecimal transferAmount = new BigDecimal("200_000");
        when(accountRepository.findById(1L)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(toAccount));

        // When & Then
        InsufficientBalanceException exception = assertThrows(
            InsufficientBalanceException.class,
            () -> accountService.transfer(1L, 2L, transferAmount)
        );

        // Kiểm tra message
        assertTrue(exception.getMessage().contains("Số dư không đủ"));

        // Verify: không gọi save() lần nào
        verify(accountRepository, never()).save(any());

        // Kiểm tra: số dư không thay đổi
        assertEquals(new BigDecimal("100_000"), fromAccount.getBalance());
        assertEquals(new BigDecimal("50_000"), toAccount.getBalance());
    }

    @Test
    void transfer_WhenValidTransfer_ShouldUpdateBalancesAndReturnSuccess() {
        // Given
        BigDecimal transferAmount = new BigDecimal("200_000");
        fromAccount.setBalance(new BigDecimal("500_000"));

        when(accountRepository.findById(1L)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(toAccount));
        when(accountRepository.save(any(Account.class)))
            .thenAnswer(invocation -> invocation.getArgument(0));

        // When
        TransactionResult result = accountService.transfer(1L, 2L, transferAmount);

        // Then
        assertNotNull(result);
        assertEquals("SUCCESS", result.getStatus());
        assertEquals(new BigDecimal("300_000"), result.getFromNewBalance());
        assertEquals(new BigDecimal("250_000"), result.getToNewBalance());
        assertEquals(new BigDecimal("500_000"), result.getFromOldBalance());
        assertEquals(new BigDecimal("50_000"), result.getToOldBalance());

        // Verify: gọi save() 2 lần
        verify(accountRepository, times(2)).save(any(Account.class));
    }

    @Test
    void transfer_WhenAccountNotFound_ShouldThrowException() {
        // Given
        when(accountRepository.findById(99L)).thenReturn(Optional.empty());
        when(accountRepository.findById(2L)).thenReturn(Optional.of(toAccount));

        // When & Then
        assertThrows(AccountNotFoundException.class,
            () -> accountService.transfer(99L, 2L, new BigDecimal("50_000")));

        verify(accountRepository, never()).save(any());
    }

    @Test
    void transfer_WhenAmountIsNegative_ShouldThrowException() {
        assertThrows(InvalidAmountException.class,
            () -> accountService.transfer(1L, 2L, new BigDecimal("-100_000")));
        verify(accountRepository, never()).findById(any());
    }

    @Test
    void transfer_WhenSameAccount_ShouldThrowException() {
        assertThrows(SameAccountTransferException.class,
            () -> accountService.transfer(1L, 1L, new BigDecimal("50_000")));
        verify(accountRepository, never()).findById(any());
    }
}
```

---

## 4. Tổng kết quy trình 3 vòng

| Vòng | Mục tiêu | Cải tiến chính |
|------|----------|---------------|
| **Vòng 1 — Robustness** | Chống lỗi | Null check, validate amount, check balance, BigDecimal, Custom exceptions, check same-account |
| **Vòng 2 — Maintainability** | Chuyên nghiệp hóa | `@Transactional` (ACID), `@Slf4j` logging, Optimistic Locking `@Version`, Clean Code tách method |
| **Vòng 3 — Context-specific** | Đầu ra chuẩn | `TransactionResult` DTO (trạng thái + số dư cũ/mới), JUnit 5 test cho fail và success case |
