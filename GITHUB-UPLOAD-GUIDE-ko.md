# 파닥이 Android 소스 GitHub 업로드 안내

이 폴더 전체를 GitHub 저장소의 최상위 경로에 업로드하면 됩니다.

## 포함해야 하는 파일

- `.github/workflows/android-ci.yml`
- `.gitignore`
- `app/`
- `gradle/`
- `gradlew`
- `gradlew.bat`
- `build.gradle`
- `settings.gradle`
- `gradle.properties`
- `README.md`
- `twa-manifest.json`
- 등록 문서와 `store-assets/`

## GitHub에 올리면 안 되는 파일

다음 파일은 서명정보 또는 로컬 빌드 결과이므로 업로드하지 않습니다.

- `android.keystore`
- `keystore.properties`
- `*.jks`
- `*.keystore`
- `local.properties`
- `.gradle/`
- `.idea/`
- `build/`
- `app/build/`

위 항목은 `.gitignore`에 등록되어 있습니다.

## 웹에서 업로드하는 방법

1. GitHub에서 새 저장소를 만듭니다.
2. 저장소 이름 예시로 `padaki-android`를 입력합니다.
3. 공개 여부를 선택합니다. 고객정보나 서명키는 이 저장소에 넣지 않습니다.
4. 저장소 화면에서 **Add file → Upload files**를 선택합니다.
5. 이 ZIP을 먼저 압축 해제한 뒤 내부 파일과 폴더 전체를 업로드합니다.
6. 커밋 메시지에 `Initial Android source`를 입력하고 커밋합니다.
7. **Actions** 탭에서 `Android CI`가 통과하는지 확인합니다.

## Git 명령으로 업로드하는 방법

새 저장소의 URL을 아래 `<GITHUB_REPOSITORY_URL>` 자리에 넣습니다.

```bash
git init
git branch -M main
git add .
git commit -m "Initial Android source"
git remote add origin <GITHUB_REPOSITORY_URL>
git push -u origin main
```

## GitHub Actions 결과

`main` 브랜치에 푸시하거나 Pull Request를 만들면 다음 작업이 자동 실행됩니다.

- JDK 17 설치
- Android SDK 36 설치
- Gradle Wrapper 검증
- 디버그 APK 빌드
- 빌드된 `padaki-debug-apk` Artifact 제공

GitHub Actions에서 생성되는 디버그 APK는 테스트용입니다. Google Play에는 책임자가 별도로 만든 서명키로 서명한 AAB를 업로드해야 합니다.

## Google Play 출시 빌드

서명키와 `keystore.properties`는 GitHub에 올리지 않고 안전한 로컬 환경 또는 GitHub Secrets로 관리합니다.

로컬 출시 빌드:

```bash
./gradlew clean :app:bundleRelease
```

결과:

```text
app/build/outputs/bundle/release/app-release.aab
```

