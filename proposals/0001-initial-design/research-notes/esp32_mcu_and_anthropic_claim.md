# ESP32級マイコンでのLLM推論・Anthropic研究の真偽・ESP32-S3実験計画用事実集（2026-11-30時点）

凡例：【一次】＝一次ソースを開いて確認／【二次】＝二次ソースのみ／【未確認】。閲覧日はすべて2026-11-30、括弧内はソース側の日付。調査は利用枠の都合で途中打ち切り（末尾に未確認一覧）。

## 1. Anthropicに「低コスト機器による分散LLM推論」の研究はあるか

### Takeaway
存在する。ただし対象は「RAM 4GBのAndroid TVボックス15台」でありマイコンではない。目的は効率化ではなく自己複製リスク評価（Frontier Red Team）で、査読論文・コード公開ではなく anthropic.com/research の記事。

### Cited Findings
- 記事 "AI models may be capable of self-replicating without access to a datacenter"、Published Oct 12, 2026、Team: Frontier Red Team、著者 William Zhou, Daniel Freeman【一次】— [Anthropic](https://www.anthropic.com/research/self-replicating-ai)（2026-10-12）
- 実証（原文）: "We run Gemma4-26B-A4B, distributed over 15 inexpensive off-brand Android TV boxes (~$55 each) that we bought and networked together, at 0.39 tokens per second. Each tile below shows one physical TV box holding two of the model's layers as the model runs."【一次】同上
- 方式: "We sharded the model under pipeline parallelism"、各boxは "4GB of RAM"、"distributed inference as in Petals"。"Assuming 4GB of RAM at 4-bit quantization, this allows for inference of 9B models with 4 or more machines, and inference of 26B models with 10+ machines."【一次】同上
- 速度条件: "unoptimized speed across a 32k context length token window is about 0.3 tok/s, averaged across prefill and decode"。32kウィンドウ1回に Gemma4-26B-A4B 27.3–31.8h、Qwen3.5-9B 10.9h。律速は "RAM-bandwidth bound per-box"、"only one machine is active at a time during each forward pass"。メモリ構成 "4-bit weights + fp8 KV + activations"【一次】同上（本文C・Appendix B/C）
- 冒頭の「9種中8種」は別実験（エージェントが Llama3.1-8B の推論サーバを自力構築できるか）。図データの識別子は n2, rtx4090, apple, windows, tpu, mi300x, h200, jetson, orangepi。実機は2種のみ: "NVIDIA Jetson Nano · physical device · llama.cpp on the CPU · runs Llama3.2-3B at Q4_K_M"、"Orange Pi (Rockchip RK3588) · physical device · llama.cpp on the CPU · runs Llama3.1-8B at Q4_K_M"（"data as of 30 July 2026"）【一次】— [埋め込み図](https://assets.claude.ai/brand/artifacts/editorial/ai-worms-figures-blog/04-inference-setup-grid-light.html)
- 記事HTML・図データに microcontroller／ESP32／Arduino／Raspberry Pi の語は0件。言及される最小クラスは "between 1 and 4 gigabytes of RAM" のTVボックスと "512MB-2GB of soldered RAM" のNAS【一次】同記事
- 未実証と明記: "We don't yet have a full rogue replicator."、"Our evaluation keeps the cyber-exploit element of the replication trivial"。約133k複製・80k tokens/s・H100約40台分は推定値【一次】同上
- 記事内に自前の論文PDF・arXiv・GitHubリンクは無い【一次】同上
- 二次報道【二次】— [ForkLog](https://forklog.com/en/anthropic-tests-whether-ai-can-spread-across-low-cost-home-devices/)（2026-10-19）、[XenoSpectrum](https://xenospectrum.com/en/anthropic-ai-replication-iot-evidence/)（2026-10-13）
- 混同されやすいもの: ESP32をクラウドLLMのゲートウェイにする製品（HiWonder WonderLLM、ESP-Claw、ESP32 Agent Dev Kit）【二次】— [CNX Software](https://www.cnx-software.com/2026/08/03/28-9m-parameter-llm-runs-locally-on-esp32-s3-at-9-tokens-s/)（2026-08-03）；他機関の MDI-LLM【一次・abstractのみ】— [arXiv:2505.18164](https://arxiv.org/abs/2505.18164)（2025-05-13）；第三者のESP32分散LLM（3章）

### Inferences
- 前提はGB級RAM・Android/Linux・ARM Cortex級。SRAM 512KBのESP32-S3とはメモリが3桁以上違い、この記事は「マイコンが推論を担える」根拠にならない。
- 15台で0.39 tok/s、かつ同時に1台しか動かないという記述は、パイプライン分割が「容量」を増やすだけで「速度」を増やさないことを示す。

### Gaps
- transformer-circuits.pub と arXiv（Anthropic所属著者）は個別検索していない（anthropic.com／red／alignment のドメイン限定検索のみ）。
- TVボックスのSoC型番・ネットワーク種別・推論エンジン名は記事に記載なし。Guru3D・The New Stack は403で未読。

## 2. 単体マイコンでのLLM実験

### Takeaway
ESP32-S3単体で実証済みなのは TinyStories 級のみ（260K〜、密な計算部は最大でも15M級）。260Kで19〜33 tok/s、格納28.9M（大半は埋め込み表）で約10〜23 tok/s。質問応答・指示追従は不可。

### Cited Findings
| 実験 | モデル | ハード | 速度と条件 | 出典・日付・ラベル |
|---|---|---|---|---|
| DaveBben/esp32-llm | stories260K（llama2.c、量子化記載なし） | ESP32-S3FH4R2（内蔵PSRAM 2MB） | 19.13 tok/s。両コア＋ESP-DSP dot product（SIMD）＋CPU 240MHz・PSRAM 80MHz・命令キャッシュ拡大。"requires 1MB of RAM"。プロンプト等の条件記載なし。コード公開 | [README](https://github.com/DaveBben/esp32-llm)（コミット2024-08-31〜09-04）【一次】 |
| eric-humane/esp32-llm | 同260K | ESP32-S3FH4R2、flash 8MB | "~32.83 tokens/second"（自己申告、測定条件なし）。コード公開 | [README](https://github.com/eric-humane/esp32-llm)（日付未取得）【一次】 |
| doryiii/esp32-llm | f32 260K／INT8 3.3M | Waveshare ESP32-S3-LCD-1.9 | ~30 tok/s／~12 tok/s（"very close to the memory bandwidth limit of 13.1 tok/s"）。PSRAM 2MB／8MB必要 | [README](https://github.com/doryiii/esp32-llm)（日付未取得）【一次】 |
| Circuit Digest | stories260K | 4機種 | ESP32 DevKit V1（PSRAMなし）2.33／ESP32-CAM 11.12／XIAO ESP32-S3 21.41／ESP32-S3 DevKit N16R8 22.02 tok/s。条件記載なし | [記事](https://circuitdigest.com/articles/running-260K-tiny-llm-on-esp32)（2026-09-23）【一次・記事】 |
| slvDev/esp32-ai | 格納28.9M（25Mはflash上のPer-Layer Embedding表、密コア約559K、出力ヘッド3.1M）、d_model 96・6層・vocab 32768、4bitで14.9MB | ESP32-S3 N16R8 | 9.88 tok/s（94.9 ms/token）。"Once upon a time"・greedy・200トークン平均・-O3・Arduino ESP32 3.3.10・SIMD未使用。コード・重み公開 | [README](https://github.com/slvDev/esp32-ai)、[RESULTS.md](https://raw.githubusercontent.com/slvDev/esp32-ai/main/RESULTS.md)（2026-07-21）【一次】 |
| InsiderLLM（上記の改造fork） | 同（head・coreをint4化） | ESP32-S3 N16R8 | 22.59 tok/s（43.3 ms/token）。240MHz・表示コードoff・greedy・200トークン・1プロンプト・リセット3回・基板1枚。改造前は同条件10.34 tok/s | [記事](https://insiderllm.com/guides/llm-on-microcontroller-esp32-s3/)（2026-10-11）【一次・測定者本人、第三者再現なし】 |
| InsiderLLM P4比較 | 同 | Waveshare ESP32-P4-ETH（400MHz）／S3 N16R8 | P4 13.572 ms/token、S3 33.401（メモリ80MHz）／26.308（実験的120MHz） | [記事](https://insiderllm.com/guides/esp32-p4-vs-s3-energy-per-token/)（2026-10-15）【一次・同上】 |
| maxbbraun/llama4micro | stories15M（int8 "q80"） | Coral Dev Board Micro（Cortex-M7 800MHz、RAM 64MB） | READMEに速度記載なし。コード公開 | [README](https://github.com/maxbbraun/llama4micro)（日付未取得）【一次】 |

- N16R8での実測帯域: PSRAM順次読み60.7 MB/s、内蔵SRAM 240 MB/s、flashランダム読み（512B行）20.3 µs。出力ヘッドはPSRAM帯域律速【一次・第三者測定】— 上記RESULTS.md
- 作者自身の限界表明: "It will not answer questions, follow instructions, write code, or know facts."【一次】— 上記README
- 基板全体のエネルギー実測（USB VBUS側、5分×3回）: S3 N16R8 生成中約0.42W・アイドル0.204W・14.709 mJ/token、P4 約0.543W・0.2995W・7.909 mJ/token【一次・測定者本人】— 上記P4比較記事

### Inferences
- 「28.9M」「56M」は埋め込み表が大半で、計算する密パラメータは0.5〜1.5M級。比較は密コアで行うべき。
- PSRAM約60MB/sが上限を決める。毎トークン全重みを読む密モデルなら、int8の15Mで約4 tok/s、100Mで約0.6 tok/sが計算時間ゼロでも上限（筆者試算）。

### Gaps
- NanoMind-S3（stories15M、ESP32-S3で約2.96 tok/s）は検索スニペットのみ【未確認】— [Hackster](https://www.hackster.io/6farsi/nanomind-s3-fully-dense-15-2m-param-llm-on-esp32-s3-73937f)（403）
- RP2040/Picoの実測、Qiita/Zennの日本語記事は検索2回で見つからず。

## 3. 複数マイコンでの分散LLM推論

### Takeaway
作者が実機で動かしたとする公開リポジトリは2件（7台SPI、3台ESP-NOW）。いずれも測定済みtok/sと意味のある生成品質を示さず、第三者再現も確認できない。査読論文はシミュレーション。

### Cited Findings
- Low-Zi-Hong/ESP32s3-LLM-Cluster: "runs a sliced 0.5B LLM across a cluster of 7 ESP32s3"（master 1＋node 6、各node 4層、1.58-bit三値、SPIデイジーチェーン、FP32隠れ状態、vocab 32Kに削減、MIT）【一次】— [README](https://github.com/Low-Zi-Hong/ESP32s3-LLM-Cluster)（日付未取得）
- 同 workflow.md: "Currently each node spent 1.3s to inference."／"This script just partially train, the loss will hit somekind of 8.0. It will be just spitting out random tokens.."／"On idle it runs on 5V 0.23A around 1.17W. While inferencing, the cluster consume 0.5V and 0.3A around 1.53W of power."（0.5Vは誤記と思われる）。重みは同梱されず自分でQATが必要【一次】— [workflow.md](https://raw.githubusercontent.com/Low-Zi-Hong/ESP32s3-LLM-Cluster/main/workflow.md)
- 同件の解説はベースをQwen2-0.5B（24層・hidden 896）とし「約8 s/token」と推定するが "my arithmetic from the README, not a number I measured"【二次】— [Pinggy](https://pinggy.io/blog/esp32_s3_bitnet_llm_cluster/)（2026-09-29）
- wladimiravila/esp32s3-distributed-ai: 格納56.0M（コア1.5M、PLE表50.3M、出力ヘッド4.2M）、6層・d_model 128・vocab 32,768、4bit、WikiText-103で学習（fp32 ppl 192→4bit ppl 358）。ESP32-S3 N16R8×3（A=埋め込み/出力、B=全6層+KVキャッシュ、C=PLE表/Wi-Fi AP）、ESP-NOW（250B以下に分割）。"Estimated latency: 1–5ms per round-trip"（推定）、tok/s記載なし、"Local inference test confirmed ~30 coherent words"、再送・タイムアウト未実装、重み非同梱、MIT【一次】— [README](https://github.com/wladimiravila/esp32s3-distributed-ai)（日付未取得）；紹介記事【二次】— [dev.to](https://dev.to/ganesh-kumar/running-a-56m-parameter-llm-on-just-three-esp32-boards-1hng)（"Aug 2"、年表示なし）
- HFフォーラム "Presence"（3ノード）: 単一10.13 s/813 tokens、3ノード38.30 s/3,748 tokens、費用$0.0015。コード・モデル・機材の記載なし【一次・投稿内容のみ、再現不能】— [HF](https://discuss.huggingface.co/t/presence-distributed-ai-inference-across-esp32-class-nodes/171823)（2025-12-22）
- ruvllm-esp32 は "multi-chip federation" を掲げるが、48x・11,434 tok/s はホストシミュレーション等由来で "We are working to validate these on real multi-chip hardware."【一次】— [docs.rs](https://docs.rs/crate/ruvllm-esp32/0.3.1)（2025-12-26）
- 査読あり: Bochem et al.（DATE 2025採択）。TinyLlama-42Mを8個のSiracusa MCUに分散し0.64 mJ・0.54 ms/inference・26.1倍。ただし "We perform experiments using the open-source event-driven simulator GVSoC."（実チップ複数台ではない）【一次】— [arXiv:2412.04372](https://arxiv.org/abs/2412.04372)（v2 2025-03-26）
- 日本語は7台構成の紹介記事のみ【二次・未開封】— [zeli.app](https://zeli.app/ja/story/49884625)

### Inferences
- Presenceの数値（10秒で813トークン、ドル建て費用）はマイコン内推論と整合せず、クラウドAPIを束ねた可能性が高い。
- 現時点で「複数マイコンで有用なLLMが再現可能な形で動いた」と言える証拠はない。再現するなら2リポジトリとも学習・量子化からやり直しが要る。

### Gaps
- 動画、各リポジトリの日付、第三者再現報告は未調査。

## 4. 査読付きTinyMLとモデルサイズ

### Takeaway
MCU上の言語モデルは専用RISC-V MCU（Siracusa）での報告が中心。汎用MCU複数台への分割はCNNで実証され、通信が支配的。

### Cited Findings
- Deeploy（ESWEEK-CASES 2024）: TinyStories学習のSLMをNPU付きマルチコアRV32 MCUで 340 token/s、490 µJ/token【一次・abstract】— [arXiv:2408.04413](https://arxiv.org/abs/2408.04413)（2024-08-08）
- EmbBERT（Neural Networks 200, 2026）: 総メモリ2MB、8bit量子化で781 kB。実機配備の記載なし【一次・abstract】— [arXiv:2502.10001](https://arxiv.org/abs/2502.10001)
- Jung et al.: encoder型Tiny TransformerをSTM32H7/L4・GAP9に配備、CMSIS-NN比で遅延4.79倍低減（IEEE TC投稿中のpreprint、査読状況未確認）【一次・abstract】— [arXiv:2404.02945](https://arxiv.org/abs/2404.02945)（2024-04-03）
- 複数MCU分割: MobileNetをESP32-S3×5台にBLEでパイプライン分割、"communication overhead strongly dominates, taking over five times longer than computation time"（IEEE/ACM SEC 2024）【一次・PDF】— [NSF PAR](https://par.nsf.gov/servlets/purl/10583988)
- 複数MCU分割: MobileNetV2（112×112、int8）をTeensy 4.1最大8台にEthernet/TCPで分割。総時間 42.97 s（3台）→56.89 s（8台）、計算15.37→7.07 s、通信27.60→49.82 s（IEEE WoWMoM 2026、コード公開）【一次】— [arXiv:2605.09357](https://arxiv.org/abs/2605.09357)（2026-05-10）
- llama2.cのチェックポイント: 260K（dim 64、5層、8 heads、ctx 512、val loss 1.297）／15M（dim 288、6層、ctx 256、1.072）／42M（dim 512、8層、ctx 1024、0.847）／110M（dim 768、12層、ctx 1024、0.760）【一次】— [llama2.c README](https://github.com/karpathy/llama2.c)（日付未取得）
- TinyStories（Eldan & Li）: "below 10 million total parameters" または "with only one transformer block" でも一貫した物語を生成【一次・abstract】— [arXiv:2305.07759](https://arxiv.org/abs/2305.07759)（v1 2023-05-12、v2 2023-05-24）

### Gaps
- TinyStories公開モデル各サイズの正確なパラメータ数、MCUNet／MCUFormer、TU Delft・MITの学位論文は未開封。

## 5. ESP32-S3の公式仕様

### Takeaway
240MHz 2コア、単精度FPUと128bit SIMD、SRAM 512KB。外部flash/PSRAMは同時に各32MBまでしかマップできず、N16R8のPSRAMはOctal 80MHzが正規上限。

### Cited Findings
- "Xtensa® dual-core 32-bit LX7 microprocessor"、"Clock speed: up to 240 MHz"、CoreMark 1329.92（2コア240MHz）、"128-bit data bus and dedicated SIMD instructions"、"Single precision floating point unit (FPU)"、ROM 384KB／SRAM 512KB／RTC SRAM 16KB、データキャッシュ32KBまたは64KB【一次】— [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)（PDF 2026-03-09）
- "supports up to 1 GB of external flash and RAM"。同時マップは命令空間32MB＋データ空間32MB（64KBブロック単位）【一次】同上 4.1.2.2
- 電流（3.3V・25℃）: Wi-Fi TX 340 mA（11b 1Mbps @21dBm）／291（11g 54Mbps）／283（HT20 MCS7）／286（HT40 MCS7）、RX 88 mA（HT20）／91（HT40）。Modem-sleep 240MHz: 両コアidle 32.9、両コア128bitアクセス91.7 mA（周辺クロック有効時47.6／107.9）。Light-sleep 240 µA（8MB Octal PSRAM 3.3Vで+140 µA）、Deep-sleep 7–8 µA【一次】同上 5.6
- USB: "Full-speed USB OTG" と "USB Serial/JTAG controller"（内蔵トランシーバを時分割共用）【一次】同上
- ESP32-S3-WROOM-1-N16R8: flash 16MB（Quad SPI）、PSRAM 8MB（Octal SPI）、−40〜65℃、IO35/36/37はPSRAM専用【一次】— [モジュールDatasheet v1.8](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)（PDF 2026-03-02）
- Quad flash＋Octal PSRAM: flash 120/80/40/20MHz SDR、PSRAM 120/80/40MHz DDR。"120 MHz DDR mode is an experimental feature."（約20℃超の温度変化でクラッシュの恐れ）【一次】— [ESP-IDF v6.1.1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/flash_psram_config.html)
- PSRAMは仮想アドレス32MBまで（flashの命令・rodataと共用）、flashキャッシュ無効中はアクセス不可、DMAは制約あり【一次】— [ESP-IDF v6.1.1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/external-ram.html)
- Wi-Fiスループット（iperf example、単一ストリーム、ASUS RT-N66U、CPU 240MHz 2コア、flash QIO 80MHz）: シールドボックスで UDP RX 88／TX 98、TCP RX 73／TX 83 Mbit/s。Air In LabではUDP 30、TCP 20 Mbit/s【一次】— [ESP-IDF v6.1.1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/wifi-driver/wifi-performance-and-power-save.html)
- ESP-NOW: ペイロードv1.0 250B／v2.0 1470B、peer最大20（暗号化は既定7、最大17）、既定レート1 Mbps（esp_now_set_peer_rate_config()で変更）。"It is not guaranteed that application layer can receive the data."【一次】— [ESP-IDF v6.1.1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/network/esp_now.html)
- ESP-NN: Person Detection（INT8、内部メモリ、240MHz）2300 ms→54 ms。MobileNetV3 Small 26679→729 ms、YOLO11n 130753→1253 ms（80MHz Octal PSRAM、データキャッシュ64KB）。TFLite-Micro側READMEも同値【一次】— [esp-nn](https://github.com/espressif/esp-nn)、[esp-tflite-micro](https://github.com/espressif/esp-tflite-micro)（日付表示なし）
- ESP-DL v3.3.11: int8／int16／混合精度、.espdl形式。READMEに遅延表なし【一次】— [esp-dl](https://github.com/espressif/esp-dl)（news 2026-09-01）

### Gaps
- PIE命令の公式文書（TRM）とESP-DSPベンチ表は未開封（後者は404）。PSRAM帯域のEspressif公式値は未発見（2章の第三者値のみ）。

## 6. Freenove基板・技適・特例制度

### Takeaway
ESP32-S3-WROOM-1 は工事設計認証 201-220052 を保有（Espressif証明書と総務省DBで一致）。Freenove N16R8版も同モジュール系だが、IPEXアンテナ版の存在が文書に書かれているため、現物のシールド刻印確認が必須。刻印があれば特例届出は不要。

### Cited Findings
- 証明書: "Certificate of Radio Equipment in JAPAN No: 201-220052 / 00"、Type designation ESP32-S3-WROOM-1、表示 "R 201-220052"、Telefication、2022-01-24。条件 "PCB antenna, max gain of 3.26 dBi at 2.4 GHz"、有効範囲は "products, which are equal to the one examined"【一次】— [Espressif](https://documentation.espressif.com/ESP32-S3-WROOM-1%20MIC%20Certification.pdf)
- 総務省DB: 番号201-220052、Espressif Systems (Shanghai) Co., Ltd.、型式ESP32-S3-WROOM-1、2022-01-24、Kiwa Nederland B.V.、「相互承認(MRA)による工事設計認証」、第2条第19号および第19号の2【一次】— [総務省API](https://www.tele.soumu.go.jp/giteki/list?SC=1&NUM=201-220052&OF=2&DC=1)（lastUpdateDate 2026-11-30）
- 別型式は別番号: ESP32-S3-WROOM-1U＝201-220894、ESP32-S3-WROOM-2＝020-250321【一次】— [総務省API](https://www.tele.soumu.go.jp/giteki/list?SC=1&TN=ESP32-S3-WROOM&OF=2&DC=4)
- Freenove公式チュートリアル: モジュールはESP32-S3-WROOM-1（PCBアンテナ、IPEXアンテナ版もあると記載）。N8R8（黒基板）とN16R8（赤基板）の2版で "The only difference between these two boards lies in their built-in Flash storage capacity."、"ESP32-S3 WROOM uses CH343 to download codes."、SDスロットは裏面（GPIO38–40、SDMMC 1bit）、OPI PSRAM使用時GPIO35–37不可、GPIO19/20はUSB【一次】— [Freenove docs](https://docs.freenove.com/projects/fnk0085/en/latest/fnk0085/codes/C/Preface.html)（日付表示なし）
- ストア: SKU FNK0085、flash 8MBまたは16MB、PSRAM 8MB、"USB-OTG" と USB書き込み用ポート、カメラ、メモリカードスロット、$19.99（閲覧時売り切れ）【一次】— [Freenove store](https://store.freenove.com/products/fnk0085)
- 公式写真（N8R8版）: USB Type-C×2、EN/RSTとBOOTボタン、LED（ON/TX/RX/IO2）とRGB LED "48"、カメラFPC。シールド刻印は ESPRESSIF／ESP32-S3-WROOM-1／技適マーク＋R 201-220052／FCC ID: 2AC7Z-ESPS3WROOM1／M0N8R8。ピン配置図: WS2812＝GPIO48、USB D−/D+＝GPIO19/20【一次・画像目視】— [Board.jpg](https://raw.githubusercontent.com/Freenove/Freenove_ESP32_S3_WROOM_Board/main/Board.jpg)、[Pinout](https://raw.githubusercontent.com/Freenove/Freenove_ESP32_S3_WROOM_Board/main/ESP32S3_Pinout.png)
- 特例制度（現行）: "使用開始前に開設届出を行ってください"、"届出後は180日以内に廃止し、届出を行ってください"、"事前審査や許可・承認等はありません"、"届出が到達したときから直ちに特例の効力が生じます"、"同じ目的・規格で届出を行えるのは一回限りです"、"技適マークがある場合は、この手続きを行わなくても使用できます"。対象はFCC ID・CEマーク等の外国認証があり、Wi-Fi 2.4GHz帯200mW以下、Bluetooth（2.1以降）200mW以下など。目的は実験・試験・調査の3類型【一次】— [総務省](https://www.tele.soumu.go.jp/j/sys/others/exp-sp/)（本文Last-Modified 2026-07-28）、[判定フロー図](https://www.tele.soumu.go.jp/j/sys/others/exp-sp/dest/GUDS0055_02.png)、届出は [Web届出システム](https://www.denpa.soumu.go.jp/)
- 総務省資料: "法人・個人のいずれも届出可能、手数料なし。同じ規格・目的での単純再延長は不可"、届出件数は令和6年2,170件・令和7年1,833件、"180日そのものの見直しについては法改正を要する"（調査のうえ制度改善を検討）【一次】— [規制改革WG資料1](https://www8.cao.go.jp/kisei-kaikaku/kisei/meeting/wg/2501_04startup/260319/startup12_01.pdf)（2026-03-19）

### Inferences
- 目視確認項目: (1) シールドに "ESP32-S3-WROOM-1"（-1Uや他社互換品でない）、(2) 技適マークと "R 201-220052"、(3) 型番行がN16R8相当（N8R8写真は "M0N8R8"、N16R8の正確な文字列は未確認）、(4) PCBアンテナが無改造で外部アンテナ無し。
- 制度は2026-11-30時点で継続中と判断（公式ページが稼働し180日条件を掲示）。

### Gaps
- カメラ型番、Type-C 2口それぞれの役割の明文、N16R8版の現物刻印、届出アカウントの本人確認要件、2026年3月以降の法改正の有無は未確認。

## 7. 電力測定機器

### Takeaway
ESP32基板（約0.2〜0.5W）はコンセント型では測れず、PPK2かINA系が必要。Mac側はpowermetrics（推定値）と壁コンセント計の併用になる。価格はすべて概算。

### Cited Findings
- Nordic PPK2: 200nA〜1A、分解能100nA〜1mA、100ksps、ソースメータ0.8〜5V、1A時はUSB 2本、デジタル入力8本【一次】— [Nordic](https://www.nordicsemi.com/Products/Development-hardware/Power-Profiler-Kit-2)。価格 ¥17,687（税抜）／¥19,455.70（税込）、在庫1,205【一次】— [DigiKey Japan](https://www.digikey.jp/ja/products/detail/nordic-semiconductor-asa/NRF-PPK2/13557476)（2026-11-30）
- INA219モジュール（Adafruit 904、±3.2A、I2C）¥2,300（税込）、在庫あり【一次】— [秋月電子](https://akizukidenshi.com/catalog/g/g108221/)（2026-11-30、発売2014-08-21）
- INA226: M5Stack 絶縁型ユニット（±1A／±10A）各¥1,606（税込）【一次・検索一覧のみ】— [スイッチサイエンス](https://www.switch-science.com/search?q=INA226)（2026-11-30）
- INA228（SparkFun Qwiic、20bit、0–85V、シャント15mΩ）¥3,080（税込）、売り切れ【一次】— [スイッチサイエンス](https://www.switch-science.com/products/11335)（2026-11-30、発売2026-09-28）
- INA226＋0.1Ω＋Pi Pico自作ロガー（約826Hz）での実例。互換品INA226はゲイン・オフセット較正が必要で、市販USBメータは全基板で0.00A表示だった【一次・測定者本人】— [InsiderLLM](https://insiderllm.com/guides/esp32-p4-vs-s3-energy-per-token/)（2026-10-15）
- Joulescope JS220は販売終了（"The Joulescope JS320 replaces the discontinued JS220."）。JS220は$999、2Msps、0.5nA分解能、macOS対応【一次】— [Joulescope](https://www.joulescope.com/products/js220-joulescope-precision-energy-analyzer)。JS320は$999〜$1,399【二次】— [TestEquity](https://www.testequity.com/product/20021371-JS320-K000)
- 安価なUSBメータ例 FNIRSI FNB58: 表示分解能0.00001V/A、低速ログ2〜100sps、$58.99【二次・未開封】— [FNIRSI](https://www.fnirsi.com/products/fnb58)
- powermetrics: "The tool may also display estimated power consumed by various SoC subsystems, such as CPU, GPU, ANE (Apple Neural Engine). Note: Average power values reported by powermetrics are estimated and may be inaccurate - hence they should not be used for any comparison between devices"。既定間隔5000ms、出力はtext／plist【一次・manページの写し】— [man page mirror](https://keith.github.io/xcode-man-pages/powermetrics.1.html)（manページ日付5/1/12）
- ラトックシステム RS-WFWATTCH2（Wi-Fi）: 標準価格7,800円（税別）、1〜1,500W、精度±3%、0.5W未満は0W表示、リアルタイム1秒、本体ログは1分間隔で約2日・1時間間隔で約2か月、CSV出力可、Windowsアプリあり【一次】— [RATOC](https://www.ratocsystems.com/products/sensor/watt/rswfwattch2/)
- 同 RS-BTWATTCH2（Bluetooth）: 標準価格6,800円（税別）、10〜1500Wで±1%、1秒更新、リアルタイム値は本体に保存されない、CSVはiOS/Androidアプリから、Windows/Macアプリなし【一次】— [RATOC](https://www.ratocsystems.com/products/sensor/watt/rsbtwattch2/)

### Inferences
- ESP32-S3のTXピーク340mA・3.3VはPPK2の範囲内。壁コンセント計は下限1W・精度±1〜3%なのでMac専用。
- powermetricsはSoC内の推定値で、電源損失や周辺機器を含まない。機器間比較には壁コンセント計の値を使うべき。

### Gaps
- 下記まとめ参照。

## 未確認・確認できなかった事項（まとめ）
- Anthropic: transformer-circuits.pub／arXiv著者検索は未実施。TVボックスのSoC・通信方式・推論ソフトは非公開。
- 単体実験: NanoMind-S3、Hackster "TinyTinyLM"（素のESP32で19–42 tok/sとの検索スニペット）、RP2040/Pico、HFの rp2040-tinystory、日本語記事（Qiita/Zenn）、eric-humane・doryiii・llama4microの日付。
- 分散: 2リポジトリの第三者再現とコミット日、動画、MDI-LLMの評価機材。
- 査読: MCUNet、MCUFormer、arXiv:2507.16594、PMC12349209、TU Delft・MIT学位論文、TinyStories各モデルの正確なパラメータ数。
- ESP32-S3: PIE命令の公式文書、ESP-DSP・ESP-DLのベンチ数値、PSRAM帯域の公式値、ESP-NOW v2.0の導入バージョン。
- Freenove: カメラ型番、USBポートの役割明記、N16R8版の現物刻印。
- 技適特例: アカウント発行の本人確認要件、罰則条文の内容、2026年3月以降の改正動向。
- 測定機器: PPK2の秋月・スイッチサイエンス・マルツ価格（スイッチサイエンスはサイト内検索で該当なし、Mouserは503）、INA219/226/228のIC仕様（変換時間・分解能）、INA228 Adafruit版（¥3,135は検索スニペットのみ）、JS320の国内価格、USBメータの国内価格と実サンプリング、SwitchBot・TP-Link Tapo・サンワサプライ等のログ機能、RATOCの実売価格、powermetricsのroot要否とApple Silicon固有のsampler一覧。
