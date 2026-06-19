# kotobasns

**Quippy** — 言葉のSNSプロトタイプ。

## デモ

- **本番:** https://kotobasns.vercel.app
- **GitHub:** https://github.com/yushininaba4sj-wq/kotobasns
- ローカル: `quippy.html` をブラウザで開く

```bash
open quippy.html
# または
npm run dev
# → http://localhost:3000 （/quippy.html にリダイレクト）
```

## コンセプト

| 時間帯 | 体験 |
|--------|------|
| **昼** | ラフなお題1つ + タイムライン |
| **夜** | 深いお題2つ（通知で届く） |
| **つぶやき** | 12時間だけ見えるラフな一言（振り返りには残る） |
| **カプセル** | 自分が思ったことを封じる |
| **振り返り** | 過去の言葉アーカイブ |

夜モードは 18:00〜6:00 に自動切替。

状態は `localStorage`（`quippy_v4`）。

## デプロイ

### GitHub

```bash
git push -u origin main
```

### Vercel

```bash
npx vercel --prod
```

`public/quippy.html` を `/` から表示するよう Next.js のリダイレクトを設定済み。
