# 문서 편집기 앱을 처음부터 다시 만드는 프롬프트

아래 "--- 프롬프트 시작 ---"부터 끝까지를 그대로 복사해서 새 AI 세션(Claude Code 등)에 붙여 넣으세요.
디자인 시안·아이콘 그림이 있으면 함께 첨부하면 같은 모양으로 만듭니다(이 저장소의 `docs/design/` 폴더).

--- 프롬프트 시작 ---

안드로이드용 **모바일 문서 편집기 앱(APK)** 을 만들어 줘. 참고 사이트: https://hwp-mobile-editor.pages.dev/
대부분의 문서가 열리고, 휴대폰에서 바로 고칠 수 있어야 해. 완성되면 **설치용 APK 파일을 직접 첨부해서** 줘.

## 0. 공통 규칙
- 나에게는 항상 한국어로 답한다. 화면 문구도 모두 쉬운 한국어.
- 뒤로가기: 열린 창(대화상자·시트) 닫기 → 진행 중 동작(선택·글 넣기 모드) 취소 → 찾기 닫기 → 편집 끝내기 → 문서 닫기 → 홈의 다른 탭이면 홈 탭으로 → 홈에서는 "앱을 종료하겠습니까?"를 묻고 "예"면 종료.
- 실제로 돌려 보고 확인한 것과 못 한 것을 구분해서 알려 줘. 폰에서만 되는 기능(파일 쓰기·공유·인쇄 등)은 "확인 못 함"으로 표시.
- 기능을 고칠 때마다 버전을 올리고(versionCode·versionName, 화면의 "문서 편집기 x.y") 새 APK를 첨부.

## 1. 구조
- `web/` : 편집기 화면. Vite + 순수 JavaScript(프레임워크 없이). 형식마다 `src/formats/<형식>.js` 모듈이
  `open({bytes, name, ext, body, extra, scroll, ctx})` → `{kind, ext, mime, canEdit, setEditing, tools(), save(), info(), destroy(), back?, notice?}` 를 돌려주는 같은 모양.
  `ctx.changed()`로 "고침" 표시, `tools()`는 아래 도구 막대 단추 목록(`editOnly` 표시 가능).
- `android/` : WebView 하나짜리 껍데기 앱(Java, minSdk 26, targetSdk 34, compileSdk 35). 빌드 결과(`web` 빌드)를 `assets/www`에 넣는다.
  - 화면 파일은 `shouldInterceptRequest`로 `https://docedit.app.local/...` 주소에서 assets를 내준다(파일 접근 끄기).
  - JS 다리 `NativeBridge`: 파일 고르기(SAF `ACTION_OPEN_DOCUMENT`, 지속 권한 받기), 최근 문서 다시 열기(uri), 원본에 덮어쓰기(`wt`→`rwt`→`w` 순서로 시도),
    새 파일로 저장(`ACTION_CREATE_DOCUMENT`), 공유(자체 ContentProvider로 캐시 파일 내주기), 인쇄(`createPrintDocumentAdapter`), 종료(`finishAndRemoveTask`).
  - 큰 파일 전달: 읽기는 `https://docedit.app.local/__file/<id>` 로 스트림 제공, 쓰기는 JS가 base64를 384KB(3의 배수) 조각으로 보내 임시 파일에 모은다.
  - 다른 앱의 "이 앱으로 열기(VIEW)"·"공유(SEND)"로 받은 파일을 화면에 넘긴다(화면 준비 신호 `ready()` 뒤에).
  - 뒤로가기 버튼은 `window.__onBack()`(JS)에 맡긴다. `launchMode="singleTask"`, `adjustResize`.
  - 인터넷 권한은 글꼴 받기에만 쓴다.
- 서명: 직접 설치용 키스토어를 하나 만들어 release를 그 키로 서명(같은 키여야 덮어 설치 가능). **키는 잃어버리지 않게 보관**.

## 2. 지원 형식과 편집 방식 (원본 서식을 최대한 지킨다: 고친 부분만 원본 XML에 반영)
| 형식 | 보기 | 편집 · 저장 |
|---|---|---|
| HWP·HWPX | `@rhwp/core`(WASM)로 쪽을 SVG로 그림, 화면에 보일 때만 그리기 | 문단·표 칸을 누르면(hitTest) 고치기 창 → 바뀐 부분만 delete/insert, 줄바꿈은 splitParagraph. 글꼴·크기는 `applyCharFormat(…, {"fontName": 이름, "fontSize": pt*100})`(표 칸은 `…InCellByPath`). `exportHwp`/`exportHwpx`로 저장. 비밀번호 문서는 `openWithPassword` |
| DOCX | `docx-preview` | 화면 문단과 원본 `word/document.xml` 문단을 글 내용으로 짝짓고, 문단을 contenteditable로. 글 바뀐 부분만 해당 `w:t` 조각에 반영. Enter=문단 나누기, 빈 문단 Backspace=지우기. 굵게·기울임·밑줄·정렬·글꼴(`w:rFonts` 4종)·크기(`w:sz`/`w:szCs`) — 스키마 순서 지키기 |
| XLSX·XLS·CSV | SheetJS로 표(합친 칸·칸 너비 반영, 3000행·150열까지) | 칸 누르고 아래 입력줄에서 값·수식(=…) 입력. XLSX는 고친 칸만 시트 XML에 반영하고 `calcChain` 제거·`fullCalcOnLoad`. XLS는 XLSX 새 파일로 저장 |
| 은행·관공서 "엑셀"(속이 HTML 표/XML인 .xls) | 내용으로 판별해서 표로 연다. **표가 여러 개면 한 시트에 위아래로 이어 붙이고**, colspan/rowspan 합친 칸 유지, `3,200,000` 같은 값은 숫자(쉼표 표시)로, 계좌번호 같은 값은 글자 그대로, 칸 너비는 글자 길이에 맞춤(한글 넓게) | XLSX로 저장 |
| PPTX | `@aiden0z/pptx-renderer` | 슬라이드를 누르면 글상자마다 입력칸이 있는 시트: 글 수정(줄=문단), 글상자별 글꼴(`a:latin`/`a:ea`)·크기(`sz`), 슬라이드 복제·삭제(presentation.xml·rels·Content_Types 함께 고치기) |
| PDF | `pdfjs-dist`(4.x legacy 빌드, cMap·standard_fonts 포함), 보이는 쪽만 그리기 | `pdf-lib`: 글 넣기(누른 자리에 — 글은 고른 글꼴로 캔버스에 그려 PNG로 넣음, 한글 안전), 쪽 돌리기, 쪽 지우기. 암호 PDF는 보기만 |
| HTML·HTM | `sandbox="allow-same-origin"` iframe(srcdoc)에 표시. **스크립트 실행 안 함**, CSP meta로 외부 요청 차단, 인터넷 그림·스타일 주소는 `data-docedit-*` 속성으로 옮겨 아예 안 불러옴(저장 때 되돌림), meta refresh 끄기. 링크는 막고 인터넷 링크는 "브라우저로 열까요?" | body contenteditable, 굵게·기울임·밑줄·글꼴·크기·되돌리기. 저장은 **화면과 분리된 DOMParser 문서에서** 앱이 넣은 요소를 빼고 원본 속성 복원, UTF-8 |
| TXT·MD 등 글 파일 | textarea | 그대로 고침. UTF-8 실패 시 EUC-KR로 읽기. 보는 글꼴·크기 설정(화면용) |
| DOC·PPT(옛 형식) | `cfb`로 글만 뽑아 DOCX로 변환해서 열기 | DOCX 새 파일로 저장(안내 문구 표시) |
- 형식 판별은 확장자보다 **파일 내용(첫 바이트·zip 안 파일)** 우선. 비밀번호 걸린 오피스 문서는 안내.
- 새 문서 만들기: 워드·엑셀·슬라이드(pptxgenjs)·한글(rhwp `createBlankDocument`)·메모 → 바로 편집 상태로.
- 공통 도구: 찾기(CSS Highlight API, 다음/이전), 확대·축소(두 손가락 포함), 폭 맞춤, 메뉴(저장·다른 이름으로 저장·공유·인쇄/PDF로 내보내기·중요 표시·문서 정보).
- 저장: 원본에 덮어쓰기 전 한 번 확인. 덮어쓸 수 없거나 형식이 바뀌면 새 파일로 저장.

## 3. 임시저장 (가장 중요한 기능 — 반드시 시험)
- 고칠 때마다 약 1.2초 뒤 자동으로 문서 전체를 **IndexedDB**에 보관(이름·원본 주소·형식·내용). 저장은 순서대로(앞 저장이 끝난 뒤).
- 화면을 떠날 때(`visibilitychange`, `pagehide`, 안드로이드 `onPause`에서 JS 호출) 즉시 임시저장.
- **앱이 종료돼도 남고**, 편집 중 꺼졌다면 다시 켤 때 그 문서를 자동으로 다시 연다("임시저장된 내용을 불러왔습니다" 안내).
- 문서를 닫을 때 고친 게 있으면 [버리기]·[임시저장]·[저장] 중 고르기.
- 홈과 "내 문서" 탭에 "임시저장 — 이어서 편집" 목록(지우기 가능). 같은 파일을 다시 열면 "임시저장본이 있습니다: 이어서 편집 / 원본 열기"를 묻기.
- 파일로 저장하면 그 임시저장본은 지운다.

## 4. 다른 앱과의 연결
- 다른 앱(텔레그램·카톡·파일 관리자)에서 연 문서를 닫으면 **그 앱 화면으로 돌아가야 한다**. `moveTaskToBack`은 기기에 따라 홈 화면이 나오므로 **`finish()`** 로 화면을 끝낸다. 앱 안에서 연 문서는 홈으로.
- **기본 앱 설정**: 처음 실행 때(이후 설정 탭에서도) 형식별(HWP·HWPX·DOCX·DOC·XLSX·XLS·PPTX·PPT·PDF·TXT·HTML) 목록 표시.
  - 상태는 견본 content uri로 만든 VIEW 요청을 `resolveActivity`/`queryIntentActivities`로 보고 "이 앱이 기본 / 정해지지 않음 / 다른 앱(이름)" 표시(`<queries>` 선언 필요).
  - [설정]은 그 견본 uri로 VIEW를 띄워 시스템 "연결 프로그램" 창이 뜨게 한다(견본 파일은 자체 ContentProvider로 제공, 이 앱으로 돌아와도 문서로 열지 않음).
  - 다른 앱이 기본이면 [풀기] → 그 앱 정보 화면 열기. **하나 설정하고 돌아와도 설정 창이 다시 보이게**(onResume·onNewIntent에서 다시 그리기).
- 매니페스트: VIEW·SEND 필터에 오피스·PDF·한글·텍스트·HTML MIME과 `application/octet-stream`.

## 5. 글꼴 (한글 무료 글꼴을 최대한 많이 — 모두 SIL OFL 1.1)
- 빌드 스크립트(`web/scripts/build-fonts.py`, fonttools+brotli)로 모은다. woff2는 용량이 커서 git에 넣지 않고 스크립트로 다시 받는다.
  - **앱에 넣는 글꼴(보통·굵게 두 굵기만)**: 나눔고딕·나눔바른고딕·나눔스퀘어(·라운드·ac)·나눔명조·마루 부리·나눔손글씨 펜·붓·또박또박·나눔바른펜(npm `@kfonts/*`),
    Noto Sans KR·Noto Serif KR(가변 글꼴은 400/700으로 잘라냄)·고운바탕·고운돋움·Gothic A1·IBM Plex Sans KR·함렛·송명·개구·하이멜로디·감자꽃·서툰 이야기·싱글데이·귀여운 글꼴·독도·동해 독도·검은고딕·구기·스타일리시·해바라기·동글·오르빛·산하엽·가석·모이라이·능소화·베이글·흑백사진·기랑해랑·나눔고딕코딩(google/fonts 저장소 TTF→woff2),
    Pretendard·SUIT·Wanted Sans(npm), LINE Seed·리디바탕·KCC-한빛·학교안심 바른돋움/산뜻돋움/바른바탕/산뜻바탕·배민 주아/도현/한나 Pro/한나는 열한살/한나 Air/연성/을지로/을지로10년후·Neo둥근모·D2Coding(@kfonts). 약 61종.
  - **앱 안에서 받아 쓰는 글꼴**: 나머지 OFL `@kfonts` 패키지(나눔손글씨 100여 종, 학교안심 등 약 140종, OTF판·옛한글판 중복 제외, 같은 글꼴 이름 중복 제거). jsDelivr(`cdn.jsdelivr.net/npm/@kfonts/<패키지>@<버전>/<파일>.woff2`)에서 받아 IndexedDB에 보관, 앱 시작 때 `FontFace`(blob URL)로 등록 → 한 번 받으면 인터넷 없이 사용.
  - `fonts.css`: 글꼴마다 `@font-face`(한글 이름이 CSS 이름, 영문 별명도 같이), 굵게가 없으면 같은 파일로 700도 등록.
  - **상용 글꼴 별명**: 맑은 고딕→Noto Sans KR, 굴림·돋움·함초롬돋움·HY중고딕→나눔고딕, 바탕·함초롬바탕·한컴바탕·신명조·HY견명조→Noto Serif KR, 궁서→송명, HY헤드라인M·HY견고딕→검은고딕, HY둥근고딕→나눔스퀘어라운드, Consolas·Courier New→D2Coding 등.
- 한글 문서는 글자 폭을 재기 전에 문서에 쓰인 글꼴(`getDocumentInfo().fontsUsed`)을 `document.fonts.load`로 미리 읽어야 줄바꿈이 맞는다. `globalThis.measureTextWidth`(캔버스) 등록 필수.
- **글꼴 고르기 창**: 이름 찾기, 분류(전체·고딕·명조·손글씨·꾸밈·코딩·받은 글꼴), 각 줄을 그 글꼴 모양으로 미리보기, 받을 글꼴은 크기와 [받기](진행률)·[지우기]. 크기 고르기 창(8~72pt).
- 워드·한글·파워포인트·PDF·HTML·메모 편집에 글꼴·크기 단추. 고르는 창이 열리면 선택 범위가 풀리므로 **선택을 기억했다가 되살린 뒤** 적용.

## 6. 화면 디자인 (시안 첨부 시 그대로)
- 홈: 파란 그라데이션 머리(왼쪽 메뉴 ☰, "문서 편집기 / 모든 문서를 쉽고 빠르게", 돋보기·톱니), "HWP · DOCX · XLSX / PPTX · PDF", "다양한 문서를 이제, 한 곳에서!", 오른쪽에 앱 아이콘 그림.
  그 아래 걸쳐 놓인 둥근 큰 [파일 열기] 버튼, "새 문서 만들기" 카드(워드 W·엑셀 X·슬라이드 P·한글 한·메모 T 색깔 아이콘), "최근 문서"(형식 아이콘·이름·날짜·☆·⋮, 전체보기).
- 아래 탭: 홈 · 최근 문서(이름 찾기) · 내 문서(파일 열기, 임시저장, 중요 문서) · 설정(글꼴, 기본 앱으로 설정, 안내·오픈소스).
- 문서 화면: 위 막대(‹ 뒤로, 파일 이름, 편집/완료, 고친 게 있으면 파란 [저장], ⋮ 메뉴), 노란 안내 줄, 아래 도구 막대(아이콘+글자).
- 상태 표시줄 파란색, 앱 아이콘은 첨부한 그림(적응형 아이콘 전경 + 구형 mipmap).
- 안내 화면: 파일은 기기 안에서만 처리하고 올리지 않음(글꼴 받을 때만 인터넷), 책임 한계, 상표 안내, 오픈소스·글꼴 라이선스.

## 7. 시험 (꼭 돌려 보고 결과를 알려 줘)
- Playwright로 폰 크기(Pixel 7) 브라우저에서: 형식별 열기→수정→저장, 새 문서 5종, 뒤로가기 순서·종료 확인, 임시저장(페이지 강제 종료 후 자동 복원·닫기 창·버리기), 기본 앱 창(가짜 NativeBridge), 은행 HTML 엑셀, 글꼴 받기·적용, HTML 스크립트 차단·외부 요청 0건.
- 저장된 파일은 python-docx·openpyxl·python-pptx·`@rhwp/core`로 다시 열어 내용·서식(글꼴 이름·크기)이 들어갔는지 확인.
- APK는 `aapt dump badging`·`apksigner verify`로 버전·권한·서명 확인 후 첨부.

## 8. 알려진 한계(그대로 두어도 됨)
- 엑셀 수식은 앱 안에서 재계산하지 않음(엑셀에서 열 때 계산). PDF에 넣은 글은 그림으로 들어감. HTML 문서 안 찾기 미지원. 앱 크기 약 70MB(대부분 글꼴).

--- 프롬프트 끝 ---
