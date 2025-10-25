## 문제 상황

### 에러 메시지
```
java.security.InvalidAlgorithmParameterException: Cannot reuse iv for GCM encryption
    at com.sun.crypto.provider.GaloisCounterMode.init(GaloisCounterMode.java:162)
    at im.bigs.pg.external.pg.AesGcmEncryption.encrypt(AesGcmEncryption.kt:23)
```

### 발생 시점
- TestPG API 결제 승인 요청 시 AES-256-GCM 암호화 중 발생
- 첫 번째 요청은 성공하나, 두 번째 요청부터 에러 발생

---

## 원인 분석

### 1. GCM(Galois/Counter Mode)이란?

**AES-GCM**은 암호화와 무결성 검증을 동시에 제공하는 인증 암호화 모드이다.

- **암호화**: 평문을 읽을 수 없는 암호문으로 변환
- **무결성 검증**: 데이터 변조 여부를 확인하는 인증 태그(Authentication Tag) 생성
- **성능**: 병렬 처리 가능, TLS 1.3 표준 암호화 방식

### 2. IV(Initialization Vector)의 역할

기존의 IV는 동일한 평문을 암호화해도 매번 다른 암호문이 생성되도록 하는 랜덤 값이다.  

```
평문: "1111111111111111"
Key: (동일)

IV #1: abc123 → 암호문: xF7gH2kL9...
IV #2: def456 → 암호문: yK9mP5nQ8...  (완전히 다름)
```  

**그러나 Test PG API에 의해 고정된 IV를 제공받음으로서 문제가 발생하였다.**

### 4. 문제가 된 코드

**AS-IS**
```kotlin
@Component
class TestPgClient(...) {
    private val encryption = AesGcmEncryption(apiKey, iv)
}

class AesGcmEncryption(
    private val apiKey: String,
    private val ivBase64Url: String,
) {
    private val cipher = Cipher.getInstance("AES/GCM/NoPadding")  // singleton처럼 고정된 객체를 유지

    fun encrypt(plainText: String): String {
        val iv = Base64.getUrlDecoder().decode(ivBase64Url)  // Test PG API에 의해 고정된 IV를 제공함
        val gcmSpec = GCMParameterSpec(128, iv)
        cipher.init(Cipher.ENCRYPT_MODE, secretKey, gcmSpec)  // 재사용 시도 X
        // ...
    }
}
```

**문제점:**
1. `Cipher` 인스턴스를 클래스 필드로 선언
2. TestPG API 요구사항으로 IV가 고정값
3. 여러 요청에서 동일한 Cipher 객체를 같은 IV로 재초기화 시도
4. Java Cipher가 보안상 이를 차단 → 예외 발생

---

## 해결 방법

### TO-BE

```kotlin
class AesGcmEncryption(
    private val apiKey: String,
    private val ivBase64Url: String,
) {
    fun encrypt(plainText: String): String {
        // 매 요청마다 새로운 Cipher 인스턴스 생성
        val cipher = Cipher.getInstance("AES/GCM/NoPadding")

        val keyBytes = MessageDigest.getInstance("SHA-256")
            .digest(apiKey.toByteArray(Charsets.UTF_8))
        val secretKey = SecretKeySpec(keyBytes, "AES")

        val iv = Base64.getUrlDecoder().decode(ivBase64Url)
        val gcmSpec = GCMParameterSpec(128, iv)
        cipher.init(Cipher.ENCRYPT_MODE, secretKey, gcmSpec)

        val encrypted = cipher.doFinal(plainText.toByteArray(Charsets.UTF_8))

        return Base64.getUrlEncoder().withoutPadding().encodeToString(encrypted)
    }
}
```

**변경 사항:**
- `private val cipher` 필드 삭제
- `encrypt()` 메서드 내부에서 Cipher 인스턴스 생성

---

## 참고 자료

### 표준 문서
- [NIST SP 800-38D: GCM 사용 가이드](https://csrc.nist.gov/publications/detail/sp/800-38d/final)
- [RFC 5116: AEAD Cipher Modes](https://datatracker.ietf.org/doc/html/rfc5116)

### 보안 권고
- OWASP: [Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- 금융보안원: 전자금융거래 암호화 가이드라인

### 성능 최적화
- [Google Conscrypt: High-performance crypto library](https://github.com/google/conscrypt)
- [Intel AES-NI: Hardware acceleration](https://www.intel.com/content/www/us/en/architecture-and-technology/advanced-encryption-standard-aes/data-protection-aes-general-technology.html)

---

## 요약

| 구분 | 내용 |
|-----|------|
| **문제** | 고정 IV로 Cipher 인스턴스 재사용 시 GCM 보안 정책 위반 |
| **원인** | TestPG API의 고정 IV 요구사항 + Cipher 필드 재사용 |
| **해결** | Cipher를 매 요청마다 새로 생성 |
| **현업 적용 방안** | 랜덤 IV 생성 + IV를 암호문과 함께 전송 |
