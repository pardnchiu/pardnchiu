마지막 업데이트: 2026-12-09

# Pardn Chiu (邱敬幃)

> **Show code, not just words — 코드가 곧 저의 자기소개입니다.**<br>
> 대만 · 인프라 엔지니어링<br>
> iOS로 시작해 웹 프런트엔드와 백엔드에 능숙하며, 현재는 인프라에 집중하고 있습니다.
>
> 지금까지 릴리스한 것은 모두 공개되어 있으며, 모든 공개 저장소는 자유롭게 사용할 수 있습니다. <br>
> 하지만 진짜 가치는 노하우에 있으며, 그것은 다음에 만들 것을 위해 간직합니다.

---

<a href="https://agenvoy.com/"><img src="https://avatars.githubusercontent.com/u/260084267?s=200&v=4" alt="Agenvoy 로고" align="left" width=96 height=96></a>

## [Agenvoy](https://agenvoy.com/)

**단일 Go 바이너리로 제공되며, 사용자의 컴퓨터에서 daemon으로 24시간 실행되는 프라이빗 AI agent입니다.**<br>
작업을 한 문장으로 설명하면 Agenvoy가 단계를 계획하고, 도구를 호출하고, 결과를 전달합니다. 맞는 도구가 없으면 새로 작성하고, 샌드박스에서 테스트한 뒤, 재사용할 수 있도록 보관합니다.

<br clear="left"/>

- **도구를 스스로 구축** — 키가 필요 없는 공개 API를 찾거나 새 도구를 작성하고, 샌드박스화된 동일한 도구 라이브러리를 Claude Code, Codex 및 모든 MCP agent와 공유합니다
- **로컬 우선 설계** — session, 메모리, 일정은 디스크의 SQLite에 저장되고, 자격 증명은 OS keychain에 남으며, 명령은 `sandbox-exec` / `bwrap`에서 실행되고 네트워크는 기본적으로 꺼져 있습니다
- **한 문장으로 자동화** — 자연어로 만든 cron 일정이 사용자의 컴퓨터에서 실행되어 결과를 Telegram 또는 Discord로 전송하며, 인바운드 포트를 열 필요가 없습니다
- **모든 모델** — 15개 LLM 제공업체와 로컬 Ollama / LM Studio를 지원하며, 작업 기반 라우팅, MCP(stdio/HTTP), 이미지 생성, STT, TTS를 제공합니다
- **보이고, 제어할 수 있음** — 스트리밍 TUI와 Web 대시보드, 민감한 경로에 대한 확인 게이트, 웨이크 워드를 지원하는 핸즈프리 음성 모드를 제공합니다

---

## AI

- **[go-llm-router](https://go-llm-router.pardn.io)** — 15개 LLM 제공업체를 위한 통합 Go 인터페이스입니다. `provider@model` 문자열로 모든 모델을 확인하고, Claude, Gemini, OpenAI의 추론 수준을 6단계로 정규화하며, 각 공급업체의 토큰 및 캐시 사용량을 하나의 형식으로 통합합니다. Agenvoy에서 분리되었으며, 현재 Agenvoy는 전적으로 이 위에서 동작합니다.
- **[ToriiDB](https://toriidb.pardn.io)** — 벡터 검색을 내장한 임베디드 Go JSON 키-값 저장소입니다. 데이터 디렉터리를 처음 연 프로세스가 공유 unix-socket daemon이 되고, 쓰기는 추가 전용 로그에 fsync되며 원자적 스냅샷으로 압축되고, 16개 데이터베이스에서 17개의 Redis 스타일 명령이 동작합니다.

## 인프라

- **[HakoRun](https://hakorun.pardn.io)** — Docker나 Kubernetes 없이 사용하는 셀프 호스팅 FaaS입니다. Python, JS 또는 TS 함수를 업로드하면 HTTP로 호출할 수 있습니다. 각 실행은 Bubblewrap에 격리되고(모든 namespace 분리, 네트워크 없음, capabilities 제거), systemd slice로 자원이 제한되며, 타임스탬프로 고정된 버전과 함께 SSE로 스트리밍됩니다.
- **[QemuRun-pve](https://qemurun-pve.pardn.io)** — API 호출 한 번으로 공식 클라우드 이미지에서 SSH 접속이 가능한 Proxmox VE VM을 만듭니다. 동시 VMID/IP 할당을 처리하고, 클러스터 전체의 공통 CPU 기준선을 감지해 VM의 마이그레이션 가능성을 유지하며, SSH를 통해 노드 간에 `qm`을 분배합니다. 모든 프로비저닝 단계는 SSE로 스트리밍됩니다.

## 라이브러리

- **[go-queue](https://go-queue.pardn.io)** — 하나의 min-heap에서 5단계 우선순위를 처리하는 작업 큐입니다. 기아 방지 승격, 전용 재시도 계층, panic 격리, 기한이 있는 graceful shutdown을 제공합니다.
- [![Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go) **[go-scheduler](https://go-scheduler.pardn.io)** — 작업 의존성 체인(실패 시 중지 또는 건너뛰기), 작업별 타임아웃, 실행 중 작업 추가와 제거를 지원하는 min-heap 이벤트 루프를 갖춘 cron 스케줄러입니다.
- [![Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go) **[go-jwt](https://go-jwt.pardn.io)** — Redis JTI 화이트리스트를 통한 즉시 폐기, 기기 지문 바인딩, 인스턴스 간에도 안전한 잠금 보호 refresh 회전을 제공하는 ES256 JWT입니다.

## 프런트엔드

- [![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/nanomd)](https://www.jsdelivr.com/package/npm/@pardnchiu/nanomd) **[NanoMD](https://nanomd.pardn.io)** — 렌더러에 독립적인 JSON AST를 출력하는 싱글 패스 TypeScript Markdown 파서입니다. 4 MB 문서를 약 90 ms에 렌더링하며(marked보다 1.1–1.3배 빠름), Mermaid / KaTeX / Chart.js 온디맨드 렌더링과 정제된 HTML 출력을 지원합니다.
- [![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/quickui)](https://www.jsdelivr.com/package/npm/@pardnchiu/quickui) **[QuickUI](https://quickui.pardn.io)** — 빌드 단계 없이 script 태그 하나로 실행되는 의존성 없는 바닐라 JavaScript UI 프레임워크입니다. 데이터, 반복문, 조건문, 이벤트를 HTML 템플릿에 직접 바인딩하고, 배치 처리된 Proxy 반응성이 영향을 받은 바인딩 블록만 다음 animation frame에서 다시 계산하며, i18n 로캘은 런타임에 전환됩니다.

## 제품

- **[JOBALL](https://joball.tw)** — 대만의 프리랜서 전문가 마켓플레이스 · **최대 사용자 1만 명 / 월간 조회수 34만 회**

---

<details>

<summary><strong>더 보기</strong></summary>

**Go / AI Agent**

- [go-browser](https://go-browser.pardn.io)
- [go-bot](https://go-bot.pardn.io)
- [KuraDB](https://kuradb.pardn.io)
- (보관됨) [cim-prototype](https://github.com/pardnio/cim-prototype)

**Go / 인프라**

- [PodRun](https://podrun.pardn.io)
- (보관됨) [go-image-server](https://go-image-server.pardn.io)

**Go / 툴킷**

- (보관됨) [go-ip-sentry](https://go-ip-sentry.pardn.io)
- (보관됨) [go-redis-fallback](https://go-redis-fallback.pardn.io)
- (보관됨) [go-web-monitor](https://go-web-monitor.pardn.io)
- (보관됨) [go-rss-reader](https://go-rss-reader.pardn.io)
- (보관됨) [go-rest-client](https://go-rest-client.pardn.io)
- (보관됨) [go-logger](https://github.com/pardnio/go-logger)

**출시된 앱**

- [C2hat (Chrome)](https://chromewebstore.google.com/detail/c2hat-cross-domain-chat/chngimmfgmkpninihhljpidnieocmhdn)
- [NanoMD (VS Code)](https://marketplace.visualstudio.com/items?itemName=pardnchiu.nanomd)
- [NanoMD (Chrome)](https://chromewebstore.google.com/detail/nanomd/pdklinlfmpobpakengplkhbbneaamijd)
- (서비스 종료) [NanoMD (macOS)](https://apps.apple.com/us/app/nanomd-markdown-%E7%B7%A8%E8%BC%AF%E5%99%A8/id6740427920)
- (서비스 종료) [Ninlog (macOS)](https://apps.apple.com/tw/app/ninlog-%E9%8D%B5%E7%9B%A4%E6%BB%91%E9%BC%A0%E8%BF%BD%E8%B9%A4/id6741706238)
- (서비스 종료) [JOBALL (iOS)](https://apps.apple.com/us/app/joball-接洽/id1272878907)

**프런트엔드**

- [NanoJSON](https://nanojson.pardn.io)
- (보관됨) [FlexPlyr](https://flexplyr.pardn.io)
- (보관됨) [RenderJS](https://renderjs.pardn.io)
- (보관됨) [pdf2image](https://pdf2image.pardn.io)
- (보관됨) [demo-web](https://demo-web.pardn.io)
- (보관됨) [WebUI](https://pardnio.github.io/WebUI/)
- (보관됨) [AdminUI](https://pardnio.github.io/AdminUI/)
- (보관됨) [DeskUI](https://pardnio.github.io/DeskUI/)
- (보관됨) [css-pokemon-quest](https://pardnio.github.io/css-pokemon-quest/)
- (보관됨) [SkilliconsPicker](https://pardnio.github.io/SkilliconsPicker/)
- (보관됨) [web-admin-20220917](https://pardnio.github.io/web-admin-20220917/)

**Node.js**

- (보관됨) [node-image-server](https://node-image-server.pardn.io)
- (보관됨) [node-jwt-auth](https://node-jwt-auth.pardn.io)
- (보관됨) [node-mysql-pool](https://node-mysql-pool.pardn.io)

**PHP**

- (보관됨) [php-async](https://github.com/pardnio/php-async)
- (보관됨) [php-mysql-cli](https://github.com/pardnio/php-mysql-cli)
- (보관됨) [php-redis-cli](https://github.com/pardnio/php-redis-cli)
- (보관됨) [php-cache-fallback](https://github.com/pardnio/php-cache-fallback)
- (보관됨) [php-session-fallback](https://github.com/pardnio/php-session-fallback)
- (보관됨) [php-mailer](https://github.com/pardnio/php-mailer)

**iOS**

- (보관됨) [ExSwift](https://github.com/pardnio/ExSwift)
- (보관됨) [demo-swiftui](https://github.com/pardnio/demo-swiftui)
- (보관됨) [demo-swift-firebase-messaging](https://github.com/pardnio/demo-swift-firebase-messaging)
- (보관됨) [demo-swift-moneybook](https://github.com/pardnio/demo-swift-moneybook)

**Infra / Shell**

- (보관됨) [pdpve](https://github.com/pardnio/pdpve)

</details>
