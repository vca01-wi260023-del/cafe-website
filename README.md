# ひだまりカフェ

静的なカフェ紹介サイトです。GitHub Pages では `docs` フォルダを公開元として使用します。

## GitHub Pages で公開する方法

1. 変更を GitHub の `main` ブランチへ push します。
2. リポジトリの **Settings** → **Pages** を開きます。
3. **Build and deployment** の Source で **Deploy from a branch** を選びます。
4. Branch を **main**、Folder を **/docs** に設定して保存します。

公開用の入口は `docs/index.html` です。ページ間のリンク、CSS、JavaScript はすべて `docs` 内で完結しているため、そのまま公開できます。

## 構成

```text
docs/
├── index.html      # ホーム
├── menu.html       # メニュー
├── access.html     # アクセス・予約
├── contact.html    # お問い合わせ
├── style.css       # 共通スタイル
├── script.js       # メニュー・フォーム動作
└── .nojekyll       # GitHub Pages の静的配信指定
```
