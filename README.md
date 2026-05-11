# Instagram 発信チェックリスト

ハンドメイド販売のためのInstagram発信習慣を、ブラウザ上でチェックできるシンプルなWebアプリです。

## 特徴

- 24項目を5カテゴリーに分けてチェック
- 達成度バーで進捗を可視化
- チェック状態はブラウザのlocalStorageに自動保存
- 全項目クリアでお祝い演出
- スマートフォン対応

## デプロイ方法（GitHub Pages）

1. GitHubで新しいリポジトリを作成（例: `instagram-checklist`）
2. このフォルダ内の `index.html` と `README.md` をリポジトリにアップロード
3. リポジトリの `Settings` → `Pages` を開く
4. `Source` で `Deploy from a branch` を選択
5. `Branch` を `main` / `/ (root)` に設定して `Save`
6. 数十秒〜数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

## ファイル構成

```
.
├── index.html   # アプリ本体（HTML / CSS / JS が1ファイルにまとまっています）
└── README.md    # このファイル
```

## ライセンス

個人利用を想定しています。
