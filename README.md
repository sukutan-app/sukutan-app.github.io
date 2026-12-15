# スクたん Biz のリンク用サイト（GitHub Pages）

ライセンスのリンクを `https://ユーザー名.github.io/biz/license#code=SK1.…` の形にするためのファイル。

- アプリが入っていれば、リンクを押すとそのままアプリが開いてライセンスが読み込まれる
- 入っていなければ `biz/license/index.html` が開き、«App Store で入れる → アプリで開く» を案内する
- コードは `#` のうしろにあるので、GitHub のサーバーには送られない（«データの収集なし» のまま）

| ファイル | 役目 |
|---|---|
| `.well-known/apple-app-site-association` | «このサイトのリンクは スクたん Biz で開いてよい» と iPhone に伝える |
| `.nojekyll` | GitHub Pages が `.well-known` を消さないようにする（中身は空でよい） |
| `biz/license/index.html` | アプリが無いときの案内ページ |
| `index.html` | TikTok などのプロフィールに貼るリンクページ（App Store・公式サイト） |
| `icon.png` / `apple-touch-icon.png` | リンクページのアイコン |

## はじめの設定（1 回だけ）

1. **GitHub のアカウントを作る**（github.com → Sign up）。ユーザー名がそのまま URL になる（例：`itosiba` → `itosiba.github.io`）
2. **リポジトリを作る**：右上の «＋» → «New repository»
   - Repository name：`ユーザー名.github.io`（ユーザー名と完全に同じにする）
   - Public を選ぶ（無料の Pages は公開リポジトリだけ）
3. **このフォルダの中身を全部アップロードする**：«Add file» → «Upload files» に、このフォルダの中身をドラッグ
   - Finder では `.well-known` と `.nojekyll` が隠れている。`⌘ + Shift + .` で表示してから一緒にドラッグする
4. **Pages をオンにする**：リポジトリの «Settings» → «Pages» → Source を «Deploy from a branch»、Branch を `main` ／ `/ (root)` にして Save
5. 数分後、`https://ユーザー名.github.io/.well-known/apple-app-site-association` を開いて、中身の文字が出れば成功

## ユーザー名が決まったら書き換える所（3 か所＋案内ページ）

| 場所 | 書き換え |
|---|---|
| `Sukutan/SukutanLicense.swift` の `webHosts` | `["ユーザー名.github.io"]` |
| `SukutanEnterprise/SukutanEnterprise.entitlements` | Associated Domains に `applinks:ユーザー名.github.io` を足す |
| `tools/license/sukutan-license.swift` の `defaultWebHost` | `"ユーザー名.github.io"` |
| `biz/license/index.html` の `APP_STORE_URL` | App Store Connect の «App 情報» の Apple ID を使った URL |

★`webHosts` と Associated Domains は «足すだけ»★ 独自ドメインに移るときも、古いホストは残して新しいホストを足す。
配ったリンクや印刷した QR は古いホストのままなので、GitHub Pages も消さずに残しておく。
