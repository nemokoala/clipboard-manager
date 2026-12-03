# 📋 ClipBoard Manager — 클립보드 히스토리 매니저

복사한 텍스트·링크·이미지를 자동으로 기록하고, 전역 단축키로 언제든 꺼내 쓰는
데스크탑 클립보드 매니저입니다. **macOS / Windows** 모두 지원합니다.

<p>
  <img alt="Electron" src="https://img.shields.io/badge/Electron-30-47848F?logo=electron&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="TailwindCSS" src="https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="better-sqlite3" src="https://img.shields.io/badge/better--sqlite3-9-003B57?logo=sqlite&logoColor=white">
</p>

![오버레이 메인 창](docs/screenshots/overlay.png)

![여러 항목 선택·삭제](docs/screenshots/multi-select.png)

![설정 창](docs/screenshots/settings.png)

![라이트/다크 테마](docs/screenshots/light-dark.png)

## ✨ 기능

- **자동 캡처** — 클립보드 변경을 감지해 저장 (직전 항목과 중복이면 건너뜀). OS 의 클립보드 변경 카운터(Windows `GetClipboardSequenceNumber`, macOS `changeCount`)를 `koffi` 로 읽어, 바뀌지 않은 tick 에서는 내용을 읽지 않으므로 유휴 CPU 가 사실상 0 입니다. 변화가 없으면 폴링 간격을 500ms → 1000ms 로 늘립니다.
- **타입 분류** — `text` / `link`(http·https) / `image`(PNG) 자동 구분 후 탭 필터 제공
- **영구 저장** — `better-sqlite3` 로 로컬 DB(`userData/clipboard.db`)에 보관, 재시작해도 유지. 이미지는 목록용 축소본을 따로 저장해 목록에 원본을 싣지 않습니다.
- **오버레이 창** — `Ctrl/Cmd + Shift + V` 로 토글하는 frameless 창, 포커스를 잃으면 자동 숨김
- **날짜별 목록** — 고정됨 / 오늘 / 어제 … 날짜 그룹으로 나누고, 카드는 시간·빠른 복사 번호를 오른쪽 칸에 둔 한 줄 형태. 가상 스크롤(`@tanstack/react-virtual`)로 화면 근처 행만 그려 항목이 수천 개여도 가볍습니다.
- **여러 항목 선택·삭제** — `Ctrl/Cmd + 클릭` 토글, `Shift + 클릭` 범위 선택, 날짜 헤더의 "이 날짜 선택". 선택 중에는 상단에 "N개 선택됨 · 선택 해제 · N개 삭제" 가 나오고, 한 트랜잭션으로 지웁니다.
- **화면 캡처** — `Ctrl/Cmd + Shift + S` 로 실행, 창 자동 선택 또는 자유 영역 드래그 후 미리보기·복사·PNG 저장 (다중 모니터 지원)
- **고정(즐겨찾기)** — 중요한 항목을 상단에 고정, 자동 정리 대상에서 제외
- **자동 정리** — 보관 기간(일) / 최대 개수 초과 시 오래된 항목부터 삭제 (기본값 무제한)
- **빠른 복사** — 목록이 열린 상태에서 `수정자 + 숫자키(1~9, 0)` 로 해당 항목을 즉시 복사 (수정자는 Ctrl·Alt·Shift 중 선택, 0 은 10번째)
- **테마** — 라이트 / 다크 / 시스템(OS 추종) 3종, 모든 창에 실시간 반영
- **트레이** — 열기 / 전체 삭제 / 종료, 로그인 시 자동 실행 옵션 (자동 실행 시에는 창을 띄우지 않고 백그라운드에서 시작)
- **커스터마이즈** — 오버레이·캡처 전역 단축키 재지정, 창 크기 저장, 포커스 아웃 시 숨김 여부 토글

## 🛠 기술 스택

| 영역          | 사용 기술                                                       |
| ------------- | --------------------------------------------------------------- |
| 메인 프로세스 | Electron 30, TypeScript, better-sqlite3, electron-store, koffi  |
| 렌더러        | React 18, TailwindCSS 3, Vite 5, @tanstack/react-virtual        |
| 빌드          | vite-plugin-electron, electron-builder(NSIS · DMG)              |

## 🏗 아키텍처

세 계층으로 분리되어 있고, 렌더러는 오직 preload 가 노출한 API 로만 메인과 통신합니다.

![아키텍처 구성도](docs/screenshots/architecture.png)

- **렌더러 → 메인**: `window.clipboardAPI.xxx()` → `ipcRenderer.invoke(채널)` → `ipcMain.handle(채널)`
- **메인 → 렌더러**: `webContents.send(채널)` → preload 의 `onNewItem` / `onRefresh` / `onToast` / `onThemeChanged` / `onCapture*` 구독

```
electron/
  main.ts        앱 부트스트랩(whenReady / 종료 정리)
  ipc.ts         모든 IPC 채널 등록
  preload.ts     contextBridge 로 window.clipboardAPI 노출
  db.ts          better-sqlite3 CRUD + 보관 정책 정리
  purge.ts       보관 기간 / 최대 개수 기준 정리
  clipboard.ts   클립보드 폴링(적응형 간격)
  clipboard-counter.ts OS 클립보드 변경 카운터(koffi FFI)
  classify.ts    text / link 분류
  thumbnail.ts   이미지 목록용 축소본 생성
  backfill.ts    축소본이 없는 옛 이미지를 백그라운드에서 채움
  settings.ts    electron-store 기반 설정
  shortcuts.ts   전역 단축키 등록·해제
  launch.ts      로그인 시 자동 실행 + 숨김 시작
  window-bounds.ts Windows 창 경계 자동 감지
  display-modes.ts 모니터 실제 해상도(다중 모니터 캡처)
  theme.ts       라이트/다크 판정 + 창 배경색
  broadcast.ts   모든 창에 이벤트 전파
  tray.ts        트레이 아이콘 + 메뉴
  windows/       overlay.ts · capture.ts · settings-window.ts · toast.ts · shared.ts

src/
  App.tsx        오버레이 메인 UI (검색 · 탭 · 선택 상태 · 빠른 복사)
  main.tsx       URL 해시로 오버레이/설정/토스트/캡처 분기 렌더링
  components/    SearchBar · TabBar · StorageInfo · SelectionBar · HistoryList(가상 스크롤) ·
                 DateGroup · HistoryItem · Settings · CaptureOverlay · CapturePreview · Toast ·
                 ui/(Toggle · SegmentedControl · OptionGrid)
  utils/         accelerator.ts · format.ts · image.ts · theme.ts · platform.ts
  types/         공유 타입 (preload 에서 API 타입을 파생)
```

### 보안 설계

- `contextIsolation: true`, `nodeIntegration: false`
- 네이티브 모듈(`better-sqlite3`)은 **메인 프로세스에서만** 사용
- 렌더러는 `window.clipboardAPI`(preload contextBridge) 를 통해서만 DB/클립보드에 접근
- `window.clipboardAPI` 의 타입은 preload 구현에서 `typeof` 로 파생시켜, 손으로 적은
  인터페이스가 실제 구현과 어긋나는 일이 없게 했습니다

## 🚀 개발

```bash
npm install      # 의존성 설치 + better-sqlite3 네이티브 리빌드
npm run dev      # Vite 개발 서버 + Electron 자동 실행
npm run build    # 타입체크(tsc) + 프로덕션 번들
npm run lint     # ESLint
npm run format   # Prettier 일괄 포맷
```

### ⚠️ `ELECTRON_RUN_AS_NODE` 주의

셸 환경에 `ELECTRON_RUN_AS_NODE=1` 이 설정되어 있으면 Electron 이 **일반 Node 로
실행**되어 `require('electron')` 이 API 객체 대신 실행파일 경로 문자열을 반환합니다
(→ `app.whenReady` 가 undefined). 앱 실행 전에 해제하세요.

```powershell
# PowerShell
$env:ELECTRON_RUN_AS_NODE=$null ; npm run dev
```

```bash
# bash
unset ELECTRON_RUN_AS_NODE && npm run dev
```

## 📦 빌드 / 배포

```bash
npm run dist:win   # Windows NSIS 설치 프로그램
npm run dist:mac   # macOS DMG
```

배포 전 `assets/` 에 아이콘을 넣어주세요 (자세한 내용은 `assets/README.md`):

- `icon.ico` (Windows, 트레이 포함)
- `icon.icns` (macOS)
- `iconTemplate.png` (macOS 트레이)

아이콘이 없어도 개발 실행은 가능합니다(투명 플레이스홀더 폴백).

## 📄 라이선스

[MIT](LICENSE)
