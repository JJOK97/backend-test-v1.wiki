### 배경

> 올해 초 읽었던 우아한 테크 블로그의 [Java 레거시 시스템을 Kotlin으로 전환한 이야기](https://techblog.woowahan.com/22586/) 글을 보며  
> 한번 쯤은 Kotlin으로 서버를 구현해보고 싶었는데, 이렇게 빠르게 기회가 올 줄은 상상도 못했습니다.  
> 
> 과제를 진행하며 익숙하지 못한 문법 덕에 많은 시행착오를 겪었으며, 이를 통해 얻게 된 인사이트를 공유하고자 합니다.

---

### Kotlin + Spring이 효율적인 이유

### 1. 생성자 주입 간소화

Kotlin은 불필요한 보일러플레이트를 줄이는 데 탁월합니다.  
```kotlin
@Service
class PaymentService(
    private val partnerRepository: PartnerOutPort,
    private val feePolicyRepository: FeePolicyOutPort,
    private val paymentRepository: PaymentOutPort,
    private val pgClientSelector: PgClientSelector,
) : PaymentUseCase
```

클래스 선언부에서 필드 선언, 생성자, 의존성 주입을 동시에 처리합니다.  
별도의 @Autowired나 생성자 작성이 필요 없습니다.

---

### 2. Data Class로 DTO 간소화

Kotlin의 data class는 DTO 설계의 복잡함을 획기적으로 줄입니다. 
 
```kotlin
data class PaymentCommand(
    val partnerId: Long,
    val amount: BigDecimal,
    val cardBin: String? = null,
    val cardLast4: String? = null,
    val productName: String? = null,
)
```

`equals()`, `hashCode()`, `toString()`, `copy()` 메서드를 자동 생성하므로 Lombok이 필요하지 않습니다.   
코드가 단순해지고 유지보수성이 높아집니다.

---

### 3. Null 안전성

Kotlin의 핵심 철학 중 하나는 “Null로부터의 해방”입니다.  
NullPointerException(NPE)을 언어 차원에서 방지하기 위해, Kotlin은 타입 시스템에 “nullable” 여부를 명시적으로 포함시켰습니다.  

```kotlin
val partner = partnerRepository.findById(command.partnerId)
    ?: throw IllegalArgumentException("제휴사를 찾을 수 없습니다: ${command.partnerId}")
require(partner.active) { "비활성화된 제휴사입니다: ${partner.id}" }
```

Elvis 연산자(`?:`)와 `require()`를 활용하면 null 처리와 검증 로직을 명확하고 직관적으로 표현할 수 있습니다.

---

### 4. Extension Function
Kotlin은 기존 클래스에 새로운 기능을 자연스럽게 추가할 수 있습니다.  
Mapper 클래스 없이도 객체 변환 로직을 깔끔하게 정의할 수 있습니다.  
```kotlin
private fun Payment.toEntity() =
    PaymentEntity(
        id = this.id,
        partnerId = this.partnerId,
        amount = this.amount,
        // ...
    )

private fun PaymentEntity.toDomain() = Payment(/* ... */)

// 사용
override fun save(payment: Payment): Payment =
    repo.save(payment.toEntity()).toDomain()
```

함수형 스타일로 읽히는 변환 로직은 가독성과 유지보수성을 크게 높입니다.  

---

### 5. 간결한 컬렉션 함수

Kotlin의 컬렉션 함수는 Stream API보다 간결하고 직관적입니다.
```kotlin
mappings.forEachIndexed { index, mapping ->
    logger.info("  ${index + 1}순위: ${mapping.pgType}")
}

val items = list.map { it.toDomain() }
```

---

6. McokK
Kotlin의 `final class`, `non-null` 타입 특성 때문에 Java의 Mockito보다 MockK가 자연스럽습니다.
람다 기반 문법으로 가독성이 높고, null-safe합니다.

```kotlin
class PaymentServiceTest {
    private val partnerRepository = mockk<PartnerOutPort>()
    private val paymentService = PaymentService(partnerRepository, /* ... */)

    @Test
    fun `비활성 제휴사면 예외 발생`() {
        every { partnerRepository.findById(any()) } returns Partner(active = false)
        assertFailsWith<IllegalArgumentException> {
            paymentService.pay(PaymentCommand(1, BigDecimal.TEN))
        }
    }
}
```

---

### 결론

> Kotlin의 큰 장점은 코드 간소화를 통한 가독성 증가와 Null과 관련된 안정성이였습니다. 이는 복잡한 금융 도메인에 아주 큰 장점으로 작용함을 깨달았습니다.  
>  
> 또한 MockK나 ktlint 등의 도구들은 정확하게 사용하는데 시간은 걸렸으나, 점차 이해를 하고 난 후 최고의 효율성을 가진 도구라는 것을 알게 되었습니다.
