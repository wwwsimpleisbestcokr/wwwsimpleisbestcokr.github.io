# 플랫폼별 개인정보 처리 대조표

이 표는 개발 소스와 공개 문구를 비교하는 데 사용한다. 스토어 제출 전 최종 빌드와 콘솔에서 다시 확인한다. 앱 권한 선언, 실제 API 사용, 외부 전송은 각각 확인한다.

## 공통 문의

Simple is Best는 `www.simpleisbest.co.kr@gmail.com`으로 문의를 받는다. 회신 주소, 내용과 첨부파일을 답변에 사용하고 답변 완료 후 30일 이내에 삭제한다. 이 기간은 개발자가 관리하는 문의 메일에 적용한다. 기기 저장 기록, 별도 백업, 개인 서버, Gmail 및 광고 서비스의 보관 기간과 구분한다. 문의에는 불필요한 개인 정보나 기기 식별값을 포함하지 않도록 안내한다.

## 앱 데이터와 외부 처리

| 대상 | 기기·권한 | 백업·삭제 | 외부 처리와 확인 과제 |
| --- | --- | --- | --- |
| SwitchMate Android | BLE 주소와 이름, 별칭, 배터리, 설정, 예약 사본, 타이머·취침 결과, 위젯, 선택 복사 진단. Android 11 이하 위치, 12 이상 근처 기기, 정확한 알람 | `switcher_prefs.xml`을 클라우드와 기기 이전에서 제외. 앱에서 등록을 지워도 본체 예약이 남음 | 하단 AdMob 배너 1개. SDK 23.0.0 초기화·요청 확인. 앱의 명시적 UMP 호출 미확인. 광고 ID, IP, 상호작용·진단 정보와 실제 배포 설정 대조 |
| SwitchFriend iOS | Bluetooth UUID와 설정, App Groups 위젯, 키체인 연결 확인, 메모리 로그 최대 200건 | 위젯 표시 파일은 백업 제외 요청. UserDefaults 복원·직접 이전은 실기기 확인. 앱 삭제와 앱 정리하기 구분 | 하단 배너 1개, UMP 허용 후 요청. 광고 개인 최적화, 게시자 자체 ID, SDK 위치 권한 기반 수집 비활성화. ATT 요청 없음. 실제 파트너 추적·보호 수준 및 국외 처리 확인 |
| Weekly Steps Android 1.0.0(15) | 계획과 기록, 위젯, 사진 선택기 표지 최대 384px | 자동 백업 해제, DB의 클라우드 백업·기기 이전 제외, 표지는 백업 제외 폴더에 저장 | AdMob Next-Gen과 UMP 사용. 돌아보기, 목표 추가·편집, 할 일 추가·편집, 다음 주 계획, 메모·시간 입력 등 7곳에 배너 연결. 전체 화면 배치 계획과 구분 |
| Weekly Steps iOS 1.0.0(3) | 앱과 위젯이 App Group의 SQLite v4 공유, 표시 요약과 대형 위젯의 완료·되돌리기, PhotosPicker 표지 최대 512px | 표지는 앱 전용이며 백업 제외 요청. 이전 DB는 전환 후 남을 수 있고 기록 삭제·초기화·복원 성공 시 정리 시도. iCloud 백업·이전 검증 필요 | AdMob 배너 7곳과 UMP 사용. 개인 맞춤 광고와 게시자 자체 ID 비활성화. 앱이 ATT 권한을 요청하거나 IDFA를 직접 조회하지 않음. 실제 동의 양식과 배포본의 SDK 처리 확인 |
| Haengundi Android 무광고 | 진행·장비·설정·보급 대기시간·전투 중간 기록을 기기에 저장. 0.1.4(12)는 진동 권한만 요청 | 임시 파일과 이전 정상 사본으로 복구 시도. 초기화 성공 시 진행과 복구 사본 삭제. 자동 백업 해제, 직접 이전은 기기별 확인 | 0.1.4(12)·0.1.3(11)·0.1.2(8)는 AdMob·UMP 미포함. 광고 요청·표시 없음 |
| Haengundi Android 광고 포함 | 0.1.2(6·7) 등 기존 광고 빌드. 홈의 ‘선택 보급 · 광고’ 메뉴로 구분 | 게임 기록 삭제와 Google의 광고 정보 처리는 별개 | UMP에서 요청 가능할 때 로비 배너와 선택형 보상 광고를 미리 불러올 수 있음. IP 주소·상호작용·진단·식별자와 광고 개인정보 선택 안내 유지 |
| Haengundi iOS | 앱 소스 없음 | 미확인 | 한·영 준비 안내만 제공. 소스 확보 후 저장·삭제, 백업, 권한, 광고 SDK와 전송 여부 검토 |
| JipKive Android | HTTPS 개인 서버, 메모리 세션, 미디어·로컬 네트워크 접근, 전송 기록, 서버·계정별 자동 업로드 식별자 | 연결·전송 자료 백업 제외 설정. 로그아웃, 연결 삭제, 원본·공유본·내려받은 파일 삭제는 각각 별도 | 사진·동영상 자동 업로드 기본 꺼짐. 켜면 선택한 범위에서 새 원본을 개인 공간으로 전송. WorkManager 동작과 권한 신고 검증 |
| JipKive iOS | 개인 서버, 키체인 연결 확인용 설치 표식과 별도 자동 업로드 식별자, 사진·로컬 네트워크 접근, 메모리 세션, 전송 임시본 | 연결 저장 폴더 백업 제외 요청. 이전·재인증·재개 검증 | 앱이 활성화될 때 새 항목 확인. 앱 종료 중 자동 전송 완료를 보장하지 않음 |

한주갈피 양쪽 앱은 암호화되지 않은 JSON v1 백업을 지원한다. 복원 파일은 최대 32 MiB이며 메모와 진행 이력을 포함하고 표지와 위젯 배치는 제외한다. 복원하면 현재 기록이 교체되고 전체 초기화 후에도 표지와 내보낸 파일은 남는다. 두 앱 모두 계정 기반 동기화가 없다.

한주갈피 iOS `e70cea2`는 앱에 Google Mobile Ads 13.13.0과 UMP 3.1.0을 연결한다. 홈·설정·위젯에는 배너가 없다. 앱을 열면 동의 정보를 갱신하고 필요하면 배너 화면에서 양식을 표시한다. UMP의 `canRequestAds`를 SDK 초기화 전과 배너 요청 직전에 확인한다. 양식 오류가 있어도 이 값이 참일 수 있다.

- [배너와 수첩 기록](../weekly-steps/ios/privacy/index.html#ads) — 목표, 할 일, 메모, 체크, 시간 기록, 표지 사진과 백업 파일을 광고 요청에 넣지 않는다. 앱은 광고 상태를 위젯 공유 저장소와 JSON 백업에 복사하지 않는다. 기록 저장은 광고나 인터넷 연결에 의존하지 않는다.
- [정보 처리](../weekly-steps/ios/privacy/index.html#ad-data)와 [선택 변경](../weekly-steps/ios/privacy/index.html#ad-choices) — Google의 IP·대략적 위치, 앱·기기 정보와 식별자, 광고·상호작용, 진단·성능 및 동의 정보 처리를 구분한다. [Google의 iOS 공개 안내](https://developers.google.com/admob/ios/privacy/data-disclosure?hl=ko)는 검토 시점에 13.12.0을 기준으로 했다. 최종 아카이브의 개인정보 보고서와 [SDK 버전 변경 사항](https://developers.google.com/admob/ios/rel-notes)을 추가 대조한다.

한주갈피 Android의 4×4 할 일 수첩별 목표 선택은 내보낸 파일에 포함되지 않는다. 복원할 때 기기에 설정된 목표가 복원한 계획에도 있으면 그대로 표시한다. 없으면 다시 선택하거나 새 계획을 작성한다. 위젯에서 복원 전에 사용하던 완료·되돌리기 버튼으로 새 기록을 바꿀 수 없다. `Checklist.kt`의 `reconcileChecklists`와 `PlannerBackup.kt`의 복원 처리를 함께 확인한다.

집카이브는 앱 개발자와 서버 운영자의 접근 범위를 구분한다. 그룹 공유 사진은 지원 서버에서 위치정보 제거가 기본이고 매번 원본 공개를 선택할 수 있다. 영상 원본은 위치·소리 포함 가능성을 별도 확인한다. 일반 파일 공유는 별도 게시본을 관리한다. 관리자 발급 계정의 삭제 요청 경로와 서버 백업 기준을 확인한다. [Android 방침](../jipkive/android/privacy/index.html)과 [iOS 방침](../jipkive/ios/privacy/index.html)에서 각각 안내한다.

- 자동 업로드는 두 종류 모두 기본 꺼짐이다. 켠 뒤 새 항목만 개인 공간에 저장한다. 끄면 해당 대기를 비우지만 서버 원본은 남고 중복 확인용 계정 식별자와 해시값은 원본 삭제 후에도 남을 수 있다. 계정별 설정과 처리 이력, 오프라인 중단 요청이 남는 경우를 확인한다.
- 기준 서버의 세션은 최대 8시간, 이어 올리기 미완료 자료는 생성 또는 마지막 조각 확정 후 24시간이다. 이 기준은 서버에 보관하는 파일·공유본·로그·백업과 개발자 문의 보관 기간에 적용하지 않는다. 재생 위치, 게시 권한, 복원 후 이전 전송 중단도 함께 확인한다.

## 소스 대조 위치

- Android는 각 앱의 매니페스트, 백업 XML, 빌드 의존성과 최종 병합 매니페스트를 확인한다. 스위치메이트는 `MainActivity.kt`, `DeviceStore.kt`, `BleDiagnostics.kt`, 한주갈피는 `RecapAds.kt`, `SettingsScreen.kt`, 집카이브는 `AutoUploads.kt`, `Publishing.kt`, `SessionController.kt`를 함께 확인한다.
- iOS는 프로젝트 설정, Info.plist, 권한, 개인정보 매니페스트, SDK 초기화와 저장 코드를 대조한다. 스위치메이트의 `BannerAds.swift`, `WidgetSnapshot.swift`, 한주갈피의 `CoverSticker.swift`, `SettingsView.swift`, `SharedDatabase.swift`, `WeeklyStepsWidget.swift`, `AdPolicy.swift`, `PlannerAds.swift`, `BannerList.swift`, `Config/App-Info.plist`, 집카이브의 `AutoSettings.swift`, `AutoUploadCenter.swift`, `PhotoSharing.swift`, `ConnectionStore.swift`를 확인한다.
- 행운디는 `export_presets.cfg`, `game_data.gd`, `save_store.gd`, `main_menu.gd`, `native_ads.gd`를 확인한다. 버전 코드별로 `BUILD_INFO.json`, 최종 매니페스트와 앱 번들에 포함된 SDK를 대조한다. [무광고 안내](../haengundi/android/privacy/index.html#no-ads)와 [기존 광고 포함 안내](../haengundi/android/privacy/index.html#ads)를 따로 검토한다.
