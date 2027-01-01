# 앱 출시 및 사이트 현황

앱 출시와 문서 게시를 따로 관리한다. 아래는 사이트 작업본 기준이다. 준비 중 문서도 GitHub Pages 배포 후에는 주소를 아는 사람이 열 수 있다. 저장소의 문서도 공개될 수 있으므로 인증 정보나 심사용 접근 정보는 기록하지 않는다.

| 앱·플랫폼 | 출시 및 기준 | 배포 지역 | 본문이 있는 문서 | 다음 확인 |
| --- | --- | --- | --- | --- |
| 스위치메이트 Android · SwitchMate | 2026-11-06 첫 출시, 1.5.0(11) 출시 기록, 1.6.0(12) 후보 | 대한민국 | [가이드](../switchmate/android/guide/index.html) · [지원](../switchmate/android/support/index.html) · [방침](../switchmate/android/privacy/index.html) | 출시 코드와 광고 설정, 새 방침 적용 시점 |
| 스위치메이트 iOS · SwitchFriend | 미출시, 프로젝트 설정 1.6.0(7) | 대한민국 | [가이드](../switchmate/ios/guide/index.html) · [지원](../switchmate/ios/support/index.html) · [방침](../switchmate/ios/privacy/index.html) | 프로젝트 버전, 잠금 중 타이머, 위젯, 광고 및 출시일 |
| 한주갈피 Android · Weekly Steps | 미출시, 1.0.0(15) 후보 | 전 세계 예정 | [가이드](../weekly-steps/android/guide/index.html) · [고객지원](../weekly-steps/android/support/index.html) · [방침](../weekly-steps/android/privacy/index.html) | 7개 배너 위치, 국가별 동의 화면과 Play 데이터 보안 대조 |
| 한주갈피 iOS · Weekly Steps | 미출시, 1.0.0(3) 후보 | 전 세계 예정 | [가이드](../weekly-steps/ios/guide/index.html) · [고객지원](../weekly-steps/ios/support/index.html) · [방침](../weekly-steps/ios/privacy/index.html) | 실제 iOS 앱 ID의 UMP 양식 재검증, 배포된 한·영 방침 및 App Store Connect 공개 항목 확인 |
| 행운디 Android · Haengundi | 미출시, 0.1.4(12) 무광고 후보 | 미확정 | [가이드](../haengundi/android/guide/index.html) · [고객지원](../haengundi/android/support/index.html) · [방침](../haengundi/android/privacy/index.html) | 제공 중인 버전 코드와 광고 신고 대조, 초기화·복구 실기기 확인 |
| 행운디 iOS · Haengundi | 미출시, 앱 소스 없음 | 미확정 | 한·영 준비 안내만 있음 | 앱 소스 확보 후 세 문서 작성 |
| 집카이브 Android · JipKive | 미출시, 개발 빌드 0.1.0(1) | 대한민국 예정 | [가이드](../jipkive/android/guide/index.html) · [고객지원](../jipkive/android/support/index.html) · [방침](../jipkive/android/privacy/index.html) | 앱 내 링크, 제한 기능 접근, 미디어 권한과 Play 데이터 보안 |
| 집카이브 iOS · JipKive | 미출시, 프로젝트 표기 1.0(1) | 대한민국 예정 | [가이드](../jipkive/ios/guide/index.html) · [고객지원](../jipkive/ios/support/index.html) · [방침](../jipkive/ios/privacy/index.html) | 앱 내 링크, 체험 격리, 심사 접근과 App Privacy |

## 5단계 통합 점검

사이트 기준 커밋은 `ac7cedf`다. 공개 사이트에서는 홈, 앱 문서 24개, 이전 주소 3개와 `app-ads.txt`의 응답을 해당 커밋과 대조했다. 공통 CSS와 SVG 12개도 일치했다. 이번 수정은 로컬 Chrome에서 확인했으며 배포 후 다시 확인한다.

| 검토한 앱 | Android 소스 | iOS 소스 | 앱에서 여는 방침 주소 |
| --- | --- | --- | --- |
| 스위치메이트 | `e1eabbb` | `02af439` | [Android](https://wwwsimpleisbestcokr.github.io/switchmate/android/privacy/) · [iOS](https://wwwsimpleisbestcokr.github.io/switchmate/ios/privacy/) |
| 한주갈피 | `76a852b` | `17b503b`에서 점검 후 `e70cea2`로 재검토 | [Android](https://wwwsimpleisbestcokr.github.io/weekly-steps/android/privacy/) 설정 확인. iOS는 앱 내 요약과 [한국어 전문](https://wwwsimpleisbestcokr.github.io/weekly-steps/ios/privacy/)·[영어 전문](https://wwwsimpleisbestcokr.github.io/weekly-steps/ios/privacy/#en) 연결 |
| 행운디 | `c7e1484` | 앱 소스 없음 | [Android](https://wwwsimpleisbestcokr.github.io/haengundi/android/privacy/) 연결. iOS 준비 문서는 스토어 제출에서 제외 |
| 집카이브 | `d5c17bb` → `ec589b2` | `2efc071` → `10f98da` | 58단계 커밋에는 없던 방침·지원 링크를 두 앱의 60단계 미커밋 소스에서 확인 |

- 홈과 앱 본문 21개, 행운디 iOS 준비 안내 3개에 공통 디자인을 적용했다. 한국어·영어, 밝은 화면·다크 모드, 320~1440px 사이 17개 너비에서 화면 넘침과 제목·삽화 겹침을 검사했다.
- 한주갈피 Android 작업본은 점검 중 확정된 `76a852b`와 다시 대조했다. 할 일 수첩의 목표 재선택, 주간 횟수와 되돌리기, 복원 후 위젯 동작을 반영했다. 스위치메이트는 플랫폼별 타이머 조건과 본체 시계 확인 방법을 보완했다.
- 앱 소스에서 확인한 URL과 실제 제출 빌드의 연결은 따로 검증한다. [직접 확인 항목](RELEASE_CHECKLIST.md#직접-확인할-항목)에 스토어·실기기·서버 운영자 확인 사항을 정리했다.

## 날짜 관리

- 스위치메이트 Android의 첫 출시일과 기존 방침 시행일은 모두 2026-11-06이다. 신규 업데이트의 공개일은 미정이다. 1.6.0 안내는 미리보기다.
- 다른 플랫폼과 앱은 출시일 미정이다. 빌드일이나 문서 작성일로 채우지 않는다. 스위치메이트 iOS 방침 시행일은 첫 공개 배포일이다.
- 한주갈피 Android 2026-12-11, 행운디 Android 2026-12-14, 집카이브 Android 2026-12-28은 기존 방침의 시행일로 유지한다. 앱 출시일로 쓰지 않는다.

## 한주갈피 출시 전 확인

- 두 플랫폼 모두 한·영 문서가 있다. 기본 주소는 한국어, 영어는 같은 주소의 `#en`이다. iOS 방침 시행일은 미정이며 확정 후 두 언어의 `effective-date`와 `en-effective-date`를 갱신한다.
- Android 앱 설정과 Play Console이 [기존 방침 주소](https://wwwsimpleisbestcokr.github.io/weekly-steps/android/privacy/)를 사용하는지 확인한다. 최종 광고 SDK와 지역별 동의 화면을 [Play 데이터 보안](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko) 답변과 대조한다.
- iOS 1.0.0(3) 광고 연동 기준은 `e70cea2`다. 배포 후 앱의 설정 → 앱 정보 → 개인정보처리방침 → 개인정보처리방침 전문 보기에서 한국어와 영어(`#en`)를 확인한다. App Store Connect에는 [방침 URL](https://wwwsimpleisbestcokr.github.io/weekly-steps/ios/privacy/)과 [지원 URL](https://wwwsimpleisbestcokr.github.io/weekly-steps/ios/support/)을 확인한다.
- iOS 저장소의 `docs/admob.md`에는 실제 iOS 앱 ID로 시험했을 때 UMP 오류 4(구성된 양식 없음)가 발생했고 `canRequestAds`가 참이었다는 기록이 있다. 실제 메시지 구성과 선택 절차는 미확인이다. [출시 체크리스트](RELEASE_CHECKLIST.md#한주갈피-ios-광고와-동의)를 따른다.
- [Apple 심사 지침 5.1.1](https://developer.apple.com/app-store/review/guidelines/#privacy)에 따라 실제 데이터 수신자와 처리 조건을 확인한다. 제3자와 정보를 공유하는 경우 동등한 보호 여부를 확인해 방침에 명시한다. 국가별 동의와 국외 처리 고지도 검토한다.
- 테스트용 JSON v1을 양방향으로 교환해 복원 전후 건수, 메모, 위젯, 빈 백업과 취소 동작을 확인한다. 기기 이전과 복구 사본 삭제는 실기기에서 검증한다.

## 집카이브 출시 전 확인

- **60단계 · 로컬 작업본** — 대한민국 한정 무료·무광고 일반 공개를 준비한다. 두 앱 모두 미출시로 정식 버전과 출시일은 미정이다. 실제 NAS는 개발자와 가족만 이용한다. 다른 설치자는 내장 샘플만 쓸 수 있으며 공개 가입·계정·저장 공간 제공과 다른 서버 구축·연결 지원은 없다.
- 홈페이지 기준 `5e568b1`에서 집카이브 카드와 아래 6개 문서의 한·영 본문을 갱신했다. 기본 주소와 `#ko`는 한국어, `#en`은 영어다. `#sample`과 `#en-sample`은 각 문서의 체험 안내다. 기존 URL을 유지하며 이번 작업본은 배포하지 않았다. 이전 공개 응답으로 새 문구 반영을 판단하지 않는다.

| 플랫폼 | 방침 | 지원 | 가이드 |
| --- | --- | --- | --- |
| Android | [방침](https://wwwsimpleisbestcokr.github.io/jipkive/android/privacy/) | [지원](https://wwwsimpleisbestcokr.github.io/jipkive/android/support/) | [가이드](https://wwwsimpleisbestcokr.github.io/jipkive/android/guide/) |
| iOS | [방침](https://wwwsimpleisbestcokr.github.io/jipkive/ios/privacy/) | [지원](https://wwwsimpleisbestcokr.github.io/jipkive/ios/support/) | [가이드](https://wwwsimpleisbestcokr.github.io/jipkive/ios/guide/) |

- **대조 근거** — 두 앱의 58단계 소스·심사 준비·검증 기록과 서버의 60단계 안내를 대조했다. Android는 에뮬레이터와 별도 실기 시험 앱, iOS는 시뮬레이터와 실기에서 확인한 범위가 서로 다르다. 두 앱의 60단계 미커밋 변경도 읽기 전용으로 확인했다. Android의 `PublicLinks.kt`와 iOS의 `PublicHelp.swift`에 위 플랫폼별 방침·지원 주소가 있고 시작·로그인 화면과 내 계정에 연결된다. 체험 중에는 종료 후 이용 방법만 안내한다. 이번에는 앱을 빌드하거나 기기에서 재시험하지 않았다.
- **로컬 웹 검증** — Chrome에서 6개 문서와 홈의 한·영 화면을 320~1440px 사이 19개 너비와 라이트·다크 모드로 확인했다. 기존 앵커, 문서·플랫폼 이동, 언어 전환, 카드 복귀, 이미지·아이콘과 메일 링크, 키보드 포커스와 FAQ, 접근성 트리와 텍스트 대비를 점검했다. 외부 URL 응답과 실제 메일 수신은 확인하지 않았다.
- **제출 보류** — 체험으로 실제 로그인·기기 간 전송·자동 업로드를 검토할 수 없다. 공개 적합성과 제한 기능 접근, 운영 기준 및 두 앱 최종 빌드의 방침·고객지원 연결은 [출시 체크리스트](RELEASE_CHECKLIST.md#집카이브-60단계-이후)에서 추적한다. Android 방침의 기존 시행일은 유지하고 iOS 시행일과 새 개정일은 미정으로 둔다.

## 행운디 출시 전 확인

- Android의 같은 0.1.2 버전에도 광고 포함 코드 6·7과 무광고 코드 8이 있다. 로컬 앱 번들에서 코드 6·7의 AdMob·UMP 포함 여부와 코드 8·11·12의 미포함 여부를 확인했다. 현재 무광고 후보 0.1.4(12)는 진동 권한만 요청한다.
- 앱의 `main_menu.gd`에 연결된 [Android 방침](https://wwwsimpleisbestcokr.github.io/haengundi/android/privacy/)과 이전 주소 `/haengundi/privacy/`를 유지한다. 게시 후 설정에서 방침을 열고 [고객지원](https://wwwsimpleisbestcokr.github.io/haengundi/android/support/)과 [사용 가이드](https://wwwsimpleisbestcokr.github.io/haengundi/android/guide/)도 확인한다. 영어 주소에는 `#en`을 붙인다.
- Play Console에서 테스트 트랙과 정식 트랙의 실제 제공 버전 코드를 확인한다. 해당 빌드의 광고 유무, 광고 ID 사용 여부와 [데이터 보안](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko) 답변을 대조한다. 광고 포함 빌드를 제공한다면 UMP 동의 화면, 배너와 보상형 광고 요청도 점검한다.
- 실기기에서 무료 보급 대기시간, 저장 중단 후 복구, 전체 데이터 초기화 후 사본 삭제와 기기 이전을 확인한다. 테스트용 진행 기록을 사용한다.
- iOS는 [가이드](../haengundi/ios/guide/index.html)·[고객지원](../haengundi/ios/support/index.html)·[방침](../haengundi/ios/privacy/index.html)에 준비 안내만 둔다. iOS 구현을 검토한 뒤 한·영 본문을 작성하고 검색 색인 제외를 해제한다. 홈과 Android에서 iOS 링크를 열고 App Store Connect의 개인정보 공개 및 지원 URL을 확인한다.

## 작업 순서

1. 스위치메이트의 두 플랫폼 화면, 한·영 문구와 기존 앱 연결 주소를 확인한다.
2. 한주갈피 1.0.0의 두 플랫폼 문서를 최종 배포 빌드와 대조하고 위 출시 전 항목을 확인한다.
3. 집카이브의 두 플랫폼 문서를 최종 배포 화면과 대조하고 위 출시 전 항목을 확인한다.
4. 행운디 Android의 배포 트랙과 광고 선언을 확인한다. iOS는 소스가 확보되면 준비 안내를 실제 문서로 교체한다.
5. 정식 출시가 확정되면 스토어 링크와 날짜를 반영하고 이 표와 [출시 체크리스트](RELEASE_CHECKLIST.md)를 갱신한다.
