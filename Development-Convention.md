### 1. Commit Message
🔗 **Template**
```
Refactor: 중복되는 DB 연결 로직을 싱글톤 패턴으로 분리               // 50자 이내, 대문자로 시작, 마침표 제거, 현재형/명령문

- 서비스 레이어마다 흩어져 있던 Connection 코드를 DBContext로 통합   // 필수x, 개발 이유 설명
- 코드 가독성 향상 및 리소스 낭비 방지
```
| Type | 설명 | 예시 |
|----|----------|-------|
| Feat | 새로운 기능 개발 | `Feat: 네이버 로그인 API 연동` |
| Fix | 버그 수정 | `Fix: 로그인 시 토큰 만료 에러 해결` |
| Docs | 문서(README, API 문서 등) 수정 | `Docs: API 명세서 최신화` |
| Style | 코드 포맷팅, UI 스타일 변경 (로직 변경 X) | `Style: Prettier 적용 및 린트 에러 수정` |
| Refactor| 코드 리팩토링(기능 변경 없이 구조만 개선) | `Refactor: 중복된 인증 로직 유틸화` |
| Test | 테스트 코드 작성 및 수정 | `Test: 회원가입>  서비스 단위 테스트 추가` |
| Chore | 빌드 설정, 패키지 관리, 환경 설정 변경 | `Chore: dotenv 라이브러리 추가` |

---

### 2. Git Branch
🔗 work flow 전략: **_Github Flow_**
> 충돌 확률이 적고 지속적 배포 환경에 최적화된 개인 프로젝트의 특성에 맞춤<br>
> 속도감 있는 개발 리듬 및 빠른 피드백 위함

🔗 **구성**
* `mian` 브랜치 : 상용 환경에 배포되는 최신 상태 코드. 직접적인 커밋 금지
* 하위 브랜치(`feature` 브랜치) : 코드 수정을 위해 main에서 분기한 브랜치

🔗 **하위 브랜치 명명 규칙**
> 멀티모듈 구조를 반영하여 **계층형 구조(`접두어/모듈명/상세내용`)** 사용
* 모듈명: `booking`, `waiting`, `read`, `payment` (공통 작업은 `root` 사용)<br>
* 상세내용: 소문자와 하이픈(-)을 사용하여 작업 단위 명시<br>

| 접두어 | 설명 | 예시 |
|----|----------|-------|
| feat | 새로운 기능 개발 | `feat/oauth-naver` |
| fix | 버그 수정 | `fix/login-error` |
| docs | 문서(README, API 문서 등) 수정 | `docs/update-readme` |
| style | 코드 포맷팅, UI 스타일 변경 (로직 변경 X) | `style/fix-margin` |
| refactor| 코드 리팩토링(기능 변경 없이 구조만 개선) | `refactor/clean-auth-logic` |
| test | 테스트 코드 작성 및 수정 | `test/user-service-test` |
| chore | 빌드 설정, 패키지 관리, 환경 설정 변경 | `chore/add-dotenv` |

---

### 3. Pull Request
* 작업 로그 확보: 혼자 작업하더라도 `main` merge 시 PR을 날리는 습관 들이기
* 개발 내용 & 간단한 코드 리뷰 작성
* PR Template 활용