# 파닥이 Google Play 출시 체크리스트

## 필수 결정

- [ ] 패키지 ID `kr.co.parkgolfdoctor.padaki` 최종 승인
- [ ] 앱 이름 `파닥이 - 파크골프닥터` 최종 승인
- [ ] 실제 사업자명, 주소, 전화번호, 이메일 입력
- [ ] 고객 데이터 보관 기간 확정
- [ ] 삭제 요청 처리 담당자와 채널 확정
- [ ] Firebase/FCM 프로젝트 생성 여부 결정

## Android 빌드

- [ ] JDK 17 설치
- [ ] Android SDK 36 설치
- [ ] 업로드 키 저장소 생성 및 안전한 백업
- [ ] `keystore.properties` 작성
- [ ] `./gradlew :app:bundleRelease` 성공
- [ ] `app-release.aab` 내부 테스트 트랙 업로드
- [ ] Android 13 이상에서 알림 권한 흐름 확인
- [ ] 사진 선택과 업로드 확인
- [ ] 뒤로가기 및 외부 링크 동작 확인

## TWA 검증

- [ ] Play App Signing SHA-256 확인
- [ ] `assetlinks.template.json` 지문 교체
- [ ] `/.well-known/assetlinks.json` 공개 배포
- [ ] TWA에서 주소창이 숨겨지는지 확인
- [ ] 홈, 접수, 진행조회, 공지, 개인정보처리방침 링크 확인

## Play Console

- [ ] 앱 생성 및 기본 언어 한국어 지정
- [ ] 앱/게임: 앱
- [ ] 무료/유료: 무료
- [ ] 카테고리: 스포츠
- [ ] 스토어 등록 문안 입력
- [ ] 앱 아이콘 업로드
- [ ] 피처 그래픽 업로드
- [ ] 휴대전화 스크린샷 업로드
- [ ] 개인정보처리방침 URL 입력
- [ ] 광고 여부: 광고 없음
- [ ] 앱 액세스 정보 입력
- [ ] 콘텐츠 등급 설문 완료
- [ ] 타깃 연령 및 아동 대상 여부 확정
- [ ] Data safety 설문 완료
- [ ] 뉴스 앱 여부: 아니요
- [ ] 건강 앱 여부: 의료 진단 앱이 아닌 스포츠 용품 수리 서비스로 정확히 설명

## 테스트 및 출시

- [ ] 내부 테스트 완료
- [ ] 신규 개인 개발자 계정에 적용되는 비공개 테스트 요건 확인
- [ ] 테스터 피드백 반영
- [ ] 프로덕션 액세스 신청
- [ ] 관리형 게시 또는 자동 게시 선택
- [ ] 출시 후 비정상 종료, 업로드 오류, 개인정보 문의 모니터링

## 현재 Google 정책 대응

2026년 8월 31일부터 새 앱과 업데이트는 Android 16(API 36) 이상을 타깃해야 하므로 이 프로젝트는 `targetSdk 36`으로 준비했습니다.

공식 참고:

- https://support.google.com/googleplay/android-developer/answer/11926878
- https://support.google.com/googleplay/android-developer/answer/10787469
- https://support.google.com/googleplay/android-developer/answer/9866151
- https://developer.chrome.com/docs/android/trusted-web-activity/quick-start
