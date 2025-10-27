> [결제 비즈니스 모델 이해](https://github.com/JJOK97/backend-test-v1/wiki/%EA%B2%B0%EC%A0%9C-%EB%B9%84%EC%A6%88%EB%8B%88%EC%8A%A4-%EB%AA%A8%EB%8D%B8-%EC%9D%B4%ED%95%B4) 자료가 해당 문제 해결에 큰 도움이 되었습니다.

---

### 1. 배경
> 초기의 결제 시스템은 MockPgClient와 TestPgClient 두 개의 PG만을 지원하고 있습니다.  
> 그러나 이러한 단일 PG 구조는 여러 운영상의 문제를 야기하고 있습니다.  
>  
> 첫째, PG 장애에 대한 대응이 불가능합니다. 만약 현재 사용 중인 PG에 장애가 발생하면 결제 서비스 전체가 중단됩니다.  
> 이는 비즈니스 연속성 측면에서 치명적인 위험 요소입니다.  
> 
> 둘째, 제휴사별로 독립적인 PG를 설정할 수 없습니다. 예를 들어, A 음식점은 낮은 수수료의 PG를 원하고 B 음식점은 정산이 빠른 PG를 원할 수 있습니다.   
> 하지만 현재 구조에서는 모든 제휴사가 동일한 PG를 사용해야 합니다.  
>
> 셋째, PG 전환이 매우 어렵습니다. 새로운 PG로 전환하거나 기존 PG를 변경하려면 코드를 수정하고 재배포해야 합니다.  
> 이는 시간과 비용이 많이 소모되며, 배포 과정에서 서비스 중단이 발생할 수 있습니다.  
> 
> 마지막으로, 비즈니스 요구사항 변화에 유연하게 대응할 수 없습니다. 
> 시장 상황에 따라 빠르게 PG를 추가하거나 변경해야 하는 상황에서 현재 구조는 발목을 잡는 요소가 됩니다.   

<br>

### 2. 해결해야 할 과제
1. 다중 PG 지원
2. PG 장애 시 자동으로 다음 PG 선택
3. 제휴사별 독립적인 PG 관리
4. 운영 중 PG 추가/변경 가능

<br>

### 3. 문제 해결을 위한 대안

**1. DB 기반 + 동적 선택 (선택)**
   - 장점:
      1. 제휴사별 독립적 설정
      2. 우선순위 기반 Failover 자동화
      3. 운영 중 실시간 변경 가능
   - 단점:
      - DB 조회 오버헤드  

**2. Circuit Breaker 패턴**
   - 장점: 실패하는 PG를 일정 시간 차단
   - 단점: simple failover에 비해 구현 복잡도 높음  

**3. Load Balancing (여러 PG 동시 사용)**
  - 장점: 부하 분산
  - 단점: 복잡도 증가, 비용 증가

<br>

---

## 구현 과정

### 1. 도메인 모델 설정
   ```kotlin
   PgType
      - enum을 통해 Mock, Test, DUMMY로 변수 안정성 확보

   enum class PgType {
      MOCK,
      TEST_PG,
      DUMMY_PAY
   }
   ```

   ### 수정
   - 기존에는 빠른 개발을 위해 pg_mapping 테에블에 pgtype으로 구분을 하였으나,  
   추 후의 확장을 고려해 pg 테이블로 분리작업을 완료하였습니다.
   

<br>

### 2. 영속성 계층
   ```kotlin
   스키마
   - (partner_id, priority) 복합 인덱스  
   → 제휴사별 우선순위 조회 최적화

   CREATE TABLE partner_pg_mapping (
      id BIGINT PRIMARY KEY AUTO_INCREMENT,
      partner_id BIGINT NOT NULL,
      pg_type ENUM('MOCK', 'TEST_PG', 'DUMMY_PAY'),
      priority INT NOT NULL,
      is_active BOOLEAN NOT NULL DEFAULT true,
      INDEX idx_partner_priority (partner_id, priority)
   );
   ```

<br>

### 3. 시드 데이터 설정
   ```kotlin
   DataInitializer
   - priority 설정

   pgMappingRepo.save(PgMappingEntity(
       partnerId = p1.id!!,
       pgType = PgType.MOCK,
       priority = 1
   ))
   ```

<br>

### 4. PgClientSelecotr

   ```kotlin
   fun approveWithFailover(partnerId: Long, request: PgApproveRequest): PgApproveResult {
      // 1. DB에서 제휴사의 활성화된 PG 매핑을 우선순위 순으로 조회
      val mappings = pgMappingRepository.findActiveByPartnerIdOrderByPriority(partnerId)

      // 매핑이 없으면 즉시 실패
      if (mappings.isEmpty()) {
          throw IllegalStateException("제휴사 $partnerId 에 대한 PG 매핑이 없습니다")
      }

      // 2. 실패한 PG 추적용
      val failedPgs = mutableListOf<String>()

      // 3. 우선순위대로 PG 시도
      for (mapping in mappings) {
          // 매핑된 타입의 PG Client 찾기
          val pgClient = pgClients.find { it.type == mapping.pgType }

          // 구현체가 없으면 스킵
          if (pgClient == null) {
              failedPgs.add("${mapping.pgType}(구현체 없음)")
              continue
          }

          try {
              // PG 승인 시도
              val result = pgClient.approve(request)
              return result  // 성공하면 즉시 반환
          } catch (e: Exception) {
              // 실패하면 다음 PG로
              failedPgs.add("${mapping.pgType}(${e.message})")
          }
      }

      // 4. 모든 PG 실패
         throw IllegalStateException(
         "제휴사 $partnerId 의 모든 PG 승인 실패. 시도한 PG: $failedPgs"
      )
   }
   ```


  **구현 시 고려 사항**

  1. PG 선택 시점
     - 매 요청마다 DB에서 매핑을 조회할 것인가?
     - 캐싱을 도입할 것인가?
     - 결정: 일단 매 요청마다 조회 (향후 Redis 등으로 캐싱 최적화 가능)

  2. 실패 처리
     - 어떤 예외를 Failover 대상으로 볼 것인가?
     - 모든 예외를 Failover? 특정 예외만?
     - 결정: 모든 예외를 Failover 대상으로 (안전한 선택)  

<br>

   **장애 대응을 위한 로깅**
   ```kotlin
   logger.info("[PG 선택] 제휴사 ID: $partnerId")
   logger.info("[PG 매핑 조회] 활성화된 PG 매핑 ${mappings.size}개 발견")

   mappings.forEachIndexed { index, mapping ->
      logger.info("  ${index + 1}순위: ${mapping.pgType} (우선순위: ${mapping.priority})")
   }

   for ((index, mapping) in mappings.withIndex()) {
      logger.info("[${index + 1}순위 ${mapping.pgType}] 결제 승인 시도 중...")

      try {
         val result = pgClient.approve(request)
         logger.info("[${index + 1}순위 ${mapping.pgType}] ✓ 승인 성공!")
         logger.info("  - 승인번호: ${result.approvalCode}")
         return result
      } catch (e: Exception) {
         logger.warn("[${index + 1}순위 ${mapping.pgType}] ✗ 승인 실패: ${e.message}")
         logger.info("[Failover] ${index + 2}순위 PG로 재시도합니다...")
      }
   }
   ```

  **로깅으로 얻는 이점**
  1. 운영 중 Failover 발생 즉시 감지
  2. 어느 PG에서 문제가 생겼는지 추적
  3. 장애 대응 시간 단축
  4. 통계 데이터 수집 가능 (어떤 PG가 자주 실패하는지)

<br>

### 5. 검증 결과

`PgClientSelectorFailoverTest > 4 tests PASSED` 

   - 우선순위 1순위 PG로 결제 승인 성공
   - 우선순위대로 여러 PG 정렬 조회
   - 비활성화된 PG 스킵
   - 매핑 없는 제휴사 예외 발생

<br>

### 6. 아키텍처 준수
포트-어댑터 패턴
   - PgClientOutPort (포트)
   - MockPgClient, DummyPayClient, TestPgClient (어댑터)
   - PgMappingOutPort (포트)
   - PgMappingPersistenceAdapter (어댑터)

멀티모듈 경계
   - Domain: PgType, PgMapping (순수 도메인)
   - Application: PgClientSelector (유스케이스)
   - Infrastructure: PgMappingPersistenceAdapter (영속성)
   - External: PgClient 구현체들 (외부 연동)

