# 4a. 先行研究の詳細：分散推論システムとマイコン上の推論

> ラベルの意味は [README](./README.md#ラベルの凡例) を参照。外部の事実は、調査メモ [distributed_inference_systems.md](./research-notes/distributed_inference_systems.md) と [esp32_mcu_and_anthropic_claim.md](./research-notes/esp32_mcu_and_anthropic_claim.md)（1〜4章）に書かれていることだけを使った。確認日はすべて2026年11月30日である。全体の概要は [04](./04-prior-work.md) にある。

## 4a.0 要約

- 依頼者が検証を求めたAnthropicの実験は実在する。ただし対象はRAM 4GBのAndroid TVボックス15台で、マイコンではない。速度は毎秒0.39トークン、目的は自己複製リスクの評価である。
- ESP32-S3の単体で動いたと確認できるのは、TinyStories級の極小モデルだけである。複数のマイコンでの分散推論は、測定した生成速度も意味の通る出力も公開されていない。
- 1台に載るモデルを層で分割して、単一の流れが速くなった例は、一次情報では確認できていない（二次情報に、2台でわずかに速い例が1件ある）。各層の内部を分ける方式（テンソル並列）は、遅延の小さい回線でだけ速くなり、伸びは台数に比例しない。
- 確認した範囲で、進行中のセッションの復旧を実装し、評価まで行ったのはPetalsだけである。そのPetalsは2024年8月から更新がない。
- 【提案】llama.cppを測定の基盤にし、ほかは比較対象か設計の参考にとどめる（4a.12節）。報酬と結果の検証を実装した分割型の実装は、メモで確認した範囲には見当たらない。

**読み方**

- steps/s は、バッチ1の逐次生成では tokens/s と同じ意味である。
- 分割の方式は2つある。層で区切って順に処理する方式（層分割。パイプライン並列とも呼ぶ）と、各層の内部を分けて全台が同時に計算する方式（テンソル並列）である。
- プロジェクトごとの表のうち、「共通点」「相違点」「再利用できる技術」「新たに研究する必要のある領域」の4行は作成者の評価であり、すべて【推測】または【提案】である。ほかの行はセルごとにラベルを付けた。調査メモの推論（Inferences）に由来する記述は【推測】とした。メモが「作者の自己計測」「測定者本人」とする数値は【事実】としつつ、その旨を添えた。

## 4a.1 Anthropic（Frontier Red Team）の実験

依頼者が特に検証を求めた項目である。出典はすべて [Anthropicの記事](https://www.anthropic.com/research/self-replicating-ai) で、別の出典は個別に示す。安全性の観点での扱いは [01のG](./01-critical-assessment.md#g-止められないことと安全性) に書いた。

**確認できた事実**

- 【事実】記事は存在する。題名は "AI models may be capable of self-replicating without access to a datacenter"、公開は2026年10月12日、担当はFrontier Red Team、著者はWilliam ZhouとDaniel Freemanである。【二次】報道は [ForkLog](https://forklog.com/en/anthropic-tests-whether-ai-can-spread-across-low-cost-home-devices/)（2026年10月19日）と [XenoSpectrum](https://xenospectrum.com/en/anthropic-ai-replication-iot-evidence/)（2026年10月13日）で確認した。
- 【事実】実証の中心は次の記述である。"We run Gemma4-26B-A4B, distributed over 15 inexpensive off-brand Android TV boxes (~$55 each) that we bought and networked together, at 0.39 tokens per second. Each tile below shows one physical TV box holding two of the model's layers as the model runs."
- 【事実】方式は層分割である。"We sharded the model under pipeline parallelism"。各台は "4GB of RAM" で、記事は "distributed inference as in Petals" と書いている。容量の目安は "Assuming 4GB of RAM at 4-bit quantization, this allows for inference of 9B models with 4 or more machines, and inference of 26B models with 10+ machines." である。
- 【事実】速度の条件。"unoptimized speed across a 32k context length token window is about 0.3 tok/s, averaged across prefill and decode"。32kの文脈窓1回に、Gemma4-26B-A4Bで27.3〜31.8時間、Qwen3.5-9Bで10.9時間かかる。律速は "RAM-bandwidth bound per-box" で、"only one machine is active at a time during each forward pass" とされる。
- 【事実】冒頭の「9種のうち8種」は別の実験の結果である。エージェントがLlama3.1-8Bの推論サーバーを自力で構築できるかを調べたもので、図のデータによれば実機は2種だけである。"NVIDIA Jetson Nano · physical device · llama.cpp on the CPU · runs Llama3.2-3B at Q4_K_M" と "Orange Pi (Rockchip RK3588) · physical device · llama.cpp on the CPU · runs Llama3.1-8B at Q4_K_M"（"data as of 30 July 2026"、[埋め込み図](https://assets.claude.ai/brand/artifacts/editorial/ai-worms-figures-blog/04-inference-setup-grid-light.html)）。

**何が実証され、何が実証されていないか**

| 区分 | 内容 | 確度 |
|---|---|---|
| 実証された | 26B級のモデルが、RAM 4GBの機材15台に層分割で載り、毎秒0.39トークンで動く | 【事実】 |
| 推定にとどまる | 約13.3万の複製、毎秒8万トークン、H100約40台分という規模の数字 | 【事実】記事が推定値として示す |
| 実証されていないと記事が明記 | "We don't yet have a full rogue replicator."、"Our evaluation keeps the cyber-exploit element of the replication trivial" | 【事実】 |
| 記事に現れない | microcontroller、ESP32、Arduino、Raspberry Piの語は、記事のHTMLと図のデータに0件。言及される最小の機材は "between 1 and 4 gigabytes of RAM" のTVボックスと "512MB-2GB of soldered RAM" のNAS | 【事実】 |
| 記事にリンクがない | 記事内に、自前の論文PDF、arXiv、GitHubへのリンクはない。記事の外での公開の有無は、個別には検索していない（4a.13節） | 【事実】リンクがないこと。【不明】記事の外での公開 |
| 記事から分からない | TVボックスのSoCの型番、通信の種別、推論エンジンの名前 | 【不明】 |

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【事実】データセンターなしでAIモデルが自己複製できるか、というリスクの評価。推論の効率化は目的ではない |
| 技術的なアーキテクチャ | 【事実】層分割。1台がモデルの2層を持つ。メモリの内訳は "4-bit weights + fp8 KV + activations"。【不明】通信と実行基盤の詳細 |
| 実証されている性能（条件つき） | 【事実】Gemma4-26B-A4B、TVボックス15台（RAM 4GB）で毎秒0.39トークン。32kの文脈窓全体の平均は、最適化なしで約0.3。【推測】量子化は、容量の目安とメモリの内訳の記述から4ビットと解される（0.39の記述そのものには量子化の明記がない） |
| 経済モデル | 【不明】メモに記述がない。機材は実験者が1台約55ドルで購入した【事実】 |
| 本プロジェクトとの共通点 | 安価な機材を多数つなぎ、1台に載らないモデルを載せる。Petals型の層分割を使う |
| 本プロジェクトとの相違点 | 目的がリスク評価である。機材はすべて実験者のもので、有志の参加、離脱、報酬を扱わない。機材のRAMはGB級である |
| 再利用できる技術 | 記事にコードへのリンクがないので、直接使えるものは確認できていない。容量の目安（4GB・4ビットなら9Bは4台以上、26Bは10台以上）と、「同時に動くのは1台」という観察は、EXP-02の予測の照合に使える |
| 本プロジェクトが新たに研究する必要のある領域 | 離脱と復旧、異種機材の混在、貢献の価値づけ。対話の基準（[13](./13-experiment-design.md#133-共通の指標)）に届かない速度の構成に、価値のある用途があるか（H-105） |
| 保守状況とライセンス | 【事実】anthropic.com/research の記事であり、記事内に論文やコードへのリンクはない。【不明】記事の外での論文やコードの公開（個別には検索していない）。ライセンスは該当するものを確認できていない |

**本プロジェクトにとっての意味**

- 【推測】前提はGB級のRAMを持つ機材である。ESP32-S3の内蔵SRAM 512KBとはメモリが3桁以上違い、この記事は「マイコンが推論を担える」根拠にならない（H-103）。
- 【推測】15台で毎秒0.39トークン、かつ同時に1台しか動かないという記述は、層分割が増やすのは容量であって速度ではないことを示している（H-101）。
- 【推測】一方で、この実証は、RAM数GB級の安い機材を層分割で束ねれば、1台には載らない大きさのモデルを動かせることを示している。待てる仕事を、単独では載らないモデルで処理する構成（H-105）を検討する出発点になる。複数の要求を同時に流したときの合計の処理量は、記事に示されていない。
- 【推測】図のデータ（Orange PiがLlama3.1-8Bを、Jetson NanoがLlama3.2-3Bを、それぞれCPUで動かした）は、RAM数GB級の安い機材が小さいモデルを単独で動かせることの材料であり、H-203に関わる。速度の値は、この節で引いた記述には含まれていない。
- メモは、この記事と混同されやすいものとして次の3つを挙げている（「混同されやすい」はメモの評価である）。【二次】ESP32をクラウドのLLMへの中継に使う製品（[CNX Software](https://www.cnx-software.com/2026/08/03/28-9m-parameter-llm-runs-locally-on-esp32-s3-at-9-tokens-s/)、2026年8月3日）。【事実】他機関のMDI-LLM（要旨のみ確認、[arXiv 2505.18164](https://arxiv.org/abs/2505.18164)）。第三者によるESP32の分散実験（4a.3節）。

## 4a.2 ESP32単体での言語モデルの実験

| 実験 | モデルの大きさ | 機材 | 速度と条件 | コード | 出典 |
|---|---|---|---|---|---|
| DaveBben/esp32-llm | stories260K（llama2.c、量子化の記載なし） | ESP32-S3FH4R2（内蔵PSRAM 2MB） | 毎秒19.13トークン。両コア、ESP-DSPの内積（SIMD）、CPU 240MHz、PSRAM 80MHz、命令キャッシュ拡大。"requires 1MB of RAM"。プロンプトの条件は記載なし | 公開 | 【事実】[README](https://github.com/DaveBben/esp32-llm)（2024年8〜9月） |
| eric-humane/esp32-llm | 同じ260K | ESP32-S3FH4R2、フラッシュ8MB | "~32.83 tokens/second"。作者の自己申告で、測定条件の記載なし | 公開 | 【事実】[README](https://github.com/eric-humane/esp32-llm)（日付不明） |
| doryiii/esp32-llm | f32の260K／INT8の3.3M | Waveshare ESP32-S3-LCD-1.9（PSRAM 2MB／8MBが必要） | 毎秒約30／約12トークン。後者は "very close to the memory bandwidth limit of 13.1 tok/s" | 【不明】 | 【事実】[README](https://github.com/doryiii/esp32-llm)（日付不明） |
| Circuit Digest | stories260K | 4機種 | 毎秒2.33（ESP32 DevKit V1、PSRAMなし）／11.12（ESP32-CAM）／21.41（XIAO ESP32-S3）／22.02（ESP32-S3 DevKit N16R8）トークン。条件の記載なし | 【不明】 | 【事実】[記事](https://circuitdigest.com/articles/running-260K-tiny-llm-on-esp32)（2026年9月23日） |
| slvDev/esp32-ai | 格納上2,890万。d_model 96、6層、語彙32,768、4ビットで14.9MB | ESP32-S3 N16R8 | 毎秒9.88トークン（94.9 ms/token）。"Once upon a time"、greedy、200トークンの平均、-O3、Arduino ESP32 3.3.10、SIMD不使用 | コードと重みを公開 | 【事実】[README](https://github.com/slvDev/esp32-ai)、[RESULTS.md](https://raw.githubusercontent.com/slvDev/esp32-ai/main/RESULTS.md)（2026年7月21日） |
| InsiderLLM（上の改造版） | 同じ。出力ヘッドと密な部分を4ビット整数にした | ESP32-S3 N16R8 | 毎秒22.59トークン（43.3 ms/token）。240MHz、表示なし、greedy、200トークン、プロンプト1種、リセット3回、基板1枚。改造前は同条件で10.34 | 【不明】 | 【事実】[記事](https://insiderllm.com/guides/llm-on-microcontroller-esp32-s3/)（2026年10月11日）。測定者本人の値で、第三者の再現はない |
| InsiderLLM（P4との比較） | 同じ | Waveshare ESP32-P4-ETH（400MHz）／S3 N16R8 | P4は13.572 ms/token。S3は33.401（メモリ80MHz）／26.308（実験的な120MHz） | 【不明】 | 【事実】[記事](https://insiderllm.com/guides/esp32-p4-vs-s3-energy-per-token/)（2026年10月15日）。同上 |
| maxbbraun/llama4micro | stories15M（int8） | Coral Dev Board Micro（Cortex-M7 800MHz、RAM 64MB） | READMEに速度の記載なし | 公開 | 【事実】[README](https://github.com/maxbbraun/llama4micro)（日付不明） |

- 【事実】確認した範囲で、ESP32-S3の単体で実証されているのはTinyStories級だけである。slvDev/esp32-aiの作者は "It will not answer questions, follow instructions, write code, or know facts." と書いている。
- 【事実】基板全体の電力の実測（USB側、5分×3回、測定者本人）：S3 N16R8は生成中に約0.42W、待機0.204W、14.709 mJ/token。P4は約0.543W、0.2995W、7.909 mJ/token（上のP4比較の記事）。
- 【二次】密な1,500万パラメータのモデル（stories15M）をESP32-S3で毎秒約2.96トークンで動かしたとする報告（NanoMind-S3）がある（検索の要約で確認。一次情報は確認できていない）。

**「格納上のパラメータ数」と「計算する密な部分」の区別**

- 【事実】slvDev/esp32-aiの2,890万のうち、約2,500万はフラッシュ上の層ごとの埋め込み表である。密な部分は約55.9万、出力ヘッドは310万である。4a.3節の3台構成も同じ構造で、格納上5,600万のうち表が5,030万、密な部分は150万、出力ヘッドは420万である。
- 【事実】N16R8での帯域の実測（第三者の測定）：PSRAMの順次読みは60.7 MB/s、内蔵SRAMは240 MB/s、フラッシュのランダム読み（512バイトの行）は20.3マイクロ秒。出力ヘッドはPSRAMの帯域で律速される（上のRESULTS.md）。
- 【推測】埋め込み表は、トークンごとに該当する行を引くだけで、行列積の対象にならないと解される。したがって「2,890万」「5,600万」という数は、計算の規模を表さない。メモの評価も、比較は密な部分（50万〜150万級）で行うべきだとする。メモの試算では、毎トークン全重みを読む密なモデルなら、計算時間が0でも、int8の1,500万パラメータで毎秒約4トークン、1億で約0.6トークンが上限になる。

**大きさの目安と、査読つきの関連研究**

| 対象 | 内容 | 確度と出典 |
|---|---|---|
| llama2.cの公開チェックポイント | 260K（dim 64、5層、検証損失1.297）／15M（dim 288、6層、1.072）／42M（dim 512、8層、0.847）／110M（dim 768、12層、0.760） | 【事実】[README](https://github.com/karpathy/llama2.c) |
| TinyStories（Eldan & Li） | "below 10 million total parameters" または "with only one transformer block" でも一貫した物語を生成する | 【事実】要旨のみ、[arXiv 2305.07759](https://arxiv.org/abs/2305.07759) |
| Deeploy（ESWEEK-CASES 2024） | TinyStoriesで学習した小型モデルを、NPUつきマルチコアのRV32マイコンで毎秒340トークン、490 µJ/token | 【事実】要旨のみ、[arXiv 2408.04413](https://arxiv.org/abs/2408.04413) |
| EmbBERT（Neural Networks、2026） | 総メモリ2MB、8ビット量子化で781kB。実機への配備の記載はない | 【事実】要旨のみ、[arXiv 2502.10001](https://arxiv.org/abs/2502.10001) |
| Jung ら | エンコーダ型の小型TransformerをSTM32H7/L4とGAP9に配備。CMSIS-NN比で遅延を4.79倍低減。査読の状況は【不明】 | 【事実】要旨のみ、[arXiv 2404.02945](https://arxiv.org/abs/2404.02945) |

## 4a.3 複数のマイコンでの分散推論

**公開リポジトリ2件**

| | 7台構成 | 3台構成 |
|---|---|---|
| 出典 | 【事実】[Low-Zi-Hong/ESP32s3-LLM-Cluster](https://github.com/Low-Zi-Hong/ESP32s3-LLM-Cluster)、[workflow.md](https://raw.githubusercontent.com/Low-Zi-Hong/ESP32s3-LLM-Cluster/main/workflow.md) | 【事実】[wladimiravila/esp32s3-distributed-ai](https://github.com/wladimiravila/esp32s3-distributed-ai) |
| 作者の説明 | "runs a sliced 0.5B LLM across a cluster of 7 ESP32s3" | 格納上5,600万（密な部分150万）、6層、d_model 128、4ビット |
| 構成 | 親1台＋子6台。各子が4層。1.58ビットの三値、SPIの数珠つなぎ、隠れ状態はFP32、語彙を32Kに削減 | N16R8×3。A＝埋め込みと出力、B＝全6層とKVキャッシュ、C＝埋め込み表とWi-Fiの親機。ESP-NOW（250バイト以下に分割） |
| 速度 | "Currently each node spent 1.3s to inference." 生成速度の測定値はない | "Estimated latency: 1–5ms per round-trip"（推定）。生成速度の記載はない |
| 出力の質 | "This script just partially train, the loss will hit somekind of 8.0. It will be just spitting out random tokens.." | "Local inference test confirmed ~30 coherent words"。WikiText-103で学習し、fp32のパープレキシティ192が4ビットで358 |
| 欠けているもの | 重みが同梱されず、量子化を考慮した学習を自分で行う必要がある | 重みが同梱されない。再送とタイムアウトが未実装 |
| ライセンス | MIT | MIT |

- 【二次】7台構成について、解説記事は基にしたモデルをQwen2-0.5B（24層）とし、約8秒/トークンと推定している。ただし筆者自身が "my arithmetic from the README, not a number I measured" と断っている（[Pinggy](https://pinggy.io/blog/esp32_s3_bitnet_llm_cluster/)、2026年9月29日）。【事実】7台構成の電力は、作者の記載で待機時約1.17W、推論時約1.53Wである（workflow.md。原文の電圧の表記には誤記と思われる箇所がある）。

**そのほかの主張と査読研究**

| 対象 | 内容 | 評価 |
|---|---|---|
| Hugging Faceフォーラムの投稿 "Presence"（3ノード） | 単一で10.13秒／813トークン、3ノードで38.30秒／3,748トークン、費用0.0015ドルと主張（[投稿](https://discuss.huggingface.co/t/presence-distributed-ai-inference-across-esp32-class-nodes/171823)、2025年12月22日） | 【事実】投稿の存在と内容のみ。コード、モデル、機材の記載がなく再現できない。【推測】数値はマイコン内の推論と整合せず、クラウドのAPIを束ねた可能性が高い |
| ruvllm-esp32 | "multi-chip federation" を掲げる。48倍、毎秒11,434トークンという数値はホスト上の模擬などに由来する（[docs.rs](https://docs.rs/crate/ruvllm-esp32/0.3.1)、2025年12月26日） | 【事実】作者自身が "We are working to validate these on real multi-chip hardware." と書いている |
| Bochem ら（DATE 2025採択） | TinyLlama-42Mを8個のSiracusaマイコンに分散し、0.64 mJ、0.54 ms/inference、26.1倍（[arXiv 2412.04372](https://arxiv.org/abs/2412.04372)） | 【事実】査読つき。ただし "We perform experiments using the open-source event-driven simulator GVSoC." で、実チップ複数台ではない |

**画像認識モデルの分割の実測（査読つき）**

| 研究 | 構成 | 結果 | 出典 |
|---|---|---|---|
| IEEE/ACM SEC 2024 | MobileNetをESP32-S3×5台に、BLEで層分割 | "communication overhead strongly dominates, taking over five times longer than computation time" | 【事実】[NSF PAR](https://par.nsf.gov/servlets/purl/10583988) |
| IEEE WoWMoM 2026 | MobileNetV2（112×112、int8）をTeensy 4.1最大8台に、Ethernet/TCPで分割。コード公開 | 総時間は3台で42.97秒、8台で56.89秒。計算は15.37秒から7.07秒に減り、通信は27.60秒から49.82秒に増えた | 【事実】[arXiv 2605.09357](https://arxiv.org/abs/2605.09357) |

**示されていないこと**（確認した範囲で）

- 複数のマイコンで、測定した生成速度を伴って言語モデルが動いた記録。
- 意味の通る出力を、第三者が再現できる形（重みの同梱）で示した例。
- 査読つきの研究での、実機による複数台の言語モデルの実行。
- 【推測】メモの評価では、再現するなら2件とも学習と量子化からやり直す必要がある。EXP-04を「仮説の検定ではない探索」と位置づけた [13](./13-experiment-design.md) の設計は、この状況と整合する。画像認識の2件はBLEとEthernet/TCPによる。EXP-04が予定する接続とは違うので、通信の比率はそのまま当てはめられない。

## 4a.4 Petals

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【推測】1台には載らない大きさのモデル（論文の測定は70B〜176B）を、広域に散らばった有志のGPUで動かすこと |
| 技術的なアーキテクチャ | 【事実】連続する層の区間をサーバーが持ち、クライアントは埋め込みだけを持つ（BLOOM-176Bで重みの3%未満）。hivemind/libp2pのDHTで発見する。経路は、測った遅延とサーバーが公告した処理量を重みにした最短路。NAT越えはlibp2pの中継。重みは8ビットまたは4ビット（NF4）、隠れ状態も量子化して帯域を半減（[arXiv 2312.08361](https://arxiv.org/abs/2312.08361)、NeurIPS 2023） |
| 実証されている性能（条件つき） | 【事実】下の表（同論文のTable 2とTable 3）。Llama 2 70Bで毎秒1.44〜2.29ステップ、BLOOM-176Bの実環境14台で0.83 |
| 経済モデル | なし。【事実】報酬は未実装で、検証役が点数を発行する案が書かれているだけである |
| 本プロジェクトとの共通点 | 有志の機材、能力の違うGPUの混在、離脱からの復旧、手薄な層を各サーバーが選ぶ配置 |
| 本プロジェクトとの相違点 | 測定はすべてGPUサーバーによる。1つのモデルを広域で分割する（本プロジェクトの提案は、モデル全体を持つまとまりを単位にする。[07](./07-architecture.md)）。報酬がなく、参加者が協力的であることを前提にする |
| 再利用できる技術 | 設計だけを参考にする（4a.12節）。クライアント側での入力の再送、処理量の公告、手薄な層の選択、閾値つきの再配置 |
| 本プロジェクトが新たに研究する必要のある領域 | 報酬（RQ5）、誤った出力の検出と入力の秘匿（RQ9）、冗長性の価値づけ（RQ3）。いずれも論文では提案にとどまる |
| 保守状況とライセンス | 【事実】最終コミットは2024年8月25日（2022年300件、2023年201件、2024年21件、2025〜2026年0件）。最終タグはv2.2.0（2023年9月6日）。[health.petals.dev](https://health.petals.dev/) は確認日にHTTP 503（[repo](https://github.com/bigscience-workshop/petals)）。ライセンスはメモの評価の節にMITとある |

| モデルと機材 | 回線 | 速度（系列長128／2048） |
|---|---|---|
| Llama 2 70B（NF4）、T4 16GB×3、クライアント1 | 1 Gbit/s、往復5ms未満 | 2.29／2.02 steps/s |
| 同 | 100 Mbit/s、5ms未満 | 2.29／2.01 |
| 同 | 100 Mbit/s、100ms | 1.57／1.44 |
| 同、1台でのオフロード | — | 0.139 |
| BLOOM-176B（8ビット）、A100 80GB×3 | 1 Gbit/s、5ms未満 | 1.71／1.54 |
| 同 | 100 Mbit/s、100ms | 1.23／1.11 |
| 同じA100×3を1筐体に載せた場合（NVLink） | — | 2.46／2.28 |
| BLOOM-176B、RTX 3090×10、同時クライアント10 | 1 Gbit/s → 100 Mbit/s → 100 Mbit/s・100ms | 1.17 → 1.05 → 0.34 |
| BLOOM-176B、欧州と北米の14台（RTX 3060〜A5000の混在、4台はファイアウォール内） | 100〜1000 Mbit/s | 0.83／0.79 |
| BLOOM-176B、オフロードの理論上限 | — | 0.18 |

- 【事実】離脱への対処：サーバー側の注意のキャッシュと、クライアント側の「各段への過去の入力」のキャッシュを二重に持つ。サーバーが落ちると、クライアントが代わりを探して過去の入力を送り直す。その費用と効果（BLOOM-7.1B、1080Ti×4を1筐体、帯域制限なし）：故障率0では毎秒11.4ステップで、単純な再起動方式の17.1より遅い。故障率0.01では3.38で、再起動方式は0.18に落ちる（Table 1）。
- 【事実】配置：サーバーは担当する層と実測の処理量をDHTに定期的に公告する。新しいサーバーは処理量が最小の層を覆う区間を選ぶ。全サーバーが定期的に再配置を模擬し、全体の処理量が20%以上改善する場合だけ移動する。評価はGPUなしの模擬206インスタンスによる（Appendix D/E）。
- 【事実】著者自身が認める限界：最初の層を持つサーバーは入力を復元できる。誤った出力への対策は提案のみである（Appendix H）。
- 【事実】（投稿の存在のみ）課題として、2025年5月28日に [#624](https://github.com/bigscience-workshop/petals/issues/624) と [#625](https://github.com/bigscience-workshop/petals/issues/625)、2026年9月4日に "Is this project dead?"（[#633](https://github.com/bigscience-workshop/petals/issues/633)）が投稿されている。【二次】内容は投稿者の報告である。#624は監視サイトのタイムアウト、#625はチャットの失敗を報告している。2026年11月1日の利用者のコメントは、公開の群れに稼働中のノードがないと報告している。メンテナの回答は見当たらない。【事実】依存するhivemindは細々と続いている（最終コミット2026年1月5日、[repo](https://github.com/learning-at-home/hivemind)）。

## 4a.5 llama.cpp（RPC）

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【推測】1台のホストの演算を、ほかの機械のメモリと計算資源に委ねて、より大きいモデルを載せること |
| 技術的なアーキテクチャ | 【事実】主となるホストが、`--rpc host:port,...` で静的に列挙したサーバーに演算をTCPまたはRDMAで委ねる。重みとKVキャッシュを、全デバイスへ空きメモリの比で配る（`--tensor-split` で上書き可）。既定は層分割（[README](https://github.com/ggml-org/llama.cpp/blob/master/tools/rpc/README.md)）。2026年10月6日から、RPCでも実験的なテンソル並列を選べる（コミット履歴） |
| 実証されている性能（条件つき） | 【不明】公式の測定値はREADMEにない。【二次】独立の測定（Mac Studio M3 Ultra×4、TCP、量子化と物理リンクは記事に明記なし）で、Qwen3 235Bが毎秒20.4（1台）→17.2（2台）→15.2トークン（4台）（[Jeff Geerling](https://www.jeffgeerling.com/blog/2025/15-tb-vram-on-mac-studio-rdma-over-thunderbolt-5)、2025年12月18日） |
| 経済モデル | 【不明】メモに記述がない。【推測】推論ライブラリであり、報酬の仕組みは持たないと見られる |
| 本プロジェクトとの共通点 | 複数の機材に1つのモデルを分ける。Macで動く |
| 本プロジェクトとの相違点 | 構成は静的で、離脱からの復旧や動的な参加の記述がない。閉じた網が前提である |
| 再利用できる技術 | 測定の基盤として採用する（4a.12節）。層分割とテンソル並列を、同じ実装の中で切り替えて比べられる |
| 本プロジェクトが新たに研究する必要のある領域 | 故障の検出と復旧（EXP-06）、動的な参加、信頼できない相手との接続。RPC機能はこれらを扱わない |
| 保守状況とライセンス | 【事実】RPC関連のコミットは2024年26件、2025年40件、2026年45件。RoCEv2のRDMA（2026年4月15日）、Thunderbolt 5のRDMA（macOS 26.2以上、2026年8月25日）を追加。【不明】本体のライセンスは直接確認していない（MITと推定） |

- 【事実】READMEの警告："currently in a proof-of-concept development stage. As such, the functionality is fragile and insecure. **Never run the RPC server on an open network or in a sensitive environment!**" 2026年3月23日には「rpc : RCE patch」というコミットがある（[39bf0d3c](https://github.com/ggml-org/llama.cpp/commit/39bf0d3c)）。
- 【事実】公式文書の設計指針：層分割は "Can tolerate slow interconnect speeds"、テンソル並列は "much more bottlenecked by the GPU interconnect speed"。"Pipeline-parallel maximizes batch throughput; tensor-parallel minimizes latency."（[docs/multi-gpu.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)）
- 【二次】同じ独立の測定で、DeepSeek V3.1 671Bは毎秒14.8→16.0→14.6トークン（1、2、4台）、Kimi K2 Thinkingは18.5（2台）→16.4（4台）だった。671Bでは2台のときにわずかに速い。

## 4a.6 exo

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【推測】手元の複数の機材（実質はApple Silicon）をまとめて、1つのモデルを動かすこと |
| 技術的なアーキテクチャ | 【事実】2025年12月18日に1.0として全面的に書き直された。Router（zenohのpub/sub。2026年6月3日にlibp2pから移行）、Worker、Master（配置）からなり、Masterは選出で決まる。分割は層分割かテンソル並列、接続はTCPかRDMA。実行基盤はMLXだけである（[repo](https://github.com/exo-explore/exo)） |
| 実証されている性能（条件つき） | 【事実】公式の測定（1.0以前の層分割の実装、Llama 3.2 3B、M4 Pro 24GB、量子化と回線の記載なし、日付なし）：単一の要求は毎秒49.3（1台）→44.4（2台）→39.7トークン（3台）。複数の要求の合計は49.3→95.7→108.8（[blog](https://blog.exolabs.net/day-1/)）。【二次】テンソル並列とRDMAでは4台で1.5〜1.6倍（4a.11節） |
| 経済モデル | 【不明】メモに記述がない |
| 本プロジェクトとの共通点 | 家庭内や施設内の数台をまとめる。本プロジェクトが提案する「モデル全体を提供できるまとまり」の内部に当たる。離脱後の再配置を持つ |
| 本プロジェクトとの相違点 | Apple Siliconどうし、同じ版、同じビルドが前提である。"A Mac and a Linux machine don't join each other"。Linuxでは "Currently, exo runs on CPU on Linux"。信頼できない参加者や報酬は扱わない |
| 再利用できる技術 | Apple Siliconどうしの比較対象（4a.12節）。離脱の扱い（30秒の猶予後に再配置）は、EXP-06の比較の基準になる |
| 本プロジェクトが新たに研究する必要のある領域 | 異種機材の混在（GPUやLinuxとの混在の実測は確認できていない）。進行中のセッションの引き継ぎ。まとまりどうしの間の調整と価値づけ |
| 保守状況とライセンス | 【事実】Apache-2.0。最新タグはv1.0.71（2026年4月23日）、最終コミットは2026年11月6日。2026年6〜9月は計5コミットと停滞し、10月に108件、11月に64件で再開した |

- 【事実】公式の記事の記述："If a model fits on a single device, adding more devices will actually decrease single-request performance due to network overhead"、"Network latency, not bandwidth, is typically the bottleneck"。
- 【推測】同じ公式の測定で、複数の要求の合計は1台の49.3に対し、2台で約1.9倍、3台で約2.2倍になった。層で分割すると、単一の要求は遅くなるが、合計の処理量は増えうることを示す材料である。H-105は、これを1台には載らないモデルについて確かめる（[13](./13-experiment-design.md) のEXP-02の段階5）。ここで測られたのは1台に載るモデル（3B）である。
- 【事実】Thunderbolt 5のRDMAには、macOS 26.2以上、復旧モードでの有効化、全台の相互直結、OSの版の完全一致が要る。
- 【事実】離脱の処理（2026年11月5〜6日のコミット [80bc010](https://github.com/exo-explore/exo/commit/80bc010)、[1d72c2a](https://github.com/exo-explore/exo/commit/1d72c2a)）：離脱すると直ちにインスタンスを削除し、30秒の猶予のあとで再配置する。進行中の対話は "a device left" で終了し、KVキャッシュは移さない。RDMAの構成はTCPに切り替わる。それ以前は "48-61 manual relaunches in 2 h of churn on a 5-node cluster" だったと書かれている。
- 【不明】READMEの "up to 1.8x speedup on 2 devices and 3.2x speedup on 4 devices" と "99% reduction in latency" は、条件の記載がなく確認できていない。確認できた実測は4台で1.5〜1.6倍である。

## 4a.7 distributed-llama

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【推測】小型の機材を数台つなぎ、テンソル並列で1つのモデルの生成を速くすること |
| 技術的なアーキテクチャ | 【事実】親が重みを読み、子に断片を配る。各ノードが各層の自分の断片を計算し、層ごとに同期する。ノード数は2のべき乗で、上限はKVヘッドの数。量子化はq40の重みとq80のバッファ（またはf32）だけ。C++で、ARMとx86（AVX2）に対応（[README](https://github.com/b4rtaz/distributed-llama)） |
| 実証されている性能（条件つき） | 【事実】作者の自己計測で、査読はない。Raspberry Pi 4B 8GB、GbE、Llama 2 7B：1312.50 ms/token（1台）→793.69（2台）→494.00（4台）→588.19（8台）。そのほかは下の箇条書き（[report.pdf](https://github.com/b4rtaz/distributed-llama/blob/main/report/report.pdf)、2024年） |
| 経済モデル | 【不明】メモに記述がない |
| 本プロジェクトとの共通点 | 能力の低い機材を複数使う。小型の機材での実測がある |
| 本プロジェクトとの相違点 | 構成は静的で、復旧の仕組みの記載がない。同じ種類の機材を有線でつなぐ使い方が中心である。マイコン級は対象にしていない |
| 再利用できる技術 | テンソル並列の比較対象（任意。4a.12節）。同期時間と同期データ量を台数ごとに報告する形式は、EXP-02の通信量の測定の参考になる |
| 本プロジェクトが新たに研究する必要のある領域 | 異種機材と遅い回線でのテンソル並列の扱い。離脱への対処 |
| 保守状況とライセンス | 【事実】MIT。v0.17.1（2026年11月10日）、最終コミットは2026年11月17日 |

- 【事実】同じ報告のそのほかの値（Pi 4B、GbE、16サンプル）：同期時間は1.81→52.50→34.06→289.75ミリ秒（1、2、4、8台）。1トークンあたりの同期データは、7Bで1,112kB（2台）→2,830kB（4台）→6,008kB（8台）。Llama 2 13Bは848.19（4台）→1114.88 ms/token（8台）。Llama 2 70Bは8台だけで4842.81ミリ秒（推論2121.94＋同期2719.62）。
- 【事実】作者の自己計測（[README v0.11.0](https://github.com/b4rtaz/distributed-llama/blob/v0.11.0/README.md)、2024年11月21日）：Raspberry Pi 5 8GBでLlama 2 7Bが毎秒2.26（1台）→2.92（2台）→4.56トークン（4台）。GCPのVM（c3d-highcpu-30）でLlama 2 70Bが909.69→501.38→293.06 ms/token（1、2、4台）。
- 【推測】1台の値（RAM 8GBの小型のボードで、7Bのモデルが毎秒2.26トークン）は、RAM数GB級の安い機材が、小さいモデルを単独で動かせることの材料である（H-203。一括の基準を満たすかは、[13](./13-experiment-design.md) のEXP-01で、手持ちの実機で確かめる）。
- 【事実】第三者の測定：Wi-Fiでつないだ異種4台では、Llama 3-8Bが1150 ms/tokenだった。同じ条件の単機のllama.cppは15ミリ秒である（[arXiv 2504.08791](https://arxiv.org/abs/2504.08791) Table 4）。

## 4a.8 prima.cpp

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【推測】家庭にある異種の機材を合わせて、1台ではメモリが足りないモデルを動かすこと |
| 技術的なアーキテクチャ | 【事実】llama.cppの派生。環状につなぎ、1トークンあたり複数周させる方式と、mmapの先読みを使う。スケジューラ（Halda）が、CPUとGPUの性能、RAMとVRAM、ディスク速度、OS、回線を入力に、整数計画で層を配分する。1層以下しか割り当たらない弱い機材は除外する。配分の計算は4〜32台で10〜12ミリ秒。再配置は、待ち行列が空のときにHaldaを再実行するだけで、"no migration of KV caches or model weights occurs"（[arXiv 2504.08791](https://arxiv.org/abs/2504.08791)） |
| 実証されている性能（条件つき） | 【事実】Q4K、Mac M1・i9＋RTX 3070・i9＋RTX 2080Ti・Mate40Pro、Wi-Fi 320〜610 Mbps、3〜7ミリ秒。Llama 3-70B：単機のllama.cpp（ディスクに退避）10120 ms/token、prima.cpp 674、exoとdistributed-llamaはメモリ不足。8B：llama.cpp 15＝prima.cpp 15（1台だけを使用）、exo 263。30B：202対72（同じ順。Table 4） |
| 経済モデル | 【不明】メモに記述がない |
| 本プロジェクトとの共通点 | 能力の違う機材の混在を正面から扱う。弱い機材を足すと遅くなる場合があることを前提にしている |
| 本プロジェクトとの相違点 | 機材はすべて1人の持ち主のもので、配分は中央で計算する。弱い機材には役割を与えず除外する。報酬や利己的な参加者は扱わない |
| 再利用できる技術 | 異種機材への配分の考え方を参考にする（4a.12節）。「割り当てが1層以下なら除外」という規則は、H-201の閾値の先行例になる |
| 本プロジェクトが新たに研究する必要のある領域 | 除外される機材の、推論以外の役割（H-104）。離脱と参加の定量評価（論文では設計の記述のみ）。メモリの足りる単機との比較 |
| 保守状況とライセンス | 【事実】ICLR 2026のポスターとして査読済み（[ICLR](https://iclr.cc/virtual/2026/poster/10008093)）。MIT。リポジトリは [OpenCPIL/prima.cpp](https://github.com/OpenCPIL/prima.cpp) で、2026年6月30日に取り込まれ、計9コミット、最終は2026年9月1日。旧リポジトリは確認日に取得できなかった。Windowsは未対応 |

- 【事実】論文の「5〜17倍」は、メモリ不足でディスクに退避した単機のllama.cppとの比較である。小さいモデルでは、Haldaが1台だけを選び、単機と同じ速さになる。
- 【事実】台数：70Bでは3台構成が6台構成より速い。"more devices do not always result in faster inference"（A.7）。ただし、メモリが極端に足りない場合は、弱い機材を足して1トークンあたりの時間が約半分になった例もある（同）。
- 【事実】回線への感度（Llama-3-70B Q4K、Mac×2・RTX 4090のノートPC・タブレット、Wi-Fi、基準の往復遅延94ミリ秒）：帯域は約50 Mbps未満を除き影響が小さい。往復遅延が100から200ミリ秒になると、1トークンあたりの時間が68%延びる（A.17）。
- 【事実】投機的復号を併用すると、Qwen-2.5-32Bで38±5 ms/token、Llama 3.3-70Bで442±11（Table 10。機材の条件はメモでは未精読）。

## 4a.9 そのほかの実装

| 実装 | 確認できたこと | 確認できていないこと | ライセンス | 保守状況 |
|---|---|---|---|---|
| Parallax（Gradient） | 【事実】層分割。P2PはLattica、GPUはSGLang/vLLM、MacはMLX LM。参加時は律速している層へ割り当て、離脱時は割り当てを解除する。層の欠損か負荷の偏りで全体を再配置し、256 GPUで計算に8.55ミリ秒。論文の測定はRTX 5090×5＋RTX 4090×2（データセンター間、平均10ミリ秒）、Qwen3-32BでHexGen比0.40対0.11 req/s（[repo](https://github.com/GradientHQ/parallax)、[arXiv 2509.26182](https://arxiv.org/abs/2509.26182)） | 単機との比較（論文にない）。論文の査読の状況 | Apache-2.0 | 最終コミット2026年7月1日、最終タグv0.1.2（2025年12月2日） |
| Cake（evilsocket） | 【事実】Rust、層分割、mDNSで発見、VRAMの比で層を配分。認証はHMACだけで通信は平文。"experimental code"。公開の測定は単機だけ（Qwen2.5-0.5B、RTX 3080のノートPCで毎秒184トークン。ollamaは421。2026年3月18日）（[repo](https://github.com/evilsocket/cake)） | 分散構成での実測 | FAIR License（OSI非承認。事業利用には契約が要る） | コミットは2026年3月に981件が集中。最終は2026年4月24日 |
| AI Horde | 【事実】活動だけを確認。最終コミット2026年11月29日、v6.0.0（2026年11月9日） | 【不明】構造（モデル全体を載せた作業者に要求を配る方式かどうか） | 【不明】 | 活動中 |
| MLC-LLM／WebLLM | 【事実】活動だけを確認。MLC-LLMの最終コミット2026年11月21日、WebLLM v0.2.89（2026年11月17日） | 【不明】分散の方式 | 【不明】 | 活動中 |
| LocalAI | 【事実】活動だけを確認。v5.1.0（2026年11月29日） | 【不明】P2Pと連合の動作 | 【不明】 | 活動中 |
| GPUStack | 【事実】活動だけを確認。v2.3.1（2026年11月11日） | 【不明】分散推論の方式 | 【不明】 | 活動中 |

- [01](./01-critical-assessment.md) と [06](./06-research-questions.md) は、AI Hordeを「モデル全体を載せた作業者に要求を配る網」として挙げている。この文書が使った2本のメモは、その構造を確認していない。ここでは判断しない。
- 【不明】2025〜2026年のほかの新しい実装（dnet、Prime Intellectの層分割の推論、Kalavaiなど）は、名前が挙がっただけで調査していない。

## 4a.10 学術研究

| 研究 | 査読の状況 | 内容と条件 | 出典 |
|---|---|---|---|
| EdgeShard | arXiv上は "Under review"。掲載先は【不明】 | 動的計画法で、機材の選択と分割を同時に最適化する。full-precisionのLlama2、Jetson AGX Orin×12＋Orin NX×2＋RTX 3090×1、帯域は起点とクラウドの間が1 Mbps、ほかが50 Mbps。7Bは単独の140.34 ms/tokenが75.88に下がる（速いRTX 3090への委譲による）。70Bは3086.43。1 Mbpsで均等に2分割すると単機より遅い（227.35） | 【事実】[arXiv 2405.14371](https://arxiv.org/abs/2405.14371) |
| TPI-LLM | arXiv上は査読中。採否は【不明】 | テンソル並列の律速は "link latency, not bandwidth"。模擬の8台（各8コア・8GB、300 Mbps、1ミリ秒）、FP32でLlama 2-70Bが26.1秒/トークン | 【事実】[arXiv 2410.00531](https://arxiv.org/abs/2410.00531) |
| Helix | ASPLOS 2025 | 最大流と混合整数計画で、異種GPUの配置と経路を決める。テンソル並列は "significant overhead in high-latency networks" とし、ノードの内部に限る | 【事実】[arXiv 2406.01566](https://arxiv.org/abs/2406.01566) |
| DeServe | 【不明】 | "achieving competitive low latency compared to a centralized serving system is challenging due to inherent network latency issues" とし、待てる処理の処理量に特化する | 【事実】[arXiv 2501.14784](https://arxiv.org/abs/2501.14784) |
| 分散型の投機的復号の批判的分析 | 【不明】 | サーバーが両方のモデルを持てるなら、同じ場所で行うほうが遅延が小さい。分散型が優位なのは、DSDで往復60ミリ秒未満、SpecEdgeで50ミリ秒未満の場合だけと整理する。利点は多数の利用者を抱えるときのサーバーの容量にある | 【事実】[arXiv 2606.25091](https://arxiv.org/abs/2606.25091) |
| SpecEdge | 採否は【不明】 | 著者の主張：サーバーの処理量が2.22倍、トークン間の遅延が11.24%減 | 【事実】[arXiv 2505.17052](https://arxiv.org/abs/2505.17052) |
| P2P分散推論の改竄検出 | プレプリント | 検査用の入力に対する活性の偏差で検出する。著者の主張ではAUROC 1.0 | 【事実】要旨のみ、[arXiv 2607.19490](https://arxiv.org/abs/2607.19490) |
| prima.cpp、Parallax、Petals | ICLR 2026ポスター／査読の記載なし／NeurIPS 2023 | 4a.8、4a.9、4a.4の各節 | — |

- 【事実】書誌だけを確認したもの（中身は未読）：Galaxy（INFOCOM 2024、2405.17245）、Jupiter（INFOCOM 2025、2504.08242）、LinguaLinked（2312.00388）、MDI-LLM（2505.18164）、DSD（2511.21669）、PipeSD（ICML 2026、2605.13319）。要求の振り分けと段階的な処理ではFrugalGPT（2305.05176）、Hybrid LLM（ICLR 2024、2404.14618）、RouteLLM（2406.18665）。サーベイは2407.18921、2505.01821、2507.16731、2510.13890。
- 【推測】DeServeの立場（低遅延で集中型に並ぶのは難しいので、待てる処理に特化する）は、[01のB](./01-critical-assessment.md#b-分割しても単一の応答は速くならない増えるのは容量と合計の処理量である) の提案（一括処理を最初から設計に入れる）と同じ方向である。

## 4a.11 横断的な整理

### (a) 分割で単一の流れは速くなるか

| 方式 | 機材と回線 | モデル | 台数ごとの速度 | 確度と出典 |
|---|---|---|---|---|
| 層分割（exo、1.0以前） | M4 Pro 24GB。回線の記載なし | Llama 3.2 3B | 毎秒49.3（1台）→44.4（2台）→39.7トークン（3台）。−19% | 【事実】4a.6節 |
| 層分割（Petals） | 同じA100×3。1筐体と、1 Gbit/s・5ms未満の分散 | BLOOM-176B、8ビット | 2.46（1筐体）→1.71 steps/s（分散）。−30% | 【事実】4a.4節 |
| 層分割（Anthropic） | TVボックス15台、RAM 4GB | Gemma4-26B-A4B（量子化は4ビットと解される【推測】） | 毎秒0.39トークン。単機との比較は、メモで確認した範囲にない | 【事実】4a.1節 |
| 層分割（llama.cppのRPC、TCP） | Mac Studio M3 Ultra×4 | Qwen3 235B | 毎秒20.4（1台）→17.2（2台）→15.2トークン（4台） | 【二次】4a.5節 |
| 同 | 同 | DeepSeek V3.1 671B | 14.8→16.0→14.6 | 【二次】同 |
| テンソル並列＋RDMA（exo） | 同じMac Studio×4、Thunderbolt 5 | Qwen3 235B（8ビット） | 19.5→26.2→31.9（4台で1.64倍） | 【二次】[exoに同梱の測定](https://github.com/exo-explore/exo/tree/main/docs/benchmarks/jeffgeerling) |
| 同 | 同 | DeepSeek V3.1 671B（8ビット） | 21.1→27.8→32.5 | 【二次】同 |
| テンソル並列（distributed-llama） | Raspberry Pi 4B 8GB、GbE | Llama 2 7B、Q40 | 1312.50→793.69→494.00→588.19 ms/token（1、2、4、8台） | 【事実】作者の自己計測、4a.7節 |
| 同 | Raspberry Pi 5 8GB | Llama 2 7B | 毎秒2.26→2.92→4.56トークン（1、2、4台） | 【事実】同 |
| 同 | Wi-Fiの異種4台 | Llama 3-8B | 1150 ms/token。単機のllama.cppは15（約77倍遅い） | 【事実】第三者の測定、4a.7節 |
| 環状の層分割（prima.cpp） | 同じWi-Fiの異種4台 | Llama 3-8B／70B、Q4K | 8Bは15（1台だけを使用）。70Bは674で、単機（ディスクに退避）は10120 | 【事実】4a.8節 |

- 【事実】メモリの足りる単機に載るモデルを層分割して、最速の単一機より速くなった例は、一次情報で確認した範囲にない。EdgeShardの7Bは、弱い単機（140.34 ms/token）に比べれば75.88に速くなったが、これは構成内のより速いRTX 3090に委ねたためである（4a.10節）。単機がディスクやRAMへの退避を強いられる場合は例外で、分割が勝つ（Petalsで10倍以上、prima.cppで15倍）。【二次】llama.cppのRPCでDeepSeek V3.1 671Bが2台のときに14.8→16.0と速くなった例が1件ある。量子化の記載がなく、単機にメモリが足りていたかは分からない。
- 【事実】テンソル並列は、遅延の小さい回線では速くなる。Pi 4BのGbE（4台まで）、Pi 5（測定は1〜4台）、GCPのVM（同）、Thunderbolt 5のRDMA（同、【二次】）で、台数に比例しない伸びが測られている（Pi 4B、Pi 5、GCPは作者の自己計測。Pi 5とGCPの回線の条件はメモにない）。Pi 4Bの8台とWi-Fiでは逆転する。RDMAの測定を行った記事は、RDMAの不安定さも報告している（【二次】）。
- 【推測】H-101は、対象を層分割に限っている。テンソル並列を試した場合は、結果を別に記録し、H-101の判定には含めない（[06](./06-research-questions.md)、[13](./13-experiment-design.md) のEXP-02）。上のテンソル並列の実測（1台で動いたモデルが、4台でより速い）は、この扱いを分けた理由である（単機がメモリ不足だったかどうかは、メモでは分からない）。上の671Bの例（層分割で、2台のときに約8%速い）は、H-101の反証条件（5%以上）に触れうる。06の事前予測も、この例を挙げている。
- 【推測】分割の利得は、単一の流れの速さではなく、複数の要求の合計の処理量に出る。exoの公式の測定では、層分割で合計の処理量が増えた（4a.6節）。H-105は、単独では載らないモデルについて、合計の処理量が単一の流れの1.5倍以上になるかを確かめる（EXP-02の段階5）。
- 【不明】メモリの足りる単機と分割構成を、同じモデルと量子化で、広域の回線で比べた査読つきの実測は見つかっていない。

### (b) 遅い回線と遅いノードの影響

| 要因 | 実測と記述 | 確度と出典 |
|---|---|---|
| 帯域 | Petals：1 Gbit/sから100 Mbit/sにしても、単一の流れはほぼ変わらない（Llama 2 70Bで2.29→2.29）。prima.cpp：約50 Mbps未満を除き影響が小さい。EdgeShard：1 Mbpsでは均等な2分割が単機より遅い | 【事実】4a.4、4a.8、4a.10節 |
| 往復遅延 | Petals：100ミリ秒で、Llama 2 70Bは2.29→1.57（帯域は100 Mbit/sで同じ）、BLOOM-176Bは1.71→1.23（帯域も1 Gbit/sから100 Mbit/sに変わっている）。prima.cpp：100→200ミリ秒で68%延びる | 【事実】同 |
| 段数と同時利用 | Petals：10台・同時10クライアントでは、100ミリ秒の遅延で1.05→0.34 steps/s | 【事実】4a.4節 |
| 同期の回数 | distributed-llama：同期時間は2台の52.50ミリ秒が8台で289.75ミリ秒。70Bの8台では、同期（2719.62）が推論（2121.94）を上回る | 【事実】作者の自己計測、4a.7節 |
| 当事者の整理 | exo："Network latency, not bandwidth, is typically the bottleneck"。TPI-LLM："link latency, not bandwidth"。Helix：テンソル並列は遅延の大きい網では不利で、ノードの内部に限る | 【事実】4a.6、4a.10節 |
| 遅いノード | prima.cpp：弱い機材を除外する。70Bでは3台が6台より速い。ただしメモリが極端に足りない場合は、弱い機材の追加で約半分の時間になった例がある | 【事実】4a.8節 |
| 速いノード | EdgeShard：7Bが速くなったのは、速いRTX 3090に委ねたためである | 【事実】4a.10節 |
| マイコン | いずれも言語モデルではなく画像認識モデルの分割である。ESP32-S3×5台（BLE）では、通信が計算の5倍超。Teensy 4.1（Ethernet/TCP）では、3台から8台に増やすと総時間が延びた | 【事実】4a.3節 |

- 【推測】メモの評価では、律速は帯域ではなく、往復遅延と1トークンあたりの通信回数の積である。層分割は段数の回数、テンソル並列は層数の2倍程度の回数の同期が要る。広域の有志の網で、単一の流れを速くできる根拠は見当たらない。
- 【推測】EXP-02の段階3（第2期。遅延0〜100ミリ秒、帯域1000〜10 Mbps）は、上の実測の範囲を覆っている。10 Mbpsの条件は、prima.cppが影響ありとした50 Mbps未満に入る。
- 【推測】遅いノードの追加が有利になった例（prima.cpp A.7）は、メモリが足りない場合に限られる。H-102とH-201を判定するときは、メモリが足りる場合と足りない場合を分けて報告する必要がある。

### (c) 離脱、再配置、復旧の方式

| 実装 | 参加時の配置 | 離脱時の再配置 | 進行中のセッション | 評価 |
|---|---|---|---|---|
| Petals | DHTへの公告と、手薄な層を覆う区間の選択 | 全体の処理量が20%以上改善する場合だけ移動 | クライアントが過去の入力を代わりのサーバーに送り直して継続 | 【事実】あり（Table 1、模擬206インスタンス） |
| Parallax | 律速している層へ割り当て | 割り当ての解除とDHTの鍵の失効。層の欠損か負荷の偏りで全体を再配置 | 【不明】 | 【事実】再配置の計算時間だけ（256 GPUで8.55ミリ秒） |
| exo | Masterが配置 | 直ちにインスタンスを削除し、30秒の猶予後に再配置 | 終了する（KVキャッシュは移さない） | 【不明】定量評価は確認していない |
| prima.cpp | 整数計画による配分 | 待ち行列が空のときに再計算 | KVキャッシュも重みも移さない | 【不明】定量評価は確認できなかった |
| llama.cppのRPC、distributed-llama、Cake | 静的な構成 | 記載なし | 記載なし | — |
| Anthropicの実験 | 【不明】 | 【不明】 | 【不明】 | — |

- 【事実】確認した中で、セッション単位の復旧を実装し評価しているのはPetalsだけである。
- 【推測】復旧の費用は故障のない時にも払う。Petalsは故障率0で、再起動方式より遅い（11.4対17.1）。EXP-06で冗長性の費用を測るときに、同じ形の比較（故障のない時の損失と、故障時の利得）を取る価値がある。
- 【推測】2本のメモで確認した範囲では、待機の状態（ホット、ウォーム、コールド）ごとの価値づけを扱う実装の記述は見当たらない（メモはこの点を各実装について調べたわけではない）。RQ3の未解決の点は、この範囲では先行例が見当たらない。ただし調査は打ち切った領域があり、ないとは言い切れない（[05](./05-originality.md)）。

## 4a.12 再利用の判断

すべて【提案】である。理由の欄はメモの事実による。

| 対象 | 判断 | 理由 | 留意点 |
|---|---|---|---|
| llama.cpp | 測定の基盤として採用する。RPC機能は閉じた網に限って使う | RPC関連のコミットは2026年に45件で、開発が続いている。層分割とテンソル並列の両方を選べる。一方でREADMEは "fragile and insecure" とし、開いた網での使用を禁じている。2026年3月にはRCEの修正があった | 復旧と動的な参加の仕組みはない。テンソル並列は2026年10月に入ったばかりの実験的な機能である。本体のライセンスは直接確認していない |
| exo | Apple Siliconどうしの比較対象とする | 実行基盤はMLXだけで、Apple Siliconが第一の対象である。公式の測定と、離脱後の再配置の実装がある。Apache-2.0 | 同じ版・同じビルドでないと参加できない。2026年6〜9月に停滞した。RDMAは全台の相互直結とOSの版の一致が要る。[13](./13-experiment-design.md) は、手元のMacで動かす手間が2日以内に収まる場合に限って、EXP-02の比較対象にしている |
| Petals | 動かさず、設計だけを参考にする | 【事実】最終コミットは2024年8月25日である。【二次】公開の群れは事実上止まっている（監視サイトの応答がHTTP 503であることと、利用者の報告による）。参考にする設計は4つ：(1) 利用者側での入力の再送、(2) 処理量の公告、(3) 手薄な層の選択、(4) 閾値（20%）つきの再配置 | 報酬と誤出力の検証は論文でも提案にとどまるので、参考にしても自前の設計が要る。[13](./13-experiment-design.md) は、最終のコミットが2024年8月であることから、EXP-02でPetalsを動かさないとしている |
| distributed-llama | テンソル並列の比較対象とする（任意） | MITで、2026年11月も更新が続く。小型の機材での台数ごとの実測と、同期の内訳を公開している | ノード数は2のべき乗、量子化は1種類だけという制約がある。llama.cppのテンソル並列で足りれば不要である |
| prima.cpp | 動かさず、異種機材への配分の考え方を参考にする | 査読済み（ICLR 2026）。能力、メモリ、ディスク、回線から配分を決め、弱い機材を除外する。"more devices do not always result in faster inference" | リポジトリは計9コミットで、最終は2026年9月1日。離脱と参加の定量評価がない。Windowsは未対応 |
| Cake | 使わない | ライセンスがOSI非承認のFAIR Licenseで、事業利用には契約が要る。通信は平文で、作者自身が "experimental code" とする。分散構成での測定がない | — |

- 【提案】Parallaxと4a.9節のほかの実装は、判断を保留する。Parallaxは、メモの評価では再利用しやすい実装に挙がっている（Apache-2.0）。ただし最終コミットが2026年7月1日で止まっており、単機との比較もないので、ここでは採否を決めない。AI Horde、MLC-LLM／WebLLM、LocalAI、GPUStackは、分散の方式を確認できていない。
- 【推測】メモの評価では、マイコン級を参加させる実装は、確認した範囲に存在しない。異種の混在では、分割よりも、弱い機材の除外、要求の振り分け、補助的な役割への割り当てのほうが実測と整合する（H-104）。
- 【推測】ここで再利用できるのは、実行と配置の部分だけである。価値づけ、報酬、検証を実装した分割型の実装は、メモで確認した範囲には見当たらない（Petalsは提案のみで、ほかはメモに記述がない）。

## 4a.13 確認できなかったこと

- **Anthropicの実験**：TVボックスのSoCの型番、通信の種別、推論エンジンの名前（記事に記載がない）。transformer-circuits.pubとarXivでの関連文書の有無（個別には検索していない）。Guru3DとThe New Stackの報道（取得できなかった）。
- **マイコン単体**：NanoMind-S3の一次情報。Raspberry Pi PicoなどRP2040での実測。日本語の記事。eric-humane、doryiii、llama4microの日付。doryiii、Circuit Digest、InsiderLLMの改造版のコード公開の有無。TinyStoriesの公開モデル各サイズの正確なパラメータ数。MCUNet、MCUFormer、学位論文。Jungらの査読の状況。
- **マイコンの分散**：2リポジトリの日付と、第三者による再現。7台構成を紹介する日本語の記事（未読）。MDI-LLMの評価機材。
- **Petals**：公開の群れの実際のノード数、メンテナの公式の見解、READMEの「Llama 2 70Bで最大毎秒6トークン」の測定条件（論文の2.29と一致しない）、Llama 3.1 405Bの実測、ライセンスの直接の確認、hivemindのライセンス。
- **llama.cpp**：RPCの公式の測定値、RDMAの変更に付いた測定値、本体のライセンス。独立の測定（Mac Studio×4）の量子化とTCPの物理リンク。
- **exo**：READMEの1.8倍、3.2倍、99%の条件。公式の測定記事の公開日と量子化。GPUやLinuxとの混在での実測。
- **distributed-llamaとprima.cpp**：Mac mini M4 Pro×4の測定（Discussion #147）。prima.cppの査読の内容、離脱と参加の定量評価、投機的復号の測定の機材条件。
- **そのほかの実装**：AI Horde、LocalAI、GPUStack、MLC-LLM、WebLLMの分散の方式とライセンス（活動だけを確認）。dnet、Prime Intellectの層分割の推論、Kalavaiなど、2025〜2026年のほかの実装。
- **目的と経済モデル**：各プロジェクトが自ら掲げる目的の原文と、経済モデルの有無（Petalsを除き、メモに明示がない）。
- **学術研究**：EdgeShardの掲載先。TPI-LLM、Parallaxの論文、SpecEdgeの採否。DeServeと、投機的復号の批判的分析の査読の状況。書誌だけを確認した論文とサーベイの中身。
