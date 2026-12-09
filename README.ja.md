最終更新：2026-12-09

# 邱敬幃 (Pardn Chiu)

> **Show code, not just words — コードこそが私の自己紹介です。**<br>
> 台湾 · インフラストラクチャエンジニアリング<br>
> iOS からキャリアを始め、Web のフロントエンドとバックエンドに精通し、現在はインフラストラクチャに注力しています。
>
> これまでにリリースしたものはすべて公開済みで、公開リポジトリはすべて自由にお使いいただけます。 <br>
> ただし本当の価値はノウハウにあり、それは次に作るもののために取っておきます。

---

<a href="https://agenvoy.com/"><img src="https://avatars.githubusercontent.com/u/260084267?s=200&v=4" alt="Agenvoy ロゴ" align="left" width=96 height=96></a>

## [Agenvoy](https://agenvoy.com/)

**単一の Go バイナリで提供され、あなた自身のマシン上で daemon として 24 時間稼働するプライベート AI agent です。**<br>
タスクを一文で伝えるだけで、Agenvoy が手順を計画し、ツールを呼び出し、結果を届けます。合うツールがなければ新しく書き、サンドボックスでテストし、再利用のために保存します。

<br clear="left"/>

- **ツールを自ら構築** — キー不要の公開 API を見つけるか新しいツールを書き、同じサンドボックス化されたツールライブラリを Claude Code、Codex、あらゆる MCP agent と共有します
- **ローカルファースト設計** — session、メモリ、スケジュールはディスク上の SQLite に保存され、認証情報は OS の keychain に残り、コマンドは `sandbox-exec` / `bwrap` の下で実行され、ネットワークはデフォルトで無効です
- **一文で自動化** — 自然言語で作成した cron スケジュールがあなたのマシン上で実行され、結果を Telegram や Discord に送信します。受信ポートを開く必要はありません
- **あらゆるモデル** — 15 の LLM プロバイダーに加えてローカルの Ollama / LM Studio に対応し、タスクに応じたルーティング、MCP（stdio/HTTP）、画像生成、STT、TTS を備えています
- **見えて、制御できる** — ストリーミング TUI と Web ダッシュボード、機密パスへの確認ゲート、ウェイクワード対応のハンズフリー音声モードを備えています

---

## AI

- **[go-llm-router](https://go-llm-router.pardn.io)** — 15 の LLM プロバイダーを統一する Go インターフェースです。`provider@model` 文字列から任意のモデルを解決し、Claude、Gemini、OpenAI の推論レベルを 6 段階に正規化し、各ベンダーのトークンとキャッシュの使用量を 1 つの形式にまとめます。Agenvoy から切り出されたもので、現在の Agenvoy は完全にこの上で動作しています。
- **[ToriiDB](https://toriidb.pardn.io)** — ベクトル検索を内蔵した組み込み型の Go JSON キーバリューストアです。データディレクトリを最初に開いたプロセスが共有の unix-socket daemon となり、書き込みは追記ログに fsync され、アトミックなスナップショットで圧縮されます。16 のデータベースで 17 の Redis スタイルのコマンドが動作します。

## インフラストラクチャ

- **[HakoRun](https://hakorun.pardn.io)** — Docker や Kubernetes を使わないセルフホスト型 FaaS です。Python、JS、TS の関数をアップロードすれば HTTP 経由で呼び出せます。各実行は Bubblewrap で隔離され（すべての namespace を分離、ネットワークなし、capabilities を削除）、systemd slice でリソースが制限され、タイムスタンプで固定されたバージョンとともに SSE でストリーミングされます。
- **[QemuRun-pve](https://qemurun-pve.pardn.io)** — 1 回の API 呼び出しで、公式クラウドイメージから SSH 接続可能な Proxmox VE 上の VM を作成します。並行する VMID/IP の割り当てを処理し、クラスター全体で共通の CPU ベースラインを検出して VM の移行可能性を保ち、SSH 経由で各ノードに `qm` を振り分けます。すべてのプロビジョニング段階は SSE でストリーミングされます。

## ライブラリ

- **[go-queue](https://go-queue.pardn.io)** — 1 つの min-heap 上に 5 段階の優先度を持つタスクキューです。飢餓防止の昇格、専用のリトライ層、panic の隔離、期限付きのグレースフルシャットダウンを備えています。
- [![Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go) **[go-scheduler](https://go-scheduler.pardn.io)** — タスクの依存チェーン（失敗時に停止またはスキップ）、タスクごとのタイムアウト、実行中のタスク追加と削除に対応する min-heap イベントループを備えた cron スケジューラーです。
- [![Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go) **[go-jwt](https://go-jwt.pardn.io)** — Redis の JTI ホワイトリストによる即時失効、デバイスフィンガープリントのバインド、インスタンス間でも安全なロック保護付きの refresh ローテーションを備えた ES256 JWT です。

## フロントエンド

- [![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/nanomd)](https://www.jsdelivr.com/package/npm/@pardnchiu/nanomd) **[NanoMD](https://nanomd.pardn.io)** — レンダラーに依存しない JSON AST を出力する、シングルパスの TypeScript Markdown パーサーです。4 MB のドキュメントを約 90 ms でレンダリングし（marked より 1.1–1.3 倍高速）、Mermaid / KaTeX / Chart.js のオンデマンド描画とサニタイズ済みの HTML 出力に対応しています。
- [![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/quickui)](https://www.jsdelivr.com/package/npm/@pardnchiu/quickui) **[QuickUI](https://quickui.pardn.io)** — ビルド不要で、script タグ 1 つから動作する依存ゼロのバニラ JavaScript UI フレームワークです。データ、ループ、条件分岐、イベントを HTML テンプレートに直接バインドし、バッチ化された Proxy リアクティビティが影響を受けたバインディングブロックだけを次の animation frame で再計算します。i18n のロケールは実行時に切り替えられます。

## プロダクト

- **[JOBALL](https://joball.tw)** — 台湾のフリーランス専門家マーケットプレイス · **ピーク時ユーザー 1 万人 / 月間 34 万ビュー**

---

<details>

<summary><strong>その他</strong></summary>

**Go / AI Agent**

- [go-browser](https://go-browser.pardn.io)
- [go-bot](https://go-bot.pardn.io)
- [KuraDB](https://kuradb.pardn.io)
- （アーカイブ）[cim-prototype](https://github.com/pardnio/cim-prototype)

**Go / インフラ**

- [PodRun](https://podrun.pardn.io)
- （アーカイブ）[go-image-server](https://go-image-server.pardn.io)

**Go / ツールキット**

- （アーカイブ）[go-ip-sentry](https://go-ip-sentry.pardn.io)
- （アーカイブ）[go-redis-fallback](https://go-redis-fallback.pardn.io)
- （アーカイブ）[go-web-monitor](https://go-web-monitor.pardn.io)
- （アーカイブ）[go-rss-reader](https://go-rss-reader.pardn.io)
- （アーカイブ）[go-rest-client](https://go-rest-client.pardn.io)
- （アーカイブ）[go-logger](https://github.com/pardnio/go-logger)

**リリース済みアプリ**

- [C2hat（Chrome）](https://chromewebstore.google.com/detail/c2hat-cross-domain-chat/chngimmfgmkpninihhljpidnieocmhdn)
- [NanoMD（VS Code）](https://marketplace.visualstudio.com/items?itemName=pardnchiu.nanomd)
- [NanoMD（Chrome）](https://chromewebstore.google.com/detail/nanomd/pdklinlfmpobpakengplkhbbneaamijd)
- （提供終了）[NanoMD（macOS）](https://apps.apple.com/us/app/nanomd-markdown-%E7%B7%A8%E8%BC%AF%E5%99%A8/id6740427920)
- （提供終了）[Ninlog（macOS）](https://apps.apple.com/tw/app/ninlog-%E9%8D%B5%E7%9B%A4%E6%BB%91%E9%BC%A0%E8%BF%BD%E8%B9%A4/id6741706238)
- （提供終了）[JOBALL（iOS）](https://apps.apple.com/us/app/joball-接洽/id1272878907)

**フロントエンド**

- [NanoJSON](https://nanojson.pardn.io)
- （アーカイブ）[FlexPlyr](https://flexplyr.pardn.io)
- （アーカイブ）[RenderJS](https://renderjs.pardn.io)
- （アーカイブ）[pdf2image](https://pdf2image.pardn.io)
- （アーカイブ）[demo-web](https://demo-web.pardn.io)
- （アーカイブ）[WebUI](https://pardnio.github.io/WebUI/)
- （アーカイブ）[AdminUI](https://pardnio.github.io/AdminUI/)
- （アーカイブ）[DeskUI](https://pardnio.github.io/DeskUI/)
- （アーカイブ）[css-pokemon-quest](https://pardnio.github.io/css-pokemon-quest/)
- （アーカイブ）[SkilliconsPicker](https://pardnio.github.io/SkilliconsPicker/)
- （アーカイブ）[web-admin-20220917](https://pardnio.github.io/web-admin-20220917/)

**Node.js**

- （アーカイブ）[node-image-server](https://node-image-server.pardn.io)
- （アーカイブ）[node-jwt-auth](https://node-jwt-auth.pardn.io)
- （アーカイブ）[node-mysql-pool](https://node-mysql-pool.pardn.io)

**PHP**

- （アーカイブ）[php-async](https://github.com/pardnio/php-async)
- （アーカイブ）[php-mysql-cli](https://github.com/pardnio/php-mysql-cli)
- （アーカイブ）[php-redis-cli](https://github.com/pardnio/php-redis-cli)
- （アーカイブ）[php-cache-fallback](https://github.com/pardnio/php-cache-fallback)
- （アーカイブ）[php-session-fallback](https://github.com/pardnio/php-session-fallback)
- （アーカイブ）[php-mailer](https://github.com/pardnio/php-mailer)

**iOS**

- （アーカイブ）[ExSwift](https://github.com/pardnio/ExSwift)
- （アーカイブ）[demo-swiftui](https://github.com/pardnio/demo-swiftui)
- （アーカイブ）[demo-swift-firebase-messaging](https://github.com/pardnio/demo-swift-firebase-messaging)
- （アーカイブ）[demo-swift-moneybook](https://github.com/pardnio/demo-swift-moneybook)

**Infra / Shell**

- （アーカイブ）[pdpve](https://github.com/pardnio/pdpve)

</details>
