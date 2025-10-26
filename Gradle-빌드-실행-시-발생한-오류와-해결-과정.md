 ### 문제 상황

  1. gradlew.bat CLASSPATH 오류
  Windows 환경에서 Gradle 빌드 실행 시 다음과 같은 오류 발생
  ```bash
  PS C:\Users\spdlq\OneDrive\Desktop\backend-test-v1> .\gradlew.bat build
  Error: -classpath requires class path specification
  Usage: java [options] <mainclass> [args...]
             (to execute a class)
     or  java [options] -jar <jarfile> [args...]
             (to execute a jar file)
  ```

<br>

2. .env 파일 로딩 실패

   - 애플리케이션 실행 시 환경 변수를 찾지 못하는 오류 발생  
     `Could not resolve placeholder 'TESTPG_API_KEY' in value "${TESTPG_API_KEY}"`

  ---
  ### 원인 분석

  1. gradlew.bat CLASSPATH 오류

     - gradlew.bat 파일에서 CLASSPATH 변수가 비어있음
     - -jar 옵션으로 Gradle Wrapper JAR를 실행하려 했으나, 정확한 실행 방식은 -classpath 옵션과 GradleWrapperMain 클래스 지정

<br>

  2. .env 파일 로딩 실패

     - 실행 시 working directory가 달라서 .env 파일을 찾지 못함

  ---
  ### 해결 방법

  **1. gradlew.bat 수정**

  수정 내용 1
```
  # 변경 전 (Line 73)
  set CLASSPATH=

  # 변경 후 (Line 73)
  set CLASSPATH=%APP_HOME%\gradle\wrapper\gradle-wrapper.jar
```

  수정 내용 2
```
  # 변경 전 (Line 77)
  "%JAVA_EXE%" %DEFAULT_JVM_OPTS% %JAVA_OPTS% %GRADLE_OPTS% "-Dorg.gradle.appname=%APP_BASE_NAME%" -jar 
  "%APP_HOME%\gradle\wrapper\gradle-wrapper.jar" %*

  # 변경 후 (Line 77)
  "%JAVA_EXE%" %DEFAULT_JVM_OPTS% %JAVA_OPTS% %GRADLE_OPTS% "-Dorg.gradle.appname=%APP_BASE_NAME%" -classpath "%CLASSPATH%" 
  org.gradle.wrapper.GradleWrapperMain %*
```

  변경 이유
  - Gradle Wrapper는 -jar 방식이 아닌 -classpath로 GradleWrapperMain 클래스를 실행해야 함
  - CLASSPATH에 wrapper JAR 경로를 명시적으로 설정

<br>
<br>

  **2. .env 파일 위치 변경**
변경 경로
```
~/.env -> ~/modules/bootstrap/api-payment-gateway/.env 
```
  
  대안  
  - 아래와 같이 application.yml에 명시적으로 설정 가능함. 그러나 상위 디렉토리 탐색에서 복잡성이 증가해 현재 대안 선택  
  ```
  spring:
    config:
      import: optional:file:../../../.env[.properties]
  ```

### 수정 (#6)  
docker-compose가 도입되면서 .env를 전역적으로 사용 할 수 있게하는것이 확장성이 높다고 판단되어 파일 위치를 수정하였습니다.  
application.yml을 비롯한 설정 파일에 명시적으로 경로 기재가 필요합니다.
