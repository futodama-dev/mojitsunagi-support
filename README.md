# mojitsunagi-support

「もじつなぎ」のサポートサイト(プライバシーポリシー・利用規約・お問い合わせ先)です。GitHub Pagesで公開するための、静的HTMLのみのサイトです(JavaScriptなし、外部サービスなし)。

## ファイル構成

```text
mojitsunagi-support/
├─ index.html         トップページ
├─ privacy/
│  └─ index.html      プライバシーポリシー
├─ terms/
│  └─ index.html      利用規約
├─ style.css           共通スタイル
└─ README.md           このファイル
```

## 公開手順(初心者向け)

ここでは、コマンド操作を使わない、GitHubのWeb画面だけで完結する方法を説明します。

### 1. GitHubで新しいリポジトリを作成する

1. GitHub(https://github.com)にログインします。
2. 右上の「+」→「New repository」をクリックします。
3. 「Repository name」に `mojitsunagi-support` と入力します。
4. 公開設定は **Public** を選びます(GitHub Pagesで無料公開するにはPublicである必要があります)。
5. 「Add a README file」などのチェックボックスは**入れないまま**で構いません(このフォルダに既にREADME.mdがあるため)。
6. 「Create repository」をクリックします。

### 2. ファイルをアップロードする

1. 作成されたリポジトリの画面で、「Add file」→「Upload files」をクリックします。
2. このフォルダ(`mojitsunagi-support`)の中身、
   - `index.html`
   - `style.css`
   - `README.md`
   - `privacy`フォルダ(中の`index.html`ごと)
   - `terms`フォルダ(中の`index.html`ごと)

   を、フォルダ構造ごとドラッグ&ドロップします(ブラウザの「Upload files」画面は、フォルダごとドラッグするとその中の構造を保ったままアップロードできます)。
3. 画面下部の「Commit changes」をクリックします。

### 3. GitHub Pagesを有効にする

1. リポジトリ画面上部の「Settings」タブを開きます。
2. 左側メニューから「Pages」を選びます。
3. 「Build and deployment」の「Source」で「Deploy from a branch」を選びます。
4. 「Branch」で `main` を選び、フォルダは `/(root)` のままにします。
5. 「Save」をクリックします。
6. 数分待つと、ページ上部に公開URLが表示されます。

## 公開後のURL

GitHubのユーザー名を `GITHUB_USERNAME` とした場合(実際のユーザー名に置き換えてください)、以下のURLで公開されます。

- トップページ: `https://GITHUB_USERNAME.github.io/mojitsunagi-support/`
- プライバシーポリシー: `https://GITHUB_USERNAME.github.io/mojitsunagi-support/privacy/`
- 利用規約: `https://GITHUB_USERNAME.github.io/mojitsunagi-support/terms/`

## 公開後の確認方法

- **PC**: 上記URLをブラウザで開き、3ページとも文字化けなく表示されること、リンク(トップ⇄プライバシーポリシー⇄利用規約、Googleの公式ページへのリンク)が正しく動くことを確認してください。
- **iPhone**: SafariやChromeで同じURLを開き、横スクロールが発生しないこと、文字が読みやすいサイズで表示されることを確認してください。

## 内容を修正したいとき

`privacy/index.html`・`terms/index.html`の文章、または`index.html`のお問い合わせ先を直接編集し、GitHubへ再度アップロード(上書き)すれば反映されます。
