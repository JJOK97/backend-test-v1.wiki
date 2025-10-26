### 문제
   - Windows 환경에서 파일 저장 시 CRLF로 변환
   - .kts 파일 한 줄만 수정해도 전체 파일이 변경된 것처럼 표시

### 해결
   - .gitattributes 파일 추가
     ```
      * text=auto

      # Kotlin files
      *.kt text eol=lf
      *.kts text eol=lf

      # Gradle files
      *.gradle text eol=lf
      gradle-wrapper.properties text eol=lf

      # Config files
      *.yml text eol=lf
      *.yaml text eol=lf
      *.properties text eol=lf
      *.xml text eol=lf
      *.json text eol=lf

      # Shell scripts
      *.sh text eol=lf
      gradlew text eol=lf

      # SQL files
      *.sql text eol=lf

      # Markdown files
      *.md text eol=lf
     ```
     