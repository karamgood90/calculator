# 계산기 (웹 + Android 앱)

기본 계산기를 **웹(GitHub Pages)** 과 **Capacitor 안드로이드 앱** 두 가지로 함께 쓰는 저장소입니다.
안드로이드 앱에는 **AdMob 하단 배너**가 연결되어 있고, 지금은 **Google 공식 테스트 광고 ID**가 들어 있어
Android Studio에서 바로 실행하면 테스트 광고가 뜹니다.

| 구분 | 위치 | 주소 |
| --- | --- | --- |
| 웹(공개) | 저장소 루트 `index.html` | https://karamgood90.github.io/calculator/ |
| 앱(안드로이드) | `www/index.html` + `android/` | Android Studio에서 빌드 |

> 루트 `index.html`은 GitHub Pages용이라 그대로 두었습니다. 앱에서 보이는 화면은 `www/index.html`입니다.
> 계산기 기능을 고칠 때는 **`www/index.html`을 고친 뒤 `npx cap sync android`** 를 실행해야 앱에 반영됩니다.
> 웹 페이지에도 같이 반영하려면 루트 `index.html`도 수정하세요(광고 코드는 넣지 않아도 됩니다).

---

## 1. 처음 빌드하는 방법 (Android Studio)

준비물: Node.js 20 이상, Android Studio(최신), JDK 21(Android Studio에 포함).

```bash
# 1) 저장소 폴더에서 의존성 설치
npm install

# 2) 웹 자산(www/)과 AdMob 플러그인을 안드로이드 프로젝트에 동기화
npx cap sync android

# 3) 안드로이드 프로젝트 열기 (Android Studio가 실행됩니다)
npx cap open android
```

`npx cap open android`가 안 되면 Android Studio에서 **File → Open** 으로 이 저장소의 **`android` 폴더**를 직접 선택해도 됩니다.

그다음:

1. 상단의 기기 선택에서 에뮬레이터나 USB로 연결한 휴대폰을 고릅니다.
2. **Run ▶** 을 누릅니다. (처음에는 Gradle 동기화 때문에 몇 분 걸릴 수 있습니다.)
3. 앱이 뜨면 화면 아래에 **"Test Ad"** 라고 쓰인 배너가 표시됩니다. 이게 정상입니다.

> 첫 실행 시 Gradle이 `google()` 저장소에서 Google Mobile Ads SDK(25.4.x)를 내려받습니다. 인터넷 연결이 필요합니다.

---

## 2. 실제 광고로 바꾸는 곳 (딱 2군데)

지금은 Google 공식 테스트 ID라서 아무리 눌러도 수익이 잡히지 않고, 정책 위반도 아닙니다.
본인 AdMob 계정에서 앱과 광고 단위를 만든 뒤 아래 두 값을 바꾸세요.

### (1) 앱 ID — `android/app/src/main/AndroidManifest.xml`

`<application>` 안의 이 부분을 본인 **앱 ID**로 교체합니다. (`~`가 들어가는 값입니다.)

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713" />   <!-- ← 여기를 교체 -->
```

### (2) 배너 광고 단위 ID — `www/index.html` 맨 아래 스크립트

```html
const ADMOB_BANNER_ID = "ca-app-pub-3940256099942544/6300978111"; // ← 여기를 교체
```

- 앱 ID: AdMob 콘솔 → 앱 → 앱 설정의 `ca-app-pub-0000000000000000~0000000000` 형식
- 배너 ID: AdMob 콘솔 → 앱 → 광고 단위 → 배너의 `ca-app-pub-0000000000000000/0000000000` 형식
- 코드에서 `adSize: "ADAPTIVE_BANNER"`, `position: "BOTTOM_CENTER"` 로 하단에 붙입니다.
  배너 높이만큼 화면 아래 여백(`--ad-inset`)을 자동으로 비워 계산기 버튼을 가리지 않습니다.

바꾼 뒤에는 반드시 다시 동기화하고 빌드하세요.

```bash
npx cap sync android
```

> ⚠️ 실제 광고 ID로 테스트하면서 본인 휴대폰에서 광고를 계속 누르면 "무효 트래픽"으로 계정이 정지될 수 있습니다.
> 테스트는 **테스트 ID**로 하거나, AdMob의 **테스트 기기**로 등록한 기기에서 하세요.

---

## 3. 폴더 구조

```
calculator/
├─ index.html                 # GitHub Pages 웹 계산기 (그대로 유지)
├─ www/
│  └─ index.html              # 앱용 계산기 화면 + AdMob 배너 코드
├─ capacitor.config.json      # appId: com.karamgood90.calculator, webDir: www
├─ package.json               # Capacitor 8 / AdMob 플러그인 의존성
└─ android/                   # Capacitor가 생성한 안드로이드 네이티브 프로젝트
   └─ app/src/main/AndroidManifest.xml   # AdMob 앱 ID(테스트) 메타데이터
```

- `webDir`가 `www`라서 앱은 `www/index.html`을 불러옵니다. 루트 `index.html`은 웹 전용입니다.
- `node_modules/`, 안드로이드 빌드 산출물은 `.gitignore`로 제외되어 있습니다.
  (`android/app/src/main/assets/public` 등은 `npx cap sync android`가 다시 만들어 줍니다.)

---

## 4. 자주 겪는 문제

- **배너가 안 보여요** → `npx cap sync android` 후 다시 빌드했는지 확인하세요. 에뮬레이터·기기 모두 인터넷이 되어야 합니다.
  Logcat에서 `AdMob`으로 시작하는 로그를 보면 원인이 나옵니다.
- **Gradle 동기화 실패 (SDK 없음)** → Android Studio → SDK Manager에서 Android SDK Platform 36과 Build-Tools를 설치하세요.
- **`npm install` 오류** → Node.js 20 이상인지 확인하세요. (Capacitor 8 기준)
- **웹(GitHub Pages)만 고치고 싶어요** → 루트 `index.html`만 수정하면 됩니다. 앱과는 별개입니다.
