# 草原アニマル

## 画像

次の画像を `image/` に置いてください。透過 PNG が扱いやすいです。

- `1cat.png`
- `2chicken.png`
- `3dog.png`
- `4penguin.png`
- `5tiger.png`
- `6hourse.png`（指定どおりの綴り）
- `7dear.png`（指定どおりの綴り）

草原画像は `image/grass.jpg` に置いてください。SVG ファイルを `index.html` と同じ階層ではなく、`image/` フォルダの中に入れます。

## iPhone での表示

`index.html` を HTTPS で公開して iPhone の Safari で開き、横向きにして「カメラを開始」を押してください。カメラ利用には Safari の許可が必要です。人物の背景切り抜き用モデルは初回にインターネットから読み込みます。

## Unity WebSocket 接続

ブラウザーは人物マスクから計算した値を約 0.1 秒ごとに JSON で送信します。Netlifyで開く場合は、`unityWs` パラメーターにUnity PCへ中継する `wss://` アドレスを指定してください。Unityから受信確認が返ると、ブラウザーの開発者コンソールに送信成功ログが出ます。

```json
{
  "type": "personMetrics",
  "personAreaPx": 123456,
  "personPercent": 12.34,
  "progress": 0.63,
  "meterPercent": 63.0,
  "animalIndex": 4,
  "animal": "とら",
  "gyroAvailable": true,
  "gyroX": 12.3,
  "gyroY": -4.5,
  "gyroZ": 1.2,
  "gyroDeltaSeconds": 0.1
}
```

NetlifyはHTTPSなので、スマートフォンのブラウザーから通常の `ws://` には接続できません。UnityサーバーのTLS設定を変えずに試すには、Unityを起動したPCでCloudflare Tunnelを起動して、HTTPS/WSSをローカルの `ws://localhost:7777` へ中継します。`cloudflared` をインストールしてから、PCのターミナルで次を実行してください。

```sh
brew install cloudflared
cloudflared tunnel --url http://localhost:7777
```

表示された `https://<ランダム名>.trycloudflare.com` のホスト名を使い、スマートフォンでは次の形式で開きます。トンネルを終了するときはPCのターミナルで `Ctrl+C` を押してください。

```text
https://lucky-basbousa-b89226.netlify.app/?unityWs=wss%3A%2F%2F<ランダム名>.trycloudflare.com
```

CloudflareのQuick Tunnel URLは起動のたびに変わります。トンネル稼働中はURLを知る人がUnityのWebSocketポートに接続できるため、使用後は必ず停止してください。
