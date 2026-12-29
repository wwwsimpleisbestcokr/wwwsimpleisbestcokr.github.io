# Simple is Best 개발자 홈페이지

[개발자 홈페이지](https://wwwsimpleisbestcokr.github.io/)에서 운영하는 앱을 소개하고 플랫폼별 개인정보처리방침, 사용 가이드와 고객지원을 제공합니다.

- [GitHub 저장소](https://github.com/wwwsimpleisbestcokr/wwwsimpleisbestcokr.github.io)의 기본 브랜치는 `main`입니다.
- GitHub Pages로 배포합니다. HTML, CSS, SVG와 필요한 최소한의 JavaScript를 사용하며 별도 빌드 과정은 없습니다.
- 문의는 [www.simpleisbest.co.kr@gmail.com](mailto:www.simpleisbest.co.kr@gmail.com)으로 보내 주세요.

## Android 앱과 공식 페이지

| 앱 | 소개 | Android 개인정보처리방침 | 사용 가이드·고객지원 |
| --- | --- | --- | --- |
| 스위치메이트 (SwitchMate) | 블루투스 스마트 스위치 호환 리모컨 | [개인정보처리방침](https://wwwsimpleisbestcokr.github.io/switchmate/android/privacy/) | [Android 가이드](https://wwwsimpleisbestcokr.github.io/switchmate/android/guide/) |
| 한주갈피 (Weekly Steps) | 주간 목표 및 할 일 관리 | [개인정보처리방침](https://wwwsimpleisbestcokr.github.io/weekly-steps/android/privacy/) | — |
| 행운디 (Haengundi) | 행성 운석 디펜스 게임 | [개인정보처리방침](https://wwwsimpleisbestcokr.github.io/haengundi/android/privacy/) | — |
| 집카이브 (JipKive) · 공개 준비 | 개인 서버의 사진·파일 관리와 그룹별 사진 공유 | [개인정보처리방침 원본](jipkive/android/privacy/index.html) | [고객지원 원본](jipkive/android/support/index.html) |

스위치메이트, 한주갈피, 행운디의 개인정보처리방침 주소는 Google Play Console과 기존 앱에서 사용하므로 유지합니다. 행운디는 같은 정책 페이지에서 무광고 버전과 광고 포함 버전의 안내를 구분합니다.

## 집카이브 (JipKive) Android 공개 준비

호환되는 개인 서버 주소와 관리자가 발급한 계정이 필요합니다. 계정 삭제 절차와 백업 보관 기간은 각 서버 운영자가 정합니다. 앱 지원과 개인정보 문의는 사이트 공용 이메일로 받고, 문의 메일과 첨부파일은 답변 완료 후 30일 이내에 삭제합니다.

| 용도 | 게시 예정 주소 |
| --- | --- |
| Google Play 지원 웹사이트 | `https://wwwsimpleisbestcokr.github.io/jipkive/android/support/` |
| Google Play 및 앱 내 개인정보처리방침 | `https://wwwsimpleisbestcokr.github.io/jipkive/android/privacy/` |

두 페이지는 한국어가 기본이며 `#en`으로 영문 본문에 바로 연결할 수 있습니다. 홈페이지의 앱 카드 앵커는 `/#jipkive`입니다.

- 새 안내는 게시 권한이 있는 그룹을 하나 이상 선택하는 Android 버전을 기준으로 합니다. 확인한 0.1.0 (1)에는 그룹 선택 기능이 없습니다. 게시 전 대상 빌드와 서버에서 공유 대상 선택, 갱신 시 대상 교체, 공유 해제를 확인합니다.
- 게시 승인 후 홈페이지 카드와 두 페이지를 함께 배포합니다. 비공개 테스트 중에는 설치 링크를 제공하지 않습니다.

## 스위치메이트 iOS 첫 출시 준비

Android 영문명은 SwitchMate, iOS 영문명은 SwitchFriend입니다. 두 플랫폼 모두 기존 `switchmate/` 경로를 사용합니다. 홈페이지에는 iOS 안내 페이지만 연결하며 App Store 다운로드 링크는 출시 후 확인합니다.

| App Store Connect 항목 | 게시 예정 주소 |
| --- | --- |
| 개인정보 처리방침 URL | https://wwwsimpleisbestcokr.github.io/switchmate/ios/privacy/ |
| 지원 URL | https://wwwsimpleisbestcokr.github.io/switchmate/ios/support/ |

- iOS 앱의 `SwitchFriendViewModel.privacyPolicyURL`에 위 방침 주소가 연결되어 있습니다. 게시 후 앱의 ‘문제 해결 · FAQ’에서 확인합니다.
- 시행일은 첫 공개 배포일입니다. 날짜가 확정되면 [방침](switchmate/ios/privacy/index.html)의 `effective-date`에 한·영 공통 날짜를 표시합니다.
- 배포 빌드의 App Groups 공유, iCloud 복원·직접 이전, 광고 SDK와 UMP 설정을 확인하고 방침 및 App Store 개인정보 공개 답변과 대조합니다.
- [Apple 심사 지침 5.1.1](https://developer.apple.com/app-store/review/guidelines/#privacy)에 따라 실제 광고·동의 관리 파트너 목록과 적용 약관에서 동등한 보호, 보관·삭제 및 철회 절차를 확인합니다. 확인 후 한·영 방침에 보호 수준을 명시적으로 확약합니다.
- AdMob·UMP와 Gmail 각각에 대해 [개인정보 보호법 제28조의8](https://www.law.go.kr/LSW/lsLinkCommonInfo.do?chrClsCd=010202&lsJoLnkSeq=1034516307)의 적용 여부와 이전 근거를 확인합니다. 이전 항목, 국가, 시기·방법, 수령 법인과 연락처, 이용 목적과 보유·이용 기간, 거부 방법·절차와 영향을 확인해 필요한 고지와 별도 동의 절차를 반영합니다. 현재 국외 처리 가능성 안내나 UMP 표시만으로 이 검토를 마친 것으로 보지 않습니다.

## 파일과 URL 관리

| 경로 | 역할 |
| --- | --- |
| [index.html](index.html) | 앱 소개, 플랫폼별 공개 페이지 링크, 개발자 문의 |
| [app-ads.txt](app-ads.txt) | 여러 앱에서 공유하는 광고 인증 파일 |
| `{app-name}/cover.svg` | 앱별 대표 일러스트 (480 × 270, 16:9) |
| `{app-name}/{platform}/{page-type}/index.html` | 플랫폼별 독립 페이지 |
| `{app-name}/ios/.gitkeep` | 안내 페이지가 없는 앱의 빈 iOS 디렉터리 유지 |

앱 디렉터리명에는 영문 소문자와 하이픈을 사용합니다. 플랫폼은 `android`와 `ios`로 구분합니다. 공개 URL에서는 `index.html`을 생략하고 마지막 `/`를 유지합니다.

필요한 페이지만 만듭니다. 페이지 유형은 `privacy`(개인정보처리방침), `terms`(이용약관), `support`(고객지원), `guide`(사용 가이드), `faq`(자주 묻는 질문), `delete-account`(계정 및 데이터 삭제 안내)입니다.

### 기존 주소 호환성

기존 앱과 외부 링크를 위해 아래 파일을 유지합니다.

| 기존 파일 | 기존 공개 경로 | 이동 대상 |
| --- | --- | --- |
| [privacy-policy.html](privacy-policy.html) | `/privacy-policy.html` | `/switchmate/android/privacy/` |
| [weekly-steps/privacy/index.html](weekly-steps/privacy/index.html) | `/weekly-steps/privacy/` | `/weekly-steps/android/privacy/` |
| [haengundi/privacy/index.html](haengundi/privacy/index.html) | `/haengundi/privacy/` | `/haengundi/android/privacy/` |

JavaScript에서 `location.replace`로 쿼리 문자열과 앵커를 함께 전달합니다. JavaScript가 꺼져 있으면 메타 새로고침과 수동 링크가 기본 목적지로 연결됩니다.

## 앱과 플랫폼 추가

1. 신규 앱은 앱 디렉터리와 `cover.svg`를 준비합니다. 기존 앱의 iOS 버전은 같은 앱 폴더 아래에 `ios/privacy/index.html`을 추가합니다. 공개 경로는 `/{app-name}/ios/privacy/`입니다.
2. 실제 출시 버전의 권한, 저장·백업·삭제 동작과 외부 SDK 설정을 확인해 플랫폼별 정책을 작성합니다. 가급적 한국어와 영어를 함께 제공합니다.
3. 홈페이지의 앱 카드와 페이지 설명을 갱신합니다. 공개된 플랫폼과 페이지만 연결하고 이 문서의 앱 목록도 갱신합니다.
4. 모바일·태블릿·PC에서 카드와 본문을 확인하고, 정책 링크와 앱 카드로 돌아가는 앵커를 점검합니다. 배포 후 공개 주소를 확인하고 앱 및 스토어에 반영합니다.

## Windows와 macOS에서 함께 작업하기

작업을 시작할 때 현재 브랜치와 미커밋 변경을 확인하고 원격 정보를 갱신합니다.

```sh
git branch --show-current
git status -sb
git fetch origin
git status -sb
```

- `main`이 `origin/main`보다 뒤처져 있고 작업 트리가 깨끗하면 변경 내용을 검토한 뒤 `git pull --ff-only origin main`으로 동기화할 수 있습니다.
- 미커밋 변경이 있거나 양쪽 이력이 갈라졌다면 먼저 차이를 확인합니다. 강제 초기화나 강제 병합으로 해결하지 않습니다.
- UTF-8과 LF를 사용합니다. [.gitattributes](.gitattributes)에서 웹 소스와 문서의 줄바꿈을 지정하고 [.gitignore](.gitignore)에서 운영체제 임시 파일 등을 제외합니다.
- 파일명 대소문자와 링크 경로를 정확히 맞추고 웹 경로에는 `/`를 사용합니다. 컴퓨터별 절대 경로를 소스에 넣지 않습니다.
- 공개 저장소이므로 새 파일과 변경 내용을 검토해 비밀번호, 토큰, 인증서, 서명 키 등 민감한 정보가 포함되지 않았는지 확인합니다.

자동화 도구의 작업 범위와 검증 절차는 [AGENTS.md](AGENTS.md)를 참고하세요.
