## 개요
  
1. 파일 끝 newline 없음 → 모든 파일은 빈 줄로 끝나야 함
2. import 순서 잘못됨 → 알파벳 순서 (프로젝트 → kotlin → org → java)
3. wildcard import → import foo.* 금지, 명시적 import 사용
4. 콤마 뒤 공백 없음 → (2024,1,1) → (2024, 1, 1)
5. 연속된 빈 줄 → 빈 줄은 1개만
6. 줄 끝 공백 → trailing space 제거

---

### 수정 (#3)
ktlint를 활용하여 자동으로 수정하자..!