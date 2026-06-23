Dưới đây là bài phân tích lỗ hổng bảo mật/logic cùng quy trình thiết kế chuỗi Prompt cải tiến 3 vòng giúp đưa đoạn mã nguồn ngân hàng từ trạng thái "nguy hiểm" lên chuẩn Production bền vững.

---

## 1. PHÂN TÍCH CÁC LỖ HỔNG NGHIÊM TRỌNG CỦA MÃ NGUỒN BAN ĐẦU

Đoạn code của lập trình viên tập sự vi phạm hầu hết các nguyên tắc thiết kế hệ thống tài chính cốt lõi:

* **Thiếu quản lý giao dịch (No Transactions / Vi phạm ACID):** Lỗi nghiêm trọng nhất. Không có `@Transactional`. Nếu hệ thống sập hoặc xảy ra lỗi ngay sau dòng `accountRepository.save(from);`, tiền đã bị trừ ở tài khoản A nhưng tài khoản B chưa nhận được. Tiền của khách hàng sẽ "bốc hơi" khỏi hệ thống.
* **Lỗi tiềm ẩn NullPointerException (NPE):** Hàm `.orElse(null)` trả về `null` nếu không tìm thấy ID tài khoản. Ngay dòng tiếp theo, việc gọi `from.getBalance()` mà không kiểm tra `null` chắc chắn sẽ gây crash ứng dụng ở môi trường thực tế.
* **Sai số tiền tệ do dùng kiểu dữ liệu `double`:** Kiểu `double` sử dụng dấu phẩy động (floating-point representation) gây ra sai số làm tròn khi thực hiện các phép tính cộng/trừ tiền tệ. Trong ngân hàng, điều này dẫn đến việc lệch sổ sách kế toán.
* **Thiếu Validation dữ liệu đầu vào:** Hệ thống cho phép truyền `amount` là số âm (`amount <= 0`) hoặc tài khoản gửi không đủ số dư (`balance < amount`), dẫn đến việc tài khoản có thể bị âm tiền vô hạn hoặc thao tác hack chuyển tiền đảo ngược.
* **"Câm lặng" hoàn toàn (No Logging & Exception Handling):** Không có dòng `log` nào để ghi nhận vết giao dịch (audit trail). Khi xảy ra sự cố, đội ngũ vận hành (Ops) hoàn toàn không có dữ liệu để điều tra. Hệ thống cũng không bắt hay ném ra bất kỳ Exception tường minh nào để API lớp trên xử lý.

---

## 2. CHUỖI PROMPT CẢI TIẾN ĐẦU RA (3 VÒNG LIÊN TIẾP)

### Vòng 1: Tập trung vào Tính bền vững (Robustness Prompt)

> **Prompt:** "Hãy đóng vai trò là một Java Backend Tech Lead. Tôi có một hàm transfer tiền tệ. Nhiệm vụ của bạn ở vòng 1 là gọt giũa tính Robustness (bền vững và an toàn dữ liệu) cho hàm này.
> 1. Hãy đổi kiểu dữ liệu của `amount` và `balance` sang `BigDecimal` để tránh sai số tiền tệ.
> 2. Bổ sung kiểm tra Null phòng trường hợp không tìm thấy tài khoản trong DB (ném ra `AccountNotFoundException`).
> 3. Kiểm tra tính hợp lệ của số tiền chuyển: `amount` bắt buộc phải lớn hơn 0, nếu không hợp lệ ném `InvalidArgumentException`.
> 4. Kiểm tra số dư tài khoản nguồn: nếu tài khoản gửi không đủ số dư để thực hiện giao dịch, ném `InsufficientBalanceException`.
     > Đưa ra mã nguồn sau khi sửa đổi."
>
>

###  Vòng 2: Tập trung vào Khả năng bảo trì & Tính nguyên tử (Maintainability & Clean Code Prompt)

> **Prompt:** "Tiếp tục cải tiến từ mã nguồn ở vòng 1, mục tiêu vòng 2 là nâng cao Maintainability và tính toàn vẹn dữ liệu theo chuẩn Spring Boot.
> 1. Thêm Annotation `@Transactional(rollbackFor = Exception.class)` từ Spring Framework để đảm bảo tính nguyên tử (Atomicity), nếu xảy ra bất kỳ Exception nào trong quá trình chuyển, toàn bộ giao dịch phải được Rollback.
> 2. Sử dụng thư viện Lombok (áp dụng `@RequiredArgsConstructor` để Injection Repository thay vì viết Boilerplate code).
> 3. Tích hợp Log với `@Slf4j`. Hãy log thông tin rõ ràng ở cấp độ `info` khi bắt đầu giao dịch và thành công; log cấp độ `error` kèm thông tin tài khoản khi giao dịch thất bại.
     > Hãy xuất ra mã nguồn hoàn chỉnh của vòng này."
>
>

###  Vòng 3: Tinh chỉnh theo ngữ cảnh đặc thù & Kiểm thử (Context-specific Tuning & Unit Test Prompt)

> **Prompt:** "Đây là vòng gọt giũa cuối cùng để đưa code lên Production.
> 1. Thay vì hàm `void`, hãy thay đổi kiểu trả về của hàm `transfer` thành một đối tượng `TransactionResult` (chứa các trường: `transactionId` dạng String, `status` dạng Enum SUCCESS/FAILED, `timestamp` dạng LocalDateTime, và `message` dạng String).
> 2. Hãy viết một class kiểm thử độc lập sử dụng JUnit 5 và Mockito để test kịch bản: Chuyển tiền thất bại do tài khoản nguồn KHÔNG ĐỦ SỐ DƯ (`InsufficientBalanceException`). Đảm bảo mock đầy đủ hành vi của `AccountRepository` và kiểm tra xem hàm `save` có bị ngăn chặn gọi hay không (`verify` no interactions/no further saves)."
>
>

---

## 3. MÃ NGUỒN VÀ TEST CASE HOÀN CHỈNH SAU CẢI TIẾN

Dưới đây là toàn bộ mã nguồn nghiệp vụ và mã kiểm thử đã được tối ưu hóa toàn diện sau khi trải qua chuỗi 3 vòng xử lý của AI.

###  3.1. Mã nguồn nghiệp vụ (`AccountService.java` và các Class bổ trợ)

```java
package com.bank.service;

import com.bank.exception.AccountNotFoundException;
import com.bank.exception.InvalidArgumentException;
import com.bank.exception.InsufficientBalanceException;
import com.bank.model.Account;
import com.bank.model.TransactionResult;
import com.bank.model.TransactionStatus;
import com.bank.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    /**
     * Thực hiện chuyển tiền bất đồng bộ/đồng bộ giữa 2 tài khoản.
     * Đảm bảo tính ACID tuyệt đối thông qua @Transactional.
     */
    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TX: {}] Bắt đầu yêu cầu chuyển số tiền: {} VND từ Tài khoản ID: {} sang Tài khoản ID: {}", 
                txId, amount, fromAccountId, toAccountId);

        try {
            // 1. Validation: Kiểm tra số tiền hợp lệ
            if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
                throw new InvalidArgumentException("Số tiền chuyển giao dịch phải lớn hơn 0");
            }

            // 2. Validation: Kiểm tra sự tồn tại của hai tài khoản
            Account fromAccount = accountRepository.findById(fromAccountId)
                    .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản nguồn ID: " + fromAccountId));

            Account toAccount = accountRepository.findById(toAccountId)
                    .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản đích ID: " + toAccountId));

            // 3. Validation: Kiểm tra số dư khả dụng
            if (fromAccount.getBalance().compareTo(amount) < 0) {
                throw new InsufficientBalanceException(
                        String.format("Tài khoản %d không đủ số dư. Hiện tại: %s, Yêu cầu: %s", 
                                fromAccountId, fromAccount.getBalance(), amount)
                );
            }

            // 4. Thực thi trừ/cộng tiền lũy tiến an toàn
            fromAccount.setBalance(fromAccount.getBalance().subtract(amount));
            toAccount.setBalance(toAccount.getBalance().add(amount));

            // 5. Cập nhật trạng thái xuống Database
            accountRepository.save(fromAccount);
            accountRepository.save(toAccount);

            log.info("[TX: {}] Giao dịch chuyển tiền thành công hoàn toàn.", txId);
            
            return TransactionResult.builder()
                    .transactionId(txId)
                    .status(TransactionStatus.SUCCESS)
                    .timestamp(LocalDateTime.now())
                    .message("Giao dịch chuyển tiền thành công.")
                    .build();

        } catch (Exception ex) {
            log.error("[TX: {}] Giao dịch thất bại do lỗi: {}. Hệ thống tự động kích hoạt Rollback dữ liệu.", txId, ex.getMessage());
            // Ném ngược lại Exception để kích hoạt cơ chế Spring @Transactional Rollback
            throw ex; 
        }
    }
}

```

```java
package com.bank.model;

import lombok.Builder;
import lombok.Getter;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Getter
@Builder
public class TransactionResult {
    private final String transactionId;
    private final TransactionStatus status;
    private final LocalDateTime timestamp;
    private final String message;
}

```

---

###  3.2. Mã nguồn Unit Test (`AccountServiceTest.java`)

Đoạn mã JUnit 5 kết hợp Mockito dùng để kiểm thử nghiêm ngặt kịch bản giao dịch thất bại do lỗi không đủ số dư, đảm bảo tính toàn vẹn của Mocking.

```java
package com.bank.service;

import com.bank.exception.InsufficientBalanceException;
import com.bank.model.Account;
import com.bank.repository.AccountRepository;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    @DisplayName("Chuyển tiền thất bại khi số dư tài khoản nguồn không đủ - Phải ném InsufficientBalanceException")
    void transfer_ShouldThrowInsufficientBalanceException_WhenBalanceIsLessThanAmount() {
        // Arrange (Chuẩn bị dữ liệu Mock giả định)
        Long fromId = 1L;
        Long toId = 2L;
        BigDecimal transferAmount = new BigDecimal("5000000"); // Yêu cầu chuyển 5 triệu

        Account mockFromAccount = new Account();
        mockFromAccount.setId(fromId);
        mockFromAccount.setBalance(new BigDecimal("2000000")); // Tài khoản chỉ có 2 triệu

        Account mockToAccount = new Account();
        mockToAccount.setId(toId);
        mockToAccount.setBalance(new BigDecimal("10000000"));

        // Định hình hành vi giải quyết của Mock Repository
        when(accountRepository.findById(fromId)).thenReturn(Optional.of(mockFromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(mockToAccount));

        // Act & Assert (Thực thi hành vi và Kiểm tra ngoại lệ)
        InsufficientBalanceException exception = assertThrows(InsufficientBalanceException.class, () -> {
            accountService.transfer(fromId, toId, transferAmount);
        });

        // Xác thực thông điệp Exception chứa đúng nội dung nghiệp vụ lỗi
        assertTrue(exception.getMessage().contains("không đủ số dư"));

        // Bảo mật: Xác minh rằng hệ thống CHƯA TỪNG gọi hàm save() để thay đổi DB khi dính lỗi logic
        verify(accountRepository, never()).save(any(Account.class));
    }
}

```