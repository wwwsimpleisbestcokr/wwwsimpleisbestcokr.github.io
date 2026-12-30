# Simple is Best 디자인 기준

[홈페이지](../index.html)와 스위치메이트의 [사용 가이드](../switchmate/android/guide/index.html), [고객지원](../switchmate/ios/support/index.html), [개인정보처리방침](../switchmate/ios/privacy/index.html)을 기준으로 한다. 빌드 없이 정적 HTML과 CSS로 제공한다.

## 공통 구성

| 파일 | 관리 항목 |
| --- | --- |
| [common.css](../assets/css/common.css) | 색상, 글꼴, 밝은 화면과 다크 모드, 키보드 초점, 브랜드, 언어 전환, 문의, 푸터 |
| [home.css](../assets/css/home.css) | 앱 카드, 출시 상태, 플랫폼별 문서 링크와 개발자 소개 |
| [pages.css](../assets/css/pages.css) | 플랫폼 전환, 앱 배너, 문서 탭, 목차, 본문, FAQ |
| [waiting.css](../assets/css/waiting.css) | 준비 중 안내 전용 |
| [브랜드](../assets/images/simple-is-best.svg) · [아이콘](../assets/images/icons.svg) | 개발자 로고와 공통 탐색 아이콘 |
| 각 앱의 `cover.svg`, `logo.svg` | 카드 대표 이미지와 앱별 배너 그림 |

- 공통 바탕은 밝은 회청색, 본문은 짙은 남색, 동작은 파란색을 쓴다. 색상은 공통 CSS의 변수로 관리한다. 앱마다 대표 그림을 달리하고 문서 위치와 용어를 통일한다.
- 사이트 폭은 최대 70rem, 긴 글의 본문은 최대 46rem이다. 홈은 58rem 초과에서 2열, 그 이하에서 1열이다. 36rem 이하에서는 그림을 작게 배치하고 문서 링크를 별도 줄에 둔다.
- PC에서는 목차를 왼쪽에 두고 충분한 높이에서만 고정한다. 작은 화면에서는 목차를 본문 앞으로 옮긴다. 긴 이메일 주소도 줄바꿈을 허용한다.
- 사이트 머리말의 로고는 홈으로, 앱 안내 링크는 해당 앱 카드로 연결한다. 문의에는 이메일 주소를 화면에도 제공한다.
- 플랫폼을 바꿔도 같은 문서 종류로 이동한다. 탭은 사용 가이드 → 고객지원 → 개인정보처리방침 순으로 두고 선택 상태에 `aria-current="page"`를 쓴다.

## 문서별 작성 기준

1. 가이드는 지원 환경, 시작 전 준비, 실제 메뉴 순서와 확인 결과를 담는다. 플랫폼별 제한과 되돌릴 수 없는 작업을 해당 단계에서 설명한다.
2. 고객지원은 증상과 해결 순서를 먼저 보여 준다. FAQ는 기본 HTML `details`로 작성한다. 문의에 필요한 기종·버전·재현 순서와 보내지 말아야 할 정보를 안내한다.
3. 방침은 적용 앱, 플랫폼, 시행일, 연락처, 처리 목적과 항목, 수신자, 저장·백업, 삭제와 권리 행사를 담는다. 다른 플랫폼 방침을 그대로 복제하지 않는다.
4. 준비 안내는 출시 미정과 문의 경로를 제공하고 검색 색인에서 제외한다. 내용과 배포 환경을 확인한 후 실제 문서로 교체한다.

## 한글과 영어

홈과 신규 문서는 한국어 `#ko`, 영어 `#en`을 사용한다. 영어 목차의 ID는 `en-`으로 시작한다. CSS의 `:has()`가 현재 주소에 해당하는 본문을 표시하며 미지원 환경에서는 두 언어가 이어진다. 새 ID를 추가할 때 중복을 검사한다. 한국어 카드 ID와 기존 문서의 해시 주소는 유지한다.

한주갈피의 [가이드](../weekly-steps/android/guide/index.html), [고객지원](../weekly-steps/ios/support/index.html), [방침](../weekly-steps/android/privacy/index.html)은 같은 공통 스타일과 [수첩 그림](../weekly-steps/logo.svg)을 사용한다. 기존 Android 방침의 `#contact`는 문의 항목으로 연결한다.

집카이브는 홈과 문서에 [같은 그림](../jipkive/cover.svg)을 사용한다. 기존 Android [방침](../jipkive/android/privacy/index.html)과 [고객지원](../jipkive/android/support/index.html)의 `#title-ko`, `#title-en`, `#항목-en`도 유지한다. 새 영어 링크는 `#en-항목`으로 작성하고 기존 `#contact-en`과 새 `#en-contact`가 모두 영어 본문을 여는지 확인한다.

행운디는 Android 문서와 iOS 준비 안내에 공통 스타일과 [행성 그림](../haengundi/logo.svg)을 사용한다. [Android 방침](../haengundi/android/privacy/index.html)의 기존 `#contact`를 유지한다. 무광고 안내는 `#no-ads`와 `#en-no-ads`, 광고 포함 안내는 `#ads`와 `#en-ads`로 연결한다.

홈과 Android 문서에서는 iOS를 링크 없이 준비 중으로 표시한다. iOS 준비 안내에는 `noindex`를 두고 언어 전환, 문의, 같은 종류의 Android 문서로 이동하는 링크를 제공한다. 320px 화면에서도 플랫폼 이름이 중간에 끊기지 않는지 확인한다.
