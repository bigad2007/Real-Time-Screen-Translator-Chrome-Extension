<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=48&fontColor=00F5D4&desc=Chrome%20%E6%8B%A1%E5%BC%B5%20%C2%B7%20Manifest%20V3%20%C2%B7%20%E3%83%93%E3%83%AB%E3%83%89%E4%B8%8D%E8%A6%81&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🌐 Real-Time Screen Translator

**ウェブページ上の好きなテキストをドラッグすると、その場に翻訳が付きます。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Manifest_V3-9B5DE5?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Manifest V3" />
<img src="https://img.shields.io/badge/Build_step-none-00F5D4?style=for-the-badge&labelColor=000000" alt="No build step" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🌐 隅のフローティングボタン | レイアウトを邪魔しない小さなボタン1つで翻訳ボックスを開閉 |
| 🖱️ 選択ですぐ翻訳 | 文字を選ぶと翻訳タブが開き、訳文が表示されます |
| 📄 画面上へのリアルタイム挿入 | 段落・見出し・リンクなどページのすべてのテキストノードの後ろに `(訳文)` を付けます |
| 🧹 重複の除去 | すでに翻訳した要素とその内側は再翻訳せず、訳文が積み重なりません |
| 🎯 4言語対応 | 한국어 · English · 日本語 · 中文 (原文を自動判定して翻訳) |
| 🧩 インストール型拡張 | ビルドツール不要。`chrome://extensions` でフォルダ1つを読み込むだけ |

---

## 🧠 しくみ

この拡張には**バックグラウンドのサービスワーカーもサーバーもありません**。`manifest.json` がすべてのページに `content.js` を注入し、その1つのスクリプトが UI 生成・翻訳リクエスト・DOM 挿入をすべて担います。

```mermaid
flowchart TD
    A["ウェブページを開く"] --> B["manifest.json がスクリプトを注入<br/>matches: all_urls"]
    B --> C["translator-root DOM を生成<br/>フローティングボタン + 翻訳ボックス"]
    C --> D{"ユーザーの操作"}
    D -->|"フローティングボタンをクリック"| E["翻訳ボックスを開閉"]
    D -->|"テキストを選択して mouseup"| F["選択テキストを取得"]
    E --> G{"タブ"}
    G -->|"開発者情報タブ"| H["制作者 · ライセンスを表示"]
    G -->|"画面翻訳タブ"| I["翻訳実行ボタン"]
    F --> J["Google 翻訳を呼び出す<br/>sl=auto · tl=選択言語"]
    J --> K["訳文をボックスに表示<br/>状態: 翻訳完了"]
    I --> L["本文のテキスト要素を収集<br/>p · span · h1~h4 · a · li · b"]
    L --> M{"すでに翻訳済み?<br/>祖先に翻訳ノードがある?"}
    M -->|"はい"| N["スキップ (重複除去)"]
    M -->|"いいえ"| O["原文が2〜99文字のものだけ翻訳リクエスト"]
    O --> P["翻訳 span を挿入<br/>dataset.translated = true"]
    P --> Q["適用件数を累積 → 状態表示"]
    Q --> R["もう一度押すと挿入したノードをすべて削除"]
```

### 段階ごとの内容

1. **注入** — `content_scripts` に `<all_urls>` で登録されているため、ページが開いた瞬間に `content.js` が実行され、`document.body` の末尾に `#translator-root` を追加します。
2. **翻訳リクエスト** — `https://translate.googleapis.com/translate_a/single` に `client=gtx`, `sl=auto`, `dt=t` で問い合わせます。応答の `data[0]` の断片をつないで1つの文にします。
3. **重複除去** — 要素ごとに `dataset.translated` フラグを立て、子から祖先まで遡って翻訳済みノードがあれば丸ごとスキップします。これで「翻訳の中に翻訳」が生まれません。
4. **リアルタイム挿入** — 要素を1つずつ巡回し、リクエスト間に50msの間隔を置きます。応答が失敗 (`!res.ok`) したら300ms休んで次へ進みます。ボタンをもう一度押すと `translatedElements` に集めたノードをすべて消し、元のページに戻します。
5. **状態表示** — ボックス下部に `待機中` → `翻訳中...` → `リアルタイム翻訳完了 (N件適用)` の順で進行を表示します。

---

## 🗂️ 構成

```text
Real-Time-Screen-Translator-Chrome-Extension/
├── manifest.json   # MV3 設定 · 権限 · コンテンツスクリプト登録
├── content.js      # UI 生成 + 翻訳 + DOM 挿入 (全ロジック)
├── content.css     # フローティングボタン · 翻訳ボックスのスタイル
└── README.md
```

---

## 🚀 インストール (ビルドなし)

1. このリポジトリをダウンロードするか、`Code → Download ZIP` で解凍します。
2. Chrome のアドレスバーに `chrome://extensions` と入力して Enter。
3. 右上の**デベロッパーモード**をオンにします。
4. **パッケージ化されていない拡張機能を読み込む**を押し、`manifest.json` があるフォルダを選びます。
5. 任意のウェブページで右下 (レイアウトによっては隅) の 🌐 ボタンを押すと翻訳ボックスが開きます。

> Edge や Brave など Chromium 系ブラウザも `edge://extensions` などから同じ手順でインストールできます。

---

## 📖 使い方

| したいこと | 方法 |
|---|---|
| 単語・文を翻訳 | 文字をドラッグ → ボックスに `[原文] / [訳文]` が表示されます |
| ページ全体に翻訳を付ける | **画面上へのリアルタイム翻訳挿入**ボタン → 要素ごとに `(訳文)` を追加 |
| 翻訳を取り消す | 同じボタンをもう一度押すと、挿入した訳文がすべて消えます |
| 言語を変える | ボックス上部のセレクトで 한국어 / English / 日本語 / 中文 を選択 |

---

## ⚠️ 知っておくこと

- 翻訳は **Google の公開翻訳エンドポイント**をそのまま使います。正式な API キーを使う方式ではないため、Google が応答形式を変えたり呼び出しを制限したりすると翻訳が失敗することがあります。
- リアルタイム挿入はページのテキスト要素を**1つずつ順にリクエスト**します。段落が非常に多いページでは時間がかかり、短時間にリクエストが集中すると一部の要素が飛ばされることがあります。
- 訳文はページの DOM に直接挿入されます。保存されないため、再読み込みするとすべて消えます。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。
- 改変は許可しておらず、配布時には出典を明記する必要があります。
- この拡張は個人的な学習・研究目的で制作されました。翻訳結果の正確さや使用による結果について保証しません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
