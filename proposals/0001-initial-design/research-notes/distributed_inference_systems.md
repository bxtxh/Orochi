# 分散・協調LLM推論の既存システムと学術研究（2026-11-30時点）

凡例: 【一次】= 一次情報を本調査で開いて確認 / 【二次】= 二次情報のみ / 【未確認】。
確認方法: リポジトリは2026-11-30に `git clone` し commit 履歴・タグ・README/docs を直接読んだ。論文数値は arXiv PDF 全文から。steps/s はバッチ1の逐次生成で tokens/s と同義。予算制約で調査を途中で打ち切ったため、未着手分は末尾に列挙。

## Petals

### Takeaway
連続ブロック単位の pipeline 分割を hivemind/libp2p DHT 上で行う設計。論文の実測は 70B〜176B で 0.8〜2.3 steps/s。2026-11時点で公開 swarm は事実上停止、リポジトリは2024-08以降更新なし。

### Cited Findings
- 【一次】構成: client は embedding のみ保持（BLOOM-176B で重みの3%未満）、server は連続する transformer block を保持。server 側 attention cache + client 側「各ステージへの過去入力」cache の二重 cache。server 障害時は client が代替 server を探し、過去入力を再送して状態復元（1障害あたり O(t) 転送）。経路は ping した latency と server 申告 throughput を重みに最短路（D* Lite）。NAT 越えは libp2p Circuit Relay — [arXiv 2312.08361 §3.2](https://arxiv.org/abs/2312.08361)（NeurIPS 2023, 2023-12-13）
- 【一次】block 選択: server は block と実測 throughput（min(回線, GPU)）を DHT に定期公告。新規 server は throughput 最小の block を覆う連続区間を貪欲に選択。全 server が定期的に再配置を模擬し、全体 throughput が p=20% 以上改善する場合のみ移動（移動は当該 block の attention cache を破棄）。評価は GPU なしの模擬206インスタンスで上限の10〜15%以内 — 同 Appendix D/E
- 【一次】圧縮: BLOOM は 8-bit（LLM.int8）、Llama 2 は 4-bit NF4、hidden state は dynamic blockwise quantization で帯域半減。8-bit の速度低下は batch 1 で約5%（8×A100: 4.18→3.95 tok/s）— 同 §3.5, Table 5
- 【一次】Llama 2 70B（NF4, 3×T4 16GB, client 1）: 1 Gbit/s・RTT<5ms で 2.29 steps/s（系列長128）/ 2.02（2048）、100 Mbit/s・<5ms で 2.29/2.01、100 Mbit/s・RTT 100ms で 1.57/1.44、offloading 0.139 — 同 Table 2
- 【一次】BLOOM-176B（8-bit）: 3×A100 80GB で 1.71/1.54（1 Gbit/s, <5ms）、1.23/1.11（100 Mbit/s, 100ms）。同じ3×A100を1台に載せた Local PP (NVLink) は 2.46/2.28。10×RTX 3090・同時 client 10 で 1.17（1 Gbit/s）→ 1.05（100 Mbit/s）→ 0.34（100 Mbit/s, 100ms）。実環境（欧州+北米14台: 2×3060, 4×2080Ti, 2×3090, 2×A4000, 4×A5000、100〜1000 Mbit/s、4台は firewall 内）で 0.83/0.79 steps/s。offloading 理論上限 0.18 — 同 Table 3（同表は [arXiv 2209.01188v2](https://arxiv.org/abs/2209.01188), ACL 2023 Demo, 2023-03-02 にも）
- 【一次】障害耐性（BLOOM-7.1B, 1080Ti×4 を1筐体, 帯域制限なし）: 障害率0で提案法 11.4 steps/s（再起動方式 17.1 より遅い）、障害率1e-2で 3.38（再起動方式 0.18）— 同 Table 1
- 【一次】著者の言明: 最初の block を持つ server は入力を復元可能（信頼 server 限定か private swarm を推奨、将来 MPC/秘匿ハードウェア）。incentive は未実装（validator が reward point を発行する案）。誤出力対策も提案のみ（validator の抜き打ち検査と ban、複数の独立 chain で出力比較、ACL 版は pledge+hash 公開案）— 同 Appendix H / ACL版 §4
- 【一次】保守状況: 最終 commit 2024-08-25（2022年300件, 2023年201件, 2024年21件, 2025〜26年0件）、最終タグ v2.2.0（2023-09-06）— [repo](https://github.com/bigscience-workshop/petals)。PyPI 最新 2.2.0.post1（2023-11-20）— [PyPI](https://pypi.org/pypi/petals/json)。[health.petals.dev](https://health.petals.dev/) は 2026-11-30 に HTTP 503。monitor の repo は最終 commit 2024-07-24、chat app は 2024-03-17
- 【一次（投稿の存在）/二次（内容）】issue [#624](https://github.com/bigscience-workshop/petals/issues/624)（2025-05-28, monitor が timeout）、[#625](https://github.com/bigscience-workshop/petals/issues/625)（2025-05-28, chat.petals.dev が Request failed）、[#633](https://github.com/bigscience-workshop/petals/issues/633)「Is this project dead?」（2026-09-04）。2026-11-01 の利用者コメントが「public swarm に active node なし」と報告。メンテナの回答は見当たらず
- 【一次】依存の hivemind は細々と継続: 最終 commit 2026-01-05、タグ 1.1.12（2026-01-03）— [repo](https://github.com/learning-at-home/hivemind)

### Inferences
- 同一GPUで比べても分散（1.71）は単一筐体（2.46）より約30%遅い。Petals の利点は速度でなく「載らないモデルを載せる」ことと、offloading 比10倍。
- 誤出力検証・incentive は論文でも未実装の提案どまりで、再利用しても自前実装が必要。

### Gaps
- 公開 swarm の実ノード数（monitor 停止で検証不能）、メンテナの公式見解。

## llama.cpp RPC backend

### Takeaway
`ggml-rpc-server` に ggml の演算を TCP/RDMA で委譲する方式。既定は layer 分割。2026年も活発に開発中だが README は依然「proof-of-concept、fragile and insecure」。

### Cited Findings
- 【一次】main host が `--rpc host:port,...` で静的に列挙した server に演算を委譲。重みと KV cache をローカル・リモート全デバイスへ空きメモリ比で配分、`--tensor-split` で上書き。`-c` でローカル cache（重み再転送回避）。README に障害復旧・動的参加の記述なし — [tools/rpc/README.md](https://github.com/ggml-org/llama.cpp/blob/master/tools/rpc/README.md)（HEAD 2026-11-30）
- 【一次】警告原文: "currently in a proof-of-concept development stage. As such, the functionality is fragile and insecure. **Never run the RPC server on an open network or in a sensitive environment!**" — 同上。2026-03-23 に commit「rpc : RCE patch」— [39bf0d3c](https://github.com/ggml-org/llama.cpp/commit/39bf0d3c)
- 【一次】経緯: RPC backend 追加 2024-05-14、RoCEv2 RDMA 2026-04-15、Apple Thunderbolt 5 RDMA（macOS 26.2以上）2026-08-25、RPC での `-sm tensor`（実験的 tensor parallel）2026-10-06。RPC 関連 commit は 2024年26件、2025年40件、2026年45件 — commit 履歴
- 【一次】公式の設計指針: layer（pipeline）は "Can tolerate slow interconnect speeds"、tensor は "much more bottlenecked by the GPU interconnect speed"、"Pipeline-parallel maximizes batch throughput; tensor-parallel minimizes latency." 複数GPUが単一GPUより遅い場合の原因は interconnect と明記 — [docs/multi-gpu.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)（2026-11-30）
- 【二次（独立ベンチ、チャート画像を直接確認）】Mac Studio M3 Ultra ×4（512GB×2+256GB×2）、llama.cpp (TCP): Qwen3 235B で 20.4（1台）→17.2（2台）→15.2 t/s（4台）、DeepSeek V3.1 671B で 14.8→16.0→14.6、Kimi K2 Thinking で 18.5（2台）→16.4（4台）。量子化と TCP の物理リンクは記事本文に明記なし。機材は Apple 貸与 — [Jeff Geerling, 2025-12-18](https://www.jeffgeerling.com/blog/2025/15-tb-vram-on-mac-studio-rdma-over-thunderbolt-5)

### Inferences
- layer 分割 RPC は台数を増やすと単一ストリームが遅くなる（上記で最大−25%）。信頼できない volunteer 網にそのまま晒せる設計ではない。

### Gaps
- 公式ベンチ数値は README になし。RDMA PR 内の測定値は未確認。

## exo (exo-explore/exo)

### Takeaway
2025-12-18 に 1.0 として全面書き直し。MLX 専用で実質 Apple Silicon クラスタ向け。公式ベンチ自身が「1台に載るなら台数追加で単一リクエストは遅くなる」と明記。

### Cited Findings
- 【一次】構成（HEAD 2026-11-06）: Router（zenoh pub/sub、2026-06-03 に libp2p から移行）、Worker、Master（配置）、Bully algorithm の master 選出、event sourcing。sharding は Pipeline / Tensor、instance は MlxRing（TCP）/ MlxJaccl（RDMA）— [AGENTS.md / README](https://github.com/exo-explore/exo)
- 【一次】backend は MLX のみ。macOS は GPU、Linux は "Currently, exo runs on CPU on Linux"。Tier 1 は Apple Silicon のみ。同一バージョン・同一 build でないと参加不可、"A Mac and a Linux machine don't join each other" — 同 README / PLATFORMS.md
- 【一次】RDMA over Thunderbolt 5: macOS 26.2以上、Recovery で `rdma_ctl enable`、全台相互直結が必要、OS バージョン完全一致 — 同 README
- 【一次】ライセンス Apache-2.0。最新タグ v1.0.71（2026-04-23）、最終 commit 2026-11-06。2026-06〜09 は計5 commit と停滞し、10月108件・11月64件で再開 — commit 履歴
- 【一次】公式ベンチ（1.0 以前の pipeline 実装、LLaMA 3.2 3B、M4 Pro 24GB、量子化・リンク種別の記載なし、ページに日付なし）: 単一リクエスト 49.3 TPS（1台）→44.4（2台）→39.7（3台）。複数リクエスト合計 49.3→95.7→108.8（3台で2.2倍）。原文 "If a model fits on a single device, adding more devices will actually decrease single-request performance due to network overhead"、"Network latency, not bandwidth, is typically the bottleneck" — [blog.exolabs.net/day-1](https://blog.exolabs.net/day-1/)
- 【二次（exo が repo に同梱する独立ベンチ画像を直接確認）】Exo (RDMA, tensor parallel), M3 Ultra Mac Studio ×4: Qwen3 235B（README 表記 8-bit）19.5（1台）→26.2（2台）→31.9 t/s（4台）、DeepSeek V3.1 671B（8-bit）21.1→27.8→32.5、Kimi K2 Thinking（4-bit）21.6（2台）→28.3（4台）— [docs/benchmarks/jeffgeerling](https://github.com/exo-explore/exo/tree/main/docs/benchmarks/jeffgeerling)（2025-12-18）。同記事は RDMA の不安定さ（"When it doesn't..."）も報告
- 【未確認】README の "up to 1.8x speedup on 2 devices and 3.2x speedup on 4 devices"、"99% reduction in latency" は条件の記載なし。確認できた実測は4台で1.5〜1.6倍
- 【一次】離脱処理（2026-11-05/06 の commit）: ユーザー要求を deployment として記録し reconciler が再配置。離脱は NodeLeft で即時に instance 削除、30秒の猶予後に再配置。進行中の chat は "a device left" で終了（KV 移行なし）。RDMA instance は TCP ring に fallback。従来は "48-61 manual relaunches in 2 h of churn on a 5-node cluster" — [80bc010](https://github.com/exo-explore/exo/commit/80bc010), [1d72c2a](https://github.com/exo-explore/exo/commit/1d72c2a)

### Gaps
- GPU/Linux 混在クラスタでの実測は存在を確認できず。

## distributed-llama (b4rtaz)

### Takeaway
各層を水平分割する tensor parallel 型。遅い CPU を GbE でつなぐと4台までは速くなるが、8台では同期コストで逆転した実測を作者自身が公開。

### Cited Findings
- 【一次】root が重みを読み worker に slice を配布、各 node が各層の自分の断片を計算し毎層同期。制約: node 数は 2^n、上限は KV head 数、量子化は q40 重み+q80 buffer（または f32）のみ。C++、Linux/macOS/Windows、ARM・x86 AVX2、Vulkan は実験的。MIT。v0.17.1（2026-11-10）、最終 commit 2026-11-17 — [README](https://github.com/b4rtaz/distributed-llama)
- 【一次（作者の自己計測、査読なし）】Raspberry Pi 4B 8GB、Q40/Q80、GbE（TP-Link LS1008G）、16サンプル。Llama 2 7B: 1312.50 ms/token（1台）→793.69（2台）→494.00（4台）→588.19（8台）。同期時間 1.81→52.50→34.06→289.75 ms。Llama 2 13B: 848.19（4台）→1114.88（8台）。Llama 2 70B は8台のみで 4842.81 ms（推論2121.94+同期2719.62）。1 token あたり同期データ（7B）: 1112 kB（2台）→2830→6008 kB（8台）— [report.pdf](https://github.com/b4rtaz/distributed-llama/blob/main/report/report.pdf)（2024）
- 【一次（同上）】Raspberry Pi 5 8GB（v0.3.1）: Llama 2 7B 2.26 t/s（1台）→2.92（2台）→4.56 t/s（4台）。GCP c3d-highcpu-30 VM: Llama 2 70B 909.69→501.38→293.06 ms/token（1/2/4台）— [README v0.11.0](https://github.com/b4rtaz/distributed-llama/blob/v0.11.0/README.md)（2024-11-21）
- 【一次（第三者計測）】Wi-Fi の異種4台では Llama 3-8B が 1150 ms/token（同条件の単機 llama.cpp は 15 ms）— [arXiv 2504.08791 Table 4](https://arxiv.org/abs/2504.08791)

### Gaps
- Mac mini M4 Pro ×4 の Discussion #147 の数値は未確認。

## prima.cpp（Halda scheduler）

### Takeaway
ICLR 2026 poster として査読済み。「5〜17倍」はメモリ不足で disk swap に陥った単機 llama.cpp との比較で、小型モデルでは Halda が1台だけを選び単機と同速になる。

### Cited Findings
- 【一次】査読: PDF 冒頭 "Published as a conference paper at ICLR 2026"、ICLR 公式ページは Poster — [arXiv 2504.08791v3](https://arxiv.org/abs/2504.08791)（2026-07-04）、[ICLR](https://iclr.cc/virtual/2026/poster/10008093)
- 【一次】設計: llama.cpp 派生、ring 状に1 token あたり複数周する pipelined-ring parallelism と mmap prefetch、Halda が CPU/GPU 性能・RAM/VRAM・disk 速度・OS・回線を入力に ILP で層配分。1層以下しか割り当たらない弱いデバイスは除外。scheduling は4〜32台で 10〜12 ms — 同 §3, A.12
- 【一次】実測（Q4K、Mac M1・i9+RTX 3070・i9+RTX 2080Ti・Mate40Pro、Wi-Fi 320〜610 Mbps、3〜7 ms）: Llama 3-70B で llama.cpp（単機、disk offload）10120 ms/token、prima.cpp 674 ms、exo と dllama は OOM。8B は llama.cpp 15 ms = prima.cpp 15 ms（1台のみ使用）、exo 263 ms。30B は 202 対 72 ms — 同 Table 4
- 【一次】speculative decoding 併用: Qwen-2.5-32B 38±5 ms（約26 tok/s）、Llama 3.3-70B 442±11 ms — 同 Table 10（testbed 条件は未精読）
- 【一次】台数: 70B で3台構成が6台構成より低 TPOT、"more devices do not always result in faster inference" — 同 A.7
- 【一次】回線感度（Llama-3-70B Q4K、Mac×2・RTX 4090 laptop・tablet、Wi-Fi、基準 RTT 94 ms）: 帯域は約50 Mbps 未満を除き影響小、RTT 100→200 ms で TPOT +68% — 同 A.17
- 【一次】repo は [OpenCPIL/prima.cpp](https://github.com/OpenCPIL/prima.cpp)（MIT）。2026-06-30 に初回 import、計9 commit、最終 2026-09-01。旧 Lizonghang/prima.cpp は 2026-11-30 に clone 不可。Windows 未対応、Android は Termux

### Gaps
- 離脱・参加は設計記述のみで定量評価を確認できず。sufficient な単機との比較なし。

## その他のシステム

### Cited Findings
- 【一次】Cake (evilsocket): Rust、layer 分割、mDNS 発見、VRAM 比で層配分、HMAC 認証のみで通信は平文。"experimental code"。ライセンスは非 OSI の FAIR License（事業利用は契約要）。commit は 2026-03 に981件集中、最終 2026-04-24。公開ベンチは単機のみ（Qwen2.5-0.5B, RTX 3080 laptop で 184 tok/s、ollama 421 tok/s, 2026-03-18）— [repo](https://github.com/evilsocket/cake)
- 【一次】Parallax (Gradient): Apache-2.0、pipeline 分割、P2P は Lattica、GPU は SGLang/vLLM、Mac は MLX LM。最終 commit 2026-07-01、最終タグ v0.1.2（2025-12-02）— [repo](https://github.com/GradientHQ/parallax)。論文（査読記載なし）は RTX 5090×5+RTX 4090×2（データセンター間、平均10 ms）、Qwen3-32B で HexGen 比 0.40 対 0.11 req/s。単機比較なし — [arXiv 2509.26182](https://arxiv.org/abs/2509.26182)（2025-09-30）
- 【一次（活動のみ）】AI Horde 最終 commit 2026-11-29・v6.0.0（2026-11-09）、WebLLM v0.2.89（2026-11-17）、MLC-LLM 最終 commit 2026-11-21、LocalAI v5.1.0（2026-11-29）、GPUStack v2.3.1（2026-11-11）— 各 repo の commit 履歴

### Gaps
- 上記5件の分散方式の中身は未確認（末尾参照）。

## 学術研究

### Cited Findings
- 【一次】EdgeShard: DP でデバイス選択と分割を同時最適化。full-precision Llama2、Jetson AGX Orin×12+Orin NX×2+RTX 3090×1、source–cloud 間 1 Mbps・他 50 Mbps。7B は Edge-Solo 140.34 ms/token → 75.88 ms（速い RTX 3090 への offload による）、70B は 3086.43 ms/token。1 Mbps で均等2分割は単機より遅い（227.35 ms）。arXiv 上は "Under review" — [arXiv 2405.14371](https://arxiv.org/abs/2405.14371)（2024-05-23）
- 【一次】TPI-LLM: tensor parallel の律速は "link latency, not bandwidth"。模擬8台（各8 core・8GB、300 Mbps、1 ms）、FP32 で Llama 2-70B 26.1 s/token。arXiv 上は査読中 — [arXiv 2410.00531](https://arxiv.org/abs/2410.00531)（2024-10-01）
- 【一次】Helix (ASPLOS 2025): max-flow/MILP で異種GPUの配置と経路。TP は "significant overhead in high-latency networks" で node 内限定と記述 — [arXiv 2406.01566](https://arxiv.org/abs/2406.01566)
- 【一次】DeServe: "achieving competitive low latency compared to a centralized serving system is challenging due to inherent network latency issues" とし offline throughput に特化 — [arXiv 2501.14784](https://arxiv.org/abs/2501.14784)（2025-01-04）
- 【一次】分散 speculative decoding の批判的分析: server が両モデルを持てるなら co-located SD の方が低遅延。DSD は RTT 60 ms 未満、SpecEdge は 50 ms 未満でのみ優位と整理。利点は多テナント時の server 容量 — [arXiv 2606.25091v2](https://arxiv.org/abs/2606.25091)（2026-09-05）。SpecEdge 自身の主張は server throughput 2.22倍、token 間遅延 −11.24% — [arXiv 2505.17052](https://arxiv.org/abs/2505.17052)
- 【一次（abstract のみ）】P2P 分散推論の改竄検出（canary 入力の activation 偏差、著者主張 AUROC 1.0、preprint）— [arXiv 2607.19490](https://arxiv.org/abs/2607.19490)（2026-07-21）
- 【一次（書誌のみ）】Galaxy (INFOCOM 2024, 2405.17245)、Jupiter (INFOCOM 2025, 2504.08242)、LinguaLinked (2312.00388)、MDI-LLM (2505.18164)、DSD (2511.21669)、PipeSD (ICML 2026, 2605.13319)、FrugalGPT (2305.05176)、Hybrid LLM (ICLR 2024, 2404.14618)、RouteLLM (2406.18665)、survey: 2407.18921 (IEEE COMST)、2505.01821 (IEEE ComST)、2507.16731、2510.13890 — arXiv API で存在・題名・日付を確認

## 根本問題: 1モデルの分割で単一ストリームは速くなるか

### Takeaway
確認できた公開実測の範囲では、十分な単機に載るモデルを pipeline/layer 分割して速くなった例はない。tensor parallel は極低遅延リンクでのみ、台数に対し劣線形に速くなる。分割の利得は容量と複数リクエスト throughput。

### Cited Findings（数値の出典は各節）
- 【一次】pipeline: exo 公式 49.3→39.7 TPS（3台、−19%）。Petals 同一GPUで 2.46→1.71 steps/s（−30%）。prima.cpp 論文で exo 263 ms 対 単機 15 ms。
- 【二次】layer 分割 RPC: 20.4→15.2 t/s（4台）。同じ機材で tensor parallel+RDMA は 19.5→31.9 t/s（4台で1.64倍）。
- 【一次】tensor parallel の限界: dllama は4→8台で 494→588 ms と悪化。Wi-Fi では 8B で単機の約77倍遅い。
- 【一次】遅いリンク: Petals は RTT 100 ms 追加で 1.71→1.23、多段（10台・10 client）では 1.05→0.34 steps/s。帯域 1 Gbit→100 Mbit は単一ストリームにほぼ無影響。prima.cpp は RTT 倍増で +68%。
- 【一次】遅い node: prima.cpp は弱い端末を除外した方が速い（3台>6台）。ただしメモリが極端に不足する場合は弱い端末の追加で TPOT が約半減した例もある（A.7）。
- 【一次】例外: 単機が disk/RAM offload を強いられる場合は分割が勝つ（Petals 10倍以上、prima.cpp 15倍）。

### Inferences
- 律速は帯域でなく往復遅延×1 token あたりの通信回数。pipeline は段数回、tensor parallel は層数×2回程度の同期が要るため、WAN 上の volunteer 網で単一ストリームを高速化する根拠は見当たらない。

## 動的割当・再配置とセッション/KV復旧

### Cited Findings
- 【一次】Petals: DHT 公告+貪欲な区間選択+閾値20%の再配置。セッション復旧は client 側入力 cache の再送。確認できた中でセッション単位の復旧を実装・評価しているのはこれのみ。
- 【一次】Parallax: 参加時は bottleneck 層へ貪欲割当、離脱時は割当解除と DHT key 失効。pipeline 欠損か負荷の変動係数超過で全体再配置。256 GPU で 8.55 ms（計算時間のみ）— arXiv 2509.26182 §3.4
- 【一次】exo: master 選出+reconciler で再配置、進行中 chat は終了。prima.cpp: 待ち行列が空のとき Halda を再実行、"no migration of KV caches or model weights occurs"。llama.cpp RPC・dllama・Cake: 静的構成で復旧機構の記載なし。

## 再利用可能性

### Inferences（上記の一次確認事項に基づく評価）
- 再利用しやすい実装: llama.cpp（C/C++、活発、Metal/CUDA/Vulkan、ただし RPC は非公開網前提）、distributed-llama（MIT、C++、小型デバイス実績、制約多い）、Parallax（Apache-2.0、Python、2026-07以降停滞）。
- 設計のみ参考: Petals（MIT だが2年以上無保守、PyTorch 依存）。client 側再送、throughput 公告、bottleneck 被覆、閾値つき再配置は移植価値が高い。
- 条件付き: exo（Apache-2.0 だが Apple Silicon・同一 build 前提）、prima.cpp（MIT、査読済みだが repo は9 commit）。Cake は非 OSI ライセンスで事業利用不可。
- マイコン級を参加させるシステムは確認できた範囲に存在しない。異種混在では「分割」より「弱い端末の除外」「routing/cascade」「draft 役への割当」が実測と整合する。

## 未確認・確認できなかった事項

- Petals: 公開 swarm の実ノード数、メンテナの公式見解、README の「Llama 2 70B で最大6 tok/s、Falcon 180B で最大4 tok/s」の測定条件（論文値 2.29 steps/s と不一致）、Llama 3.1 405B の実測。
- exo: README の 1.8倍/3.2倍・99% の条件、day-1 記事の公開日と量子化、DGX Spark 併用構成の記事。
- llama.cpp: RPC の公式ベンチ、RDMA PR 内の測定値、Geerling 計測の量子化と TCP の物理リンク、本体 LICENSE（prima.cpp の継承文面から MIT と推定、直接は未開封）。
- distributed-llama Discussion #147、prima.cpp の OpenReview 査読内容と Hy4 770B ブログ。
- EdgeShard の査読付き掲載先（IEEE IoT Journal との記憶はあるが未確認）、TPI-LLM・Parallax 論文・SpecEdge の採否、DSSD の "ICML 2025" が本会議か workshop か。
- AI Horde の構造（whole-model worker であること）、LocalAI の P2P/federated mode、GPUStack の分散推論、MLC-LLM/WebLLM の詳細: repo の活動のみ確認。
- 2025〜2026年の他の新規システム（dnet、Prime Intellect の pipeline 推論、Kalavai 等）は記憶上の名前のみで未調査。
- cascade/routing 論文と survey 各本の中身、Galaxy/Jupiter/LinguaLinked/MDI-LLM の数値条件、hivemind のライセンス。
- 十分な単機と分割構成を同一モデル・同一量子化で比較した査読付き実測（WAN 条件）は見つけられなかった。
