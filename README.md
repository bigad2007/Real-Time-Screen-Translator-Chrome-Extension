<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=48&fontColor=00F5D4&desc=Chrome%20extension%20%C2%B7%20Manifest%20V3%20%C2%B7%20zero%20build&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🌐 Real-Time Screen Translator

**Drag any text on a web page and the translation appears right there.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Manifest_V3-9B5DE5?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Manifest V3" />
<img src="https://img.shields.io/badge/Build_step-none-00F5D4?style=for-the-badge&labelColor=000000" alt="No build step" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🌐 Corner floating button | One small button that opens and closes the translation box without covering the layout |
| 🖱️ Translate on selection | Selecting text opens the translation tab and shows the result |
| 📄 Live injection | Appends `(translation)` after every text node on the page — paragraphs, headings, links |
| 🧹 Duplicate removal | Already translated elements and their children are skipped, so translations do not pile up |
| 🎯 Four languages | 한국어 · English · 日本語 · 中文 (auto-detect the source, translate to the chosen target) |
| 🧩 Unpacked extension | No build tools; load one folder in `chrome://extensions` and it is done |

---

## 🧠 How it works

The extension has **no background service worker and no server**. `manifest.json` injects `content.js` into every page, and that one script handles the UI, the translation requests and the DOM insertion.

```mermaid
flowchart TD
    A["Open a web page"] --> B["manifest.json injects the script<br/>matches: all_urls"]
    B --> C["Build the translator-root DOM<br/>floating button + translation box"]
    C --> D{"User action"}
    D -->|"floating button click"| E["Toggle the translation box"]
    D -->|"select text, mouseup"| F["Capture the selected text"]
    E --> G{"Tab"}
    G -->|"developer info tab"| H["Show author and licence"]
    G -->|"page translation tab"| I["Run translation button"]
    F --> J["Call Google Translate<br/>sl=auto · tl=selected language"]
    J --> K["Show the translation in the box<br/>status: done"]
    I --> L["Collect body text elements<br/>p · span · h1~h4 · a · li · b"]
    L --> M{"Already translated?<br/>Translated ancestor?"}
    M -->|"yes"| N["Skip (duplicate removal)"]
    M -->|"no"| O["Request only originals of 2–99 characters"]
    O --> P["Insert a translation span<br/>dataset.translated = true"]
    P --> Q["Accumulate the count → show status"]
    Q --> R["Press again to remove every inserted node"]
```

### Step by step

1. **Injection** — registered in `content_scripts` for `<all_urls>`, so `content.js` runs the moment a page opens and appends `#translator-root` to `document.body`.
2. **Translation request** — calls `https://translate.googleapis.com/translate_a/single` with `client=gtx`, `sl=auto`, `dt=t`. The response's `data[0]` fragments are joined into one sentence.
3. **Duplicate removal** — each element gets a `dataset.translated` flag, and the code walks up through ancestors; if any already translated node is found the whole subtree is skipped, so a translation never contains another.
4. **Live insertion** — elements are visited one at a time with a 50 ms gap between requests, and a failed response (`!res.ok`) pauses 300 ms before moving on. Pressing the button again removes every node collected in `translatedElements` and restores the original page.
5. **Status** — the box footer reports `waiting` → `translating...` → `live translation complete (N elements)`.

---

## 🗂️ Structure

```text
Real-Time-Screen-Translator-Chrome-Extension/
├── manifest.json   # MV3 settings · permissions · content script registration
├── content.js      # UI + translation + DOM insertion (all of it)
├── content.css     # floating button and translation box styles
└── README.md
```

---

## 🚀 Install (no build)

1. Download this repository, or use `Code → Download ZIP` and unzip it.
2. Enter `chrome://extensions` in the Chrome address bar.
3. Turn on **Developer mode** in the top right.
4. Click **Load unpacked** and pick the folder containing `manifest.json`.
5. On any web page, press the 🌐 button in the corner and the translation box opens.

> Chromium-based browsers such as Edge and Brave install the same way, through `edge://extensions`.

---

## 📖 Usage

| Want to | How |
|---|---|
| Translate a word or sentence | Select the text; the box shows `[original] / [translation]` |
| Append translations to the whole page | Press **live page translation**; each element gets `(translation)` |
| Undo the translation | Press the same button again and every inserted translation disappears |
| Change the language | Pick 한국어 / English / 日本語 / 中文 in the select at the top of the box |

---

## ⚠️ Things to know

- Translation uses **Google's public translate endpoint** directly. It is not the official billed API, so if Google changes the response format or rate-limits calls, translation can fail.
- Live insertion sends requests **one element at a time**. Pages with a great many paragraphs take a while, and a burst of requests may cause some elements to be skipped.
- Translations are written straight into the page DOM. They are not saved, so a refresh clears them.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**.
- Modification is not permitted, and the source must be clearly credited when distributing.
- The extension was built for personal study and research. No guarantee is made about translation accuracy or the consequences of use.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
