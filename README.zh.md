<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SCREEN%20TRANSLATOR&fontSize=48&fontColor=00F5D4&desc=Chrome%20%E6%89%A9%E5%B1%95%20%C2%B7%20Manifest%20V3%20%C2%B7%20%E6%97%A0%E9%9C%80%E6%9E%84%E5%BB%BA&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SCREEN TRANSLATOR" width="100%" />

# 🌐 Real-Time Screen Translator

**在网页上拖动任意文字，译文就出现在原处。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Manifest_V3-9B5DE5?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Manifest V3" />
<img src="https://img.shields.io/badge/Build_step-none-00F5D4?style=for-the-badge&labelColor=000000" alt="No build step" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🌐 角落浮动按钮 | 一个小按钮即可开合翻译框，不遮挡页面布局 |
| 🖱️ 选中即译 | 选中文字就会打开翻译标签并显示译文 |
| 📄 页面实时插入 | 在段落、标题、链接等所有文本节点后面追加 `(译文)` |
| 🧹 去重 | 已翻译的元素及其内部不再重复翻译，译文不会层层堆积 |
| 🎯 四种语言 | 한국어 · English · 日本語 · 中文（自动判断原文语言） |
| 🧩 免安装扩展 | 无需构建工具，在 `chrome://extensions` 里加载一个文件夹即可 |

---

## 🧠 工作原理

这个扩展**没有后台 service worker，也没有服务器**。`manifest.json` 把 `content.js` 注入每个页面，这一个脚本负责界面生成、翻译请求和 DOM 插入。

```mermaid
flowchart TD
    A["打开网页"] --> B["manifest.json 注入脚本<br/>matches: all_urls"]
    B --> C["生成 translator-root DOM<br/>浮动按钮 + 翻译框"]
    C --> D{"用户操作"}
    D -->|"点击浮动按钮"| E["开合翻译框"]
    D -->|"选中文字后 mouseup"| F["取得选中的文字"]
    E --> G{"标签页"}
    G -->|"开发者信息"| H["显示作者与许可"]
    G -->|"页面翻译"| I["执行翻译按钮"]
    F --> J["调用 Google 翻译<br/>sl=auto · tl=所选语言"]
    J --> K["在框中显示译文<br/>状态: 翻译完成"]
    I --> L["收集正文文本元素<br/>p · span · h1~h4 · a · li · b"]
    L --> M{"已翻译?<br/>祖先中有译文节点?"}
    M -->|"是"| N["跳过（去重）"]
    M -->|"否"| O["只请求原文为 2–99 字符的元素"]
    O --> P["插入译文 span<br/>dataset.translated = true"]
    P --> Q["累计数量 → 显示状态"]
    Q --> R["再次点击则删除所有插入的节点"]
```

### 分步说明

1. **注入** — 在 `content_scripts` 中注册为 `<all_urls>`，页面打开的瞬间 `content.js` 就会执行，并把 `#translator-root` 追加到 `document.body` 末尾。
2. **翻译请求** — 请求 `https://translate.googleapis.com/translate_a/single`，参数为 `client=gtx`、`sl=auto`、`dt=t`，把响应中 `data[0]` 的片段拼成一句话。
3. **去重** — 每个元素打上 `dataset.translated` 标记，并向上检查祖先；只要存在已翻译的节点就整段跳过，因此不会出现“译文套译文”。
4. **实时插入** — 逐个元素处理，请求之间间隔 50ms；响应失败（`!res.ok`）时等 300ms 再继续。再次按下按钮会删除 `translatedElements` 中收集的所有节点，恢复原页面。
5. **状态显示** — 框底部依次显示 `等待中` → `翻译中...` → `实时翻译完成（已应用 N 个）`。

---

## 🗂️ 结构

```text
Real-Time-Screen-Translator-Chrome-Extension/
├── manifest.json   # MV3 配置 · 权限 · 内容脚本注册
├── content.js      # 界面生成 + 翻译 + DOM 插入（全部逻辑）
├── content.css     # 浮动按钮与翻译框样式
└── README.md
```

---

## 🚀 安装（无需构建）

1. 下载本仓库，或用 `Code → Download ZIP` 解压。
2. 在 Chrome 地址栏输入 `chrome://extensions` 并回车。
3. 打开右上角的**开发者模式**。
4. 点击**加载已解压的扩展程序**，选择包含 `manifest.json` 的文件夹。
5. 在任意网页按下角落的 🌐 按钮，翻译框就会打开。

> Edge、Brave 等 Chromium 内核浏览器也可以通过 `edge://extensions` 用同样方式安装。

---

## 📖 使用方法

| 想做的事 | 做法 |
|---|---|
| 翻译单词或句子 | 拖动选中文字 → 框内显示 `[原文] / [译文]` |
| 给整页加上译文 | 按**页面实时翻译插入**按钮 → 每个元素后追加 `(译文)` |
| 取消翻译 | 再按一次同一按钮，插入的译文全部消失 |
| 切换语言 | 在框顶部的下拉框选择 한국어 / English / 日本語 / 中文 |

---

## ⚠️ 需要知道的

- 翻译直接使用 **Google 的公开翻译端点**，不是正式的付费 API。如果 Google 更改响应格式或限制调用，翻译可能失败。
- 实时插入会**逐个**请求页面上的文本元素。段落特别多的页面会比较慢，短时间内请求过多时可能有部分元素被跳过。
- 译文直接写入页面 DOM，不会被保存，刷新后全部消失。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。
- 不允许修改，分发时必须明确标注出处。
- 本扩展为个人学习与研究目的制作，不保证翻译结果的准确性，也不对使用后果负责。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
