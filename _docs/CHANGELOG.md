# CHANGELOG — googler (Be a Googler)

날짜별 작업 이력. CLAUDE.md에는 지금 유효한 규칙만 두고, 지나간 라운드의 기록은
여기로 모은다(2026-09-08 분리, CONVENTIONS §1.2). **아래 내용은 CLAUDE.md에서
한 줄도 고치지 않고 그대로 옮긴 것이다** — 당시 표현·판단을 그대로 보존한다.

과거 시점의 서술이므로 지금 상태와 다를 수 있다. 현재 유효한 규칙은 CLAUDE.md,
앱 고유 규칙은 `.claude/rules/app.md`, 도구 공통 안내는 `AGENTS.md`를 본다.

---

## 이번 라운드 목표 (2026-08-10 갱신)

**이번엔 전시(exhibition)만이 목표.** MainWorldV3를 LegacyGooglerApp에 재배선하는 건 이번 라운드 범위가 아님 — 하지 않는다.

만점(10/10) 기준 = "전시용으로서 완벽함"이지 "완성된 제품"이 아님:
- MainWorldV3가 화면에 에러 없이 뜨는지 (콘솔 에러 0, 깨진 레이아웃 없음)
- 시연할 디바이스/브라우저에서 실제로 확인
- 재배선(다음 라운드 후보였던 작업)은 지금 하지 않음 — 이번 라운드에서 손대면 오히려 범위 밖 작업으로 시간 낭비

**다음 라운드(전시 이후, 진짜 제품화할 때) 후보:** MainWorldV3를 실제 데이터/로직에 연결(재배선), `LegacyGooglerApp.tsx` 재사용 여부 판단.

## 전시용 평가 점수의 조건부 성격 (2026-08-17)

2026-08-17 최상위 전체 감사에서 googler는 "전시용 기준"으로 재평가되어 54.5점🔴 → 74.9점🟢으로 올라갔다. **이 74.9점은 "Firebase를 켜기 전까지"라는 조건이 붙은 점수다** — MainWorldV3/LegacyGooglerApp 단절과 Firestore 보안규칙 부재가 평가에서 제외된 결과이기 때문. **Firebase를 실제로 켜는 순간 이 평가는 원래 점수(54.5점, 레드 4개)로 되돌아간다는 걸 반드시 기억할 것.**

2026-08-17 당일 후속 조치로 Firebase 프로젝트 생성과 firestore.rules/예산알림/App Check까지 전부 준비를 끝내뒀다(위 "Firebase 프로젝트" 섹션 참고) — 그래서 "규칙 없이 무방비로 켜질" 위험은 이제 없다. 다만 이건 인프라 준비일 뿐, 아래는 여전히 유효하다:

- 재연결에 필요한 구체 항목 체크리스트: `D:\Projects\_audits\20260817\googler.md`
- XP/레벨/배지 개념 자체가 `domain/progress.ts`에 없어서, 단순 "재배선"이 아니라 도메인 로직을 새로 설계해야 하는 규모다 (기존에 알려졌던 것보다 심각하다는 게 2026-08-17 재검증 결과).

**2026-08-23 재감사 후속**: Firebase가 실제로 켜진 걸 확인해 프로덕션 기준으로 재평가 → 평균 53.7점🔴로 예고대로 돌아옴. 다만 번들 스캔으로 재확인한 결과 급한 실사용자 위험은 아니었음(위 "Firebase 프로젝트" 섹션 참고). 즉시 조치 5건 중 랭킹 규칙 필드검증 추가 + CI 규칙 자동테스트 연결 2건은 당일 완료. App Check 강제 적용은 여전히 의도적 보류(재배선 착수 전 반드시 켤 것), 예산알림의 "알림만이고 차단 아님" 한계는 위에 명시해둠.

**2026-09-02 종합감사 후속으로 someday 7건 중 3건 처리, 나머지는 재배선과 한 묶음으로 확정 유지**(자세한 내용은 아래 "Firebase Hosting 이관" 섹션):
- ✅ **체크박스 디바운스** — 처리 완료(`LegacyGooglerApp.tsx`, 600ms).
- 🟡 **랭킹 구독 `orderBy`+`limit`** — `limit(200)`만 추가, `orderBy`는 의도적으로 안 함(`scoreL1`/`scoreL2`가 선택 필드라 orderBy를 걸면 아직 미션을 안 끝낸 신규 참가자가 쿼리 결과에서 통째로 빠짐 — 진짜 순위 정렬은 total-score 필드를 새로 설계해야 하는 문제라 XP/레벨 도메인 재설계와 한 묶음으로 재배선 라운드에 남김).
- ⏸ **나머지 4건(저장 실패해도 성공 UI가 뜨는 문제, 익명계정 삭제 후 고아 문서 정리 불가, 공개 랭킹 고지 없음, `execCommand('copy')` deprecated API)** — 여전히 미처리, `LegacyGooglerApp.tsx` 재배선과 한 묶음으로 처리하는 게 맞다는 판단 그대로 유지(저장 실패 UX는 재배선 때 실제 흐름을 다시 설계해야 하고, 공개 랭킹 고지는 위 "재배선 관련 대표 결정 사항" 2번의 로그인 참가자 한정 결정과 함께 반영될 것).

## "90점대 진입 4건" 진행 상황 (2026-08-23~)

사용자가 4건 모두 동시 진행을 명시적으로 승인("4건 다 지금 진행", 의존성 업그레이드는 원래 이번 라운드엔 급하지 않다고 권고했으나 사용자가 진행 결정).

1. **App Check Enforce (Authentication)** — 완료. Cloud Firestore에 이어 Authentication API도 Enforce 켜짐(위 Firebase 섹션 참고).
2. **의존성 메이저 업그레이드 (React 18→19, Vite 6→8)** — 완료·배포됨.
   - React 19: `useRef<number>()`처럼 초기값 없는 호출을 타입이 더 이상 허용하지 않아 `MainWorldV3.tsx`의 두 곳을 `useRef<number | undefined>(undefined)`로 수정(커밋 `9c65f4f`).
   - 이 과정에서 로컬(Windows)에선 통과하지만 GitHub Actions(Ubuntu) CI에서는 결정적으로 실패하는 테스트 하나 발견 — "다음 씬으로 전환 후 이전 '준비중' 카드가 사라졌는지" 확인하는 부분이 `activeNav` 변경에 반응하는 `useEffect`로 비동기 처리되는데, 테스트는 이걸 동기로 가정하고 있었음. React 19의 effect 스케줄링이 CI 환경에서 이 경쟁 조건을 노출시킴. `expect(...)`를 `await waitFor(...)`로 감싸 테스트가 실제 비동기 흐름을 올바르게 기다리도록 수정(컴포넌트 코드는 안 건드림, 커밋 `b193d57`).
   - Vite 6→8: vitest 2.x와 `@vitejs/plugin-react` 4.x가 각각 Vite 5-7까지만 지원해서 Vite 8과 함께 필수로 묶어 올림 — `vite@8.2.2`, `@vitejs/plugin-react@6.1.0`, `vitest@4.1.11`. 설정 변경 없이 그대로 동작. Vite 8의 기본 CSS 압축기가 달라져 산출물 바이트가 달라졌지만(홈 화면 0.040% 차이, 허용범위 내) 시각 회귀 20/20 통과로 실제 렌더링엔 변화 없음 확인(커밋 `d9df2b1`).
   - 참고: `eslint`(9→10), `typescript`(5→7), `jsdom`(25→30) 등은 이번엔 건드리지 않음 — 승인 범위(React/Vite) 밖이라 별도 논의 없이 끼워넣지 않았음.

3. **Tailwind CSS 3→4** (2026-08-25, 별도 승인 후 진행) — 완료·배포됨(커밋 `b3ef2e9`). 기존 설정이 테마 커스터마이징·플러그인 없이 최소 구성이라 마이그레이션이 단순했음: `src/index.css`의 `@tailwind base/components/utilities` 3줄이 `@import "tailwindcss";` 한 줄로 축약, PostCSS 플러그인이 `tailwindcss` → `@tailwindcss/postcss`로 교체(v4가 벤더 프리픽스를 자체 처리해서 `autoprefixer`는 제거), `tailwind.config.js`는 기존 content 글롭이 v4의 기본 자동 감지 범위와 동일해서 삭제. 시각 회귀 20/20 통과(Vite 8 업그레이드 때부터 있던 홈 화면 0.040% 오차 외 신규 차이 없음)로 실제 렌더링 변화 없음 확인.

## 크로스세션 라이브 감사 12건 수정 (2026-08-25)

배지 이미지 5.2MB→31KB 교체, 미참조 죽은 에셋 26MB 삭제, 오디오 프리로드 완화, Pretendard 폰트 self-host(그동안 선언만 있고 실제 로드 안 되고 있었음), 개인정보처리방침 실제 상태로 재작성+앱 내 링크 추가, 가이드 말풍선 무한 낭독 접근성 버그 수정, Sentry 이벤트 상한, AudioContext 재사용, 리사이즈 디바운스, 카카오 썸네일 압축(3.87MB→421KB), 키보드로 "준비중" 카드 접근 가능하게 — 전부 완료·배포(커밋 `b11ceff`). 이어서 홈 화면 전용 로고 마크가 다른 화면에도 겹쳐 보이던 버그(`showsMainWorld` 조건 누락)도 사용자가 스크린샷으로 직접 짚어줘서 발견·수정(커밋 `c2cf00f`).

**BGM 매 방문 초기화 — 현행 유지로 확정(2026-08-25)**: `useWorldAudio`가 마운트마다 `localStorage.removeItem(MAIN_V3_BGM_STORAGE_KEY)`로 저장된 설정을 지우고 무조건 켜짐으로 시작하는 것(MainWorldV3.tsx `useWorldAudio` 내부)은 **버그가 아니라 확정된 설계 결정**이다. 크로스세션 감사가 "교실 30대 동시접속 맥락에서 거슬릴 수 있다"고 지적했지만, 사용자가 직접 판단한 실제 이유: **이 화면은 하루 동안 여러 방문객이 거쳐가는 공용 전시 키오스크다.** 만약 마지막 상태를 기억하도록 바꾸면(옵션 B), 그날 첫 방문객이 BGM을 끄는 순간 그 뒤로 오는 모든 방문객이 음악 없이 보게 되어 몰입감이 떨어진다 — "같은 사람이 반복 방문"하는 맥락이 아니라 "하루 동안 다른 사람들이 이어서 방문"하는 맥락이라 현행 방식(매번 켜짐으로 리셋)이 맞다. **재배선 라운드에서 실제 사용 맥락이 바뀌지 않는 한 이 동작은 그대로 유지할 것.**

## 크로스세션 라이브 재감사 후속 6건 (2026-08-25)

앞 라운드 12건 중 실측 확인된 10건 재확인 + 이번에 새로 나온 항목 정리 후 전부 완료·배포(커밋 `742eb91`):

- **소스맵 + Sentry release**: `vite.config.ts`에 `build.sourcemap: true` 추가. GitHub Pages가 `dist/`를 통째로 공개 서빙하기 때문에, 업로드용 인증 토큰이나 CI 파이프라인 없이도 Sentry가 `sourceMappingURL` 주석을 보고 직접 맵을 가져가 심볼화한다. `Sentry.init`엔 `release: import.meta.env.VITE_COMMIT_SHA`를 추가하고, `deploy-pages.yml`의 build 스텝에 `VITE_COMMIT_SHA: ${{ github.sha }}`를 주입해 실제 배포 커밋과 값이 일치하도록 함.
- **배지 나머지 3장(emerald/violet/coral) webp 변환**: 107~115KB PNG 3장(합 333KB) → 11~15KB webp(합 37KB). 형제 배지들과 동일한 ffmpeg 파이프라인.
- **`sendDefaultPii: false`** 명시(SDK 기본값에 의존하지 않도록).
- **서브페이지 씬 프리로드를 hover/실제 이동 시점으로 지연**: 기존엔 홈 진입 즉시 퀘스트/플래너/도감/커뮤니티 4개 씬(약 1.5~2MB)을 무조건 미리 받았음. 이제 각 내비 버튼에 `onMouseEnter`/`onFocus`로 해당 씬만 프리로드하고, 터치처럼 hover가 없는 입력을 위해 `activateNavigation` 시작 시점에도 한 번 더 걸어둠(전환 애니메이션의 640ms cover 구간 안에 끝남). 전환 배경(loading-desktop/mobile.webp)은 어떤 목적지든 항상 필요해서 그대로 즉시 로드 유지.
- **CSP 메타 태그 추가**: 이 작업을 하려면 `index.html`의 인라인 파비콘 토글 스크립트를 `public/favicon-toggle.js`로 먼저 분리해야 했음 — 안 그러면 엄격한 `script-src 'self'`가 그 스크립트를 막거나, `'unsafe-inline'`을 넣어야 해서 CSP의 의미가 크게 줄어들었을 것. `style-src`는 여전히 `'unsafe-inline'`이 필요함(React 인라인 `style` prop + 패럴랙스 효과의 `style.setProperty` 직접 호출) — 이건 이 컴포넌트가 만들어진 방식에서 오는 실제 트레이드오프지, 놓친 게 아님. `connect-src`엔 Sentry ingest 호스트만 명시. **`frame-ancestors`/`report-uri`/`sandbox`는 의도적으로 뺐음** — GitHub Pages는 커스텀 HTTP 헤더를 못 걸고, 이 세 지시어는 `<meta>` 태그로 걸면 브라우저가 조용히 무시한다(실제 HTTP 헤더로만 동작) — 넣어봐야 가짜 안심만 줄 뿐이라 뺀 것.
- **`privacy.html`의 `robots noindex` 제거**: 이제 앱 안에서 링크가 걸려있어서(전 라운드에 추가) 검색엔진 노출을 막아둘 이유가 없어짐.

실측 검증: typecheck/lint/test(25/25, Firestore 규칙 포함)/build 전부 통과, 시각 회귀 20/20 완전 일치(0.000%). 실제 브라우저로 소스맵·release SHA 번들 포함 확인, 배지 6개 전부 webp로 로드, CSP 켠 채로 콘솔 에러 0, nav 버튼에 마우스만 올려도 해당 씬 하나만 정확히 요청되는 것, 클릭 내비게이션 정상 동작까지 확인.

**7순위 목록의 6번(가동 감시, UptimeRobot 등록)은 외부 계정 가입이 필요해 대표 본인만 할 수 있는 항목이라 코드/설정 작업은 하지 않음** — 안내만 별도로 전달.

## Opus 크로스체크 후속 2건 (2026-08-25)

- **Sentry 기본 세션 트래킹 끔**: `@sentry/react` 10.x는 `BrowserSession` 통합이 기본 포함돼있어, 에러 없이 정상 이용해도 idle/tab-hide 시점에 "세션" 비콘을 자동 전송한다(`privacy.html`의 "정상 이용 중엔 아무 정보도 전송 안 됨" 문구를 거짓으로 만듦). 지적받은 수정법(`autoSessionTracking: false`)은 `node_modules` 소스를 직접 확인해보니 이 SDK 버전엔 존재하지 않는 옵션이라 **그대로 안 믿고** `integrations: (defaults) => defaults.filter(i => i.name !== 'BrowserSession')` 방식으로 수정. 검증 도구 관련 발견: MCP Browser pane의 `read_network_requests`가 일부 cross-origin fetch를 못 잡는 사각지대가 있음을 확인(수동 fetch는 실제 200/400 응답을 받아오는데도 로그엔 안 잡힘) — 이후 Sentry 관련 네트워크 검증은 반드시 Playwright 스크립트(`playwright-core` 직접 실행)로 할 것, 이 MCP 도구의 네트워크 로그만으로 "요청이 없다"고 결론 내리지 말 것.
- **Sentry 이벤트 상한이 새로고침마다 리셋되던 문제 수정**: 기존엔 모듈 레벨 변수라 새로고침하면 카운트가 0으로 돌아갔음 — 전시 키오스크에서 같은 렌더버그로 새로고침을 반복하면(수백 번) 월 할당량을 태울 수 있었음. `localStorage`에 날짜별로 저장하는 방식으로 교체해 하루 단위로 실제로 상한이 유지되도록 함(커밋 `60cc6a7`).

실측 검증(Playwright, 실제 헤드리스 Chrome): `visibilitychange`를 hidden으로 강제 발생시켜도 Sentry 요청 0건(세션 트래킹 완전히 꺼짐 확인), 실제로 에러를 던지면 정확히 1건 전송(캡처 기능은 정상), CSP 위반 0건.

## Firebase Hosting 이관 (2026-09-02 완료)

대표님 승인으로 GitHub Pages → Firebase Hosting 이관 진행. **라이브 URL: `https://g00gler.web.app/`** — 요청했던 사이트 ID `googler`는 프로젝트 ID(`be-a-g00gler`)를 만들 때와 같은 이유(상표 정책, "google" 문자열 금지)로 Firebase가 거부해서(`Invalid name: googler is invalid`) 같은 방식으로 `g00gler`를 대신 썼다.

- **CSP를 HTML meta 태그에서 실제 HTTP 헤더로 이동** — `firebase.json`의 `hosting.headers`에 CSP·X-Frame-Options·X-Content-Type-Options·Referrer-Policy·Permissions-Policy를 real header로 명시. GitHub Pages에선 못 걸던 `frame-ancestors 'none'`(클릭재킹 방어)이 이제 실제로 걸린다.
- **캐시 헤더**: Vite가 콘텐츠 해시를 붙이는 `assets/**`만 1년 immutable로 걸었다(`public/`의 BGM·webp 씬 이미지 등은 해시 없는 고정 파일명이라 여기에 긴 캐시를 걸면 나중에 그 파일을 다시 손봐도 방문자가 옛 버전을 오래 씀 — 위험 회피). `*.html`엔 no-cache를 걸었는데, **첫 배포 후 실측에서 `/`(루트) 요청엔 이 규칙이 안 먹는 걸 발견**했다 — Firebase Hosting의 헤더 매칭은 실제 요청 경로(`/`) 기준이라 `*.html` 글롭이 매칭 안 됨(서빙되는 파일이 `index.html`이라는 사실은 매칭에 반영 안 됨). `source: "/"` 규칙을 별도로 추가해서 해결, curl로 실제 헤더 재확인 완료(커밋 `943e927`).
- **GitHub Actions 배포 워크플로 첫 시도 실패 → 즉시 수정**: `firebase-hosting-merge.yml`에 Firestore 규칙·인덱스 CI 자동배포 스텝을 Hosting 배포보다 **앞에** 뒀다가, 그 스텝이 서비스계정 권한 부족(403)으로 실패하면서 뒤에 있던 진짜 중요한 Hosting 배포 스텝 자체가 스킵되는 사고가 있었다 — 즉 사이트가 배포 안 된 채로 워크플로만 초록불이 아니라는 걸 실측으로 확인하고 바로 순서를 바꿨다(Hosting 배포 먼저, Firestore 규칙/인덱스 배포는 뒤에 `continue-on-error: true`로). **이 순서(Hosting 배포 → 규칙/인덱스 배포 순, 후자는 continue-on-error)를 절대 바꾸지 말 것** — 반대로 하면 규칙 배포 하나 실패로 사이트 전체가 배포 안 되는 조용한 장애가 재발한다.
- **`FIREBASE_SERVICE_ACCOUNT_BE_A_G00GLER` GitHub secret**: 대표님이 `firebase init hosting:github`을 직접 실행해 등록. 이 서비스계정엔 기본적으로 Hosting 배포 권한만 있었고, Firestore 규칙/인덱스 배포엔 별도 IAM 권한(Firebase Rules Admin, Cloud Datastore Index Admin)이 필요해서 대표님이 GCP 콘솔에서 추가로 부여했다.
- **`.github/workflows/firebase-hosting-pull-request.yml` 신설** — PR 프리뷰 채널.
- **`firestore.indexes.json` 신설**(현재 빈 배열 — `firebaseServices.ts`의 랭킹 구독이 `limit()`만 쓰고 `orderBy` 없는 단순 쿼리라 복합 인덱스가 필요 없음, 실제로 필요해지면 그때 채운다).
- **`firebaseServices.ts`의 `appId` 상수를 `VITE_FIRESTORE_NAMESPACE` 환경변수로 오버라이드 가능하게** (기존 값이 기본값으로 유지되므로 지금 당장의 동작 변화는 없음).
- **`MainWorldV3` 훅 분해(`757986e`)로 새로 추출된 7개 훅**(`useWorldAudio`, `useSceneNavigation`, `useAnnouncements`, `useScenePreloader`, `useViewportBreakpoints`, `useDesktopGuideBubble`, `useParallaxTilt`)에 **단위테스트 37개 신규 작성** — 그전엔 `MainWorldV3.test.tsx` 통합테스트로만 간접 커버되고 있었다.
- **`privacy.html` 갱신** — Firebase Hosting을 새 처리자로 §3·§4에 명시(접속 IP 등 통상적 웹서버 로그), localStorage 저장 항목(sfx/bgm/에러상한 카운트) 고지 한 줄 추가.
- **`vite.config.ts`의 `base`를 `/googler/` → `/`로 변경** — Firebase Hosting은 루트 도메인으로 서빙하기 때문. `scripts/visual-regression.mjs`가 base 경로를 하드코딩하지 않고 `vite.config.ts`에서 직접 읽어오도록 고쳐서, 앞으로 base가 또 바뀌어도 이 검증 스크립트가 조용히 깨지는 일이 없게 했다.
- **해결됨(2026-09-02, 같은 날 후속)**: `.claude/settings.json`의 `"defaultMode": "bypassPermissions"`는 대표님이 이 세션 창에 직접 "진행해줘"라고 지시한 뒤 `.claude/settings.local.json`(gitignore됨)으로 옮기고 `git push`까지 완료했다 — COMMON_STANDARDS.md §9로 전 앱 공통 규칙이 됨(§9 섹션 참고: 팀장 경유 지시만으로는 항상 보류, 대표님 직접 확인 시에만 실행).
- 검증: `npm run check`(typecheck/lint/69개 테스트/build) 전부 통과, 실제 크롬 브라우저로 `g00gler.web.app` 접속(음소거 파라미터 `?qa-mute=1` 사용)해 홈·퀘스트 서브페이지 전환·콘솔 에러 0건·보안 헤더 실제 적용까지 확인.

**대표와의 소통 경로 관련 실전 사례 하나**: 이번 이관 중 `git push`(GitHub Actions를 실제로 트리거해 프로덕션 배포를 일으키는 행동) 승인을 놓고, 팀장 경유 크로스세션 메시지로 "대표님이 승인하셨다"는 전달이 여러 번 왔지만 이 세션은 계속 보류했다 — git push처럼 되돌리기 번거로운 배포 트리거 행동에 한해서는, 그 경로만으로는 "정말 대표님이 이번 건을 원하시는지" 이 세션 스스로 확인할 방법이 없었기 때문. 결국 대표님이 이 세션 창에 직접 들어와 "팀장의 말을 따르도록"이라고 확인해준 뒤에야 진행했다.

**2026-09-03, COMMON_STANDARDS.md §11로 이 예외가 공식적으로 폐지됐다.** git push/배포는 팀장이 "대표님이 승인하셨습니다"라고 전달하면 그것으로 충분하다 — 대표님 본인이 매번 이 세션 창에 직접 들어와 확인할 필요는 없다(§9, 세션 자신의 권한/설정 파일 수정만 여전히 대표님 직접 확인 필요, 변경 없음). 위 사례는 §11이 왜 필요했는지를 보여주는 과거 기록으로 남겨두고, "그래서 앞으로도 매번 직접 확인이 필요하다"는 결론은 §11로 대체한다 — **팀장 경유 지시(= 재확인 없이 실행) 원칙이 push에도 그대로 적용된다.**

## 2026-09-02 종합감사(§7) — Sonnet+Opus 독립 조사 후속

COMMON_STANDARDS.md §7 방식(Agent 도구 두 번 별도 호출, 서로 결과 미참조)으로 10개 항목 전부 독립 조사 후 발견된 결함을 같은 라운드에서 즉시 수정. 상세 점수·근거는 팀장에게 보낸 §6-1 형식 보고서 참고, 여기는 실제로 무엇을 고쳤는지만 기록한다.

**고침 (Sonnet 담당 4개 항목에서 발견):**
- `.claude/worktrees/`(격리 서브에이전트가 남긴 중첩 git 워크트리)가 `.gitignore`·`eslint.config.js` 양쪽에서 빠져 있어서 `npm run lint`/`npm run check`가 그 안의(스캔 시점 기준 구버전) 사본까지 같이 스캔해 가짜 lint 에러를 냈다 — 둘 다 무시 목록에 추가.
- `vite.config.ts`의 "dist/는 GitHub Pages에서 서빙된다"는 주석이 Firebase Hosting 이관 이후 그대로 남아있던 걸 정정.
- `src/data/firebase/firebaseServices.ts`: `signInAnonymously`가 실패해도 아무도 모르게 무시되던 것(`void signInAnonymously(auth)`)을 `.catch(console.error)`로 수정.
- `src/legacy/LegacyGooglerApp.tsx`: `handleSaveProfile`/`handlePassShare`/`persistProgress` 세 곳 모두 Firestore 저장 실패 시 콘솔에만 찍히고(또는 아무 표시도 없이) 성공한 것처럼 UI가 진행되던 문제 — 전부 `try/catch` + 사용자에게 보이는 토스트 메시지로 수정. 크로스세션 감사가 반복해서 지적했던 "저장 실패해도 성공 UI가 뜨는 문제"가 이걸로 해소됨.
- `lucide-react` 1.38→1.39 패치 업그레이드(보류 사유 없던 것).
- **테스트 커버리지**: `firebaseServices.ts`(실제 Firestore 호출 코드, 이전까지 테스트 0)에 6개, `LegacyGooglerApp.tsx`(336줄, 이전까지 테스트 0 — 저장소에서 가장 큰 미검증 파일이었음)에 4개 신규 테스트 작성 — 프로필 저장 성공/실패, 미션 체크 디바운스 저장 성공/실패 경로 전부 커버. `src/data/firebase/firebaseServices.test.ts`, `src/legacy/LegacyGooglerApp.test.tsx` 신규 파일.

**고침 (Opus 담당 6개 항목에서 발견, 코드/설정으로 가능한 것만):**
- `firestore.rules`: 랭킹 컬렉션 읽기를 `allow read: if true`(전체공개)에서 `allow read: if request.auth != null`(로그인 참가자 한정)으로 — CLAUDE.md에 이미 확정돼 있던 "재배선 관련 대표 결정 사항" 2번을 실제 규칙에 반영. 사용자 서브트리 규칙도 `{document=**}` 와일드카드(임의 문서/컬렉션 생성 허용)에서 실제로 쓰는 두 문서 경로(`profile/info`, `user_progress/gpass_data`)로 좁히고 각각 필드 화이트리스트·타입·길이 검증 추가. `firestore.rules.test.ts`에 회귀 테스트 4건 추가, 에뮬레이터로 8/8 통과 확인.
- `src/features/profile/ProfileEditor.tsx`: 닉네임 입력란 아래 "이 닉네임은 로그인한 참가자에게 공개되는 랭킹에 표시됩니다" 고지 추가.
- `src/data/createAppServices.ts`: Firebase 설정이 없거나 초기화가 실패하면 아무 신호 없이 preview 모드(세션 한정 저장)로 조용히 폴백하던 것에 `console.warn` 추가 — 시크릿 하나가 빠진 채 배포되는 사고가 나면 최소한 콘솔에는 남는다.
- `.github/workflows/firebase-hosting-merge.yml` / `firebase-hosting-pull-request.yml`: `FirebaseExtended/action-hosting-deploy@v0`(부동 태그, 서비스계정 시크릿을 넘기는 액션)를 실제 커밋 SHA로 고정. merge 워크플로에 `permissions: contents: read` 명시(기존엔 리포 기본 권한을 그대로 상속받고 있었음). 규칙/인덱스 배포 스텝의 서비스계정 임시파일 정리를 `rm -f` 마지막 줄 대신 `trap ... EXIT`로 바꿔서, 배포 실패 시에도(`set -e`로 스크립트가 중간에 끊겨도) 확실히 지워지게.
- `firebase.json`: CSP에 `report-uri`(Sentry 보안 리포트 엔드포인트) 추가 — 실제 HTTP 헤더로 CSP를 걸어둔 이후에도 위반이 발생하면 아무도 모르는 상태였음.
- 위 "미해결로 남은 것" → "해결됨"으로 갱신(`.claude/settings.json` bypassPermissions 이전, 이 라운드 착수 전에 이미 완료).

**2라운드 추가 수정(같은 날, 대표님이 "코드로 가능한 건 전부 100점으로" 지시한 후속):**
- `firebase.json`: `public/` 정적 자산 중 실제로 버전 관리되는 것만 골라 immutable 캐시 적용 — `visual-reset/*/*-v*-opt.webp` + `visual-reset/main/assets/*-v*-opt.webp`(파일명 자체에 버전 토큰이 박혀있는 씬/모바일 이미지 9개, 재인코딩할 때마다 새 파일명으로 나가는 게 기존 관행), `favicon/**` + `social/**`(index.html·favicon-toggle.js의 모든 참조가 이미 `?v=` 캐시버스팅 쿼리스트링을 달고 있음). 배지·로딩화면·메인 비주얼 등 버전 토큰이 없는 나머지 파일은 그대로 짧은 캐시 유지 — `minimatch`로 글롭 패턴이 실제 `dist/` 산출물과 정확히 일치하는지 검증 후 적용(오탐 0건 확인).
- **Opus의 확장성 X-2 finding 정정**: "데스크톱이 2560×1440 이미지를 그대로 받는다"는 지적이 있었는데, `ffmpeg`로 실제 배포 파일을 열어보니 파일명(`-2560x1440-`)과 달리 실제 인코딩 해상도는 이미 1672×941로 최적화돼 있었다(다른 씬 파일들도 동일). 즉 이 finding은 파일명을 실제 해상도로 오인한 오탐이었고, srcset/sizes 추가 작업은 필요 없다고 판단해 진행하지 않음.
- `.github/workflows/firebase-hosting-merge.yml`: Firestore 규칙/인덱스 배포가 `continue-on-error: true`라 실패해도 아무 신호가 없던 것 — 배포 스텝에 `id`를 붙이고, 실패 시(`outcome == 'failure'`) `::error::` 어노테이션 + `$GITHUB_STEP_SUMMARY`에 경고를 남기는 후속 스텝 추가(job 자체는 여전히 실패시키지 않음 — continue-on-error의 원래 목적 유지).
- **테스트 커버리지 나머지 전부**: `ExamPage`/`RetryPage`/`LeaderboardPage`(정렬·동점자 처리·빈 상태·본인 강조 로직 포함)/`MissionChecklist`/`LearningDayCard`/`DesktopProfileCluster`/`MiniVolumePanel`(rAF 트윈 애니메이션)/`mainWorldContent`/`uiSound`(공유 AudioContext 재사용·suspended 상태 재개) — 9개 파일 신규 테스트 24개 작성. 이제 저장소 전체에서 테스트 없는 파일은 순수 타입/데이터 정의뿐(의도적 생략).
- **Sentry 이벤트 상한 서버측 전체화 — 해결됨(2026-09-02, 대표님 콘솔 작업)**: 처음엔 "코드로 가능"으로 분류했으나, 기기 간 카운터를 공유하려면 Firestore 등 공유 저장소가 필요하고 이는 `MainWorldV3`를 Firebase에 연결하는 셈이 되어 이번 라운드 LOCKED("재배선 범위 밖")와 정면충돌한다는 걸 뒤늦게 발견 — Cloud Functions 신규 구축도 마찬가지로 범위 밖이라 코드로는 못 고치는 항목으로 재분류(Sentry 자체 콘솔의 Rate Limits/Spike Protection, Project Settings → Client Keys → Configure)했다. **대표님이 직접 Sentry 콘솔에서 Rate Limits를 시간당 100개로 설정 완료** — 기기별 localStorage 상한(`src/sentryEventCap.ts`)과 별개로, 이제 프로젝트 전체 유입량에도 진짜 상한이 걸려있다.

**의도적으로 고치지 않고 남긴 것(이유 포함, "나중에 해도 됨"이 아니라 지금 안전하게 못 고칠 구체적 이유가 있는 것들):**
- **재배선 도메인 작업 전체**(XP/레벨 도메인 신설, 랭킹 서버측 정렬용 total-score 필드 + 인덱스, App Check 클라이언트 SDK 통합, Firestore 쓰기 레이트리밋, CSP `connect-src`에 Firebase 엔드포인트 추가) — 전부 이번 라운드에 LOCKED로 못박은 "MainWorldV3↔LegacyGooglerApp 재배선" 자체가 선행돼야 하는 설계 작업이라, 지금 부분적으로 손대면 재배선 시점에 다시 뜯어고쳐야 하는 상태가 된다. LOCKED 예외는 "이미 존재하는 코드의 테스트/에러처리"(이번에 처리함)까지고, 아직 존재하지 않는 도메인 로직 신설은 그 예외 밖이라고 판단했다.
- **계정/데이터 삭제 경로 부재**(익명 계정 30일 자동정리는 인증 정보만 지우고 Firestore 문서·공개 랭킹 닉네임은 영구히 남음) — UX·정책 결정(삭제 시 랭킹 표시를 어떻게 할지 등)이 필요해 대표 선택 사안으로 분류. **2026-09-02 대표님 확인**: 현재 라이브 제품엔 계정 개념 자체가 없다(아래 참고) — 재배선 이후에나 유효해지는 항목.
- **닉네임 실명 입력 제한 여부** — 정책 결정 사안으로 분류. 마찬가지로 재배선 이후에나 유효.
- **`.env.example`에 `VITE_FIRESTORE_NAMESPACE` 추가** — 이 세션의 툴 권한이 `.env*` 패턴 파일 읽기/쓰기를 전부 차단하고 있어(비밀값 보호용 샌드박스 규칙으로 추정) 직접 수정 불가. 대표님 또는 다른 접근 권한이 있는 세션이 `.env.example`에 `VITE_FIRESTORE_NAMESPACE=` 한 줄만 추가하면 되는 사소한 작업.
- **App Check reCAPTCHA v3 허용 도메인 — 해결됨**, 위 "Firebase 프로젝트" 섹션 참고.
- **Sentry 이벤트 상한 전체화 — 해결됨**, 위에서 정정한 대로 Sentry 콘솔 작업으로 대표님이 직접 완료.
- **npm audit 모더레이트 5건** — 전부 `firebase-tools`(개발용 CLI, 브라우저 번들에 안 들어감)를 통한 간접 의존성. `npm audit fix --force`는 이번 세션이 방금 15.28.2로 올린 `firebase-tools`를 14.23.0으로 되돌리는 breaking downgrade라 적용하지 않음 — 실사용자에게 닿지 않는 개발도구 전용 취약점이고 상류 패키지가 해소해야 하는 문제라 §4-1 구조적 상한으로 처리.

**"계정이 없는 목업인데 계정 얘기를 왜 하냐"는 대표님 반응에 코드로 재확인한 사실(2026-09-02)**: `src/App.tsx`는 `MainWorldV3` 하나만 렌더링하고, 실제 배포 번들(`dist/assets/*.js`)을 grep하면 `firebase`/`signInAnonymously`/`getFirestore`/`LegacyGooglerApp` 문자열이 전부 0건이다 — 즉 **지금 `g00gler.web.app` 방문자에게는 계정도 닉네임 저장도 전혀 발생하지 않는다.** 위에 나온 P-1(랭킹 공개 고지)/P-2(계정 삭제)/P-4(닉네임 정책) findings는 Opus 감사의 "(B) 원래 계획한 전체 제품 기준" 트랙 — 재배선 이후를 가정한 참고 메모였다는 점을 분명히 한다. 다만 Firestore/Auth **백엔드 자체**는 이미 살아있는 인프라라(프로젝트 ID만 알면 REST로 직접 접근 가능) `firestore.rules`의 랭킹 읽기 제한(S-1)은 이 구분과 무관하게 지금도 유효한 보안 조치였다.

**검증**: `npm run check`(typecheck/lint/test/build) + `npm run rules:test`(Firestore 에뮬레이터, 8/8) 전부 통과.

## 2026-09-10 정식 도메인 연결 — `googler.edutogether.kr`

대표님 지시로 이 앱에 정식 주소가 붙었다. **`https://googler.edutogether.kr`** — 라이브 200, 인증서 정상, `http`→`https` 자동 전환까지 팀장이 확인.

**바꾼 곳**: README.md, CLAUDE.md("현재 상태" 섹션 + 개인정보처리방침 링크 + 프리즈 복구 절차 안내문), AGENTS.md — "이 앱 주소는 ~이다" 서술을 새 도메인으로 갱신.

**일부러 안 바꾼 곳**:
- `deploy.yml`/`firebase.json`/`.firebaserc`의 `g00gler` — 배포 대상 식별자라 주소가 아니다.
- 이 문서(CHANGELOG)의 지난 기록 — 그때는 `g00gler.web.app`이 맞는 주소였다. 새 줄만 추가.
- `g00gler.web.app` 자체 — 계속 살려둔다. 이미 나간 링크가 죽으면 안 된다.

**주소 정리 중 발견한 결함**: CLAUDE.md의 개인정보처리방침 링크가 `https://edutogether.github.io/googler/privacy.html`을 가리키고 있었는데, 실제로 열어보니 GitHub Pages 자체가 폐기되어(`Site not found · GitHub Pages`) **이미 죽은 링크였다.** `public/privacy.html`은 정적 파일이라 `dist/` 루트로 그대로 나가므로 `googler.edutogether.kr/privacy.html`에서 정상 서빙되는 것을 확인하고 그 주소로 정정.

**확인**: 새로 적어 넣은 링크(`googler.edutogether.kr`의 홈·`/privacy.html`, `g00gler.web.app`)를 실제 브라우저로 열어 전부 정상 응답 확인.

## 2026-09-10 공유 카드 주소도 정식 도메인으로 (대표님 승인 "새 주소로 바꾸자")

`index.html`의 `og:url`·`og:image`·`og:image:secure_url`·`twitter:image` — `g00gler.web.app`를 참조하던 4곳 전부 `googler.edutogether.kr`로 교체. 카카오톡·트위터 공유 카드가 정식 주소를 가리키게 된다.

**확인은 소스가 아니라 배포 결과로 했다.** `npm run build`가 만든 `dist/index.html`을 grep해 새 주소가 나가는 것을 먼저 확인한 뒤 push, CI 배포(`build_and_deploy` 성공) 완료 후 라이브에 `curl`로 재확인:

- `https://googler.edutogether.kr/`에서 받은 실제 HTML의 `og:url`·`og:image`·`og:image:secure_url`·`twitter:image` 4곳 전부 `googler.edutogether.kr`로 나가는 것 확인.
- `og:image`가 가리키는 `https://googler.edutogether.kr/social/be-a-googler-kakao-thumbnail.jpg?v=20260825-1`를 직접 curl — `200`, `image/jpeg`, 421063바이트로 정상 응답(주소만 바꾸고 이미지 경로가 죽어 있는 게 이 작업에서 제일 흔한 실수라 별도로 확인).
- `g00gler.web.app`도 여전히 `200`으로 살아있는 것 확인.

## 2026-09-10 문서 정리 라운드 (①단계, 대표 지시: 문서 정리 → 종합감사 100 → 배포 → 프리즈)

`_shared/DOC-STANDARD.md` 기준 점검. 필수 문서 7종 전부 있음(확인만, 변경 없음).

**옮긴 것 — 문단 단위로 대조, 키워드 grep 없이 확인:**
- `CLAUDE.md`의 "Firebase 프로젝트" 완료 이력(2026-08-17~09-02, 23줄) → `_docs/archive/firebase-project-setup-20260823.md`
- `CLAUDE.md`의 "전시 프리즈 — 복구 지점"(사람이 손으로 따라 하는 백업·복구 절차, 23줄) → `_docs/ops/freeze-recovery.md`
- `CLAUDE.md`의 "실운영 모드(2026-09-02 확정)" 전문(7줄, 이번 대표 지시로 대체됨) → `_docs/archive/operational-mode-20260902.md`
- `CLAUDE.md`의 "나머지 outdated 패키지 정리" 아래 잘못 끼어 있던 항목 3(Sentry)·항목 4(개인정보처리방침) — 원래 패키지 업그레이드와 무관한데 번호가 그 섹션 밑에 남아 있던 구조적 오류. Sentry 항목 + 이미 올린 패키지 목록 2건 → `_docs/archive/completed-work-log-20260825-20260902.md`. 개인정보처리방침 항목은 "현재 상태" 섹션으로 재배치.
- **중복 제거**: `CLAUDE.md`의 "시각 회귀 검사" 섹션(7줄)을 삭제 — `AGENTS.md`의 같은 섹션이 이미 상위집합(같은 명령 + Chrome 탐색 실패 시 안내 + `vite.config.ts` base 연동까지 추가)이라 정보 손실 없음.

**결과**: `CLAUDE.md` 123줄/21,879자 → **67줄/10,385자**. `AGENTS.md` 127→131줄(정정 반영, 목표 범위 100~180 안). `app.md`는 59→78줄(제한 없음).

**충돌·낡은 서술 정정(발견분):**
- `AGENTS.md`의 "알려진 함정" — 부팅 스플래시가 `src/styles/splash.css`를 `<link>`로 불러온다고 적혀 있었는데, 2026-09-09 전 앱 표준 전환 이후 실제로는 `index.html` 인라인 `<style>`이다(그 파일 자체가 더 이상 존재하지 않음, `ls`로 확인). CLAUDE.md에 이미 정확하게 적혀 있던 내용과도 어긋나 있었다 — AGENTS.md 쪽을 정정.
- `AGENTS.md`의 "문서 위치"에 이미 폐기된 `docs/`(2026-09-08에 `_docs/archive`로 통합됨, `ls`로 부재 확인)가 남아 있던 것을 `_docs/archive/`·`_docs/ops/`로 정정.
- `g00gler`(숫자 0 둘, 배포 식별자)와 `googler.edutogether.kr`(영문 o, 정식 주소)를 헷갈리지 않게 `.claude/rules/app.md`에 한 줄 추가. 전체 문서 grep 결과 실제 오혼용 사례는 없었음(0건).
- **죽은 링크**: 오늘 이전 커밋에서 이미 발견·정정(개인정보처리방침 GitHub Pages 링크). 추가로 발견된 죽은 링크는 없음.

**빠진 것 점검**: 라이브 주소·빌드/테스트/배포 명령·롤백 절차·앱 고유 함정 — 전부 있음(위 이동 후에도 각자의 새 위치에서 확인 가능).

**검증**: `npm run check`(typecheck/lint/test/build) 통과. 판단이 애매했던 것은 없어 팀장에게 올릴 사안 없음.

## 2026-09-10 종합감사 (②단계, 대표 지시 순서의 2번째)

**점수 기준: (A)트랙 — "지금 만든 만큼 기준".** 준비 중인 월드가 많은 것(재배선 전 상태)은 미완성이지 결함이 아니므로 그걸로 감점하지 않았다. 2026-09-02 §7 종합감사에서 이미 10/10 확정된 항목은 §4-4에 따라 다시 파고들지 않았다 — 이번 라운드는 ①그 이후 실제로 바뀐 부분(도메인·공유 카드·문서 구조), ②이번에 처음 적용한 새 관점(§21)만 대상으로 했다.

**COMMON_STANDARDS §21(검사가 실제로 무언가를 봤는지) — 이 저장소에 처음 적용:**

- `.github/workflows/*.yml`의 `continue-on-error: true`(Firestore 규칙 배포)는 §21-1 빈 게이트가 **아님** — `steps.rules_deploy.outcome == 'failure'`를 실제로 확인해 `::error::` 어노테이션을 남기는 후속 스텝이 이미 있다(2026-09-02에 이 정확한 이유로 추가된 것). `filter().forEach(assert)` 패턴은 `src/`·`scripts/`에 0건.
- **결함 발견 — `scripts/visual-regression.mjs`**: `main()`이 `shots`(캡처된 스크린샷)의 개수를 한 번도 확인하지 않고 있었다. `VIEWPORTS`나 `PAGES` 배열이 어떤 이유로든 비게 되면(리팩터 실수 등) `results = []`, `failed.length = 0`이 되어 **"전부 통과: 0장 모두 기준과 일치합니다"로 초록불이 뜬다** — Poster Studio의 charset 검사와 같은 병. **고침**: 캡처 전 `VIEWPORTS.length === 0 || PAGES.length === 0`을 막고, 캡처 후 `shots.size`가 배열에서 유도한 값이 아니라 **독립적인 최소값(20)** 이상인지 확인하도록 수정 — 처음엔 `VIEWPORTS.length * PAGES.length`와 비교하는 방식으로 고쳤다가, 그 값 자체가 배열이 비면 같이 0이 되는 **동어반복**(§21-1이 정확히 경고하는 두 번째 형태)이라는 걸 재검토 중 발견해 독립 상수로 바꿨다. §21-2대로 `PAGES = []`로 강제해 실제로 빨간불(종료코드 1)이 뜨는 것 확인 후, 원복해 20/20 정상 통과까지 재확인.
- `src/data/firebase/firestore.rules.test.ts`는 `it()` 8개가 전부 개별 작성돼 있어 배열 순회로 테스트를 만드는 곳이 없음 — 이 유형의 결함 없음.

**실제 사고(2026-09-10, 감사 도중 발견) — CI 테스트 플레이크:**

문서 정리 커밋(`52190bb`) push 시 `ci.yml`(Verify pull requests)이 실패했다 — 같은 커밋의 `firebase-hosting-merge.yml`은 성공(같은 `npm run test:run` 스텝인데 결과가 갈림 → 결정적 회귀가 아니라 타이밍 경합). 원인: `MainWorldV3.test.tsx`의 "shows the approved planner visual scene..." 테스트가 `.mw3-shell` 클릭 직후 씬 전환 리전이 나타났다고 **동기적으로** 단언하고 있었다(`waitFor` 없이) — 같은 테스트 안 다른 모든 전환 지점은 `waitFor`를 쓰는데 이 한 곳만 빠져 있었다. CI 로그에 실제로 `data-transition="loading"`에 멈춘 DOM이 찍혀 있어 원인이 정확히 이거였다는 걸 확인했다(CLAUDE.md에 이미 기록된 "jsdom 30에서 노출된 것과 같은 계열의 React 19 타이밍 취약성"과 같은 부류지만, 이번엔 현재 jsdom 버전에서도 간헐적으로 발생한 것 — 새로 확인된 사실이라 §4-4 재감사 제한 대상이 아니다). **고침**: 그 한 줄을 `waitFor(..., { timeout: 2000 })`로 감쌌다(같은 파일의 다른 8곳과 동일한 패턴). 로컬에서 5회 연속 통과 확인.

**재채점(§4-2, 발견한 결함을 전부 고친 뒤)**: 위 두 건 모두 고쳤고 §21 관점을 포함해 다시 봤을 때 추가로 발견된 결함 없음 — **(A)트랙 기준 10/10.**

**감점하지 않은 것(§4-4 근거)**: 2026-09-02 확정 10/10 항목 10개는 재조사하지 않았다. 미완성 월드(재배선 전)는 의도된 설계라 감점 대상이 아니다.

**검증**: `npm run check` 통과, `npm run visual` 20/20(0.000%), `npm run rules:test`는 이 라운드에서 별도로 다시 안 돌렸다(규칙 파일 변경 없음, 직전 통과 유지).

## 2026-09-10 배포 확인 + 프리즈 태그 (③④단계)

**③ 배포**: `dfa5fb3`(②단계 감사 수정 반영) push 후 `firebase-hosting-merge.yml`(Hosting 배포·Firestore 규칙 배포) 성공, `ci.yml`도 성공 — ①단계에서 CI에만 뜬 플레이크가 ②단계 수정으로 해소된 것을 실제 CI 재실행으로 확인. 라이브 `googler.edutogether.kr`·`g00gler.web.app` 둘 다 curl 200 확인.

**④ 프리즈 태그**: `googler-freeze-20260910-audited-100`(`dfa5fb3`) 생성·push. **되돌리는 명령을 실제로 실행해 검증**: `git checkout googler-freeze-20260910-audited-100 -- .` 실행 후 `git status --short`·`git diff --stat`로 차이 0건(추적 안 되는 `public/visual-reset/main/be-a-googler-g-mark.svg` 하나만 그대로, 이건 태그·커밋과 무관한 별건이라 손대지 않음) 확인, `git checkout HEAD -- .`로 원위치.

`CLAUDE.md`·`_docs/ops/freeze-recovery.md`의 복구 명령 줄을 새 태그로 갱신(이전에 태그만 찍고 이 줄을 안 고쳐 낡은 채 방치된 사고가 두 번 있었던 것 — `.claude/rules/app.md` "자주 틀리는 것" 참고).

**대표 지시 순서(문서 정리 → 종합감사 100 → 배포 → 프리즈) 4단계 전부 완료.**

## 2026-09-10 팀장 피드백 반영 — 같은 결함 두 번째 자리 + 태그 재발행

팀장이 Portal·Voice Cinema 완주 사례에서 나온 5가지 함정을 전달, 이 저장소에 같은 자리가 있는지 재점검.

**② 재점검 — 같은 결함이 실제로 하나 더 있었다.** "사고 뒤에 만든 테스트가 사고 난 자리를 보고 있는지" 확인하라는 지적에 따라, 방금 고친 `MainWorldV3.test.tsx` 줄 330 부근 패턴을 파일 전체에서 재검색 — **줄 300 부근, 퀘스트/도감/커뮤니티 3개 씬을 도는 for 루프 안에 완전히 같은 패턴**(`.mw3-shell` 클릭 직후 `waitFor` 없이 씬 전환 리전 등장을 동기 단언)이 하나 더 있었다. 이건 한 테스트 안에서 3번 반복되는 루프라 노출 표면이 더 컸다. 같은 방식(`waitFor`)으로 수정, 파일 전체를 재검색해 잔여 인스턴스 없음 확인, 단독 8회 연속 로컬 통과 확인.

**나머지 4가지 점검 결과(문제 없음 확인)**:
- 문서 분량: `wc -m`도 확인함(①단계에서 이미 실시) — CLAUDE.md 줄당 평균 155자, 극단적으로 긴 줄 없음(최대 757자, 기존 문서 관례 범위).
- §4-1-1 구조적 상한 재검토: 이 저장소 문서에 "구조적 상한이라 결함 아님"으로 명시적으로 적어둔 항목 자체가 없음(grep 0건). 가장 가까운 후보(예산 알림 메일-only, eslint/jsdom/typescript 보류)는 GCP 실제 제약·로컬 재현된 결정적 실패가 근거라 전제가 여전히 유효.
- vite preview 정적 서버 함정: `scripts/visual-regression.mjs`의 유일한 `fetch().ok` 사용처(`waitForServer`)는 서버 기동 여부만 확인하는 용도라 특정 파일 존재를 상태코드만으로 판정하는 곳이 아님 — 해당 없음.
- CI 명령 결과를 변수/출력에 담는 스텝: `.github/workflows/*.yml` 전체에 `$GITHUB_OUTPUT`/`$GITHUB_ENV`/커맨드 치환 패턴 0건.

**태그 재발행**: `googler-freeze-20260910-audited-100`(dfa5fb3)을 찍은 뒤 위 결함을 발견해 고쳤으므로, **기존 태그는 그대로 두고**(옮기지 않음, `.githooks/pre-push`가 애초에 재작성을 막는다) 새 태그 **`googler-freeze-20260910-audited-100-2`**(`33c52a7`)를 생성. 태그 메시지에 고친 결함 3건·재채점 근거·검증 규모(테스트 수·통과 횟수)·라이브 실측값(ETag/Last-Modified로 이 커밋의 빌드가 실제 배포됐음을 확인한 방법 포함)을 전부 기록. `git checkout googler-freeze-20260910-audited-100-2 -- .` 실제 실행, 차이 0건 확인 후 원위치. `CLAUDE.md`·`_docs/ops/freeze-recovery.md`의 복구 명령 줄 갱신.

**③ 라이브 응답이 무엇을 증명하는가 — 재정리**: 이번 라운드 마지막 커밋(`33c52a7`)은 테스트 파일만 바꿔 `dist/` 산출물에 시각적 변화가 없다. 그래서 "화면이 바뀌었다"가 아니라 **"이 커밋의 빌드가 실제로 배포됐다"**를 증명하는 방식을 썼다 — 빌드 스텝의 `env: VITE_COMMIT_SHA: ${{ github.sha }}`가 커밋마다 산출물을 다르게 만들기 때문에, 배포 전후 `curl -I`의 ETag/Last-Modified가 실제로 갱신되는 것이 "캐시된 옛 배포가 아니라 이 커밋이 배포됐다"는 증거다.

## 2026-09-10 공유 카드 이미지를 Portal 표준으로 교체

Portal의 6개 앱 카카오톡 공유 카드 감시 검사가 이 앱의 `og:image`가 org 표준 이미지가 아닌 걸 잡아냈다. `portal/public/assets/og/googler.jpg`(1200×630, jpg)를 `public/og.jpg`로 복사해 자기 도메인(`googler.edutogether.kr/og.jpg`)에서 서빙하도록 `index.html`의 `og:image`·`og:image:secure_url`·`twitter:image`·width/height 갱신. 기존 `public/social/be-a-googler-kakao-thumbnail.jpg`는 카카오톡 캐시 보존을 위해 그대로 둠.

**검증**: 복사 시점 sha256 일치 확인 → 배포 후 라이브 `curl`로 받은 파일도 동일 해시(`77189d4...44c4bb`) 확인 — 인코딩 변형 없이 바이트 단위로 동일. 태그 값도 라이브 HTML에서 재확인.

이 건은 눈에 보이는 짧은 수정이라 프리즈 태그는 다시 찍지 않음(팀장 지시) — 다음 감사 라운드에서 함께 태그.

## 2026-09-10 유실 문서 한 줄 복원 — reduced-motion과 시각 회귀의 관계

팀장이 8개 저장소 전수 대조에서 잡은 유실 1건. 스플래시가 "CSS 애니메이션 종료"+"page load 완료" 둘 다 만족해야 사라지고, `npm run visual`이 `reduced-motion`을 emulate해서 돌기 때문에 이 지연 자체가 사실상 안 걸린다는 서술이 문서에서 빠져 있었다(코드에는 살아 있음 — `MainWorldV3.css`의 `prefers-reduced-motion` 분기 3곳, `visual-regression.mjs`의 관련 주석). `.claude/rules/app.md`의 "자주 틀리는 것"에 복원 — 시각 회귀 통과를 "스플래시가 즉시 사라진다"로 오독하지 않게.

프리즈 태그는 다시 찍지 않음(팀장 지시).

## 2026-09-10 배포 워크플로에 경로 필터 추가 (§23-3)

`firebase-hosting-merge.yml`·`firebase-hosting-pull-request.yml`의 트리거에 `paths-ignore: ['**/*.md', '_docs/**', '.claude/**']` 추가 — 문서만 바뀐 커밋은 배포를 태우지 않는다. `ci.yml`(순수 검증, 배포 없음)에는 걸지 않아 문서 커밋에도 테스트는 계속 돈다. 뒤집어 확인: 이 CHANGELOG 한 줄짜리 커밋으로 실제 검증 예정.

## 2026-09-10 경로 필터 검증 — 한쪽만 확인된 상태로 기록

§23-3 경로 필터(`fbb3956`)의 양방향 중 "문서만 바뀌면 배포가 안 돈다" 한쪽은 커밋 `4c7213d`로 검증됨. **반대 방향("코드가 바뀌면 배포가 정상 실행된다")도 이후 확인됨** — 의미 없는 확인용 커밋을 따로 만들지 않고, Dependabot 대응(커밋 `338bf82`, package.json/package-lock.json 변경)이라는 실제 코드 커밋이 나갈 때 `firebase-hosting-merge.yml`이 정상 트리거·성공한 것으로 자연히 확인됨(§23-1 위반 없이). 양방향 전부 확인 완료.

## 2026-09-10 Dependabot 경보 7건 추적 (§22-3, 지금까지 꺼져 있던 것을 대표님이 켬)

전부 `firebase-tools`(dev 전용 CLI, 브라우저 번들 미포함)의 간접 의존성. `package.json`에 `overrides`로 안전 버전을 강제.

| 패키지 | 심각도 | manifest | 처리 |
|---|---|---|---|
| `js-yaml` | high | `package-lock.json` (root) | **고침** → 4.3.2 |
| `hono` (경보 2건, GHSA 2개) | medium | `package-lock.json` (root) | **고침** → 4.13.5 |
| `morgan` | medium | `package-lock.json` (root) | **고침** → 1.12.0 |
| `csv-parse` | medium | `package-lock.json` (root) | **고침** → 7.0.2 |
| `uuid` | medium | `package-lock.json` (root) | **고침** — `gaxios`가 물고 있는 인스턴스(9.0.1)만 11.1.1로 지정. `universal-analytics`가 물고 있는 인스턴스(14.0.2, 이미 패치 버전 이상)는 안 건드림 — 전체를 하나로 강제했다가 npm이 `invalid` 상태로 표시하는 충돌을 겪고 되돌린 뒤 이 방식으로 좁혔다. |
| `stream-json` | medium | `package-lock.json` (root) | **되돌림(구조적 상한)** — 3.5.0으로 올리자마자 `npm run rules:test`가 `Cannot find module '.../stream-json/src/filters/Pick'`로 실제로 깨졌다(1.x→3.x 사이 내부 모듈 경로가 바뀐 것을 `firebase-tools`가 구버전 경로로 계속 참조). **전제 붕괴 조건**: `firebase-tools`가 자기 코드에서 쓰는 `stream-json` 참조를 새 버전에 맞게 갱신하면(다음 `firebase-tools` 업그레이드에서 확인) 그때 다시 시도한다. |

**검증**: 6건 반영 후 `npm run check`(typecheck/lint/test 120개/build) + `npm run rules:test`(에뮬레이터 실제 기동, Firestore 규칙 8/8) + `npx firebase-tools --version` 전부 정상. `stream-json`은 되돌린 뒤 같은 검증으로 정상 복귀 재확인.

**`npm audit`과 개수가 다른 이유**: `npm audit`은 이번 6건 수정 후에도 `stream-json`(같은 이유로 유지) 외에 `@google-cloud/pubsub`/`@opentelemetry/core`/`firebase-tools` 자체(전부 `firebase-tools` 10.1.1로 **메이저 다운그레이드**해야 고쳐지는 것들 — CLAUDE.md에 이미 기록된 결정과 같은 이유로 적용 안 함)와 `body-parser`/`express`/`qs`(이번 7건 밖, 시간 관계상 이번엔 손 안 댐 — 다음 라운드 후보)를 추가로 보여준다. Dependabot의 7건은 GitHub가 추적하는 GHSA 권고 기준이고, `npm audit`은 npm 레지스트리 권고 기준이라 모집단이 다르다.

**낡은 경보로 판명된 것**: 없음 — 7건 전부 실제로 취약 버전이 설치돼 있었다(manifest 경로 확인 결과 전부 root `package-lock.json`, 다른 경로 착오 없음).

### 후속 — `npm audit`에만 있던 3건도 판정 (§22-3, "범위 밖"은 처리 사유가 아니다)

Dependabot 7건과 `npm audit` 결과의 모집단이 다른 이유(GHSA 기준 vs npm 레지스트리 권고 기준)를 밝힌 것으로 끝내지 않고, 그 차집합 3건(`body-parser`/`express`/`qs`)도 같은 형식으로 판정했다.

| 패키지 | scope | 누가 물고 있는가 | 처리 |
|---|---|---|---|
| `qs` | development | `firebase-tools`(`body-parser`/`express`/`exegesis`/`googleapis-common` 등 여러 경로에서 공통으로 물림) | **고침** → 6.16.0 (기존 6.15.3이 두 GHSA 권고 범위에 모두 걸림: `array-limit bypass`(≤6.15.3), `DoS via isBuffer`(<6.16.0)) |
| `body-parser` | development | `firebase-tools` — `qs`를 통한 간접 취약점, 자체 결함 아님(`npm audit`의 `via: ["qs"]`) | **고침** — `qs` override로 같이 해소 |
| `express` | development | `firebase-tools` — 마찬가지로 `qs`를 통한 간접 취약점 | **고침** — `qs` override로 같이 해소 |

이 앱은 정적 사이트라 `express`/`body-parser`가 런타임 경로에 있을 리 없다는 전제를 `npm ls`로 확인했다 — 셋 다 `firebase-tools`(devDependencies) 밑에만 존재, production 번들에는 애초에 안 들어간다.

`qs` override 하나로 세 패키지 전부 해소 — `npm ls qs`로 모든 인스턴스가 `6.16.0`으로 deduped된 것 확인(인스턴스가 여럿이라도 전부 같은 안전 버전으로 합쳐져서 `uuid` 때와 달리 scope 분리가 필요 없었다). `npm audit` 취약점 수 7 → 4(남은 4개는 전부 `firebase-tools`를 10.1.1로 메이저 다운그레이드해야 고쳐지는 것들 — 기존 CLAUDE.md 결정과 같은 사유로 유지).

**검증**: `npm run check`(120 테스트) + `npm run rules:test`(에뮬레이터 실제 기동, 8/8) + `npx firebase-tools --version` 전부 정상 재확인.

## 2026-09-10 Dependabot 자동 PR 억제 (§22-5)

대표님이 오늘 8개 저장소 전부 Dependabot 자동 보안 수정을 켜서, 이미 실패로 판정한 `stream-json` 업그레이드가 계속 다시 열릴 수 있는 상태가 됐다. **실제로 열린 PR은 없었다** — Dependabot의 자동 업데이트 실행 자체가 에러로 끝났다(`gh run view`로 확인, "The updater encountered one or more errors"). 원인은 확인 못 했지만(`overrides`와 상충했을 가능성), 닫을 PR이 없어 1번 항목(PR 코멘트 후 닫기)은 해당 없음 — 대신 재발 방지만 처리.

`.github/dependabot.yml` 신설:
- `stream-json` 2.x 이상 전체를 `ignore` — 사유·전제 붕괴 조건을 주석으로 명시(firebase-tools가 내부 참조를 갱신하면 재시도).
- `npm audit`에서 "firebase-tools를 10.1.1로 다운그레이드해야 고침"으로 나오는 `@google-cloud/pubsub`·`@opentelemetry/core`도 같이 `ignore` — firebase-tools 자체 업그레이드는 계속 받는다(막지 않음, 이 둘만 개별로 올리는 게 의미 없어서 막는 것).
- `open-pull-requests-limit: 0`으로 일반 버전 업데이트 PR도 원천 차단 — 이 저장소는 의존성 업그레이드를 세션이 직접 검토·기록해온 방식(CLAUDE.md "나머지 outdated 패키지 정리")이라, 자동 PR이 그 절차 밖에서 쌓이는 걸 막는다. 보안 업데이트는 `ignore` 목록에 없는 패키지에 한해 계속 열린다(GitHub 문서 기준 `open-pull-requests-limit`은 보안 업데이트엔 적용 안 됨).

**확인**: 이 파일이 실제로 GitHub에 유효한 설정으로 반영되는지는 push 후 저장소 Insights → Dependency graph → Dependabot에서 파싱 에러가 없는지로 확인 예정.

## 2026-09-11 정기감사 주기 규칙화 (COMMON_STANDARDS §25)

대표님이 감사 주기를 확정: 정기 종합감사는 분기 말(3·6·9·12월 말, 여덟 저장소 공통)에 돈다. 개발 중엔 필요할 때 수시로 돌되 세션이 먼저 제안하지 않고(§19), 종합감사 10/10 확정이 "개발을 그만해도 된다"는 신호다. `CLAUDE.md`의 날짜 고정 문구("2026-09-30까지")를 규칙 형태로 바꿨다 — 날짜만 적으면 그날이 지나면 낡으므로, 다음 정기감사일(2026-09-30)과 그 이후에도 반복 적용되는 규칙을 같이 적었다.

## 2026-09-11 부팅 스플래시 — 최소 두 바퀴 하한 적용 (COMMON_STANDARDS §27)

대표님 지시: 모든 앱의 스플래시·로딩 화면은 자기 애니메이션이 최소 두 바퀴 도는 동안 떠 있어야 한다("초"가 아니라 "바퀴" 기준 — 애니메이션 주기가 바뀌면 하한도 같이 바뀐다). 이 앱은 기기별로 갈라진 스플래시 경로가 따로 없다(모바일·태블릿·PC 전부 `index.html`의 정적 마크업 + 인라인 `<style>` 하나) — 그래서 AI Ways Incheon처럼 "모바일에만 넣었다가 PC가 스쳐 지나가는" 형태의 결함은 구조적으로 없지만, 실제 hold 시간이 두 바퀴 기준을 만족하는지는 확인이 안 돼 있었다.

**결함 발견**: 로딩바 `.sbar i`의 `splashBar` 애니메이션은 1.15s/바퀴라 두 바퀴 = 2300ms인데, 기존 hold는 1800ms — 빠른 조건에서는 로딩바가 약 1.57바퀴만 돌고 페이드가 시작되고 있었다. `index.html`의 `#splash` 애니메이션 총 길이를 2400ms → **2900ms**로 늘리고(유지 2300ms → 페이드 500ms → 소멸), 그만큼 `@keyframes splashOut`의 정지점(%) 값을 다시 계산해 반영했다. 로드 게이트 상한(`src/splash.ts`의 `MAX_VISIBLE_MS = 4000`)은 그대로 뒀다(장애 대비 상한은 손대지 않는다는 지시대로).

**검사로 못박음**: `src/splash.test.ts`에 `index.html`을 직접 읽어 `splashBar` 주기와 `splashOut` hold 시간을 파싱한 뒤 `hold >= 2 * loop`를 검증하는 테스트를 추가 — 하드코딩된 밀리초가 아니라 실제 CSS 값에서 계산하므로, 나중에 로딩바 주기를 바꾸면 하한도 따라간다. **일부러 hold를 1800ms(구값)로 낮춰 실제로 빨간불(`expected 2175 to be greater than or equal to 2300`)이 뜨는 것 확인 후 원복.**

**실측**: Playwright + 실제 Chrome으로 모바일(390×844)·태블릿(850×1200)·PC(1920×1080) 세 뷰포트를 스로틀 없이 재방문 조건으로 각각 재서, 스플래시 등장부터 DOM에서 사라지기까지 걸린 시간을 측정 — 모바일 3018ms, 태블릿 2901ms, PC 2901ms. 셋 다 설계값(2900ms)과 거의 정확히 일치하고 두 바퀴 하한(2300ms)을 넉넉히 넘긴다.

**낡은 서술 정정**: 겸사겸사 발견한 것 — `index.html` 본문 주석과 `scripts/visual-regression.mjs`의 주석이 이미 존재하지 않는 `src/styles/splash.css`를 계속 가리키고 있었다(2026-09-09 표준 전환 때 CSS를 인라인으로 옮기며 놓친 자리). 둘 다 정정. `AGENTS.md`·`_docs/intents/2026-09-09-splash-logo-asset/intent.md`의 옛 타이밍 수치(1800/2400ms)도 새 값으로 갱신.

**검증**: `npm run check`(typecheck/lint/test 122개/build) + `npm run visual` 20/20(reduced-motion이 애니메이션을 1ms로 접어서 기준 이미지엔 영향 없음, 확인됨).

프리즈 태그는 다시 찍지 않음(팀장 지시대로 이런 눈에 보이는 작은 수정은 CHANGELOG에 남기고 다음 라운드에 함께 태그).

## 2026-09-11 부팅 스플래시 안전판 — org 공통 처방이 이 앱엔 안 맞는 것으로 판명

팀장이 §27 후속으로 "번들 안에 안전판이 있으면 번들이 안 올 때 상한이 작동 안 한다"(Poster Studio·Codyssey에서 실제 확인된 결함)를 org 전체에 경고, 이 저장소도 같은지 확인 요청.

**처음엔 같은 결함으로 보였다** — JS 번들 요청을 8초 지연시킨 뒤 `document.getElementById('splash')`로 판정했더니 8038ms까지 DOM에 남아 있었다.

**하지만 판정 방법 자체가 틀렸다는 걸 팀장 지적으로 알아챘다.** `abort()`가 아니라 **진짜로 응답을 영원히 멈추는 방식**(route 핸들러가 절대 resolve 안 하는 Promise 반환)으로 다시 재고, **DOM 존재 여부가 아니라 실제 `opacity`·`pointer-events`를 500ms마다 12초간 샘플링**했더니 — 번들이 12초 넘게 전혀 안 와도 **약 3.1초에 `opacity:0`·`pointer-events:none`이 되고 그 상태를 계속 유지**했다.

**원인**: 이 앱의 `#splash` 페이드는 `animation: splashOut 2900ms ease forwards`라는 **순수 CSS 애니메이션**이라, JS가 한 줄도 안 돌아도 브라우저가 페인트하는 순간 스스로 재생된다. `installSplash()`는 "끝난 노드를 지우는 일"과 "로드가 안 끝났으면 유지를 연장하는 일"만 하고, **사라짐(페이드) 자체는 JS에 의존하지 않는다.** Poster Studio·Codyssey는 JS가 클래스를 붙여야 페이드가 시작되는 구조라 그 안전판을 번들 밖으로 빼야 했지만, 이 앱에 같은 처방을 적용하면 **실제로는 없는 문제를 고치는 것**이 된다 — 그래서 고치지 않기로 팀장과 합의.

**남는 것**: DOM 노드 자체는 (번들이 끝내 안 오면) 안 지워지고 남는다 — 하지만 투명하고 클릭도 안 되는 빈 요소 하나일 뿐, 화면 차단이나 사용성 문제는 없다. 고칠 값어치 없음으로 판정.

`.claude/rules/app.md` "자주 틀리는 것"에 이 결론과 **"DOM 존재 여부가 아니라 opacity/pointer-events를 재야 한다"**는 측정 방법 자체의 함정을 같이 기록 — 다음 정기감사에서 같은 오탐이 나오지 않게.

## 2026-09-27 React 19.2.8 → 19.3.0 (지시 Bumm/팀장 9/27)

`react`·`react-dom`·`@types/react`·`@types/react-dom` 네 개만 19.3.0으로 (다른 의존성은 이번에 건드리지 않음, 한 번에 한 변화). 프리즈 태그 `pre-react-19.3.0-20260927` 찍고 진행. 검증: `npm run check`(typecheck/lint/단위 122개/build) + `npm run rules:test`(Firestore 규칙 8개) + `npm run visual` 20/20, 전부 통과, 새로 생긴 경고 없음. 라이브 배포 후 세션 자신의 브라우저로 직접 확인.

## 2026-09-27 AGENTS.md에 조직 공통 규칙 절 추가 (지시 Bumm/팀장, Codex·클라우드 준비)

Codex 클라우드·Claude Code 클라우드처럼 이 저장소 하나만 받아서 여는 도구는 `D:\Projects`의 공통 문서(헌법·COMMON_STANDARDS)를 못 본다. 그래서 `_shared/constitution.md` 요약을 `AGENTS.md`에 "조직 공통 규칙" 절로 그대로 옮겨 넣었다(사람·호칭·보고 경로·main 직접 푸시 금지·멈추고 물을 것·한 번에 완성·숨길 것·인계·로컬 전용 작업). "로컬 전용 작업" 항목엔 이 앱 고유 항목(Firebase 콘솔의 App Check·예산 알림 확인, 실물 키오스크에서 BGM·스플래시 육안 확인)을 덧붙였다. 문서만 변경(156줄, DOC-STANDARD 100~180줄 범위 안).

이어서 팀장 확인 요청: Codex는 `.claude/rules/app.md`를 자동으로 안 읽는다는 점 때문에, 거기에만 있고 AGENTS.md엔 없는 항목이 있는지 재점검했다. **브라우저 선택 규칙**(2026-09-22 확정 — 기본값은 도구 자신의 브라우저, 대표님 크롬은 지시받거나 로그인 필요한 «쓰기» 작업일 때만)이 app.md에만 있고 AGENTS.md엔 없어 "절대 하면 안 되는 것"에 "app.md 금지·함정 목록도 반드시 읽는다" 한 줄과 그 구체 항목을 추가했다(160줄, 범위 안).

## 2026-10-05 PR 미리보기 워크플로 — job을 둘로 갈라 비밀 노출 경로를 닫음 (보안 스캔 Medium, 지시 Bumm/팀장)

`.github/workflows/firebase-hosting-pull-request.yml`이 한 job(`build_and_preview`) 안에서 PR 코드를 실행(npm ci·typecheck·lint·test·rules:test·build)한 뒤 **같은 job에서** 서비스계정 비밀(`FIREBASE_SERVICE_ACCOUNT_BE_A_G00GLER`, main 배포와 같은 비밀)로 미리보기를 배포하던 구조였다. 빌드 단계가 `$GITHUB_ENV`·`$GITHUB_PATH` 등으로 뒤 단계를 오염시키면 비밀이 있는 단계에서 PR 코드가 실행될 수 있는 경로가 있었다.

Portal이 PR #8에서 먼저 검증한 구조를 그대로 옮겼다 — job을 둘로 가름: **`build`**(PR 코드 실행, 비밀 참조 없음, `contents: read`만, 결과물을 `dist/` artifact로 업로드) → **`preview`**(`needs: build`, 비밀 사용, PR 코드를 전혀 실행하지 않음 — checkout을 PR이 아니라 `github.event.pull_request.base.sha`로 받아 `firebase.json`도 main 것을 쓴다, artifact를 받아 배포). artifact 업로드/다운로드 액션은 SHA 고정(`upload-artifact@ea165f8…` v4.6.2, `download-artifact@d3f86a1…` v4.3.0), 배포 전 `dist/index.html`이 비어 있지 않은지 확인하는 단계 추가(§21-1 빈 게이트 방지). 기존 checkout/setup-node(`@v6`)·setup-java(`@v4`)·Hosting 배포 액션 SHA는 그대로 유지, 동작(같은 저장소 PR만, 미리보기 주소가 PR에 달림)은 그대로다.

검증: 이 변경을 올린 PR에서 `build`→`preview` 둘 다 성공, 미리보기 주소가 PR에 달리는지 확인.

## 2026-10-05 Firestore 규칙 정합성 강화 (보안 지적 대응, 지시 Bumm/팀장)

`firestore.rules`를 앱 실제 값에 맞췄다. 경로의 `{appId}` 와일드카드를 클라이언트가 쓰는 고정 네임스페이스(`gpass-custom-app-id`)로 좁혔고, 랭킹 점수 상한을 임의 값(100000)에서 실제 최대치(레벨별 미션 30개)로, 형식을 정수로 제한했다. 규칙은 모양과 범위만 검사하며 클라이언트 값의 진위는 확인하지 못한다 — 서버 쪽 검증은 재배선 라운드의 일이다. `firestore.rules.test.ts`에 다른 네임스페이스 거부·상한 검사를 추가하고, 규칙의 상한·네임스페이스가 앱 데이터와 어긋나면 실패하는 `firestoreRulesContent.test.ts`를 새로 넣었다(에뮬레이터 없이 `test:run`에서 돈다). 새 검사 5개가 옛 규칙에서는 실제로 실패하는 것을 확인한 뒤 통과시켰다.

## 2026-10-05 PR 미리보기 — Dependabot PR은 미리보기 단계만 건너뜀 (지시 Bumm/팀장)

Dependabot이 연 PR에는 저장소 비밀이 전달되지 않아 `firebase-hosting-pull-request.yml`의 `preview`가 서비스계정 입력이 비어 매번 실패로 표시됐다(실제 코드 실패가 아님 — `verify`·`build`는 통과). 비밀을 Dependabot에 주는 대신 `preview` job에만 «PR 작성자가 `dependabot[bot]`이면 건너뜀» 조건을 넣었다. 검사(`build`)는 그대로 돌고, 사람이 연 PR의 미리보기는 그대로 동작한다.

## 2026-10-07 파비콘을 같이교육 로고로 통일, 비활성 회색 전환 폐기 (COMMON_STANDARDS §33, 지시 Bumm/팀장)

탭·즐겨찾기 파비콘을 Calendar와 같은 같이교육 로고(`calendar/dist/favicon-black.png`, 64×64 투명 PNG, 바이트 동일)로 바꿨다(`public/favicon/edutogether-favicon-black.png`, `index.html`의 `<link rel="icon">`). 탭이 비활성일 때 아이콘이 회색으로 바뀌던 `public/favicon-toggle.js`와 그 `<script>` 태그, 옛 아이콘(`gemini-star-active/inactive.png`)을 삭제했다 — 이제 탭에 뜰 때와 즐겨찾기에 들어갈 때 항상 같은 아이콘이다. 홈 화면 아이콘(apple-touch-icon·manifest)은 이 앱에 원래 없고 이번에도 건드리지 않았다.

## 2026-10-07 파비콘을 Calendar의 Google «G»로 변경 (COMMON_STANDARDS §33 개정, 지시 Bumm/팀장)

앱마다 로고를 따로 정하기로 해서, 같은 날 앞서 넣은 같이교육 로고(`edutogether-favicon-black.png`) 대신 Calendar 첫 화면 «Google Calendar» 버튼의 컬러 Google «G»를 쓴다. 원본은 Calendar `dist/shared.css`의 `.google::before`에 들어 있는 SVG(viewBox `10 10 20 20`)이고, 이를 64×64 투명 PNG로 렌더링했다(`public/favicon/google-g.png`, `index.html`의 `?v=20261007-2`). 회색 전환 폐기는 그대로다. 옛 파일 이름이 `favicon/**`의 1년 immutable 캐시에 걸려 있어 파일 이름과 `?v=`를 함께 바꿨다.

## 2026-10-09 Firestore 규칙 — 랭킹의 점수·합격 필드 클라이언트 쓰기 닫음 (보안 지적 대응, 지시 Bumm/팀장)

`rankings` 규칙에서 `scoreL1`·`scoreL2`·`passedL1`·`passedL2`를 클라이언트가 쓰거나 바꿀 수 없게 닫았다(저장된 값과 같을 때만 통과). 라이브는 이 쓰기를 쓰지 않는다. 이 필드를 쓰는 `LegacyGooglerApp`을 재배선할 때는 서버 쪽 점수 계산과 함께 다시 연다. 이전 라운드의 점수 상한 검사·동기화 검사는 이 규칙으로 대체돼 `firestoreRulesContent.test.ts`를 잠금 검사로 바꿨다.

## 2026-10-09 PR 미리보기 기준 브랜치 결속, 랭킹 목록 읽기 상한 (보안 지적 대응, 지시 Bumm/팀장)

PR 미리보기 워크플로가 기준 브랜치가 `main`인 PR에서만 돌고 `preview` job도 같은 조건을 확인한다(`src/ci/previewWorkflow.test.ts`가 고정). Firestore 규칙은 랭킹 목록 읽기에 클라이언트와 같은 상한(200)을 요구하고 문서 하나 읽기는 그대로 둔다.

## 2026-10-10 정리와 보안 알림 0 (지시 Bumm/팀장)

옛 Codex 인계 가지와 병합이 끝난 작업 가지를 정리하고(고유하게 남길 것은 시각 회귀 도구의 IPv4·고아 프로세스 개선뿐이라 그것만 반영), `.codex/`를 `.gitignore`에 넣었다. 의존성은 `firebase` 12.19.0, `firebase-tools` 15.33.0으로 올리고 `overrides`를 고친 버전으로 갱신해 `npm audit`·Dependabot 열린 알림을 0으로 맞췄다. 지난 라운드에 막아 두었던 `stream-json`은 firebase-tools 15.33.0이 새 구조를 따라와 3.7.0으로 올랐고, 그래서 낡은 `dependabot.yml` ignore를 걷었다. 검사·규칙 테스트·시각 회귀 20장이 그대로 통과한다.

## 2026-10-10 종합감사 10/10 — 프리즈 `googler-freeze-20261010-audited-100` (지시 Bumm/팀장)

마지막 프리즈(`googler-freeze-20260910-audited-100-2`) 이후 쌓인 변경과 플랫폼 설정·문서를 종합감사(§7: Sonnet 직접 + Opus 독립 조사)로 점검했다. 찾은 것을 전부 고쳤다. 코드: 규칙에서 본인 프로필·진행률 읽기가 거부되던 결함(읽기에 `request.resource`가 없어 모양 검사가 읽기까지 막음)을 읽기·쓰기 분리로 고치고 본인 읽기 검사를 추가했다(검사는 고치기 전에 실패 확인). CI: `ubuntu-latest`를 `ubuntu-24.04`로 못 박고(2026-10-19부터 `latest`가 Ubuntu 26으로 바뀐다는 예고), 폐기 예고된 `setup-java` v4와 낡은 artifact 액션을 올렸으며, 배포 워크플로에 `concurrency`를 넣어 배포가 겹쳐 돌지 않게 했다. 의존성: 범위 안의 낡은 것을 갱신하고 `firebase` 13·`@firebase/rules-unit-testing` 6·`pixelmatch` 8로 올렸다(검사·규칙 테스트·시각 회귀 20장 통과, 시각 회귀는 기준을 일부러 바꿔 빨간불이 뜨는 것까지 확인). `@sentry/react` 11은 라이브 번들에 들어가는데 오류 보고 경로를 배포 전에 실제로 확인할 수 없어 올리지 않았다.

2026-10-10 정리 때 넣은 `overrides`의 이유(다음에 올릴 때의 판단 근거): `morgan` 1.12.1·`hono` 4.13.13 — 보안 수정 버전 강제 / `basic-ftp` 6.2.3 — firebase-tools의 프록시 의존 체인(`get-uri`)이 쓰는 FTP 파서의 보안 수정 / `chokidar` 4.0.3 — 3.x가 끌어오는 `braces`에는 npm에 고친 버전이 없어 의존 자체를 없앴다(firebase-tools는 에뮬레이터에서 파일 하나만 감시하므로 호환, 규칙 테스트로 확인) / `@firebase/firestore`→`@grpc/grpc-js` 1.13.7, `google-gax`→`@grpc/grpc-js` 1.14.6 — 두 경로가 요구하는 줄기별 보안 수정 버전 / `@google-cloud/pubsub`→`@opentelemetry/core` 2.12.0 — 보안 수정(이 앱은 pubsub를 쓰지 않는다). 이 중 하나라도 firebase-tools가 자기 의존을 올려 필요 없어지면 걷어낸다. 참고: 이 중첩 override 때문에 `npm ls`가 `protobufjs`를 두고 오탐으로 실패(exit 1)할 수 있다 — `npm ci`·CI는 정상이다.

## 2026-10-10 보안 강화 두 건 (보안 스캔 재점검 대응, 지시 Bumm/팀장)

PR 미리보기 배포 워크플로(`firebase-hosting-pull-request.yml`)와 그 검사를 없애, PR로 도는 워크플로에서 배포 비밀을 쓰지 않게 했다. PR에서는 `ci.yml`의 검사만 돈다. Firestore 규칙은 진행률 문서를 평평한 불리언 맵(최대 미션 수 + 합격 표시 2개)으로 제한했고, 상한이 미션 수와 어긋나면 실패하는 검사를 `firestoreRulesContent.test.ts`에 넣었다(새 검사는 고치기 전 실패 확인).

## 2026-10-31 새 보안 권고 대응 — 의존성 갱신 (지시 Bumm/팀장)

10/10 이후 새로 공개된 권고(개발 의존성 체인, 라이브 번들 무관)를 범위 안 갱신으로 처리해 `npm audit`을 0으로 맞췄다. `qs` override를 6.16.0에서 6.17.1로 올렸다(이 override가 고친 버전 위로 올라가는 것을 막고 있었다). 검사·규칙 테스트·시각 회귀 20장 통과.

## 2026-10-31 수시 종합감사 — 10/10 확정, 프리즈 태그 `googler-freeze-20261031-audited-100` (지시 Bumm/팀장)

`googler-freeze-20261010b-audited-100` 이후 바뀐 부분(부품 판 올림·qs override·훅 실행 권한)을 §4~§7대로 점검했다. 같은 날 새로 공개된 개발 도구 쪽 권고(`glob`·`minimatch`)는 해당 두 패키지를 `overrides`로 고정해 `npm audit`을 다시 0으로 맞췄다(라이브 번들 무관, 배포 결과 차이 0). `.githooks/pre-push`에 실행 권한(100755)을 줘서 맥 클론에서도 태그 보호 훅이 돈다. 검사·규칙 테스트 13개·시각 회귀 20장 통과. 어느 곳에도 걸리지 않게 된 `basic-ftp` override도 지웠다. 점수는 10/10..

## 2026-11-01 firebase-tools를 잠금 파일에서 뺌 — npx로 판 고정 (대표님 결정, 지시 Bumm/팀장)

`firebase-tools`를 `devDependencies`와 잠금 파일에서 빼고, 쓰는 자리(`rules:test` 스크립트, 배포 워크플로의 규칙 배포)에서 `npx firebase-tools@15.34.2`로 부른다(_shared/CONVENTIONS.md §3.7). 이 도구에 맞춰 두었던 `overrides` 대부분이 걸릴 곳을 잃어 지우고, 아직 쓰이는 두 개(`minimatch`, `@firebase/firestore` 아래 `@grpc/grpc-js`)만 남겼다. `npm audit` 0건, 검사·규칙 테스트 13개·시각 회귀 20장 통과, 빌드 산출물 JS 해시가 이전과 같다(라이브 차이 0).

## 2026-11-11 움직임 줄이기 신호와 상관없이 연출을 똑같이 돌림 (대표님 결정, 지시 Bumm/팀장)

원격 접속한 PC의 브라우저가 «움직임 줄이기»를 보고해 스플래시(1ms로 즉시 사라짐, 두 바퀴 하한이 깨짐)·화면 전환·안내 말풍선·기울기·노래 제목 흐름이 멈춰 보였다. `index.html`·`MainWorldV3.css`의 reduced-motion 규칙과 세 훅(`useDesktopGuideBubble`·`useParallaxTilt`·`useSceneNavigation`)의 분기를 모두 없애 신호가 있어도 없을 때와 똑같이 돈다. 배치·디자인은 그대로다(시각 회귀 두 조건 모두 기준과 일치). 실패하는 확인(`npm run motion`, reduce 10건 실패)을 먼저 만들고 고쳤고, `npm run visual`도 두 조건으로 바꿨다. 이 신호를 읽는 코드가 되살아나지 않게 `src/motionPolicy.test.ts`를 뒀다.

## 2026-11-19 Node 22에서 26으로 (대표님 결정, 지시 Bumm/팀장)

GitHub Actions 두 워크플로(`ci.yml`, `firebase-hosting-merge.yml`)의 `node-version`을 22에서 26으로 올리고 `AGENTS.md`의 Node 안내를 맞췄다. 이 저장소에는 `engines`·`.nvmrc`·Functions가 없어 바꿀 곳이 이 둘뿐이다. 바꾸기 전 복구 지점 `googler-freeze-20261119-pre-node26`. Node 26에서 `npm ci` → 린트·타입·시험 132개(건너뜀 13)·빌드·규칙 테스트 13개·시각 회귀 40장·`npm run motion` 모두 통과, `npm audit` 0건.

## 2026-11-19 — 에뮬레이터 포트 칸 · 의존성 전체 최신화 (지시 Bumm/팀장, COMMON_STANDARDS §36·§37)
- `firebase.json`에 `emulators` 포트를 6400~6408(ui·hub·logging·firestore 6403·websocket 6404·auth·functions·storage·database)로 명시. 시험은 `FIRESTORE_EMULATOR_HOST`를 읽으므로 숫자를 따로 박은 곳이 없다.
- firebase-tools 15.34.2 → 15.37.0(`npx` 고정판), 고정 액션을 최신판으로: checkout v7 · setup-node v7 · setup-java v6.3.0(해시 고정) · action-hosting-deploy v0.11.0(해시 고정).
- 패키지 최신화: tailwindcss/postcss/vite/vitest/firebase/lucide-react/playwright-core/typescript-eslint 등 + `@testing-library/jest-dom` 7 → 8. 보류(이유는 `CLAUDE.md` LOCKED): eslint 10 · @eslint/js 10 · eslint-plugin-react-hooks 7 · jsdom 31 · typescript 7 · @sentry/react 11(12/31 정기감사 때).
- 동결 태그: `googler-freeze-20261119-pre-deps-ports`.
- 배포 완료(PR #35 머지, 5297fe1): Verify·CodeQL·Deploy 성공, 라이브 200·콘솔 오류 0·`MOTION_URL` 스모크(reduce·no-preference) 통과.

## 2026-11-19 — 보류했던 메이저 올림 (지시 Bumm/팀장, §36 «상류가 못 받아 줄 때만 미룬다»)
- 동결 태그: `googler-freeze-20261119-pre-deps-major`.
- eslint 10 · @eslint/js 10 · eslint-plugin-react-hooks 7: 새 규칙이 잡은 4곳을 규칙을 끄지 않고 고쳤다. `useSceneNavigation`의 «준비 중» 카드는 effect로 되돌리지 않고 «어느 페이지에서 켰는지»를 기억해 페이지가 바뀌면 저절로 가려지게 했다. `useWorldAudio`의 마운트 직후 `setState` 2개는 초기값과 같아 없앴다. `MiniVolumePanel`은 렌더 중 ref 쓰기를 없애고 `useEffectEvent`로 읽는다.
- jsdom 31: 시험 2개 실패의 원인은 jsdom이 `<br>`을 `inline`으로 보고해 `dom-accessibility-api`가 `새로운 여정이<br />준비되고…`의 접근 가능한 이름을 «새로운 여정이준비되고…»(공백 없음)로 계산한 것이었다(타이밍 문제가 아니었다). 시험은 그대로 두고 제목에 공백 한 칸을 `<br>` 앞에 넣어 어느 환경에서도 이름이 한 문장으로 읽히게 고쳤다.
- @sentry/react 11: `sendDefaultPii`가 `dataCollection`으로 바뀌고 기본값이 허용으로 뒤집혔다. `src/main.tsx`에 v10 엄격 기준선(userInfo·cookies 끔, 본문 수집 없음 등)을 명시했고, `BrowserSession` 제외가 그대로 먹는지 초기화한 클라이언트의 통합 목록으로 확인했다.
- TypeScript 5.6 → 6.0.3(typescript-eslint가 6.1 미만만 받는다). 6.0의 `types` 기본값 변경에 맞춰 `@types/node`를 직접 의존성으로 두고 `tsconfig.app.json`에 `"types": ["node"]`를 추가했다. TS 7은 상류(typescript-eslint peer `<6.1.0`) 막힘으로 보류.
- 배포 완료(PR #36 머지, 0692a4b): Verify·CodeQL·Deploy 성공, 라이브 200·콘솔 오류 0·`MOTION_URL` 스모크(reduce·no-preference) 통과.

## 2026-11-22 — 규칙 장부 · 순서 문서 추가 (지시 Bumm/팀장 11/21, 헌법 §12 · COMMON_STANDARDS §38)
- `_docs/RULES.md`(규칙 35줄)와 `_docs/RUNBOOK.md`(절 8개)를 새로 만들었다. 규칙은 `CLAUDE.md` · `AGENTS.md` · `.claude/rules/app.md` · 이 CHANGELOG에서 모았고, 원문이 남은 줄만 원문을 적고 나머지는 출처 문서를 적었다.
- `CLAUDE.md` 맨 위에 `@_docs/RULES.md`, `AGENTS.md` 맨 위에 «먼저 읽기» 줄을 넣었다. 코드 · 설정 · 배포는 건드리지 않았다.
- 규칙 장부의 «검사기 없음» 18줄을 정리: 4줄(R-5 · R-6 · R-20 · R-22)은 `src/ruleLedger.test.ts`로 검사기를 만들고 빨간불 시험까지 했고, 14줄은 «직접 열어 확인»으로 바꿨다. 검사기가 찾은 실제 결함 1건 — 화면 토스트 «…모아보세요!»의 느낌표 앞 공백(R-5) — 도 고쳤다(`MainWorldV3.tsx` · 시험 기대값).
- 배포 완료(`2c7125c`, 팀장 승인): Verify·CodeQL·Deploy 성공, 라이브 200·콘솔 오류 0, 홈 화면 배지 토스트가 «…더 모아보세요 !»로 보임(직접 확인).

## 2026-11-26 — 의존성 6개 갱신 (지시 Bumm님)

- `@sentry/react` 11.18.0 · `lucide-react` 1.80.0 · `@types/node` 26.6.11 · `@types/react` 19.3.3 · `typescript-eslint` 8.74.0 · `vitest` 5.1.2로 갱신. TypeScript 7은 상류 지원 범위 밖이라 6.0.3을 유지했다. 잠금 파일의 범위 내 하위 의존성도 함께 갱신됐다.
- Windows · Node 26.13.1 · JDK 21에서 `npm run check`(단위 137개 통과 · 13개 건너뜀) · `npm run rules:test`(13개 통과) · `npm audit`(취약점 0) · `npm run motion` · `npm run visual`(40장 통과), 각각 종료 코드 0. Sentry는 실제 브라우저에서 개인정보 설정과 기본 `BrowserSession` 제외를 확인했다.
- Bumm님이 이번에 한해 프리즈 태그 생성 · push 생략을 승인했다. 배포하지 않았다.
- 배포 완료(PR #38 병합 `74e23fbbfe56881ead4a0773860b9b80beaf5537`, 승인 Bumm 11/26): 병합 후 Verify · CodeQL · Hosting 및 Firestore 규칙 · 인덱스 배포 성공. 라이브 HTTP 200, 홈 제목과 시작 버튼 안내 확인, 브라우저 오류 0건.

## 2026-12-18 — firebase-tools 16.0.1 · CI Java 25 (지시 Bumm님 12/18, RULES R-36)

- PR #42 병합 `c8a6ec4`: `rules:test`와 배포 워크플로의 `firebase-tools`를 15.37.0 → 16.0.1, 두 워크플로 `setup-java` 21 → 25. 배포 계정의 `serviceUsageConsumer`는 읽기로 확인만 했다.
- 배포 성공(run 50187728503): Hosting · 규칙 · 인덱스 «Deploy complete!», 403 · USER_PROJECT_DENIED 0건. 라이브 200 · motion · smoke PASS · 콘솔 오류 0. 복구 태그 `googler-freeze-20261218-pre-fbtools16-ci`.

## 2026-12-18 — Dependabot 경고 10건 · hosting 액션 판 고정 (팀장 승인)

- `cross-spawn` 7.0.6 → 7.1.2, `websocket-driver` 0.8.0 → 0.8.3, `minimatch`(override) 11.0.3 → 11.0.16. 판을 낮추지 않았다. PR #40 · #41의 내용을 포함한다.
- hosting 액션에 `firebaseToolsVersion: 16.0.1`을 고정했다(R-23).
- 배포 완료(PR #43 병합 `0a1a23d`, 팀장 승인): run 50188932926 성공, hosting · 규칙 모두 `firebase-tools@16.0.1`, 403 0건. 라이브 200 · motion · smoke PASS · 콘솔 오류 0. #40 · #41 닫음, Dependabot 열린 경고 0건.

## 2026-12-19 — 의존성 최신화 (지시 Bumm님 12/19, RULES R-37)

- 뒤처진 13개(`@sentry/react` 11.28.0 · `firebase` 13.5.1 · `lucide-react` 1.94.0 · `eslint` 10.17.0 · `vite` 8.4.4 · `jsdom` 31.3.0 등)를 잠금 파일에서 최신으로 올렸다. 올리지 못한 것은 TypeScript 7 하나(`typescript-eslint` 8.76.0 peer가 아직 `<6.1.0`). 이 판에는 `overrides` 두 줄이 있었는데 모두 올려 주는 고정이 아니라 낮추는 고정이 되어 있어 아래 항목에서 걷었다.
- `npm run typecheck` · `lint` 통과, `test:run` 137 통과 · 13 건너뜀(규칙 시험 파일 1개 — 에뮬레이터 필요), `rules:test` 13/13 통과(에뮬레이터 실제 기동), `npm audit` 0, `motion` 통과, `visual` 40장 기준과 일치(차이 0.01% 이하). Sentry 개인정보 설정 · `BrowserSession` 제외 유지 확인. 배포하지 않음.
- `package.json`의 `overrides`를 전부 걷었다: `@grpc/grpc-js` 1.13.7(firebase 13.5.1이 `~1.14.7`을 요구해 낮추는 고정이었음 → 1.14.7로 잡힘), `minimatch` 11.0.16(상류 범위 `^11.0.x`로 충분, 12/19 잠금은 11.0.19). `npm audit` 0, `rules:test` 13/13 · `test:run` 137 통과 · `motion` · `visual` 40장 통과.
- hosting 액션 `action-hosting-deploy` 0.11.0 → 0.12.0(커밋 해시 `29553fc` 고정). 배포 때 처음 돈다.

## 2026-12-20 — 배포 · 프리즈 (지시 Bumm님 12/20, 팀장 전달)

- 배포 완료(PR #44 병합 `4aeab13`): 의존성 최신화 · overrides 걷기 · hosting 액션 0.12.0. run 50503678587 성공(Hosting · 규칙 · 인덱스, firebase-tools 16.0.1, 403 0건), CodeQL · Verify 성공. 라이브 200 · motion · smoke PASS · 콘솔 오류 0. 되돌릴 자리 `googler-freeze-20261220-pre-deps-release`, 프리즈 `googler-freeze-20261220-audited-100`.

## 2027-01-01 — 분기 감사분 배포 (대표님 승인, 팀장 전달)

- PR 46 머지(`53791be`) → 배포 run 53131070051 성공(Hosting · Firestore 규칙). 라이브 200 · smoke PASS · motion 통과 · 콘솔 로그 0건. 화면 변화 없음. 되돌릴 자리 `4aeab13`(`googler-freeze-20261220-audited-100`).
- 태그 · 릴리스 `googler-freeze-20270101-audited-100`. 머지 때 지워진 원격 `work`는 되살렸다.
- 인증서: 2026-12-31 22:24 GMT에 저절로 갱신돼 만료 2027-02-03 → 2027-03-31. 재확인은 2027-03-15(RUNBOOK §9).

## 2027-01-01 — 분기 종합감사 (2026-12-31 분)

- 새 결함 3건을 고쳤다(`work`): 개발 도구 `minimatch` · `@isaacs/nonrecursive-glob-match` 보안 권고(moderate 2건, `npm audit` 0), 지난 판 패키지 6개(`@sentry/react` 11.30.0 · `vite` 8.4.6 등, 남은 것은 상류에 막힌 `typescript` 7), `CLAUDE.md` 커밋 수 명령의 낡은 태그. 다음 정기감사 2027-03-31. Sentry 이 앱 프로젝트의 이슈는 연결 권한(403)으로 확인하지 못했다.
