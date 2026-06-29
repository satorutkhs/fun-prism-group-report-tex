---
marp: true
theme: custom
paginate: true
---

<!-- _class: title -->

<div class="title-event">公立はこだて未来大学 プロジェクト学習 2026 
<br/> 7. 「函館⼭ロープウェイ」を キャラクタロボットで盛り上げる</div>

# Prismで始めるプロジェクト報告書ワークショップ

<div class="title-author">LaTeX 環境構築 & 構文ガイド</div>

<div class="title-watermark">LaTeX</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">自己紹介</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">👤</span>
      <span>Profile</span>
    </div>
  </div>
</div>

<div class="main-content">

<div class="profile-header">
  <div class="profile-title-group">
    <h2 class="profile-name">Satoru Takahashi</h2>
    <div class="profile-x">X: @cmd8051020498 / Satoru</div>
  </div>
  <div class="profile-avatar">ST</div>
</div>

<div class="profile-grid">
  <div>
    <h4 class="profile-section-title">所属・活動</h4>
    <ul class="profile-list">
      <li>🏫 <strong>公立はこだて未来大学</strong></li>
      <li>🌐 <strong>Dotto</strong> Member</li>
      <li>🚀 <strong>GDGoC Japan Hackathon 2026</strong> 運営</li>
    </ul>
  </div>

  <div>
    <h4 class="profile-section-title">好きな技術</h4>
    <ul class="profile-list">
      <li>📱 Flutter, Go</li>
      <li>🤖 Claude Code, Gemini CLI, Antigravity</li>
      <li>🔄 アジャイル開発, スクラム</li>
    </ul>
  </div>
</div>

<div class="profile-hobby">
  <h4 class="profile-section-title">趣味</h4>
  <p class="profile-hobby-text">
    🏃‍♂️ <strong>マラソン</strong> ＆ ⛷️ <strong>スキー</strong> などを楽しんでいます！
  </p>
</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">01</div>

## Prism とは？

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### Prism — ブラウザだけで使える LaTeX エディタ

- **OpenAI** が提供するオンライン LaTeX 環境
- インストール不要、ブラウザだけで完結
- OpenAI アカウント（ChatGPT と同じ）でログイン

<div class="screenshot-container">
  <img src="assets/スクリーンショット 2026-06-17 20.07.26.png" alt="Prismのトップページ" class="screenshot">
  <div class="screenshot-caption">▲ Prism のトップページ（prism.openai.com）</div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### そもそも LaTeX（ラテフ）とは？

- **論文やレポートを美しく作成するためのシステム**
  - Wordのように見た目を直接編集するのではなく、文字とコマンド（命令）を書いて文章を構成します。
  - 数式や図表、参考文献が多い文書を崩さずに作ることができます。
- **未来大のプロジェクト報告書の指定形式**
  - プロジェクト学習の成果報告書（数十ページ）は、大学の指定した LaTeX スタイルで執筆・提出する必要があります。
  - Wordのレイアウト崩れに悩まされることなく、全員が統一された美しいフォーマットで出力できます。

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### STEP 1 — Prism にサインインする

<div class="step-with-image">
  <div class="step-text">

1. ブラウザで [**prism.openai.com**](https://openai.com/ja-JP/prism/) を開く
2. 画面左下の **「サインイン」** をクリック
3. OpenAI アカウントでログイン

<div class="info-box">

アカウントがない場合は **無料** で作成できます。

</div>

<div class="warn-box">

**アカウント選択の重要情報**：
管理者（作った人）のアカウントが消失すると、プロジェクトフォルダも多分消えます。大学のGoogle Workspaceアカウントは卒業時に消去されるため、**個人のOpenAIアカウント**でプロジェクトを作るのがベストです。プロジェクト終了時にZIPでDLしておけば安心です。

</div>

  </div>
  <div class="step-image">
    <img src="assets/スクリーンショット 2026-06-17 20.08.25.png" alt="サインインメニュー" class="screenshot-sm">
    <div class="screenshot-caption">▲ サインインボタン</div>
  </div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### ログイン後 — プロジェクト一覧画面

ログインが成功すると、以下のような画面になります。

<div class="screenshot-container">
  <img src="assets/スクリーンショット 2026-06-17 20.07.55.png" alt="プロジェクト一覧" class="screenshot">
  <div class="screenshot-caption">▲ プロジェクト一覧画面</div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### STEP 2 — テンプレート ZIP をインポート

<div class="step-with-image">
  <div class="step-text">

1. 右上の **「インポート」▼** をクリック
2. **「アーカイブをインポート」** を選ぶ
3. `groupReportTexFormat-2026.zip` を選択

  </div>
  <div class="step-image">
    <img src="assets/スクリーンショット 2026-06-17 20.10.29.png" alt="インポート選択" class="screenshot-sm">
    <div class="screenshot-caption">▲ インポートメニュー</div>
  </div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">Prism とは？</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>概要</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>サインイン</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>テンプレート読込</span>
    </div>
  </div>
</div>

<div class="main-content">

### ZIP ファイルを選択してインポート

<div class="screenshot-container">
  <img src="assets/スクリーンショット 2026-06-17 20.11.22.png" alt="ZIP選択画面" class="screenshot">
  <div class="screenshot-caption">▲ groupReportTexFormat-2026.zip を選択して「開く」</div>
</div>

<div class="warn-box">

インポート直後は**コンパイルエラーが出ます**。
次の設定変更が**必須**です！

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">02</div>

## 設定ファイルの修正

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">設定ファイルの修正</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>なぜ修正が必要？</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>latexmkrc</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>main.tex</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>コンパイル確認</span>
    </div>
  </div>
</div>

<div class="main-content">

### なぜ修正が必要？

修正前にコンパイルすると → **エラーまみれ** になります。

<div class="screenshot-container">
  <img src="assets/スクリーンショット 2026-06-17 20.12.09.png" alt="エラーが出た状態" class="screenshot">
  <div class="screenshot-caption">▲ 修正前のエラー状態（pdfLaTeX で日本語が処理できない）</div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">設定ファイルの修正</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>なぜ修正が必要？</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>latexmkrc</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>main.tex</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>コンパイル確認</span>
    </div>
  </div>
</div>

<div class="main-content">

### 修正①：`latexmkrc` を書き換える

左のファイル一覧から `latexmkrc` を開き、中身を**すべて**以下に置き換え：

```perl
$ENV{'TZ'} = 'Asia/Tokyo';
$pdflatex = 'uplatex -synctex=1 %O %S';
$bibtex = 'pbibtex %O %S';
$dvipdf = 'dvipdfmx %O -o %D %S';
$makeindex = 'mendex %O -o %D %S';
$pdf_mode = 3;
$ENV{OPENTYPEFONTS} = '/usr/share/fonts//:';
$ENV{TTFONTS} = '/usr/share/fonts//:';
```

<div class="point-box">

**最大のコツ**: `$latex` → **`$pdflatex`** に変えること。
Prism は `$latex` を無視し `$pdflatex` だけを見ます。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">設定ファイルの修正</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>なぜ修正が必要？</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>latexmkrc</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>main.tex</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>コンパイル確認</span>
    </div>
  </div>
</div>

<div class="main-content">

### 修正②：`main.tex` にフォント設定を追加

`\usepackage{graphicx}` の直後に **1 行追加**：

```latex
% 画像ファイルを読み込むために
\usepackage{graphicx}

% ↓↓ この 1 行を追加！ ↓↓
\usepackage[unicode,ipaex]{pxchfon}

\def\hissu{\bgroup\color{red}}
```

<div class="info-box">

ブラウザ上のプレビューで日本語フォントが
正しく表示されるようになります。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">設定ファイルの修正</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>なぜ修正が必要？</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>latexmkrc</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>main.tex</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>コンパイル確認</span>
    </div>
  </div>
</div>

<div class="main-content">

### STEP 4 — コンパイルして確認 🎉

右上の **「コンパイル」** ボタンを押して、PDF が表示されれば成功！

<div class="screenshot-container">
  <img src="assets/スクリーンショット 2026-06-17 20.53.26.png" alt="コンパイル成功" class="screenshot">
  <div class="screenshot-caption">▲ コンパイル成功！右側に PDF プレビューが表示された状態</div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">設定ファイルの修正</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>なぜ修正が必要？</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>latexmkrc</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>main.tex</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>コンパイル確認</span>
    </div>
  </div>
</div>

<div class="main-content">

### それでもエラーが出る場合

<div class="warn-box">

**チェック①**: `latexmkrc` が `$pdflatex` になっているか確認
**チェック②**: `funpro-2026.sty` 内の以下の行をコメントアウト

</div>

```latex
\RequirePackage[obeyspaces,spaces]{url}
%\RequirePackage{okumacro}  % ← コメントアウト
\RequirePackage{verbatim}
```

<div class="info-box">

`okumacro` 固有の機能（ルビなど）を使っている場合は
表示されなくなります。まず STEP 3-1 だけで試してください。

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">03</div>

## チーム共有 & LaTeX 基本

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### STEP 5 — チームメンバーと共有する

プロジェクト名を右クリック → **「共有とコラボレーション」**

<div class="step-with-image">
  <div class="step-text">

- **招待されたユーザーのみ**：メールで個別招待
- **リンクを知っている全員**：リンクをコピーして共有

  </div>
  <div class="step-image">
    <img src="assets/スクリーンショット 2026-06-17 20.53.47.png" alt="共有ダイアログ" class="screenshot-sm">
    <div class="screenshot-caption">▲ 共有ダイアログ</div>
  </div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>Prism の特徴</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### Prism — 対話型編集 & 画像の LaTeX 化

<div class="step-with-image">
  <div class="step-text">

- **対話型の指示と修正案のDiff表示**:
  左下のチャットに「このセクションを日本語にして」「数式エラーを直して」と頼むと、AIが変更案を自動提示します。
- **画像の LaTeX (TikZ) コード化**:
  手描きの図案やダイアグラムをプロジェクトにアップロードし、「この図をLaTeXで生成して」と頼むとTikZコードに起こしてくれます。

  </div>
  <div class="step-image">
    <img src="assets/prism_tik_picture.png" alt="TikZ自動生成" class="screenshot-sm">
    <div class="screenshot-caption">▲ TikZによる図面自動生成の例</div>
  </div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>Prism の特徴</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### Prism — PDF 選択による該当コード同期

コンパイル成功後、PDFプレビューの文字やエリアを選択すると、左ペインのLaTeXソースコードの該当位置がハイライトされ同期します。

<div class="screenshot-container">
  <img src="assets/prism_latex_pdf_sync.png" alt="PDFとコード同期" class="screenshot">
  <div class="screenshot-caption">▲ PDFの選択位置とLaTeXコードが即座に同期</div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>Prism の特徴</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### Prism — ツール機能とチーム共同作業

<div class="step-with-image">
  <div class="step-text">

- **「ツール（Tools）」ボタンの機能**:
  クリックすると画面右側に「プロジェクト情報」「コメント」「ログ」を表示するパネルが開きます。
- **コメント機能による共同編集**:
  文書内の特定の箇所にコメントを残すことができ、メンバー間で相談しながら共同で執筆を進められます。

  </div>
  <div class="step-image">
    <img src="assets/prism_tools.png" alt="Prismツールパネル" class="screenshot-sm">
    <div class="screenshot-caption">▲ 共同作業用コメントとビルドログの画面</div>
  </div>
</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>Prism の特徴</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### スタイルファイル（.sty）とは？

プログラムでいう **ライブラリ**（便利な追加機能のセット）のようなもの。

```
funpro-2026.sty  ← 未来大専用の便利コマンド集
main.tex         ← あなたが書く本文
latexmkrc        ← コンパイルの設定ファイル
```

<div class="point-box">

`funpro-2026.sty` が提供する便利コマンドを使えば
カッコ付け・文責表示・図表参照などが **一瞬** で書けます。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">チーム共有 & 基本</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>共有方法</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>スタイルファイル</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>セクション構造</span>
    </div>
  </div>
</div>

<div class="main-content">

### LaTeX の基本構造 — セクション

報告書の見出し階層は以下のコマンドで作ります：

```latex
\chapter{第1章のタイトル}      % 章
\section{1.1 節のタイトル}     % 節
\subsection{さらに細かい項目}  % 小節
\paragraph{段落見出し}         % 段落
```

<div class="info-box">

`\paragraph` は未来大テンプレートで **改行なし・1文字空き** に
自動調整されます。普段通り使うだけで OK。

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">04</div>

## funpro 便利コマンド集

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">便利コマンド集</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>文責コマンド</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>カッコ・引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>書籍引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>相互参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### `\bunseki` — 文責（担当者名）を表示

章や節の末尾に、執筆担当者を **右寄せ** で表示するコマンド。

```latex
\bunseki{未来 太郎}
```

**出力 →** 右端に `（文責: 未来 太郎）` と表示

<div class="info-box">

担当分担が明確になるので、グループ報告書では
**各セクションの末尾** に必ず入れましょう。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">便利コマンド集</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>文責コマンド</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>カッコ・引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>書籍引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>相互参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### カッコ・引用符の簡略コマンド

閉じ忘れ防止＆入力を楽にするショートカット：

```latex
% === 英語用 ===
\qu{apple}        % → 'apple'  （シングル）
\qq{The Orange}   % → "The Orange"（ダブル）

% === 日本語用 ===
\yo{テスト}       % → 「テスト」（かぎかっこ）
\yy{書籍名}       % → 『書籍名』（二重かぎ）
\pp{補足}         % → （補足）  （丸かっこ）
```

<div class="point-box">

全角カッコの開き・閉じミスが なくなります。
**積極的に使いましょう！**

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">便利コマンド集</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>文責コマンド</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>カッコ・引用</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>書籍引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>相互参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### `\wasyo` `\yousyo` — 書籍タイトルの引用

文中で書籍名を紹介するとき、自動で適切な表記にします：

```latex
% 和書 → 『...』で囲まれる
\wasyo{LaTeX美文書作成入門}

% 洋書 → 斜体（イタリック）になる
\yousyo{How to write LaTeX}
```

<div class="info-box">

和書は『二重かぎかっこ』、洋書は *斜体* が
学術文書の慣例です。コマンドひとつで自動処理！

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">便利コマンド集</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>文責コマンド</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>カッコ・引用</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>書籍引用</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>相互参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### ラベル＆参照 — 番号の自動管理

図や章の番号を **手打ちせず自動管理** するコマンド群：

```latex
% ラベルを貼る        →  本文で呼び出す
\chaplab{intro}       →  \chapref{intro}  % 第○章
\seclab{method}       →  \secref{method}   % ○節
\figlab{diagram}      →  \figref{diagram}  % 図○
\tablab{result}       →  \tabref{result}   % 表○
\equlab{formula}      →  \equref{formula}  % 式(○)
```

<div class="point-box">

図が増減しても **番号が自動で振り直されます**。
手作業でのズレ修正が不要に！

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">05</div>

## 相互参照の実例

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">相互参照の実例</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>図の挿入</span>
    </div>
    <div class="sidebar-item">
      <span class="sidebar-icon">✓</span>
      <span>本文での参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### 実例：図を挿入してラベルを付ける

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=8cm]{assets/system.png}
  \caption{システム構成図}
  \figlab{sys-diagram}
\end{figure}
```

<div class="info-box">

`[htbp]` は図の配置ルール（here / top / bottom / page）。
`\centering` で中央寄せ、`\caption` でキャプション。

</div>

</div>

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">相互参照の実例</div>
  <div class="sidebar-items">
    <div class="sidebar-item">
      <span class="sidebar-icon active">✓</span>
      <span>図の挿入</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>本文での参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### 実例：本文から図を参照する

```latex
本システムの全体像は、
\figref{sys-diagram} に示す通りである。
```

**出力 →** 「本システムの全体像は、**図 1** に示す通りである。」

<div class="point-box">

`\figlab` でラベルを貼り、`\figref` で呼び出す。
**たったこれだけで番号が自動管理されます！**

</div>

</div>

---

<!-- _class: chapter -->

<div class="chapter-number">06</div>

## まとめ

---

<!-- _class: content -->

<div class="sidebar">
  <div class="sidebar-title">まとめ</div>
  <div class="sidebar-items">
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>セットアップ</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>設定変更</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>便利コマンド</span>
    </div>
    <div class="sidebar-item active">
      <span class="sidebar-icon active">✓</span>
      <span>相互参照</span>
    </div>
  </div>
</div>

<div class="main-content">

### やることチェックリスト

1. **Prism にサインイン**（prism.openai.com）
2. **テンプレート ZIP をインポート**
3. **`latexmkrc` を修正** — `$pdflatex` に書き換え
4. **`main.tex` に `pxchfon` を追加**
5. **コンパイル** → PDF 表示を確認
6. **チームメンバーと共有**

<div class="point-box">

困ったら `構文解説.md` と `手順書.md` を参照！
便利コマンドで **効率よく** 報告書を仕上げましょう 💪

</div>

</div>

---

<!-- _class: closing -->

# さあ、報告書を書こう！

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

/* ---------- Self-Introduction Slide ---------- */
.profile-header {
  display: flex !important;
  justify-content: space-between !important;
  align-items: center !important;
  margin-bottom: 24px !important;
  border-bottom: 1px solid #E0E3EF !important;
  padding-bottom: 12px !important;
}
.profile-title-group {
  display: flex !important;
  flex-direction: column !important;
  gap: 4px !important;
}
.profile-name {
  font-size: 36px !important;
  margin: 0 !important;
  color: #0D1B5E !important;
  font-weight: 900 !important;
}
.profile-x {
  font-size: 16px !important;
  color: #3D40C4 !important;
  font-weight: 700 !important;
}
.profile-avatar {
  width: 64px !important;
  height: 64px !important;
  border-radius: 50% !important;
  background: linear-gradient(135deg, #3D40C4, #0D1B5E) !important;
  color: white !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  font-size: 24px !important;
  font-weight: 900 !important;
  box-shadow: 0 4px 12px rgba(61, 64, 196, 0.3) !important;
  flex-shrink: 0 !important;
}
.profile-grid {
  display: grid !important;
  grid-template-columns: 1fr 1fr !important;
  gap: 24px !important;
  margin-bottom: 16px !important;
}
.profile-section-title {
  font-size: 18px !important;
  color: #0D1B5E !important;
  border-bottom: 2px solid #3D40C4 !important;
  padding-bottom: 4px !important;
  margin-bottom: 12px !important;
  font-weight: 700 !important;
  margin-top: 0 !important;
}
.profile-list {
  list-style-type: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.profile-list li {
  margin-bottom: 8px !important;
  font-size: 15px !important;
  display: flex !important;
  align-items: center !important;
  gap: 8px !important;
  line-height: 1.5 !important;
}
.profile-list li::before {
  content: none !important;
}
.profile-hobby {
  margin-top: 16px !important;
}
.profile-hobby-text {
  margin: 0 !important;
  font-size: 15px !important;
  line-height: 1.6 !important;
}

/* ---------- Default pagination style ---------- */
section::after {
  font-size: 16px;
  color: #A0A8C0;
  font-weight: 500;
}
</style>
