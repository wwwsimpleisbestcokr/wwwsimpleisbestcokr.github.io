# Simple is Best 개발자 홈페이지

[개발자 홈페이지](https://wwwsimpleisbestcokr.github.io/)에서 운영하는 앱을 소개하고 플랫폼별 개인정보처리방침, 사용 가이드와 고객지원을 제공합니다.

- [GitHub 저장소](https://github.com/wwwsimpleisbestcokr/wwwsimpleisbestcokr.github.io)의 기본 브랜치는 `main`입니다.
- GitHub Pages로 배포합니다. HTML, CSS, SVG와 필요한 최소한의 JavaScript를 사용하며 별도 빌드 과정은 없습니다.
- 문의는 [www.simpleisbest.co.kr@gmail.com](mailto:www.simpleisbest.co.kr@gmail.com)으로 보내 주세요.

## 앱과 문서 운영

현재 스위치메이트 Android만 출시되었습니다. 첫 출시일은 2026-11-06입니다. 다른 앱과 플랫폼의 출시일은 미정이며, 이미 게시한 개인정보처리방침의 시행일은 유지합니다. 문의 이메일과 첨부파일은 답변 완료 후 30일 이내에 삭제합니다.

| 앱 | Android 문서 | iOS 문서 |
| --- | --- | --- |
| 스위치메이트 · 1.6.0 안내 | [가이드](switchmate/android/guide/index.html) · [고객지원](switchmate/android/support/index.html) · [방침](switchmate/android/privacy/index.html) | [가이드](switchmate/ios/guide/index.html) · [고객지원](switchmate/ios/support/index.html) · [방침](switchmate/ios/privacy/index.html) |
| 한주갈피 · 1.0.0 출시 준비 | [가이드](weekly-steps/android/guide/index.html) · [고객지원](weekly-steps/android/support/index.html) · [방침](weekly-steps/android/privacy/index.html) | [가이드](weekly-steps/ios/guide/index.html) · [고객지원](weekly-steps/ios/support/index.html) · [방침](weekly-steps/ios/privacy/index.html) |
| 행운디 · 출시 준비 | [가이드](haengundi/android/guide/index.html) · [고객지원](haengundi/android/support/index.html) · [무광고·광고 포함 버전 방침](haengundi/android/privacy/index.html) | 준비 중 |
| 집카이브 · 출시 준비 | [가이드](jipkive/android/guide/index.html) · [고객지원](jipkive/android/support/index.html) · [방침](jipkive/android/privacy/index.html) | [가이드](jipkive/ios/guide/index.html) · [고객지원](jipkive/ios/support/index.html) · [방침](jipkive/ios/privacy/index.html) |

- 각 앱은 Android·iOS별 `guide`, `support`, `privacy` 경로를 갖습니다. 행운디 iOS 3개 경로에는 한·영 준비 안내만 표시합니다. 홈에서는 실제 본문이 있는 문서만 연결합니다. 준비 페이지의 검색 색인 제외 설정은 접근을 제한하지 않습니다.
- 스위치메이트의 Android 영문명은 SwitchMate, iOS 영문명은 SwitchFriend입니다. 두 플랫폼 모두 `switchmate/`를 사용합니다. 문서와 홈의 `#ko`, `#en`으로 언어를 선택합니다.
- 한주갈피(Weekly Steps)는 전 세계 출시 예정입니다. 한국어 문서 주소 끝에 `#en`을 붙이면 영어 본문이 열립니다. Android의 기존 방침 시행일은 2026-12-11이며 iOS의 시행일은 미정입니다.
- 행운디(Haengundi)는 Android 무광고 0.1.4를 기준으로 안내합니다. 기존 광고 포함 버전의 배너·보상형 광고와 동의 관리 방법을 따로 안내하며 Android 방침 시행일은 2026-12-14입니다. iOS는 출시일과 시행일 모두 미정입니다.
- 집카이브(JipKive)는 대한민국 무료·무광고 공개를 준비 중입니다. 개발자와 가족만 실제 서버를 쓰고 그 외에는 로그인 없이 내장 샘플만 이용합니다. 두 플랫폼의 한·영 문서는 체험과 실제 연결, 자동 업로드와 공유, 계정·자료 삭제 요청을 구분합니다. Android 방침의 기존 시행일은 2026-12-28이며 iOS 시행일은 미정입니다.
- [디자인 기준](docs/DESIGN_SYSTEM.md) · [앱별 출시 현황](docs/APP_STATUS.md) · [개인정보 처리 대조표](docs/PRIVACY_MATRIX.md) · [출시 점검](docs/RELEASE_CHECKLIST.md)

## 로컬 미리보기

저장소 루트에서 `python -m http.server 8080 --bind 127.0.0.1`을 실행하고 [홈페이지](http://127.0.0.1:8080/)를 엽니다. 웹 루트 기준 링크와 SVG 아이콘을 확인할 수 있습니다. 배포에는 서버 프로그램이나 빌드 과정이 필요 없습니다.

## 스위치메이트 iOS 첫 출시 준비

App Store 다운로드 링크는 실제 출시 후 확인합니다.

| App Store Connect 항목 | 문서 주소 |
| --- | --- |
| 개인정보 처리방침 URL | https://wwwsimpleisbestcokr.github.io/switchmate/ios/privacy/ |
| 지원 URL | https://wwwsimpleisbestcokr.github.io/switchmate/ios/support/ |

- iOS 앱의 `SwitchFriendViewModel.privacyPolicyURL`에 위 방침 주소가 연결되어 있습니다. 게시 후 앱의 ‘문제 해결 · FAQ’에서 확인합니다.
- 시행일은 첫 공개 배포일입니다. 날짜가 확정되면 [방침](switchmate/ios/privacy/index.html)의 `effective-date`와 `en-effective-date`에 동일한 날짜를 표시합니다.
- 배포 빌드의 App Groups 공유, iCloud 복원·직접 이전, 광고 SDK와 UMP 설정을 확인하고 방침 및 App Store 개인정보 공개 답변과 대조합니다.
- [Apple 심사 지침 5.1.1](https://developer.apple.com/app-store/review/guidelines/#privacy)에 따라 실제 광고·동의 관리 파트너 목록과 적용 약관에서 동등한 보호, 보관·삭제 및 철회 절차를 확인합니다. 확인 후 한·영 방침에 보호 수준을 명시적으로 확약합니다.
- AdMob·UMP와 Gmail 각각에 대해 [개인정보 보호법 제28조의8](https://www.law.go.kr/LSW/lsLinkCommonInfo.do?chrClsCd=010202&lsJoLnkSeq=1034516307)의 적용 여부와 이전 근거를 확인합니다. 이전 항목, 국가, 시기·방법, 수령 법인과 연락처, 이용 목적과 보유·이용 기간, 거부 방법·절차와 영향을 확인해 필요한 고지와 별도 동의 절차를 반영합니다. 현재 국외 처리 가능성 안내나 UMP 표시만으로 이 검토를 마친 것으로 보지 않습니다.

## 파일과 URL 관리

| 경로 | 역할 |
| --- | --- |
| [index.html](index.html) | 앱 소개, 플랫폼별 공개 페이지 링크, 개발자 문의 |
| `assets/css/` · `assets/images/` | 홈과 신규 문서에서 공유하는 CSS, 브랜드 로고와 아이콘 |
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
