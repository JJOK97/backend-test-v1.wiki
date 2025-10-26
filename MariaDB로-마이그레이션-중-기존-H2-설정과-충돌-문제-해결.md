### 개요

테스트 실행 시 ` org.h2.jdbc.JdbcSQLSyntaxErrorException` 오류 발생   
@DataJpaTest를 사용하는 통합 테스트가 MariaDB 대신 H2를 찾으려고 시도  

<br>

---

### 해결 과정

방법 1 : 테스트용 application.yml 추가   
   - modules/infrastructure/persistence/src/test/resources/application.yml 생성   
   - MariaDB 설정 추가   
   - 실패 : 실행 중인 MariaDB를 공유하면 테스트 격리 문제 발생   

방법 2 : Testcontainers 도입  
 
   - MariaDbTestBase 추상 클래스 생성   
   - 각 테스트마다 독립적인 MariaDB 컨테이너 생성 후 삭제   
   - 테스트 격리 보장 + 로컬 DB 영향 없음   