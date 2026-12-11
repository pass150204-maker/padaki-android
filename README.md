# 파닥이 Android / Google Play 패키지

이 폴더는 공개 파닥이 PWA를 Android Trusted Web Activity(TWA)로 감싸는 Google Play 등록용 소스 패키지입니다.

## 확정된 값

- 앱 이름: `파닥이`
- 전체 이름: `파닥이 · 파크골프닥터`
- 패키지 ID: `kr.co.parkgolfdoctor.padaki`
- 공개 웹앱: `https://web-0829bk8nf7.skywork.website`
- 시작 URL: `https://web-0829bk8nf7.skywork.website/`
- 개인정보처리방침: `https://web-0829bk8nf7.skywork.website/privacy`
- 최소 Android: API 23
- 타깃 Android: API 36
- 최초 버전: `1.0.0` / versionCode `1`

> 패키지 ID는 Play Console에서 앱을 만든 뒤 변경할 수 없습니다. 실제 사업자 도메인 기반 패키지명을 사용하려면 최초 등록 전에 변경하세요.

## 포함 자료

- Android Gradle 프로젝트
- GitHub Actions 디버그 빌드 점검
- GitHub 업로드 안내서
- TWA/Bubblewrap 설정 파일
- Play 앱 아이콘 512×512
- Play 피처 그래픽 1024×500
- 휴대전화 스크린샷 4장
- 한국어 스토어 설명문
- 개인정보처리방침 초안
- Data safety 작성 초안
- 심사 메모와 출시 체크리스트
- Digital Asset Links 템플릿

GitHub 업로드 방법은 `GITHUB-UPLOAD-GUIDE-ko.md`를 확인하세요.

## 빌드 환경

- JDK 17
- Android SDK Platform 36
- Android Build Tools 36
- Gradle 8.13
- Android Gradle Plugin 8.12.0

Android Studio에서 이 폴더를 프로젝트로 열거나 아래 명령을 사용합니다.

```bash
./gradlew :app:bundleRelease
```

## 서명키 생성

서명키와 비밀번호는 이 패키지에 포함하지 않았습니다. 프로젝트 책임자가 직접 생성하고 안전하게 보관해야 합니다.

```bash
keytool -genkeypair \
  -v \
  -keystore android.keystore \
  -alias padaki \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

`keystore.properties.example`을 `keystore.properties`로 복사한 뒤 실제 비밀번호를 입력합니다. 이 파일과 키 저장소는 Git 또는 전달용 ZIP에 포함하지 마세요.

## AAB 생성

서명 설정을 완료한 뒤:

```bash
./gradlew clean :app:bundleRelease
```

결과 파일:

```text
app/build/outputs/bundle/release/app-release.aab
```

## Digital Asset Links

TWA 주소창을 숨기고 앱과 웹사이트의 소유 관계를 검증하려면 Play App Signing 인증서의 SHA-256 지문이 필요합니다.

1. Play Console에서 **설정 → 앱 무결성 → 앱 서명 키 인증서**로 이동합니다.
2. SHA-256 인증서 지문을 복사합니다.
3. `assetlinks.template.json`의 `REPLACE_WITH_PLAY_APP_SIGNING_SHA256`을 교체합니다.
4. 완성된 파일을 웹사이트의 아래 주소에 배포합니다.

```text
https://web-0829bk8nf7.skywork.website/.well-known/assetlinks.json
```

Play App Signing 지문이 없으면 최종 `assetlinks.json`을 완성할 수 없습니다.

## Google Play 등록 순서

1. Play Console에서 앱을 생성합니다.
2. 기본 언어를 한국어로 선택합니다.
3. 앱 이름과 스토어 설명을 입력합니다.
4. 아이콘, 피처 그래픽, 스크린샷을 업로드합니다.
5. 개인정보처리방침 URL을 입력합니다.
6. Data safety, 앱 액세스, 광고, 콘텐츠 등급, 타깃 연령을 작성합니다.
7. Play App Signing을 활성화합니다.
8. 생성한 AAB를 내부 테스트 트랙에 업로드합니다.
9. Digital Asset Links를 실제 앱 서명 SHA-256으로 배포합니다.
10. 내부 테스트에서 수리접수, 사진 선택, 진행조회, 공지 화면을 검증합니다.
11. 요구되는 비공개 테스트 또는 프로덕션 심사 절차를 진행합니다.

## 현재 제한

- 이 패키지는 소스와 등록 자료까지 준비된 상태입니다.
- 서명 비밀번호와 Play Console 계정 권한이 없어 서명된 최종 AAB 업로드는 수행하지 않았습니다.
- 실제 FCM 푸시 발송은 Firebase 프로젝트와 서버 인증 설정이 필요합니다.
- Play 등록 전에 실제 사업자 이메일, 전화번호, 주소와 고객 문의 채널을 입력해야 합니다.
