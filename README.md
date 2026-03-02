# COCO 字幕生成サービス

動画・音声ファイルから自動で字幕を生成するサービス

## 橋成

- **Frontend**: Vercel (Next.js)
- **Backend**: Win3 (ABLENET VPS) + Tailscale

## 環境変数

| 変数名 | 説明 |
|--------|------|
| `AI_API_URL` | Win3のTailscale IP (例: http://100.64.1.42:8000) |
| `AI_API_KEY` | API認証キー |

## デプロイ

```bash
# 環境変数設定
vercel env add AI_API_URL production
vercel env add AI_API_KEY production

# デプロイ
vercel --prod
```

## Win3側のAPI

`/subtitle` エンドポイントが必要です。

```python
@app.post("/subtitle")
async def generate_subtitle(file: UploadFile):
    # Whisperで文字起こし
    # タイムスタンプ付きで返却
    return {
        "subtitles": [
            {"start": 0.0, "end": 2.5, "text": "こんにちは"},
            ...
        ]
    }
```
