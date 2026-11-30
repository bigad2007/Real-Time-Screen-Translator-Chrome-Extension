<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=48&fontColor=00F5D4&desc=Chrome%20Extension%20%C2%B7%20Manifest%20V3%20%C2%B7%20Zero%20Build&descAlignY=73&descSize=16&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🌐 실시간 화면 번역 박스

**웹페이지 위 아무 텍스트나 드래그하면, 그 자리에서 번역이 붙습니다.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Manifest_V3-9B5DE5?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Manifest V3" />
<img src="https://img.shields.io/badge/Build_Step-없음-00F5D4?style=for-the-badge&labelColor=000000" alt="No build step" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🌐 모서리 플로팅 버튼 | 페이지 레이아웃을 가리지 않는 작은 버튼 하나로 번역 박스를 열고 닫습니다 |
| 🖱️ 드래그 즉시 번역 | 글자를 선택하면 자동으로 번역 탭이 열리고 번역문이 표시됩니다 |
| 📄 화면 위 실시간 삽입 | 문단·제목·링크 등 페이지의 모든 텍스트 노드에 `(번역문)`을 원문 뒤에 붙입니다 |
| 🧹 중복 제거 | 이미 번역한 요소와 그 안쪽 요소는 다시 번역하지 않아 번역문이 쌓이지 않습니다 |
| 🎯 4개 언어 지원 | 한국어 · English · 日本語 · 中文 (자동 언어 감지 후 번역) |
| 🧩 설치형 확장 | 빌드 도구 없이 `chrome://extensions`에서 폴더 하나만 로드하면 끝 |

---

## 🧠 작동 원리

이 확장은 **백그라운드 서비스 워커도, 서버도 없습니다.** `manifest.json`이 모든 페이지에 `content.js`를 주입하고, 그 스크립트 하나가 UI 생성 · 번역 요청 · DOM 삽입을 모두 담당합니다.

```mermaid
flowchart TD
    A["웹페이지 접속"] --> B["manifest.json 이 content.js / content.css 주입<br/>matches: all_urls"]
    B --> C["translator-root DOM 생성<br/>플로팅 버튼 + 번역 박스"]
    C --> D{"사용자 동작"}
    D -->|"플로팅 버튼 클릭"| E["번역 박스 토글"]
    D -->|"텍스트 드래그 후 mouseup"| F["선택 텍스트 확보"]
    E --> G{"탭 선택"}
    G -->|"개발자 정보 탭"| H["제작자 · 라이선스 안내 표시"]
    G -->|"화면 번역 탭"| I["번역 실행 버튼"]
    F --> J["Google Translate 엔드포인트 호출<br/>sl=auto · tl=선택 언어"]
    J --> K["번역문을 박스에 표시<br/>상태: 번역 완료"]
    I --> L["본문 텍스트 요소 수집<br/>p · span · h1~h4 · a · li · label · b · strong"]
    L --> M{"이미 번역된 요소인가?<br/>조상에 번역 노드가 있는가?"}
    M -->|"예"| N["건너뛰기 (중복 제거)"]
    M -->|"아니오"| O["원문 길이 2~99자만 번역 요청"]
    O --> P["span.live-translated-tag 삽입<br/>dataset.translated = true"]
    P --> Q["적용 개수 누적 → 상태 표시"]
    Q --> R["다시 누르면 삽입한 노드 전부 제거"]
```

### 단계별로 보면

1. **주입** — `content_scripts`에 `<all_urls>`로 등록되어 있어, 페이지가 열리는 순간 `content.js`가 실행되고 `document.body` 끝에 `#translator-root`를 붙입니다.
2. **번역 요청** — `https://translate.googleapis.com/translate_a/single`에 `client=gtx`, `sl=auto`, `dt=t`로 요청합니다. 응답은 `data[0]` 조각들을 이어 붙여 하나의 문장으로 만듭니다.
3. **중복 제거** — 요소마다 `dataset.translated` 플래그를 세우고, 자식의 조상까지 거슬러 올라가며 이미 번역된 노드가 있으면 통째로 건너뜁니다. 그래서 "번역 안에 번역"이 생기지 않습니다.
4. **실시간 삽입** — 요소를 하나씩 순회하며 요청 사이에 50ms 간격을 두고, 응답이 실패(`!res.ok`)하면 300ms 쉬고 다음 요소로 넘어갑니다. 버튼을 다시 누르면 `translatedElements` 배열에 모아둔 노드를 전부 지워 원래 페이지로 되돌립니다.
5. **상태 표시** — 박스 하단에 `대기 중` → `번역 중...` → `실시간 번역 완료 (N개 적용)` 순으로 진행 상황이 표시됩니다.

---

## 🗂️ 구조

```text
Real-Time-Screen-Translator-Chrome-Extension/
├── manifest.json   # MV3 설정 · 권한 · 콘텐츠 스크립트 등록
├── content.js      # UI 생성 + 번역 + DOM 삽입 (전체 로직)
├── content.css     # 플로팅 버튼 · 번역 박스 스타일
└── README.md
```

---

## 🚀 설치 (빌드 없음)

1. 이 저장소를 내려받거나 `Code → Download ZIP`으로 압축을 풉니다.
2. Chrome 주소창에 `chrome://extensions` 입력 후 엔터.
3. 오른쪽 위 **개발자 모드**를 켭니다.
4. **압축해제된 확장 프로그램을 로드**를 누르고, `manifest.json`이 있는 폴더를 선택합니다.
5. 아무 웹페이지에서 오른쪽 아래(레이아웃에 따라 모서리)의 🌐 버튼을 누르면 번역 박스가 열립니다.

> Edge·Brave 등 Chromium 계열 브라우저는 `edge://extensions` 등 같은 방식으로 설치할 수 있습니다.

---

## 📖 사용법

| 하고 싶은 것 | 방법 |
|---|---|
| 단어·문장 번역 | 글자를 드래그 → 박스에 `[원문] / [번역]`이 표시됩니다 |
| 페이지 전체에 번역 붙이기 | **화면 위 실시간 번역 삽입** 버튼 → 요소마다 `(번역문)` 추가 |
| 번역 취소 | 같은 버튼을 한 번 더 누르면 삽입한 번역문이 모두 사라집니다 |
| 언어 바꾸기 | 박스 상단 셀렉트에서 한국어 / English / 日本語 / 中文 선택 |

---

## ⚠️ 알아둘 점

- 번역은 **Google의 공개 번역 엔드포인트**를 그대로 사용합니다. 정식 API 키를 쓰는 방식이 아니라서, Google이 응답 형식을 바꾸거나 호출을 제한하면 번역이 실패할 수 있습니다.
- 실시간 삽입은 페이지의 텍스트 요소를 **하나씩 순차 요청**합니다. 문단이 아주 많은 페이지에서는 시간이 걸리고, 짧은 시간에 요청이 몰리면 일부 요소가 건너뛰어질 수 있습니다.
- 번역문은 페이지 DOM에 직접 삽입됩니다. 저장되지 않으므로 새로고침하면 모두 사라집니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다.
- 수정은 허용하지 않으며, 배포 시에는 출처를 명확히 표기해야 합니다.
- 이 확장은 개인적인 학습·연구 목적으로 제작되었습니다. 번역 결과의 정확성과 사용으로 인한 결과에 대해서는 보증하지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>

<details>
<summary><b>🇺🇸 English summary</b></summary>

### Screen Translator — a zero-build Chrome extension

Drag any text on a web page and the translation appears right there; or press one button to append `(translation)` after every paragraph, heading, and link on the page.

**How it works** — `manifest.json` (MV3) injects `content.js` into every URL. The script builds its own floating UI, calls Google's public translate endpoint (`client=gtx`, `sl=auto`, `dt=t`) for the selected language, and writes the result back into the page: either into its own panel (selection mode) or as a `<span>` appended to each text node (live mode). Duplicate work is avoided with a `dataset.translated` flag that is also checked on every ancestor, and toggling live mode off removes exactly the nodes it inserted.

**Install** — download the folder, open `chrome://extensions`, enable Developer mode, "Load unpacked", pick the folder containing `manifest.json`.

**Note** — the translation endpoint is an unofficial public one, so results may fail if Google changes or rate-limits it.

</details>
