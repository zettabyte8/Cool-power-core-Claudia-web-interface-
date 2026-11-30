# 🚀 GitHubからOpenClaudiaを実行する方法（初心者向けガイド）

**OpenClaudia Web Studio** を使うのに、プログラミングの知識やアプリのインストール、ターミナル操作は**一切不要**です。お使いのブラウザ（Chrome、Edge、Safari、Firefox）でそのまま動作します。

---

## 方法1：ブラウザで直接開く（ダウンロード不要）

リポジトリで **GitHub Pages** が有効になっている場合、リンクを開くだけですぐに使えます：

1. 以下のポータルURLを開きます：
   **`https://zettabyte8.github.io/Cool-power-core-Claudia-web-interface-/`**
2. **`OpenClaudia Power Core v3`**（またはお好みのAIプロバイダー版）をクリックします。
3. 画面上部のバーに無料のAPIキーを貼り付ければ（手順は下記参照）、すぐに利用開始できます。

---

## 方法2：パソコンにダウンロードして実行する

手元のPCやMacにファイルを保存して使いたい場合の手順です：

### ステップ1：GitHubからZIPをダウンロード
1. リポジトリのページを開きます：
   `https://github.com/zettabyte8/Cool-power-core-Claudia-web-interface-`
2. ファイル一覧の右上にある緑色の **`<> Code`** ボタンをクリックします。
3. メニュー一番下の **`Download ZIP`** をクリックします。

### ステップ2：ZIPファイルを解凍（展開）する
* **Windows:** ダウンロードしたファイル（`Cool-power-core-Claudia-web-interface--main.zip`）を右クリックし、**「すべて展開...」** -> **「展開」** をクリックします。
* **Mac:** `.zip` ファイルをダブルクリックすると自動的にフォルダが解凍されます。

### ステップ3：ブラウザで開く
1. 解凍されたフォルダを開きます。
2. **`index.html`**（全エディションのランチャー）または **`openclaudia-power-core-v3.html`**（フル機能スタジオ）をダブルクリックします。
3. ブラウザで即座に画面が開きます。

---

## 🔑 無料APIキーの取得方法（クレジットカード不要）

AIに文章を生成させるには、画面上部の **API Key** 欄に無料キーを入力します：

1. **Google Gemini（無料枠あり）：**
   * [Google AI Studio](https://aistudio.google.com/) にアクセスし、Googleアカウントでログインします。
   * **Get API key** -> **Create API key** をクリックしてキーをコピーします。
   * OpenClaudia側で **Google Gemini** を選び、キーを貼り付けます。
2. **OpenRouter（無料モデル利用可能）：**
   * [OpenRouter](https://openrouter.ai/) で無料アカウントを作成します。
   * **Keys** -> **Create Key** からキーを作成してコピーします。
   * OpenClaudia側で **OpenRouter** を選び、キーを貼り付けます。

> **プライバシーについて：** 入力したAPIキーはお使いのブラウザ内（`localStorage`）のみに保存され、外部サーバーに送信されることはありません。
