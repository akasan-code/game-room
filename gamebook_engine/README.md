# ゲームブックエンジン（試作版）

## ファイル
- `index.html` : ゲームエンジン本体
- `story.json` : サンプルシナリオ
- `images/` : 挿絵置き場

## 起動方法
`index.html` と `story.json` を同じフォルダに置き、GitHub PagesなどのWebサーバーで開いてください。
`fetch()` を使っているため、HTMLファイルを直接ダブルクリックして開く方法では動作しないブラウザがあります。

## シーンの基本構造
```json
{
  "scene06": {
    "page": "06",
    "title": "次の場面",
    "text": ["本文の一段落目", "本文の二段落目"],
    "next": "scene07"
  }
}
```

## 選択肢
```json
{
  "choices": [
    { "text": "左へ進む", "next": "scene07" },
    { "text": "右へ進む", "next": "scene08" }
  ]
}
```

## ダイス判定
```json
{
  "action": {
    "type": "dice",
    "dice": 1,
    "sides": 6,
    "success": { "condition": ">= 4", "next": "scene09", "label": "成功" },
    "failure": { "next": "scene10", "label": "失敗" }
  }
}
```
