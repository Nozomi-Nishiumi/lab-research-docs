# 西海研　公開資料集

環境構築・演習・個別研究タスクの資料のうち、公開してよいものをまとめた静的サイトです。非公開の資料は別の限定公開サイト（西海研　非公開ノート）で管理しています。

## 公開サイト

**▶ https://nozomi-nishiumi.github.io/lab-research-docs/**

GitHub Pages で公開中（`main` ブランチのルートから配信、`index.html` が入口）。

## 収録ファイル

| ファイル | 区分 | 内容 |
|---|---|---|
| `index.html` | — | 入口ページ。「環境構築(SETUP/HOWTO)」「演習(PRACTICE)」「個別研究タスク(TASK)」で一覧(別紙は載せない) |
| `setup-vscode-ai.html` | SETUP | VS Code 導入・AI連携、Python / C++ の言語環境 |
| `rstudio-setup.html` | SETUP | RStudio 導入・AI連携 |
| `rstudio-visualization-sample.html` | 別紙 | 可視化サンプルコード(RStudio ページからのみ辿る) |
| `setup-iot-sensing-class.html` | SETUP | IoT・画像計測：開発環境の構築手順(Mac / Windows、OpenCV 5) |
| `setup-iot-sensing-class-mac.html` | SETUP | IoT・画像計測：開発環境の構築手順（Mac） |
| `setup-iot-sensing-class-win-ucrt64.html` | SETUP | IoT・画像計測：開発環境の構築手順（Windows・UCRT64 版） |
| `setup-iot-sensing-class-win.html` | SETUP | IoT・画像計測：開発環境の構築手順（Windows・MINGW64 の旧版） |
| `setup-opencv-camera.html` | SETUP | OpenCV だけでカメラキャプチャ(最小構成) |
| `setup-opencv-opengl.html` ほか `-cpp` / `-python` | SETUP | OpenCV + OpenGL 高速カメラ描画 |
| `setup-sparkle-opengl.html` | SETUP | キラキラエフェクト OpenGL組み込み手順書 |
| `setup-unity-viverse-login.html` | SETUP | Unity に VIVERSE ログイン認証を組み込む |
| `setup-website-claude-code.html` | HOWTO | Web サイト開発の実施要領(Claude Code + GitHub Pages) |
| `rstudio-exam-practice.html` | PRACTICE | 災害対応シナリオで学ぶ R 可視化演習 |
| `code/` `data/` `img/` `widgets/` | — | 各ページが参照するコード・データ・画像・埋め込み図 |
| `sample-visualizations.R` | — | RStudio用サンプルコード(任意。ローカルで使用) |

個別研究タスクは現在、公開している資料がありません(index には「準備中」の枠のみ)。

## GitHub Pages で公開する

### 方法1：ブラウザだけで（コマンド不要）

1. GitHub で新しいリポジトリを作成（例 `research-guide`、Public）。
2. リポジトリの「Add file」→「Upload files」で、サイトのファイル一式をアップロードしてコミット。
3. リポジトリの **Settings → Pages** を開く。
4. **Build and deployment → Source** を「Deploy from a branch」、**Branch** を `main` / `/ (root)` に設定して Save。
5. 数十秒〜数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます（`index.html` が入口）。

### 方法2：git コマンドで

```bash
# ローカルの作業フォルダにサイトのファイル一式を置いた状態で
git init
git add .
git commit -m "Add research dev guide site"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

push 後、上記「方法1」の手順3〜4で Pages を有効化します。

## 補足

- 公開URLは `https://<ユーザー名>.github.io/<リポジトリ名>/`。ユーザーサイト（`<ユーザー名>.github.io` という名前のリポジトリ）にすると、URLは `https://<ユーザー名>.github.io/` になります。
- 非公開にしたい場合は、Private リポジトリ + GitHub Pages（有料プランのアクセス制御）や、社内ホスティング、Netlify/Cloudflare Pages なども選べます。
