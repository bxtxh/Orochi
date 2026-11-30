# トークン・インセンティブ型 分散コンピュート/分散AIネットワーク比較(2026-11-30時点)

**凡例** 【一次】=一次資料(公式docs・ガバナンス提案・arXiv・リポジトリ・公式リリース)を開いて確認/【二次】=開いて確認したが二次資料のみ/【未確認】=検索スニペットのみ・取得失敗・矛盾(末尾に集約)。〔主張〕=プロジェクト自身の主張で独立実証なし、〔独立〕=第三者による測定。「閲覧」=日付のないページを2026-11-30に閲覧。トークン価格は意図的に除外。

**注意** 調査は利用上限で打ち切り。Messari のレポート本体は開けず(messari.io → app.blockworks.com へ301、HTTP 429)、Messari 由来の数値はすべて二次経由。利益相反: CoinDesk Research は io.net 委託、FalconX 共著者は SubnetStats 所有、Own Your Mind(以下 OYM)は AKT・GRASS 保有を開示。公式資料の利用実績値はすべて〔主張〕として扱う。

## 1. ネットワーク別の記録(対象・作業単位・検証・計測・トークン・支払者・最低HW・状況・批判)

### Takeaway
本番で報酬に結び付いている「検証」は、TEE attestation(Chutes・Targon・Ritual・Cocoon)か稼働・性能チェック(io.net の PoW、Aethir Checker、Render proof-of-compute)で、再実行型(Verde)や訓練検証(Psyche)が本番の報酬決定に使われている証拠は見つからなかった。作業単位はほぼすべて「1台で完結する推論」か「GPU/コンテナの時間貸し」で、供給側収入の大半は顧客支払ではなく emission である。

### Cited Findings

**Gensyn**(検証付きML実行。現在の本番アプリは AI 決済の予測市場 Delphi)
- 【一次】Verde: 複数 provider に委任し不一致箇所だけを仲裁、"with a guarantee of obtaining the correct result if at least one of them is honest"。RepOps が浮動小数点の演算順序を固定しハード間で bitwise 再現。overhead は "practical" とのみ〔主張〕 — [arXiv 2502.19405](https://arxiv.org/abs/2502.19405)(2025-02-26)
- 【一次】現行 docs の作業単位は REE(同一 model・入力→同一出力、receipt 発行)。receipt が保証するのは "reproducibility of computation, not the correctness of inputs" で、weights や実行マシンは証明しない。docs 索引に Verde・staking・slashing・ノード要件のページは無い。RL Swarm は paused("No official swarms are running at this time")、BlockAssist/CodeAssist は sunset、Delphi が Testnet/Mainnet で稼働 — [receipts](https://docs.gensyn.ai/tech/ree/receipts.md)、[testnet overview](https://docs.gensyn.ai/testnet/overview.md)、[索引](https://docs.gensyn.ai/llms.txt)(閲覧)
- 【二次】mainnet 2026-04-22、TGE 2026-04-29、供給 10B 固定("no inflation")、TGE 時流通 13.08%、"No pure airdrop"(public sale 3%+testnet rewards 2%)。testnet 230,000+ model trainings、Delphi 87,000+ traders〔主張〕。revenue の記載なし — [Binance Research](https://www.binance.com/research/projects/aigensyn)(2026-05-26)
- 【一次】セールは English auction(供給の3%)。testnet 参加度に応じ 2% pool から bonus。testnet "2,000,000+ AI models trained"・"165,000+ users"〔主張。上の 230,000+ と不一致〕 — [Gensyn Foundation リリース](https://www.aap.com.au/aapreleases/cision20251215en47107)(2025-12-15)

**Bittensor**(作業は subnet ごとに定義。TAO 上限 21M)
- 【一次】初回 halving(2025-12)後は 0.5 TAO/block(約3,600 TAO/日)。subnet の alpha は owner 18%/miners 41%/validators+stakers 41%。subnet 間配分は EMA price 比に (1 − MinerBurned) を掛け、32番目の share を中点とする gate を通す。Yuma Consensus は stake 加重中央値(kappa≈0.5)を超える weight を clip し、bonds(EMA)で validator 配当を決める。weight を付けられるのは stake weight 上位 128 のみ — [docs](https://www.bittensor.com/docs/concepts/emissions)(閲覧)
- 【二次】配分ルールは 2025-02〜2026-06 の16か月で3方式: dTAO 価格連動 → Taoflow(net stake flow の EMA、2025-11)→ root proportion × price EMA ×(1 − miner_burn)。Taoflow は「自 subnet を買って boost を得る→売る→別の自 subnet へ回転」の arbitrage を許したと説明 — [FalconX](https://www.falconx.io/newsroom/state-of-bittensor-subnet-adoption-trends-network-mechanics-and-covenants-departure)(2026-05-13)、[TAO Daily](https://taodaily.io/taoflow-is-gone-as-bittensor-ships-its-biggest-emission-mechanism-overhaul-yet/)(2026-06-23)
- 【一次】Chutes(SN64、serverless 推論): "The chutes network is now TEE-exclusive"。GPU worker は Intel TDX confidential VM 必須で旧 GraVal は廃止。報酬は7日間の compute time 合計+初回提供 bounty。bare metal・固定 IP 必須(Runpod/Vast 不可)、GPU は a10/t4〜8×H100、control node は 4 cores/32GB — [chutes-miner README](https://raw.githubusercontent.com/chutesai/chutes-miner/main/README.md)(閲覧)
- 【二次】Targon(SN4): Intel TDX+NVIDIA Confidential Computing。attestation を担う TVM orchestration 層は非公開。ARR 約$10.4M はチーム申告で未監査〔主張〕、名前の出た顧客は Bittensor 内のチームのみ、emission share は 4.63%(2026-09-22)〔独立〕 — [OYM](https://ownyourmind.pages.dev/tokenomics/targon-bittensor-confidential-compute/)(2026-04-10、更新 2026-10-06)。【一次】設計論文は abstract に実験結果なし — [arXiv 2607.21865](https://arxiv.org/abs/2607.21865)(2026-07-23)
- 【一次】〔独立〕64 subnets の on-chain データ分析: 報酬は "overwhelmingly driven by stake" で品質と報酬が不整合、stake・報酬の集中が顕著 — [arXiv 2507.02951](https://arxiv.org/abs/2507.02951)(2025-06-29)
- 【二次】128 subnets 中 67 が miner incentive の 99%+ を burn(2026-04-16)。TAO の約70%が staking。subnet の7日取引高の1/3超が上位20保有者 — FalconX(同上)
- 【二次】2026-04-09、Covenant AI(72B モデルの分散 pre-training を実施)が離脱。"decentralization theatre" と批判し、3人 multisig の実効支配と emission 停止を主張。Steeves は "I do not have the ability to suspend emissions" と否定しつつ当該 subnet の alpha 売却は認めた — [The Block](https://www.theblock.co/post/396959)(2026-04-09)、[The Block](https://theblock.co/post/397028/bittensor-co-founder-denies-suspending-subnet-emissions-after-covenant-ai-exit)(2026-04-10)。稼働中の chain に council/voting body はなく、特権操作は単一の administrator key — [OYM](https://buttondown.com/ownyourmind/archive/whose-hard-cap-is-actually-in-the-code/)(2026-08-19)

**Akash**(container/GPU lease の marketplace)
- 【一次】BME(AEP-76、Mainnet 17、2026-03-23): tenant が AKT を burn して譲渡不可・USD 連動の ACT を mint、決済時に ACT を burn して provider へ AKT を支払う(vault 優先、不足分のみ新規 mint)。collateral ratio 0.95 で警告、0.90 で mint 停止。価格急落時は新規 mint でインフレ化し得ると仕様が明記 — [AEP-76](https://akash.network/roadmap/aep-76/)(2025-09-21 作成、2026-03-23 Final)、[Akash blog](https://akash.network/blog/what-burn-mint-equilibrium-means-for-akash/)(2026-03-18)
- 【一次】Homenode の対象は RTX 3090/4090/5090・RTX Pro 6000 の desktop/server(mobile-only 不可)。fee 30%。stake の記載も計算結果の検証機構の記載もない。RTX 5090 で年約$2,698(稼働80%、$0.55/hr)〔主張〕 — [Homenode](https://homenode.akash.network/)(閲覧)
- 【二次】Q1 2026: lease revenue $253,250(前期比 −45%)、new leases 43,540、平均 GPU 使用 84/利用可能 334、BME burn 53,520 AKT(〜03-31) — [Crypto Daily](https://cryptodaily.co.uk/2026/06/akt-after-ai-rally-decentralized-compute-utilization)(2026-06-03、Messari 引用)。平均 active providers 58 — OYM(2026-08-19、Messari 引用)。【一次】〔主張〕累計 compute spend が 2026 年 Q1 中に$5M を超えた — [Akash Q1 report](https://akash.network/blog/akash-network-q1-2026-report/)(2026-04-01)

**Render**(rendering job+AI compute job)
- 【一次】顧客は USD か RENDER で credit を購入し、job 後に 95% で市場から RENDER を買って burn、5% は OTOY。検証は benchmark と定期 proof-of-compute(GPU availability・VRAM・PCIe・温度・software integrity)。報酬は job 分 25 RENDER × multiplier × 稼働時間/168(RTX 4090=1、H200=5.0)+availability 分 2 RENDER/epoch(uptime 比例)。stake 不要(収益の最初の$100 を留保)。RTX 4090/5090・H100 等、Apple 除外、100/75 Mbps、Linux — [RNP-021](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-021.md)(2025-11-04、Implemented)
- 【一次】emission は burn 量に連動しない定額 mint で、初期5年に front-load。Year 2 は 5,905,580 RENDER(月 492,132) — [RNP-001](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-001.md)(06-09-2022)、[Knowledge Base](https://know.rendernetwork.com/basics/burn-mint-equilibrium)(閲覧)
- 【二次】2026-07 の burn は 105,025 RENDER($160,008、うち最大の1件が$71,998)。YTD 純増 +2,878,319 RENDER。2026-12 に月 380,284 へ減額予定 — [KuCoin 転載の @NEWRenderBurn](https://www.kucoin.com/news/insight/RENDER/6a6de0789bd794000857627b)(2026-08-01)

**io.net**(時間貸し GPU/cluster)
- 【一次】毎時の Proof-of-Work(最大15分/時)で実機か・申告どおりの性能と VRAM かを確認、失敗で "Not Block Reward Ready" — [docs](https://io.net/docs/guides/workers/proof-of-work)(閲覧)。stake は 200 IO × max(1, multiplier)/GPU(H100=10、4070=0.25)、14日 cooldown、spoofing 等で slash→1か月の再審後 burn — [docs](https://io.net/docs/guides/staking/io-staking)(閲覧)
- 【二次】上限 800M、うち 300M が supplier 報酬(約20年)。旧方式は年 12.6% から逓減する固定 schedule。IDE(2026-06-11): 報酬を USD 建て目標にし、sustainability ratio(network earnings÷supplier payouts)が1以上なら emission の 50% 以上を burn。"earnings 約$13M に対し block rewards 約$4.5M"、"AWS より約70%安い"〔主張〕 — [CoinDesk Research](https://coindesk.com/research/the-incentive-dynamic-engine-a-new-era-for-io-net-tokenomics)(2026-06-12、io.net 委託)
- 【二次】〔独立・単一ソース〕explorer 上の per-epoch emission は flat で需要連動部分は未稼働。on-chain の client purchases は supplier 支払の約3%で、burn の原資は実質 emission — [OYM](https://buttondown.com/ownyourmind/archive/what-ionets-new-token-burn-actually-runs-on/)(2026-06-22)
- 【二次】2024-04、報酬目当ての Sybil: "~1.8M fake GPUs attempting to connect" — [The Block](https://www.theblock.co/post/291315/solana-based-depin-io-net-ceo-claims-network-was-attacked-in-detailed-postmortem)(2024-04-28)

**Aethir**(GPU container 貸し)
- 【一次】Checker が heartbeat(毎分)・QoS(毎分)・capacity(日次)を検査。host の stake は K-value × coefficient(2025-12-22 時点で H100 45,095 ATH、RTX 4090 6,324 ATH)。coefficient は前月の全体平均月次 revenue に連動し週次再計算。slashing: 日次 offline 30分超で service fee 没収、月次 uptime 70%未満または spec 不一致で stake 100%。没収分は tenant 補償 pool。供給 42B。compute reward の emission 詳細は "will be released in the near future" のまま — [checker](https://docs.aethir.com/checker-guide/what-is-the-checker-node/how-do-checker-nodes-work)、[staking](https://docs.aethir.com/aethir-cloud/aethir-cloud-host/operational-requirements-for-cloud-hosts/staking-as-cloud-host/staking-parameters.md)、[slashing](https://docs.aethir.com/aethir-cloud/aethir-cloud-host/operational-requirements-for-cloud-hosts/slashing-mechanism.md)、[emissions](https://docs.aethir.com/aethir-tokenomics/compute-reward-emissions.md)(閲覧)
- 【二次】〔独立・単一ソース〕service fee を払ったアドレスは累計 61。USD 建て fee は Q1→Q2 2026 で約41%減。建設パートナーの Axe Compute が最大供給の約15%を保有・権利保有。burn と可変 fee は計画のみで未 deploy — [OYM](https://buttondown.com/ownyourmind/archive/aethir-hired-its-own-biggest-holder/)(2026-09-01)

**その他**
- **Golem**【一次】VM task を per CPU/h で provider が値付け。Linux x86-64+nested virtualization(ARM/macOS 不可)。選定は reputation・価格等で、結果検証の記載なし、"No earnings are guaranteed" — [provider FAQ](https://docs.golem.network/docs/providers/provider-faq)(閲覧、©2026)。2025-10 以降の blog は3本で、GPU provider 関連は 2024 年が最後 — [blog](https://blog.golem.network/)(閲覧)
- **Hyperbolic**【一次】PoSP: sampling と game theory による検証、"Our protocol has a pure strategy Nash Equilibrium, compelling rational participants to act honestly"。rational 前提で、abstract に collusion 対策・実装証拠なし — [arXiv 2405.00295](https://arxiv.org/abs/2405.00295)(v1 2024-05-01、v3 2025-05-31)
- **Prime Intellect**【一次】TOPLOC: 中間 activation の locality-sensitive hash で model/prompt/precision の改変を検出、proof は 258 bytes/32 tokens、"no false positives or negatives in our empirical evaluations"〔主張〕 — [arXiv 2501.16007](https://arxiv.org/abs/2501.16007)(2025-01-27)。【二次】protocol は Base Sepolia testnet で testnet token の stake/slash のみ(実資金なし) — [Galaxy](https://www.galaxy.com/insights/research/decentralized-ai-training)(2025-09-15)。2026-07 に顧客 6,000+・annualized revenue $100M+〔主張〕、事業は per-token 課金の compute marketplace/訓練 platform。INTELLECT-2 の inference worker は RTX 3090×4 で足りる — [Latent Space wiki](https://latent.space/wiki/prime-intellect/)(2026-09-17 時点)
- **Nous Psyche**【一次】Solana 上の coordinator、witness が Bloom filter で他 client を検証(false positive あり)。"We've developed a theoretical model for verification, but a practical implementation is still an open problem."、permissioned testnet から開始 — [Nous](https://nousresearch.com/nous-psyche/)(2025-05-14)。重点を "from provability to performance" へ移行 — [Nous](https://nousresearch.com/the-next-phase-of-psyche)(2025-09-29)。【二次】報酬機構は訓練 run で未使用 — Galaxy(同上)
- **Ritual**【一次】AI 推論は1つの TEE executor で実行し attestation を on-chain 登録、"The block builder only accepts results from registered executors with valid attestations"。replication しない理由はコストと GPU 浮動小数点の機種差。genesis に executor whitelist — [docs](https://docs.ritualfoundation.org/)(閲覧)。【二次】mainnet・TGE は 2026-10-26、初期 10B・上限なし・年約5% issuance・base fee burn、airdrop 0.5%(Infernet node operator 等) — [KuCoin blog](https://www.kucoin.com/blog/ritual-mainnet-ritual-tokenomics-airdrop)(2026-10-27)
- **Inference.net(旧 Kuzco)**【一次】devnet docs は HTTP 301 で x.com/inference_net へ転送(2026-11-30 に直接観測) — [devnet docs](https://docs.devnet.inference.net/epoch-3/staking)
- **Nesa**【一次】BSNS で model を分割し異種ノードへ配分、TEE 併用、consumer-grade hardware 対象 — [arXiv 2407.19775](https://arxiv.org/abs/2407.19775)(2024-07-29、査読不明)。miner は Distributed(swarm 参加)/Non-distributed。最低 multi-core CPU・4GB RAM・50GB、software は beta、miner の stake 記載なし — [docs](https://docs.nesa.ai/nesa/run-a-nesa-node/prerequisites)(閲覧)。【二次】mainnet 2026-05-09、TGE 2026-06-24 頃、genesis 1B、inflation 約8%→下限1.8%。"8.5M daily on-chain inference requests"・"170,000 miners" は自己申告、revenue 非公開 — [Our Crypto Talk](https://ourcryptotalk.com/blog/ai-needs-private-inference-can-nesa-deliver)(2026-11-16)
- **Gradient / Parallax**【一次】pipeline-parallel で layer を異種 GPU/Mac(MLX・vLLM・SGLang)に割り当て、Apache-2.0。検証・trust model・token の記載なし — [GitHub](https://github.com/gradientHQ/parallax)(閲覧)。"real volunteer nodes" で評価、untrusted node は扱わない〔主張〕 — [arXiv 2509.26182](https://arxiv.org/abs/2509.26182)(2025-09-30)
- **2026年の新顔**【一次】Cocoon(TON): "enables running AI models in trusted execution environments, while earning TON cryptocurrency for compute services"、VM image の checksum を再現可能 — [GitHub](https://github.com/TelegramMessenger/cocoon)(閲覧)。【二次】Ambient: inference を work とする PoW chain、Proof of Logits、token なし、"134 billion tokens" 提供〔主張〕 — [Crypto Briefing](https://cryptobriefing.com/ambient-layer-1-blockchain-ai-inference/)(2026-09-04)。Akash Homenode open beta(2026-08-11、OYM 2026-08-19)、Render×Salad(下記2)

### Inferences
- 実資金の staking+slashing が本番稼働しているのは io.net と Aethir だが、対象は uptime・spoofing・spec で、計算の正しさではない。計算の正しさは TEE に委ねるのが 2026 年の主流。
- 異種ハード間の非決定性(Ritual・Psyche が明言)が再実行型検証の障害。RepOps・TOPLOC は対策案だが、本番での実績は確認できなかった。

### Gaps
- 各プロジェクトの未確認事項は末尾の一覧を参照。

## 2. 低性能デバイス(phones・browsers・IoT)への支払い

### Takeaway
phones・browsers に払っているのは帯域/scraping(Grass)などで、AI compute ではない。compute 系の参加下限は consumer desktop GPU で、その単価も小さい。

### Cited Findings
- 【二次】Grass(bandwidth/scraping): 利用者は帯域を貸し、public web の収集に使われる。報酬は USDC で GRASS 保有は受給資格に無関係。reported revenue 計$32.1M(2025-03-14〜2026 H1、cash 確認分$16.24M+$11.35M)。due diligence であり監査ではない〔主張〕。revenue と GRASS 需要を結ぶ機構は不明確 — [Weiss Ratings](https://weissratings.com/en/weiss-crypto-daily/this-ai-crypto-is-making-millions-here-s-the-catch)(2026-10-06)
- 【一次】Acurast(phones での compute): smartphone の TEE+attestation service+reputation engine。AI 性能の測定値は abstract にない — [arXiv 2503.15654](https://arxiv.org/abs/2503.15654)(v2 2026-01-08)
- 【一次】Salad(consumer GPU。Render の subnet 化を承認): 約60,000 daily heartbeating GPUs。現行報酬は USD 計上で gift card・PayPal 等に交換。例示の year-1 revenue 約 US$4.3M、Chef 報酬は月約 88,240 RENDER、revenue の 60%/35% を burn — [RNP-023](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-023.md)(2026-03-26、Approved)
- 【一次】下限の実例: Render は Apple 除外で RTX 4090/5090 以上、Homenode は mobile-only 不可、Golem は ARM 不可、io.net は 4070 の multiplier が 0.25(H100 の 1/40)。Nesa は 4GB RAM で参加可だが実働は未確立(各上記1)
- 【二次】Salad CEO: consumer GPU は低 VRAM・家庭回線のため training や低遅延用途に不向きで、画像生成・創薬・大規模データ処理など cost 重視の用途向き — [Cointelegraph](https://cointelegraph.com/news/what-role-is-left-for-decentralized-gpu-networks-in-ai)(2026-01-30)

### Inferences
- Salad の例示値では GPU 1台あたり年約$72 の売上(4.3M÷60,000、筆者計算)。phones・browsers の AI 計算価値を示す測定は見つからなかった。

### Gaps
- Gradient Sentry Node、Kuzco、Acurast の台数・収益は未確認(末尾)。

## 3. 単一モデルを複数の untrusted node に分割する本番ネットワーク

### Takeaway
token 付きで単一モデル分割の本番稼働を主張するのは Nesa だけで、独立検証は見つからない。Parallax は分割推論を実装するが token も結果検証もない。

### Cited Findings
- 【一次】〔主張〕Nesa: 論文・docs とも自己申告で、第三者の audit/benchmark は検索で見つからなかった(上記1)。
- 【一次】Parallax: token なし、untrusted node を想定せず(上記1)。
- 【二次】Pluralis: 8B モデルを4大陸の consumer GPU(80 Mb/s 家庭回線)で訓練、ownership・収益分配は未定義。Fortytwo は小モデル群の swarm 推論で分割ではない。訓練系で token 報酬と on-chain slashing が稼働していたのは Templar のみ(data-parallel。その後 Bittensor を離脱) — Galaxy(2025-09-15)
- 【一次】Chutes・Ritual・Cocoon・io.net・Akash・Render は1台(1 TEE)でモデル全体を実行(上記1)。

### Inferences
- 「untrusted node 間の layer 分割+token 報酬+独立検証」を満たす本番ネットワークは確認できなかった。

### Gaps
- Petals・VeriLLM の原論文は開けず(末尾)。

## 4. 譲渡可能性・上場・provider stake・早期参加者報酬

### Takeaway
需要側は譲渡不可の USD 連動 credit、供給側は上場 token という二層が主流。front-load された報酬と上場は fake supply・自己売買・内部者集中を繰り返し生んでいる。

### Cited Findings
- 【一次】譲渡不可 credit: Akash ACT(AEP-76)、Render Credits(RNP-001)。供給側を stablecoin/法定通貨建てで払う例: Grass(USDC)、移行前の Salad(USD)。
- 【二次】上場時期: Gensyn は mainnet の7日後、Ritual は同日、Nesa は約6週間後(各上記1)。
- 【一次】provider stake: io.net(200 IO×multiplier)、Aethir(K-value)、Render(なし・$100 留保)、Homenode・Golem(記載なし)。
- 【一次/二次】早期報酬: Render は開始時報酬を従来支払の約5倍に front-load(RNP-001)、io.net 旧 schedule は年12.6%から逓減、Aethir は rewards が front-loaded と明記、Gensyn は testnet 参加度で sale の bonus、Ritual は Infernet node operator へ airdrop(各上記1)。
- 帰結: io.net の fake GPU 約180万台、Bittensor の Taoflow arbitrage・67 subnets の 99%+ burn・stake 主導の報酬・Covenant の離脱、Aethir の単一企業による約15%保有(各上記1)。

### Inferences
- 報酬を「接続・登録」に払うと偽装供給を招く(io.net)。「stake・価格」に払うと品質と無関係になる(Bittensor)。

### Gaps
- points がtoken化されなかった事例(Kuzco)と供給離脱率は未確認(末尾)。

## 5. 経済的持続可能性(revenue 対 emission、価格比較)

### Takeaway
開いた資料の範囲では、compute 系の顧客 revenue は emission の数%〜2割程度。価格は hyperscaler の list price より安いが、token を持たない marketplace と同水準である。

### Cited Findings
- 【二次】Messari "State of DePIN 2025": 2025 年の on-chain revenue は約$72M、資金調達 約$1B(2024 年$698M)。初期 DePIN は高インフレ、現在の上位は supply inflation が小さいと整理 — [Decrypt](https://decrypt.co/356349/depin-tokens-lag-but-revenues-rise-as-sector-shifts-to-fundamentals)、[Cointelegraph](https://cointelegraph.com/news/depin-revenues-grow-despite-token-losses)(2026-01-29)
- 【二次】査読 scoping review: tokenomics の成果を定量検証した研究はほぼ無い。価格下落→provider 離脱→需要減の "death spiral" と demand bottleneck を指摘し、報酬を fiat 建てで固定する提案を紹介 — [Frontiers in Blockchain](https://www.frontiersin.org/journals/blockchain/articles/10.3389/fbloc.2025.1644115/full)(2026-03-09)
- 【二次】Bittensor: 24 subnets の顧客 revenue は年換算$28–35M(Lium $8–10M、Targon $5.5–6M、Chutes $4–5M)、emission は年$300M 超で 9–12% — [Crypto Briefing](https://cryptobriefing.com/bittensor-subnets-annualized-revenue/)(2026-09-21、SubConnect)。2026-11 は ARR 約$70M(off-chain の支払記録による推計、未監査) — [Crypto Briefing](https://cryptobriefing.com/bittensor-revenue-run-rate-70m/)(2026-11-04)。別推計では emission 予算の最大 6.4% — OYM(2026-08-19)
- 【二次】Chutes: emission 約$52M/年に対し外部 revenue $1.3–2.4M(22–40:1)。補助なしの原価は約$1.41/M tokens、市場は$0.18–0.88 — [Pine Analytics](https://pineanalytics.substack.com/p/the-bear-case-for-bittensor-tao)(2026-03-23)
- Akash・Render・io.net・Aethir の数値は上記1。
- 【一次(Akash 自社)/二次(他社は Akash による集計)】H100 の 1 GPU-hour(list price、構成は非同等): Akash 約$2.73(2026-11-03、$2.04–3.16)。Vast.ai 約$1.73〜、RunPod $1.99–2.89、Lambda $3.29–3.99、CoreWeave 約$6.16、AWS 約$6.88、Azure 約$6.98–12.29、Google Cloud 約$11.06(2026-09-12) — [Akash "The Bid"](https://akash.network/the-bid/h100-rental-price-2026-cost-per-hour/)(2026-08-19、更新 2026-11-03)

### Inferences
- Render は 2026-07 の burn が月次 emission の約21%(105,025÷492,132、筆者計算)。Akash は Q1 revenue を年換算しても約$1M。
- token を持たない Vast.ai・RunPod が Akash と同等以下なので、低価格は token 固有の効果とは言えない。

### Gaps
- Messari 原典、Akash の Q2–Q3、各 explorer の生データは未確認(末尾)。

## 6. 需給に応じた報酬調整メカニズムとその実績

### Takeaway
BME・動的 emission は稼働しているが、需要に応じて報酬が自動調整され均衡したことを示す独立証拠はない。Bittensor では調整ルール自体が gaming されて作り直された。

### Cited Findings
- 【一次/二次】Render BME: mint は burn と独立の定額なので、需要が弱いと純インフレ(2026 YTD +2.88M RENDER)。compute node は availability 報酬から usage 報酬へ比重を移す設計で、Foundation は availability 報酬を減額または最大3倍に増額可(RNP-021)。Salad は burn が報酬を revenue の約4%分上回る設計(RNP-023)。
- 【二次】Akash BME: 稼働8日で 53,520 AKT を burn。2026-06 時点で "burns offset only a fraction of issuance" — [OYM](https://buttondown.com/ownyourmind/archive/compute-providers-are-climbing-the-stack/)(2026-06-15)。【一次】testnet で warning を飛ばして halt に入る bug を修正(Akash blog 2026-03-18)。
- 【二次】io.net IDE: 委託 stress test では価格 50% 下落で emission が約2倍になり supplier の USD 収入を維持〔主張〕(CoinDesk Research)。実測では需要連動部分が未稼働(OYM 2026-06-22)。
- 【二次】Bittensor: Taoflow は arbitrage で廃止。新方式では miner burn が subnet の network 配分も減らす(TAO Daily 2026-06-23)。
- 【一次】Aethir は stake 要件を前月 revenue に連動(±5%超で更新)。Chutes は7日間の compute time。Golem は provider の自由値付け(各上記1)。

### Inferences
- 報酬を USD 建てで安定させる設計(io.net IDE、Akash ACT、Grass/Salad の USD 払い)へ収斂しているが、原資が顧客 revenue でない限り emission 増で賄うだけになる。

### Gaps
- Helium など compute 以外の BME 実績は未調査(末尾)。

## 確認できなかった事項(could not confirm)

- **Messari 原典**: "State of DePIN 2025"、"State of Akash Q1 2026" は開けず(HTTP 429)。Delphi Digital と 0xJeff の記事は paywall。
- **Gensyn**: $AI の staking・slashing・buy-and-burn と配分(community treasury 40.4% 等)はアグリゲータのスニペットのみ。Verde が mainnet で稼働しているか、ノード最低 HW は不明。
- **Bittensor**: 2回目 halving の時期が矛盾(Pine は "late 2026 or 2027"、OYM は約 2029-12-11。docs の閾値 15.75M と 3,600 TAO/日から計算すると 2029 年末側)。weight copying の実測研究は見つからず(Opentensor の working paper は未開封)。2024 年の hack は未調査。
- **Chutes/Targon**: revenue は未監査。Targon の miner HW は不明。arXiv 2607.21865 の日付(arXiv は 2026-07-23、OYM は 2026-03-23)が不一致。
- **Akash**: Q2–Q3 2026 のデータなし。AKT の staking inflation 量と burn の比較(dev.to の分析は 404。「純 burn 約 11,105 AKT/日」は未確認)。provider 側 stake 要件。Q4 2025 lease revenue 約$460,510 はスニペットのみ。
- **Render**: Dispersed の開始(2025-12)と利用増はスニペットのみ。"negative GPU supply"・burn +279% YoY(Crypto Briefing 2026-06-25、出所不明)は @NEWRenderBurn の YTD −27% と矛盾。RNP-019 は未開封。
- **io.net**: 公式 IDE blog は本文を取得できず。explorer の生データ未確認。"$13M 対 $4.5M" と "約3%" の矛盾は未解決。Proof of Time-Lock は未確認。
- **Aethir**: ARR($127.8M、$166M、$156M 等)は自己申告のスニペットのみ。Checker license 販売数、配分比率、checker node 数も未確認。
- **Golem**: active providers 約732、GPU beta 67名、Salad との提携(2026-01-13)、手数料額はスニペットのみ。emission の有無は一次未確認。
- **Hyperbolic**: 2026 年の状況(token 未発行、追加調達、CTO 退任、Forge、供給側 points の廃止)はアグリゲータのスニペットのみ。
- **Prime Intellect**: token 未発行の一次確認なし。protocol の 2026 年の状況は不明。
- **Nous Psyche**: 2026 年の状況(permissionless 化、報酬、追加調達額の矛盾)は未確認。
- **Ritual**: executor の stake/slashing 条件、最低 HW、mainnet 利用量。
- **Inference.net**: KZO/$INT points が token 化されなかった件、enterprise 転換はスニペットのみ(詳細ページは 403)。
- **Nesa**: sharding が mainnet で実際に使われている割合、リクエスト数・miner 数の独立検証、slashing。
- **Gradient**: token/TGE なし、EXP points、Sentry Node の役割と退役、Edge Host Pilot はスニペットのみ。
- **新顔**: Cocoon の開始日(2025-11-30)と利用量、Ambient の launch 時期、Fortytwo、Ocean Network の inference(2026-09-10)。
- **低性能デバイス**: Grass の node 数(8.5M と 2.5M が矛盾)、Acurast の台数(225,000→約340,000)・active 数・mainnet 日・revenue。
- **Petals・VeriLLM**(arXiv 2209.01188、2509.24257): 利用上限で開けず。スニペットでは Petals は出力検証なし・points 提案のみ。
- **供給離脱率**: 見つかった数値(Chainscore Labs 等)は出所不明のため不採用。
- **未調査**: Nodepay、Theta EdgeCloud、Dria、Hyperspace、Bless、Koii、Nosana、Spheron、Fluence、Phala、0G、Livepeer、Helium(BME の実績)。
