# あおさ / Aosa

GitHub Pagesのルートから配信する静的サイトです。ビルドと依存パッケージのインストールは不要です。

## ローカル表示

このフォルダで `python3 -m http.server 8765 --bind 127.0.0.1` を実行し、<http://127.0.0.1:8765/> を開きます。各ページ右上のリンクから同じページの言語を切り替えられます。

| 内容 | 日本語 | 英語 |
| --- | --- | --- |
| 開発者トップ | `/` | `/en/` |
| アプリ紹介 | `/nankaumareta/` | `/en/nankaumareta/` |
| プライバシー | `/nankaumareta/privacy/` | `/en/nankaumareta/privacy/` |
| サポート | `/nankaumareta/support/` | `/en/nankaumareta/support/` |

`assets/site.css` は共通スタイル、`assets/something-hatched.png` はアプリアイコンです。`.nojekyll` をリポジトリのルートに置きます。

## 公開の準備

1. サイト内容の確認後、GitHubの `aosa-apps` アカウントで認証し、そのアカウントの **Settings → Emails** でGitHub発行の正確な匿名化メールアドレスを確認します。既存アカウントの認証情報は使いません。
2. `aosa-apps/aosa-apps.github.io` の既存履歴がある場合は、指定アカウントでそのリポジトリを取得した別の作業ディレクトリに、サイトのファイルをコピーします。既存ファイルと公開差分を確認します。Gitのグローバル設定は変更しません。
3. 公開用の作業ディレクトリで `git config --local user.name "Aosa"` と `git config --local user.email "確認済みのGitHub匿名化メールアドレス"` を設定します。コミット前に、実際の作者・コミッターがどちらも意図した匿名化アドレスになることを確認します。
4. 公開承認後にコミットし、`main` にpushします。Pagesの公開元は `main` の `/(root)` です。HTTPSで日英の各ページが開けることを確認します。
5. App StoreのサポートURLを `https://aosa-apps.github.io/nankaumareta/support/`、プライバシーポリシーURLを `https://aosa-apps.github.io/nankaumareta/privacy/` に設定します。英語メタデータには対応する `/en/` のURLを使用できます。アプリ内の分かりやすい場所にもプライバシーポリシーへのリンクが必要です。

### app-ads.txt

AdMob管理画面の正式な指定文字列を取得した後、ルートに `app-ads.txt` を作成します。公開後は <https://aosa-apps.github.io/app-ads.txt> が平文で取得できることと、AdMobの確認状態を確認します。App StoreのデベロッパーサイトにはこのホストのURLを登録します。[AdMob公式手順](https://support.google.com/admob/answer/9363762)

### プライバシーの公開前確認

- 公開用アーカイブとAdMob設定を照合し、広告を有効にするか、対象年齢・配信地域、子どもの利用時の広告の扱い、同意メッセージ、実際のSDKデータ利用・共有とATTの要否を確定します。
- アーカイブのプライバシーレポート、App Storeのプライバシー申告と年齢レーティングを確認します。Googleの開示ガイドとSDKのマニフェストは申告の判断材料です。
- 問い合わせメールの保存・削除方針、権利請求への対応方法、必要な地域別の記載、制定日・更新日を、公開時の運用に合わせて確認します。

## アプリ追加

新しいアプリ用のディレクトリを日本語ルートと `en/` の下に作り、それぞれに紹介・プライバシー・サポートの `index.html` を置きます。既存ページのヘッダー・フッターと共通CSSを再利用し、言語リンクと canonical URLを新しいページに合わせます。トップページの日英それぞれのアプリ一覧にカードを追加します。
