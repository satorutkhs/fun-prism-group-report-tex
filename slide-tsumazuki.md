---
marp: true
theme: custom
paginate: true
---

<!-- _class: title -->

<div class="title-event">公立はこだて未来大学 プロジェクト学習 2026 
<br/> 7. 「函館⼭ロープウェイ」を キャラクタロボットで盛り上げる</div>

# 中間報告書 つまずきポイントと解決策

<div class="title-author">LaTeX 図配置トラブルシューティング</div>

<div class="title-watermark">FIX</div>

---

<!-- _class: chapter -->

<div class="chapter-number">01</div>

## 図の配置指定の基本

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">図の配置指定の基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>オプションの違い</span>
    </div>
  </div>
</div>

<div class="main-content">

### `[htbp]` `[tb]` `[H]` の違い

LaTeXは図・表を **float（浮動体）** として扱うため、ソースコード上の位置と実際の出力位置が **ズレることがある** のが基本挙動です。

```latex
\begin{figure}[htbp]  % here / top / bottom / page を全部許可
\begin{figure}[tb]    % here を許可しない → 押し出されやすい
\begin{figure}[H]     % float パッケージ限定・強制的にその場固定
```

<div class="info-box">

`h`=その場 / `t`=ページ上部 / `b`=ページ下部 / `p`=図表専用ページ。
`H` だけは `\usepackage{float}` が必要で、floatとして扱われなくなる特殊オプション。

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">02</div>

## 章をまたいで図が飛ぶ問題

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">章またぎ問題</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>症状</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>解決策</span>
    </div>
  </div>
</div>

<div class="main-content">

### あるある①：図が章をまたいで後ろに取り残される

<div class="warn-box">

**症状**: 縦に長い図が後回しにされている間に、次の節の見出し・本文が先にページへ流れ込んでしまう。

</div>

`[htbp]` を指定していても、どこにも収まらないと判断されると配置が後回しにされます。**本文はfloatを待たずに先に流れる**ため、図だけが章をまたいで取り残されます。

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">章またぎ問題</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>症状</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>解決策</span>
    </div>
  </div>
</div>

<div class="main-content">

### 解決策：`placeins` パッケージの `\FloatBarrier`

```latex
\usepackage{placeins} % プリアンブルに追加

...本文の最後の一文。

\FloatBarrier          % ← 未配置のfloatをここで堰き止める
\section{次の節}
```

<div class="point-box">

節の切れ目に `\FloatBarrier` を1行入れるだけで、図と次の見出しが一緒に押し出され、**章をまたいだ取り残しがなくなります**。

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">03</div>

## 段落の途中で図が浮く問題

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">段落分断問題</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>症状</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>解決策</span>
    </div>
  </div>
</div>

<div class="main-content">

### あるある②：`[tb]` 指定で段落の途中から図が浮く

<div class="warn-box">

**症状**: `tb`（top/bottom）は「その場」を許可しないため、図が次ページ上部に押し出され、段落の途中でページが割れる。

</div>

「本文の直後に図」というつもりで書いても、`[tb]` では意図した位置に固定されません。

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">段落分断問題</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>症状</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>解決策</span>
    </div>
  </div>
</div>

<div class="main-content">

### 解決策：`float` パッケージの `[H]`

```latex
\usepackage{float} % プリアンブルに追加

\begin{figure}[H]  % [tb] → [H] に変更するだけ
  \centering
  \includegraphics[width=\linewidth]{images/example.jpg}
  \caption{キャプション}
\end{figure}
```

<div class="point-box">

`[H]` はソース上の位置に必ず固定されます。ページが足りない場合は図ごと次ページに送られますが、**文章の途中でちぎれることはありません**。

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">04</div>

## コンパイルできない問題

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">コンパイル失敗</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>原因</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>解決策</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>切り分け方</span>
    </div>
  </div>
</div>

<div class="main-content">

### あるある③：コンパイルできそうでできない問題

<div class="warn-box">

**症状**: 画像を追加した直後からコンパイルが通らなくなる。原因は多くの場合 **画像ファイル名**。

</div>

```latex
% NG：日本語（非ASCII）のファイル名
\includegraphics[width=\linewidth]{prism-uploads/キャラクタ成功失敗.jpg}
```

`uplatex + dvipdfmx` の組み合わせでは、dvipdfmx側の変換時に非ASCII文字コードの解釈でコケることがあります。Overleaf系クラウド環境では特に顕著。

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">コンパイル失敗</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>原因</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>解決策</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>切り分け方</span>
    </div>
  </div>
</div>

<div class="main-content">

### 解決策：ASCII名にリネーム

```latex
% OK：ASCIIのみにリネームしてから読み込む
\includegraphics[width=\linewidth]{prism-uploads/character_success_fail.jpg}
```

<div class="point-box">

**画像ファイルをASCII名にリネームしてから読み込む** のが確実な対処です。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">コンパイル失敗</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>原因</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>解決策</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>切り分け方</span>
    </div>
  </div>
</div>

<div class="main-content">

### 原因が分からないときの切り分けフロー

1. コンパイルが通らなくなったら、**直前に追加したコード**をコメントアウトして原因箇所を特定する
2. 原因が画像の場合は、まずファイル名を日本語（非ASCII）→英数字にリネームしてみる
3. リネームしても直らない場合は、該当ファイルの削除、もしくはLaTeX側の記述を削除・コメントアウトしていったん切り戻す

<div class="info-box">

リネームでも解決しない場合は、該当のファイルを削除、もしくはLaTeX側のコードを削除・コメントアウトすることで元の状態に戻せます。

</div>

</div>

---

<!-- _class: closing -->

# 詰まったら焦らず、切り分けから

<style>
/* ============================================
   Marp Custom Theme — SpeakerDeck Style Clone
   ============================================ */

@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&display=swap');

/* ---------- Global Reset ---------- */
section {
  font-family: 'Noto Sans JP', 'Hiragino Sans', 'Yu Gothic', sans-serif;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  overflow: hidden;
  width: 1280px;
  height: 720px;
  position: relative;
}

/* ---------- Title Slide ---------- */
section.title {
  background: #3D40C4;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 60px 72px;
  color: #ffffff;
}

section.title .title-event {
  font-size: 22px;
  font-weight: 500;
  color: rgba(255,255,255,0.85);
  margin-bottom: 24px;
  letter-spacing: 0.02em;
}

section.title h1 {
  font-size: 52px;
  font-weight: 900;
  line-height: 1.3;
  color: #ffffff;
  margin: 0 0 48px 0;
  max-width: 75%;
}

section.title .title-author {
  font-size: 22px;
  font-weight: 500;
  color: rgba(255,255,255,0.85);
}

section.title .title-watermark {
  position: absolute;
  bottom: -20px;
  right: 40px;
  font-size: 180px;
  font-weight: 900;
  color: rgba(255,255,255,0.10);
  line-height: 1;
  letter-spacing: -4px;
  pointer-events: none;
  user-select: none;
}

section.title::after {
  display: none;
}

/* ---------- Chapter Slide ---------- */
section.chapter {
  background: #0D1B5E;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 60px 72px;
  color: #ffffff;
  overflow: hidden;
}

section.chapter .chapter-number {
  position: absolute;
  top: -30px;
  left: 48px;
  font-size: 340px;
  font-weight: 900;
  color: rgba(255,255,255,0.08);
  line-height: 1;
  letter-spacing: -10px;
  pointer-events: none;
  user-select: none;
}

section.chapter h2 {
  font-size: 52px;
  font-weight: 900;
  color: #ffffff;
  margin: 0;
  position: relative;
  z-index: 1;
}

section.chapter::after {
  display: none;
}

/* ---------- Content Slide (2-column) ---------- */
section.content {
  background: #F2F3F7;
  display: grid;
  grid-template-columns: 220px 1fr;
  padding: 0;
  color: #0D1B5E;
}

/* --- Sidebar --- */
section.content .sidebar {
  background: #F2F3F7;
  padding: 44px 24px 44px 40px;
  display: flex;
  flex-direction: column;
  gap: 0;
  border-right: 1px solid #E0E3EF;
}

section.content .sidebar-title {
  font-size: 20px;
  font-weight: 900;
  color: #0D1B5E;
  margin-bottom: 6px;
  line-height: 1.3;
}

section.content .sidebar-title::after {
  content: '';
  display: block;
  width: 36px;
  height: 3px;
  background: #0D1B5E;
  margin-top: 6px;
  margin-bottom: 20px;
}

section.content .sidebar-items {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

section.content .sidebar-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 13px;
  font-weight: 500;
  color: #A0A8C0;
  line-height: 1.4;
}

section.content .sidebar-item.active {
  color: #0D1B5E;
  font-weight: 700;
}

section.content .sidebar-icon {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #D0D5E8;
  color: #F2F3F7;
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 1px;
}

section.content .sidebar-icon.active {
  background: #3D40C4;
  color: #ffffff;
}

/* --- Main content area --- */
section.content .main-content {
  background: #ffffff;
  padding: 36px 48px;
  overflow: hidden;
}

section.content .main-content h3 {
  font-size: 22px;
  font-weight: 700;
  color: #0D1B5E;
  margin: 0 0 12px 0;
}

section.content .main-content p,
section.content .main-content li {
  font-size: 16px;
  color: #1E2A5E;
  line-height: 1.65;
}

section.content .main-content ul,
section.content .main-content ol {
  padding-left: 20px;
  margin: 0 0 8px 0;
}

/* ---------- Code Blocks ---------- */
pre {
  background: #0B0F19 !important;
  border: 1px solid rgba(13, 27, 94, 0.1) !important;
  border-radius: 8px !important;
  padding: 14px 18px !important;
  margin: 10px 0 !important;
  overflow-x: auto !important;
  box-shadow: 0 4px 12px rgba(13, 27, 94, 0.05) !important;
}

pre code {
  font-family: 'JetBrains Mono', 'Fira Code', 'SF Mono', 'Consolas', monospace !important;
  font-size: 13.5px !important;
  line-height: 1.6 !important;
  color: #e2e8f0 !important;
  background: none !important;
  padding: 0 !important;
}

/* Inline Code Style */
code {
  font-family: 'JetBrains Mono', 'Fira Code', 'SF Mono', 'Consolas', monospace !important;
  font-size: 14.5px !important;
  background: #EEF0F8 !important;
  color: #3D40C4 !important;
  padding: 3px 6px !important;
  border-radius: 4px !important;
  font-weight: 500 !important;
}

/* Syntax Highlighting for both Highlight.js and Prism.js */
pre code .hljs-comment,
pre code .hljs-quote,
pre code .token.comment,
pre code .token.prolog,
pre code .token.doctype,
pre code .token.cdata {
  color: #6272a4 !important;
  font-style: italic !important;
}

pre code .hljs-keyword,
pre code .hljs-selector-tag,
pre code .hljs-type,
pre code .token.keyword,
pre code .token.atrule,
pre code .token.attr-value {
  color: #ff79c6 !important;
  font-weight: 600 !important;
}

pre code .hljs-string,
pre code .hljs-meta .hljs-string,
pre code .token.string,
pre code .token.char,
pre code .token.attr-name {
  color: #50fa7b !important;
}

pre code .hljs-variable,
pre code .hljs-template-variable,
pre code .token.variable,
pre code .token.property {
  color: #8be9fd !important;
}

pre code .hljs-function,
pre code .hljs-title,
pre code .token.function,
pre code .token.class-name {
  color: #50fa7b !important;
}

pre code .hljs-number,
pre code .hljs-literal,
pre code .hljs-symbol,
pre code .token.number,
pre code .token.boolean,
pre code .token.constant {
  color: #bd93f9 !important;
}

pre code .hljs-built_in,
pre code .token.builtin {
  color: #8be9fd !important;
}

pre code .hljs-params,
pre code .token.operator,
pre code .token.punctuation {
  color: #f8f8f2 !important;
}

/* ---------- Screenshots ---------- */
.screenshot-container {
  margin: 10px 0;
  text-align: center;
}

.screenshot {
  max-width: 100%;
  max-height: 320px;
  border-radius: 8px;
  border: 1px solid #E0E3EF;
  box-shadow: 0 2px 12px rgba(13, 27, 94, 0.10);
  object-fit: contain;
}

.screenshot-sm {
  max-width: 100%;
  max-height: 220px;
  border-radius: 8px;
  border: 1px solid #E0E3EF;
  box-shadow: 0 2px 12px rgba(13, 27, 94, 0.10);
  object-fit: contain;
}

.screenshot-caption {
  font-size: 12px;
  color: #8890A8;
  margin-top: 6px;
  text-align: center;
}

/* ---------- Step with Image (side by side) ---------- */
.step-with-image {
  display: flex;
  gap: 24px;
  align-items: flex-start;
}

.step-with-image .step-text {
  flex: 1;
  min-width: 0;
}

.step-with-image .step-image {
  flex: 0 0 280px;
  text-align: center;
}

/* ---------- Info / Warning / Point Boxes ---------- */
.info-box {
  background: #EEF2FF;
  border-left: 4px solid #3D40C4;
  border-radius: 0 8px 8px 0;
  padding: 10px 14px;
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.55;
  color: #1E2A5E;
}

.info-box strong {
  color: #3D40C4;
}

.warn-box {
  background: #FFF7ED;
  border-left: 4px solid #F59E0B;
  border-radius: 0 8px 8px 0;
  padding: 10px 14px;
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.55;
  color: #78350F;
}

.warn-box strong {
  color: #B45309;
}

.point-box {
  background: #ECFDF5;
  border-left: 4px solid #10B981;
  border-radius: 0 8px 8px 0;
  padding: 10px 14px;
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.55;
  color: #064E3B;
}

.point-box strong {
  color: #047857;
}

/* ---------- Closing Slide ---------- */
section.closing {
  background: #3D40C4;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
}

section.closing h1 {
  font-size: 52px;
  font-weight: 900;
  color: #ffffff;
  text-align: center;
}

section.closing::after {
  display: none;
}

/* ---------- Default pagination style ---------- */
section::after {
  font-size: 16px;
  color: #A0A8C0;
  font-weight: 500;
}
</style>
