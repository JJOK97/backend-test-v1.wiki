## 개요  
> 사전 과제를 진행하며 빅스 페이먼츠와 함께하려면 어떤 개발자가 되어야 할지 깊이 고민해 보게 되었습니다.  
> 
> 특히 금융의 특수성을 고려할 때, 도메인에 대한 이해 없이는 높은 품질의 코드와 기능을 만들기 어렵다는 점을 깨달았습니다.  
> 그래서 서비스의 배경부터 시작하여, 각 아키텍처와 기능들이 '왜' 필요하고 '어떤 문제'를 해결해야 하는지 이해하려 노력했습니다.  
>  
> 하지만 이 과정에서 얻은 인사이트를 코드로만 남긴다면, 함께 일하는 동료들과 소통에서 병목으로 작용할 거라 판단했기에  
> 제가 작성한 코드의 맥락을 동료가 더 쉽게 파악할 수 있는 WIKI를 작성하고자 합니다.  
> 
> 이곳에는 프로젝트 배경 지식을 학습하며 깨달은 점과, 개발 과정에서 마주한 문제와 그 해결 과정을 담아냈습니다.
---


## Study
[1. 결제 비즈니스 모델의 이해](https://github.com/JJOK97/backend-test-v1/wiki/%EA%B2%B0%EC%A0%9C-%EB%B9%84%EC%A6%88%EB%8B%88%EC%8A%A4-%EB%AA%A8%EB%8D%B8-%EC%9D%B4%ED%95%B4)  
[2. 멀티 모듈과 헥사고널에 대한 이해 *](https://github.com/JJOK97/backend-test-v1/wiki/%EB%A9%80%ED%8B%B0-%EB%AA%A8%EB%93%88%EA%B3%BC-%ED%97%A5%EC%82%AC%EA%B3%A0%EB%84%90%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B4%ED%95%B4)  
[3. Kotlin + Spring와 Java + Spring의 비교 *](https://github.com/JJOK97/backend-test-v1/wiki/Java---Spring%EA%B3%BC-Kotlin---Spring%EC%9D%98-%EB%B9%84%EA%B5%90)  
[4. 테스트 품질을 높이기 위한 방법 *](https://github.com/JJOK97/backend-test-v1/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%92%88%EC%A7%88%EC%9D%84-%EB%86%92%EC%9D%B4%EA%B8%B0-%EC%9C%84%ED%95%9C-%EB%B0%A9%EB%B2%95)  
[5. GCM과 IV의 암호화 *](https://github.com/JJOK97/backend-test-v1/wiki/GCM%EA%B3%BC-IV%EC%9D%98-%EC%95%94%ED%98%B8%ED%99%94)  
[6. 커서 기반 페이지네이션의 이해 *](https://github.com/JJOK97/backend-test-v1/wiki/%EC%BB%A4%EC%84%9C-%EA%B8%B0%EB%B0%98-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%84%A4%EC%9D%B4%EC%85%98%EC%9D%98-%EC%9D%B4%ED%95%B4)   
[7. PG사 추가 시 전략 설계 과정 *](https://github.com/JJOK97/backend-test-v1/wiki/PG%EC%82%AC-%EC%B6%94%EA%B0%80-%EC%8B%9C-%EC%A0%84%EB%9E%B5-%EC%84%A4%EA%B3%84-%EA%B3%BC%EC%A0%95)  
[8. 로그와 메트릭을 활용한 운영지표 *](https://github.com/JJOK97/backend-test-v1/wiki/%EB%A1%9C%EA%B7%B8%EC%99%80-%EB%A9%94%ED%8A%B8%EB%A6%AD%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%9A%B4%EC%98%81%EC%A7%80%ED%91%9C)  
[9. MariaDB와 PostgreSQL 선택에 대한 고찰 *](https://github.com/JJOK97/backend-test-v1/wiki/Maria-DB%EC%99%80-PostgreSQL-%EC%84%A0%ED%83%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)   

<br>

## Trouble Shooting
[0. Commit Convention](https://github.com/JJOK97/backend-test-v1/wiki/Commit-Convention)  
[1. ktlint 문제 해결](https://github.com/JJOK97/backend-test-v1/wiki/ktlint-%EC%97%90%EB%9F%AC-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)  
[2. GCM 암호화 IV 재사용 오류](https://github.com/JJOK97/backend-test-v1/wiki/GCM-%EC%95%94%ED%98%B8%ED%99%94-IV-%EC%9E%AC%EC%82%AC%EC%9A%A9-%EC%98%A4%EB%A5%98)  
[3. Gradle 빌드시 발생한 오류와 해결 과정](https://github.com/JJOK97/backend-test-v1/wiki/Gradle-%EB%B9%8C%EB%93%9C-%EC%8B%A4%ED%96%89-%EC%8B%9C-%EB%B0%9C%EC%83%9D%ED%95%9C-%EC%98%A4%EB%A5%98%EC%99%80-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95)  
[4. MariaDB로 마이그레이션 중 기존 H2 설정과 충돌 문제 해결](https://github.com/JJOK97/backend-test-v1/wiki/MariaDB%EB%A1%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EC%A4%91-%EA%B8%B0%EC%A1%B4-H2-%EC%84%A4%EC%A0%95%EA%B3%BC-%EC%B6%A9%EB%8F%8C-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)  
[5. CRLF와 LF의 개행 문제](https://github.com/JJOK97/backend-test-v1/wiki/CRLF%EC%99%80-LF%EC%9D%98-%EA%B0%9C%ED%96%89-%EB%AC%B8%EC%A0%9C)  

<br>

---

>  `*` 표시는 곧 작성 및 수정 예정입니다