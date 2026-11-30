# 冗長性・可用性・異種リソース貢献の測定/検証/報酬設計:先行システムと理論(2026-11-30時点)

**凡例** 【一次】本調査で一次資料(論文本体・仕様・公式文書・ソースコード)を開いて確認/【二次】二次資料のみ/【未確認】未確認。「取得」は2026-11-30。式は原典表記のまま(PDF組版から再構成したものはその旨を付記)。利用枠の制約で調査を途中で打ち切ったため、未着手・未確認分は末尾「未確認・確認できなかった事項」に列挙した。

## 1. Filecoin(PoRep/PoSt、baseline minting、担保とスラッシング、Fil+、検索、容量)

### Takeaway
PoRep/PoStは「1回だけ保存して複数分の報酬を得る」「都度よそから取得する」「オンデマンド生成する」不正を塞ぐための証明で、証明されるのは保持であって配信能力ではない。発行は容量の基準線に連動し、有用データは10x乗数(Fil+)で優遇されるが、検証不能な属性に掛けたこの乗数が主要な濫用面になった。

### Cited Findings
- 【一次】PDP/PoRは "only guarantee that a prover had possession of some data at the time of the challenge/response"。防ぎたい3攻撃は、Sybil("pretend to store (and get paid for) more copies than the ones physically stored by creating multiple Sybil identities, but storing the data only once")、Outsourcing("relying on quickly fetching data from other storage providers")、Generation("efficiently generating on-demand using a small program")。PoRepはデータが "its own uniquely dedicated physical storage" に複製されたことを、PoStは一定期間の継続保持を証明する — [Protocol Labs, "Filecoin: A Decentralized Storage Network", 2017-07-19, §3](https://filecoin.io/filecoin.pdf)
- 【一次】保持と配信の差:Retrieval Minersは "not required to store pieces through time or generate proofs of storage"、受け渡しは "without the network witnessing the exchange of file"。分割送信+payment channelの逐次支払いで代替(配信は合意層で証明されない)— [同 §5.3](https://filecoin.io/filecoin.pdf)
- 【一次】Baseline minting(発行の30%がsimple、70%がbaseline。基準線は2.5 EiB開始・年率100%成長)— [Filecoin Spec, Block Reward Minting, 取得2026-11-30](https://spec.filecoin.io/#section-systems.filecoin_token.block_reward_minting)
```
M∞ = 55%·FIL_BASE = 1.1×10^9 FIL,  λ = ln2/(6yr),  γ = 0.7
b(t) = b0·e^{g t},  g = ln(1+g_a)/31536000s
M_S(t) = M∞S·(1 − e^{−λt}),  M∞S = M∞·(1−γ),  M∞B = M∞·γ
R̄(t) = min{b(t), R(t)},  R̄_Σ(t) = ∫_0^t R̄(x)dx
θ(t) = (1/g)·ln( g·R̄_Σ(t)/b0 + 1 )
M_B(t) = M∞B·(1 − e^{−λθ(t)}),  M(t) = M_S(t) + M_B(t)
```
- 【一次】Storage power:Quality-Adjusted Power = Raw Byte Power × Sector Quality Multiplier。乗数はCommitted Capacity 1x / Regular Deals 1x / Verified Client Deals 10x。CCと通常dealを同率にする理由は "to make self dealing irrational"。verified clientは "a layer of social trust" と明記 — [Filecoin Spec, Sector Quality](https://spec.filecoin.io/#section-systems.filecoin_mining.sector.sector-quality)
```
avgQuality = (baseSpaceTime·QBM + dealSpaceTime·DWM + verifiedSpaceTime·VDWM) / (sectorSize·sectorDuration·QBM)
SectorInitialPledge = SectorInitialStoragePledge + SectorInitialConsensusPledge
SectorInitialStoragePledge = Estimated20DaysSectorBlockReward
SectorInitialConsensusPledge = 30% × FILCirculatingSupply × SectorQAP / max(NetworkBaseline, NetworkQAP)
```
- 【一次】障害:WindowPoStは1日を30分×48 deadlineに分割。Sector fault feeは障害中1日ごとに「2.14 days worth of block reward」(初日は猶予)、検出時1.5日分、42日連続で強制終了、termination feeは90日分上限。consensus faultは "loss of all pledge collateral" と停止、通報者(slasher)に報奨。報酬は180日線形ベスティングで担保を兼ねる — [Filecoin Spec, Sector Faults / Economic parameters](https://spec.filecoin.io/#section-systems.filecoin_mining.sector.sector-faults)
- 【一次】Fil+濫用:"Misuse of the datacap program is a critical problem. It undercuts data storage businesses by becoming the primary rational strategy"、"at least 1 of the 3 tools say that nearly 45% of the datacap allocated today has open disputes with no resolution"。対策案はretrieval test条件付きのDataCap配分、段階的ペナルティ — [CryptoEconLab (Tom, Vik, Shyam, Kiran), "Is Filecoin Plus essential for Filecoin", HackMD, 日付は取得テキストに記載なし](https://hackmd.io/@cryptoecon/rknAqoOAh)
- 【一次】公式も "identify risks of incentive abuse" のための自動化が必要と認め、Fil+は複数SP・複数地域への分散複製と(後から)open datasetのretrievalを遵守要件とし、CID checker bot(分散・複製状況)とRetrieval botで監視 — [Filecoin blog, "Filecoin's Growth Trajectory: The Role of Fil+ and Compliance", 2023-09-12](https://filecoin.io/blog/filecoins-growth-trajectory-the-role-of-fil-and-compliance)
- 【二次・検索結果要約のみ】Messari「State of Filecoin Q3 2025」の報道要約:利用率36%(前期32%)、committed capacityは10%減の3.0 EiB、active deals約1,110 PiB、手数料約$793Kの99.5%がpenalty — [KuCoin news flash](https://www.kucoin.com/news/flash/messari-q3-filecoin-report-network-utilization-hits-36-capacity-drops-to-3-0-eib)(原典未開封)

### Inferences
- baseline mintingは「累積の上限付き容量」に発行を連動させる供給側コントローラ。検証できるのは容量だけなので有用性は社会的信頼層の乗数で補い、そこが攻撃面になった。大きな乗数は検証可能な属性にだけ掛けるべき、という教訓が導ける。
- 仕様書の値は後続FIPで変わっている可能性がある(現行値は未確認)。

### Gaps
- 2026年の容量・利用率、PDP/Filecoin Onchain Cloud、Spark等の検索成功率の実測値は原典未確認(末尾参照)。

## 2. Storj・Arweave・Sia(符号化、監査・修復、評判、同一ネットワークの非独立扱い)

### Takeaway
StorjとSiaは「同一/24サブネットは独立でない」という粗い規則を配置側で実装し、Arweaveは未保有データを足す方が既有データの複製より得になる採掘効率式で完全レプリカへの自己組織化を促す。/24規則はVPN/VPS転送で回避され、運営側も検出困難と認めている。

### Cited Findings
- 【一次】Storjの耐久性モデル(独立故障のPoisson近似)と修復式(PDF組版から再構成。α=1/MTTF、γ=1/MRT、m=repair threshold)— [Storj Labs, "Storj: A Decentralized Cloud Storage Network Framework", v3.0 2018-10-30 / v3.1 2024-03-07, §3.4・§7.1](https://www.storj.io/storjv3.pdf)
```
P(D) = e^{−λ} Σ_{i=0}^{n−k} λ^i / i!,  λ = p·n
LR = [1/((m+1)·ln(n/m))]·[m!/(k−1)!]·(α/γ)^{m−k+2},  ED = n/k,  BR = α(n−m+k)/(k·ln(n/m))
```
- 【一次】本番既定のReed-Solomonは `releaseDefault:"29/35/80/110-256B"`(形式 k/m/o/n)— [storj/storj `satellite/metainfo/config.go`, main, 取得2026-11-30](https://raw.githubusercontent.com/storj/storj/main/satellite/metainfo/config.go)
- 【一次】/24規則:`DistinctIP releaseDefault:"true"`、`NetworkPrefixIPv4 default:"24"`、`NetworkPrefixIPv6 default:"64"`、既定placementは `ClumpingByAttribute(LastNetAttribute, 1)`(1セグメントにつき同一ネットから1片)— [storj/storj `satellite/overlay/config.go`, main](https://raw.githubusercontent.com/storj/storj/main/satellite/overlay/config.go)。社員の説明 "all nodes from the mask /24 are considered as only the one node… This filter doesn't applicable to the audits" — [Storj forum "IP Filtering, Deep Dive", 2019-08-29](https://forum.storj.io/t/ip-filtering-deep-dive/1299)
- 【一次(コミュニティ投稿)】回避:VPS/VPN転送で/24制限を迂回する運営者の存在が議論され、"it is impossible to see if someone is using a VPN"、抑止は遅延増による競争負けとVPN費用のみ — [Storj forum "Nodes uses VPN to bypass /24 rule", 2022-11-06](https://forum.storj.io/t/nodes-uses-vpn-to-bypass-24-rule/20170)(普及度は逸話レベル)
- 【一次】規約で "Operate more than one (1) Storage Node behind the same IP address" と支払先分割を禁止。最初の9か月は報酬の75/50/25%をheld amountとして留保 — [Storj Node Operator Terms, 最終更新2026-09-25](https://www.storj.io/legal/supplier-terms-conditions/)
- 【一次】監査は確率的抜き取り、IDはproof of workで生成、評判既定値は `AuditLambda 0.999`、`AuditDQ 0.96`、`AuditCount 100` — [storj/storj `satellite/reputation/config.go`, main](https://raw.githubusercontent.com/storj/storj/main/satellite/reputation/config.go)
- 【一次】Arweave:packingでレプリカを一意化し、SPoA challengeの半分を全partition横断にして完全レプリカを優遇(2段組PDFから再構成)。"Users pay upfront for the storage of 20 replicas for 200 years, at present costs"。配信は "Karma and Optimistic Tit-for-Tat" 等の相互主義でプロトコル証明なし — [Williams, Kedia, Berman, Campos-Groth, "Arweave: The Permanent Information Storage Protocol", Draft 17, 2023-12-26, §3.4・§4](https://www.arweave.org/files/arweave-lightpaper.pdf)
```
perf_unique(n,m) = (1/2)(1 + n/m),  perf_copied(n,m) = (1/2)(1 + 1/m)
rmpe(n,m) = (2n + m + 1)/(m + 1) = 1 + 2n/(m+1)     # n→m, m→∞ で3
```
- 【一次】Sia:"The storage proofs contain no mechanism to enforce constant uptime"、冗長化はerasure code、Sybil対策はtime-locked coin — [Vorick & Champine, "Sia: Simple Decentralized Storage", 2014-11-29](https://sia.tech/sia.pdf)。証明失敗で担保没収・焼却、稼働率98%未満からスコア減衰(95%→0.91、90%→0.51、80%→0.03)— [Sia docs, 取得2026-11-30](https://docs.sia.tech/hosting/about-hosting-on-sia)
- 【一次】Siaのサブネット規則:`IPv4FilterRange = 24`、`IPv6FilterRange = 54`、"Filter filters host addresses which belong to the same subnet to avoid selecting hosts from the same region" — [SiaFoundation/siad `addressfilter.go`, master](https://raw.githubusercontent.com/SiaFoundation/siad/master/modules/renter/hostdb/hosttree/addressfilter.go)。renterd v1.0.8は24/32で `AllowRedundantIPs` 設定あり — [renterd `internal/utils/net.go`](https://raw.githubusercontent.com/SiaFoundation/renterd/v1.0.8/internal/utils/net.go)

### Inferences
- 3者とも非独立性の判定をIPプレフィックスという安価な代理指標に頼り、回避コスト(VPN費用+遅延)が抑止力の実体。Storjの規則は「報酬を減らす」のではなく「割当を1ノード分に束ねる」形で逓減を実現している。

### Gaps
- Storj公式ブログ "IP Filtering Keeps Data Distributed"(2019)は旧URLが404、Arweave 2.6仕様サイトは接続不可、replica 2.9と2026年の稼働状況は未確認。Siaの10-of-30は未確認(docsは "3x redundancy" のみ)。

## 3. BOINC・ボランティア計算・Gridcoin

### Takeaway
BOINCは自己申告(実行時間×ピーク性能)をホスト別・バージョン別の正規化と複製照合で抑える。project neutralityとdevice neutralityは両立不能と公式に認めている。暗号資産報酬を載せたGridcoinは他人の計算成果を奪える欠陥が査読論文で示された。

### Cited Findings
- 【一次】クレジット式 — [BOINC wiki "CreditNew", 日付なし, 取得2026-11-30](https://raw.githubusercontent.com/wiki/BOINC/boinc/CreditNew.md)
```
第1世代: C = H.whetstone * J.cpu_time
CreditNew: PFC(J) = T * peak_flops(J)
app_version.pfc_scale = (X/app_version.pfc_avg)                  # cross-version
host_scale = app_version.pfc_avg / host_app_version.pfc_avg      # host normalization, 上限10
C = F * cobblestone_scale,  cobblestone_scale = 200/86400e9
```
- 【一次】不正対策:"PFC(J) is not reliable; cheaters can falsify elapsed time or device attributes"。host normalizationで過大申告が以後の縮小で相殺され、単発の巨大申告はsanity check、長いジョブだけ捨てる "cherry picking" は `scale_probation` で対処 — [同 CreditNew](https://raw.githubusercontent.com/wiki/BOINC/boinc/CreditNew.md)
- 【一次】目標の矛盾:"Project neutrality" と "Device neutrality" は "inconsistent; we can't satisfy them both" — [BOINC wiki "CreditNotes"](https://raw.githubusercontent.com/wiki/BOINC/boinc/CreditNotes.md)
- 【一次】検証:replication-based validation(2台で一致しなければ追加、quorumまで)、数値差にはhomogeneous redundancy(OS+CPUベンダ、またはCPUモデルまでの同値類内でのみ複製)とhomogeneous app version、adaptive replication((host, app version)ごとの連続検証数Nが閾値を超えると複製確率が0へ)。論文版の式は `PFC(J) = Σ_{r∈R} runtime(J)·usage(r)·peak_flops(r)`。規模は約700,000台・4M CPUコア・560,000 GPU・平均93 PetaFLOPS。一方 "the volunteer population has gradually declined"、利用者は約1Mから "200K or so"、企業ブランド版クライアントは長期増につながらず — [D. P. Anderson, "BOINC: A Platform for Volunteer Computing", arXiv:1903.01699, 2018-12-09付(掲載誌 J. Grid Computing 2020 の書誌は未照合)](https://arxiv.org/pdf/1903.01699)
- 【一次】不整合:同論文は "one unit of credit represents one day of a CPU with a Whetstone benchmark of 1 GFLOPS" と書くが、wikiの係数は1 GFLOPS・1日=200クレジット(両資料で200倍の差)— [同論文 §7](https://arxiv.org/pdf/1903.01699)
- 【一次】Gridcoin:報酬はBOINCのRecent Average Creditから算出するMagnitudeに依存。"the second issue gives an attacker the ability to steal the work performed by a BOINC user, and thus effectively steal his Gridcoins"、全利用者のメールアドレスも露出。開示のうえ修正案を提示 — [Grothe, Niemann, Somorovsky, Schwenk, "Breaking and Fixing Gridcoin", USENIX WOOT '17, 2017](https://www.usenix.org/system/files/conference/woot17/woot17-paper-grothe.pdf)
- 【二次(Anderson論文経由)】調査では参加者は "male, middle-aged, IT professionals" が多い(原典:Nov, Arazy, Anderson, ICWSM 2011;Raoking et al., FIE 2014。いずれも未開封)— [同論文 §10.6](https://arxiv.org/pdf/1903.01699)

### Inferences
- 異種デバイスを共通尺度に載せる実務解は「申告値×統計的正規化+抜き取り複製」。複製率は評判で下げられるが、評判は(host, app version)単位でないと誤る。

### Gaps
- Gridcoin導入後の参加規模への影響、動機・定着の査読研究本体、Folding@homeの最大規模は未確認。

## 4. Helium(Proof-of-Coverage、偽装、対策、トークン再設計、収益対発行)

### Takeaway
PoCは密度・重複への逓減報酬を備えたが、位置・距離偽装やwitness水増しとの対策の応酬が続き、2026年7月承認のHIP 149でPoC自体を廃止して実トラフィック比例の報酬へ移った。公式の理由は "Proof-of-Coverage pays for existing rather than for serving subscribers"。

### Cited Findings
- 【一次】逓減設計:HIP 15(2020-10-07, Deployed)は望ましい冗長度Nを超えるwitnessがいても総報酬をN+1単位に固定("no significant gain to be had by having the number of witnesses way above N")。式は画像で転記不可 — [HIP 15](https://raw.githubusercontent.com/helium/HIP/main/0015-beaconing-rewards.md)。HIP 17(2020-10-20, Deployed)はhex密度をDensity_tgt〜Density_maxでclipし、各解像度の clipped/unclipped 密度比の積を送信報酬スケールにする(例:4/61→0.066)— [HIP 17](https://raw.githubusercontent.com/helium/HIP/main/0017-hex-density-based-transmit-reward-scaling.md)
- 【一次】Mobile:res12 hex内の上位3信号のみに 1X / .75X / .25X / 0X(HIP 85, 2023-05-12, Deployed)、屋外Wi-Fiは 1.00 / 0.50 / 0.25 / 0.00(HIP 105, Deployed)— [HIP 85](https://raw.githubusercontent.com/helium/HIP/main/0085-mobile-hex-coverage-limit.md)、[HIP 105](https://raw.githubusercontent.com/helium/HIP/main/0105-modification-of-mobile-subdao-hex-limits.md)
- 【一次】IoTで約350 m以内の重複witnessを無報酬にするHIP 136(2024-10-16)はClosed(不採用)— [HIP 136](https://raw.githubusercontent.com/helium/HIP/main/0136-eliminate-iot-rewards-for-redundant-coverage.md)
- 【一次】偽装と対策:"One known gaming technique works by altering the information provided by beacon and witness packets to increase reported distances"(HIP 58, 2022-04-02, Deployed)— [HIP 58](https://raw.githubusercontent.com/helium/HIP/main/0058-poc-distance-limit.md)。denylistはNova Labs運用が現状で分散化案はClosed(HIP 40, 2021-09-27)— [HIP 40](https://raw.githubusercontent.com/helium/HIP/main/0040-validator-denylist.md)。VPNで隠れる "spoofing farms" 対策(HIP 62, Closed)、署名付き受信機(HIP 72, Rejected)。先着14 witness方式は "make witness stuffing much harder"(HIP 83, 2023-05-05, Deployed)— [HIP 83](https://raw.githubusercontent.com/helium/HIP/main/0083-restore-first-to-witness.md)
- 【一次】乗数への移動:"malicious actors have moved their activities to areas outside Service Provider Boosted areas but within the highest Oracle Hex Boosted areas that are unrealistic deployment locations"。対策は実通信記録(CDR)1件以上を報酬条件化(HIP 131, 2024-08-15, Deployed)— [HIP 131](https://raw.githubusercontent.com/helium/HIP/main/0131-bridging-gap-between-verification-mappers-and-anti-gaming-measures.md)。位置申告は外部測位との差で信頼度を段階化(屋内0–200 m 1.00、201–300 m 0.25、301 m以上 0.00;HIP 119, Approved)— [HIP 119](https://raw.githubusercontent.com/helium/HIP/main/0119-closing-gaming-loopholes-within-the-mobile-network.md)
- 【一次】Burn-and-Mint Equilibriumと上限:HIP 20(2020-11-04, Deployed)は2年ごとの半減で最大223M HNT、焼却分を上限付きで再発行するNet Emissions(当初上限34.24 HNT/epoch)を導入 — [HIP 20](https://raw.githubusercontent.com/helium/HIP/main/0020-hnt-max-supply.md)
- 【一次】HIP 149(開始2026-06-02, Approved):PoCをMobile/IoT双方で廃止、配備者は配信データ量比例、36か月で約141M HNTの運営補填を新規発行(実効上限 約206M→約347M)— [HIP 149](https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md)
```
D_target        = 0.5 × R_payer × bytes_GB / HNT_price
D_cap           = 3.0 × R_payer × bytes_GB / HNT_price
α               = mobile_percent_share × 0.70
top_up          = min(max(0, smoothed_hnt_burned − net_emissions_cap), max(0, (D_target − D_baseline) / α))
staker_overflow = max(0, deployer_pool − D_cap)
```
- 【一次(発行体寄り資料)】収益対発行:Q1 2026はDC burn $3.56Mに対しHNT発行$2.45Mで145.1%(Q4 2025は51.9%)。ただし当時は協定単価$0.50/GB。Q3 2026は実勢約$0.10/GBで決済$718K(Q2は$3.35M)、HNT発行13.58M(Q2は2.02M、大半が補填)、8月31日の統合事業者離脱で7–8月の報酬対象データの47%が消失、主要キャリア1社が63% — [Blockworks Advisory, Helium Q1 2026 report](https://blockworks.com/api/investor-report/investor-relations-report-q1-2026/pdf)、[同 Q3 2026 report](https://blockworks.com/api/investor-report/helium-token-holder-report-q3-2026/pdf)

### Inferences
- 逓減乗数は「重複の定義」(hex、距離、順位)ごとに回避策を生み、乗数の高い場所へ不正が移動する。最終的に需要側の実測(課金トラフィック)へ報酬根拠を移したことが最大の教訓。
- 収益指標は内部協定価格で計上すると過大になる($0.50→$0.10/GBで約5分の1)。

### Gaps
- 外部報道・独立分析による位置偽装事例、BME批判論考、Multicoinの原論考(2018-02-13)は未開封。

## 5. Ethereum PoS・EIP-1559(再利用可能な型)

### Takeaway
(a)個別報酬を総ステークの平方根で割る発行曲線、(b)同時期にスラッシュされた総量に比例する相関ペナルティ、(c)非ファイナリティ時に二次的に効くinactivity leak。主体を特定せず「同時に落ちた量」で相関に課金する。日常の欠席へ拡張するEIP-7716はDraftのまま。

### Cited Findings
- 【一次】発行曲線(phase0、`BASE_REWARD_FACTOR = 64`、`BASE_REWARDS_PER_EPOCH = 4`)— [consensus-specs phase0, master, 取得2026-11-30](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/phase0/beacon-chain.md)
```
get_base_reward = effective_balance * BASE_REWARD_FACTOR // integer_squareroot(total_balance) // BASE_REWARDS_PER_EPOCH
```
- 【一次】Altair以降は増分単位で、報酬は参加率にも比例(他者の可用性が自分の報酬を左右)— [consensus-specs altair](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/altair/beacon-chain.md)
```
get_base_reward_per_increment = EFFECTIVE_BALANCE_INCREMENT * BASE_REWARD_FACTOR // integer_squareroot(get_total_active_balance(state))
reward_numerator = base_reward * weight * unslashed_participating_increments
rewards[index] += reward_numerator // (active_increments * WEIGHT_DENOMINATOR)
```
- 【一次】相関ペナルティ(`EPOCHS_PER_SLASHINGS_VECTOR = 8192`。乗数は1→Altair 2→Bellatrix 3。初期ペナルティは `effective_balance // MIN_SLASHING_PENALTY_QUOTIENT`、128→64→32→Electra 4096)— [phase0](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/phase0/beacon-chain.md)、[bellatrix](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/bellatrix/beacon-chain.md)、[electra](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/electra/beacon-chain.md)
```
adjusted_total_slashing_balance = min(sum(state.slashings) * PROPORTIONAL_SLASHING_MULTIPLIER, total_balance)
penalty = validator.effective_balance // increment * adjusted_total_slashing_balance // total_balance * increment
```
- 【一次】Inactivity leak:phase0は `effective_balance * finality_delay // INACTIVITY_PENALTY_QUOTIENT`(残高は約 `(1 - 1/INACTIVITY_PENALTY_QUOTIENT)**(n**2/2)`)。Altair以降は不参加で `inactivity_scores[index] += INACTIVITY_SCORE_BIAS`(=4)、`penalty = effective_balance * inactivity_scores[index] // (INACTIVITY_SCORE_BIAS * INACTIVITY_PENALTY_QUOTIENT_BELLATRIX)`(=2**24)— [altair](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/altair/beacon-chain.md)
- 【一次】反相関インセンティブ:同一クラスタ内の同時欠席は偶然より有意に多い。提案は `p[i] = misses[i] / Σ_{j=i-32}^{i-1} misses[j]`、`p ← min(p, 4)` に比例した罰(本文は「直近32スロットの平均で割る」と記すが式は総和)。大規模運営者の優位は約1.4x→約1.3x — [V. Buterin, "Supporting decentralized staking through more anti-correlation incentives", ethresear.ch, 2024-03-28](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116)
- 【一次】EIP-7716(作成2024-05-25、status: Draft、本文は2026年半ばのデータに言及):`MAX_PENALTY_FACTOR = 256`、`PENALTY_SLOPE = 765`、平滑化 `2**16`。同時オフライン1%で約9x、5%で約39x、10%で約78x、20%で約154x。"without requiring the protocol to identify entities" — [EIP-7716](https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-7716.md)
```
excess = offline_balance - min(offline_balance, state.smoothed_offline_balance)
penalty_factor = min(uint64(1) + PENALTY_SLOPE * excess // get_slot_reference_balance(state), MAX_PENALTY_FACTOR)
```
- 【一次】EIP-1559(作成2019-04-13、Final):`BASE_FEE_MAX_CHANGE_DENOMINATOR = 8`、`ELASTICITY_MULTIPLIER = 2` — [EIP-1559](https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-1559.md)
```
base_fee_per_gas_delta = max(parent_base_fee_per_gas * gas_used_delta // parent_gas_target // BASE_FEE_MAX_CHANGE_DENOMINATOR, 1)
expected_base_fee_per_gas = parent_base_fee_per_gas + base_fee_per_gas_delta      # 超過時。不足時は減算
```

### Inferences
- 個別報酬 ∝ 1/√(総ステーク)、総発行 ∝ √(総ステーク)。逓減は「総量」に掛かるので名義分割で回避できない(6章のChenらの結果と整合)。
- 相関ペナルティは窓内の被スラッシュ比率の3倍が1に達すると(=3分の1)全額没収になる。EIP-1559は1ブロック最大±12.5%の比例制御。

### Gaps
- 地理・クライアント多様性インセンティブの研究、発行曲線改定案、Bitcoinの半減期・難易度調整は未開封。

## 6. 理論・学術文献

### Takeaway
Shapley型の限界貢献配分は計算が指数的で、複製・偽名分割に頑健でない。Sybil耐性と結託耐性を同時に満たす配分は「個人の貢献に比例、係数は総量のみに依存」に限られる。可用性では相関故障が支配的で、冗長の追加は相関下で強く逓減する。

### Cited Findings
- 【一次】Data Shapleyの厳密計算は "requires exponentially large number of computations"、Truncated Monte CarloとG-Shapleyで近似 — [Ghorbani & Zou, "What is your data worth? Equitable Valuation of Data", arXiv:1904.02868v2, 2019-06-10(ICML 2019版の書誌は未照合)](https://arxiv.org/pdf/1904.02868)
- 【一次】SVは一般に "#P-complete to compute"、厳密にはO(2^N)。permutation samplingでO(N² log N)回の学習(逐次学習可能ならO(N log N))、group testingでO(N (log N)²)、疎性仮定でO(N log log N) — [Jia, Dao, Wang, Hubis, Hynes, Gurel, Li, Zhang, Song, Spanos, "Towards Efficient Data Valuation Based on the Shapley Value", AISTATS 2019, PMLR 89](https://arxiv.org/pdf/1902.10275)
- 【一次・概要のみ】連合学習の貢献評価:[Wang, Rausch, Zhang, Jia, Song, "A Principled Approach to Data Valuation for Federated Learning", arXiv:2009.06192, 2020-09-14](https://arxiv.org/pdf/2009.06192)、[Liu, Chen, Yu, Liu, Cui, "GTG-Shapley", arXiv:2109.02053, 2021-09-05](https://arxiv.org/pdf/2109.02053)
- 【一次】偽名操作:"the Shapley value, the least core, and nucleolus are all vulnerable to false-name manipulations"(例:偽名で取り分1/2→2/3)。対案はanonymity-proof core — [Yokoo, Conitzer, Sandholm, Ohta, Iwasaki, "Coalitional Games in Open Anonymous Environments", AAAI 2005](https://cdn.aaai.org/AAAI/2005/AAAI05-080.pdf)
- 【一次】複製:同一特徴を複製するとShapley配分が1/2→2/3。対策は類似度で減衰 `ψ_n(m) = ψ̂_n(m)·exp(−λ Σ_{j∈[M]\{m}} SM(X_m, X_j))` — [Agarwal, Dahleh, Sarkar, "A Marketplace for Data: An Algorithmic Solution", ACM EC '19, 2019-06](https://arxiv.org/pdf/1805.08125)
- 【一次】劣モジュラゲームで "the Shapley value is not replication robust, whereas the Banzhaf value and Leave-one-out are replication robust"。複製数k→∞で合計取り分はShapleyがv({i})へ増加、Banzhaf/LOOは0へ — [Han, Wooldridge, Rogers, Ohrimenko, Tschiatschek, "Replication Robust Payoff Allocation in Submodular Cooperative Games", IEEE Trans. AI, arXiv:2006.14583v6, 2022-11-15](https://arxiv.org/pdf/2006.14583)
- 【一次】比例配分は、非負・強い予算均衡・対称・sybil-proof・弱いcollusion-proofを満たす唯一の規則(Theorem 1)。弱い予算均衡なら `x_i(h) = c(Σ_j h_j)·h_i/Σ_j h_j`(cは非減少)のみ(Theorem 2)。リスク回避的なら両立する非零規則なし(Theorem 3)— [Chen, Papadimitriou, Roughgarden, "An Axiomatic Approach to Block Rewards", arXiv:1909.10645, 2019-09-23](https://arxiv.org/pdf/1909.10645)
- 【一次】"it is almost impossible for a system without Sybil costs to achieve good decentralization"(Sybil cost=1主体が複数ノードを動かす費用と複数主体が1台ずつ動かす費用の差)— [Kwon, Liu, Kim, Song, Kim, "Impossibility of Full Decentralization in Permissionless Blockchains", arXiv:1905.05158v2, 2019-09-01](https://arxiv.org/pdf/1905.05158)
- 【一次】上限付き報酬+自己資金によるSybil抑制:`r(σ, λ) ∼ σ′ + α′λ`、`σ′ = min{σ, β}`、`β = 1/k`、`α′ = α·(σ′ − λ·(1 − σ′/β))/β`。Sybil主体はID数に線形の資源を要する — [Brünjes, Kiayias, Koutsoupias, Stouka, "Reward Sharing Schemes for Stake Pools", arXiv:1807.11218, 2020-06-06版](https://arxiv.org/pdf/1807.11218)
- 【一次】ID生成費用cを変数にした統一モデル — [Mazorra & Della Penna, "The Cost of Sybils, Credible Commitments, and False-Name Proof Mechanisms", arXiv:2301.12813v3, 2023-06-29](https://arxiv.org/pdf/2301.12813)
- 【一次】Sybil攻撃:"without a logically centralized authority, Sybil attacks are always possible except under extreme and unrealistic assumptions of resource parity and coordination among entities"。冗長実行が同一主体に割り当たり "defeating the redundancy" — [J. R. Douceur, "The Sybil Attack", IPTPS 2002](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf)
- 【一次】相関故障(Google、1年間):"37% of failures are part of a burst of at least 2 nodes"、"correlation among node failures dwarfs all other contributions to unavailability"、従来モデルは "all assume independent failures of chunks"、rack-aware配置でstripe MTTFが概ね3倍 — [Ford, Labelle, Popovici, Stokely, Truong, Barroso, Grimes, Quinlan, "Availability in Globally Distributed Storage Systems", OSDI 2010](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Ford.pdf)
- 【一次】"under real-world failure traces with correlated failures, additional fragments/replicas result in a strongly diminishing return in availability improvement"。故障規模分布にbi-exponentialモデルを提案 — [Nath, Yu, Gibbons, Seshan, "Subtleties in Tolerating Correlated Failures in Wide-area Storage Systems", NSDI 2006](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/nath/nath.pdf)
- 【一次】erasure codeは同等の容量・帯域でMTTFが "many orders of magnitude higher"、同等の耐久性なら帯域・容量が1桁少ない(独立故障前提)— [Weatherspoon & Kubiatowicz, "Erasure Coding vs. Replication: A Quantitative Comparison", IPTPS 2002](https://oceanstore.cs.berkeley.edu/publications/papers/pdf/erasure_iptps.pdf)
- 【一次】"node failures are not independent in practice and constructing an accurate failure model is difficult" — [Haeberlen, Mislove, Druschel, "Glacier", NSDI 2005](https://www.usenix.org/legacy/event/nsdi05/tech/full_papers/haeberlen/haeberlen.pdf)。random replicationは同時故障で "almost guaranteed to lose data" — [Cidon, Rumble, Stutsman, Katti, Ousterhout, Rosenblum, "Copysets", USENIX ATC 2013](https://www.usenix.org/system/files/conference/atc13/atc13-cidon.pdf)
- 【一次】位置証明の限界:遅延ベース測位に対し攻撃者は "a clear trade-off between the accuracy and the detectability of an attack"、topology-aware手法は "actually fare worse" — [Gill, Ganjali, Wong, Lie, "Dude, where's that IP? Circumventing measurement-based IP geolocation", USENIX Security 2010](https://www.usenix.org/legacy/event/sec10/tech/full_papers/Gill.pdf)。分散RTT三辺測量の実測は "median error of 60 km" — [K. Kohls ほか, "VerLoc: Verifiable Localization in Decentralized Systems", arXiv:2105.11928v3, 2021-10-01](https://arxiv.org/pdf/2105.11928)
- 【二次・検索結果要約のみ】Birnbaum importanceは信頼度関数の成分信頼度に関する偏微分として定義され、成分の独立を前提とする。従属成分では定義が分岐する(Miziuła & Navarro)— [Wolfram Language reference "BirnbaumImportance"](https://reference.wolfram.com/language/ref/BirnbaumImportance.html)(原典・論文本体は未開封)

### Inferences
- 個人単位の逓減(凹)報酬は分割で、逓増(凸)報酬は結託で回避される。逓減は総量、または偽装費用が正の属性(サブネット、位置、担保)に掛ける設計だけが残る。その属性の偽装費用が実質的なSybil costになる。
- Shapley値は「同一資源の複製」で増えるため冗長性の評価にそのまま使えない。Banzhaf/LOO型か類似度減衰が候補だが、後者は類似度の検証を要する。
- 測位誤差が数十km規模なら、位置は都市・地域粒度の独立性判定にしか使えない。

### Gaps
- 価格機構・price of anarchy、クラウド連合のShapleyゲーム、Birnbaum原典は未開封(末尾参照)。

## 7. トークン経済・メカニズムのシミュレーション基盤

### Takeaway
未調査(優先順位と利用枠の制約で着手できず)。

### Cited Findings
- なし。

### Inferences
- なし。

### Gaps
- cadCAD、radCAD、TokenSPICE、Machinations、Mesaほかの2026年時点の保守状況と戦略的エージェント適性は一切確認していない。

## 未確認・確認できなかった事項(unverified / could not confirm)

以下は一次資料を開けていない。記憶に基づく記述は事実として扱わないこと。
- **Filecoin**:2026年の容量・利用率(確認できたのはMessari Q3 2025の報道要約のみ)。Spark測定の検索成功率(検索結果要約では2024-04-18に1.22%、2024-09-25に12.8%、ピーク約26%、「検査だけ応答する」回避の懸念)。PDP、Filecoin Onchain Cloud。仕様書以降のFIPによる担保・手数料変更。PoRep技術報告。CEL文書の発行日。
- **Storj/Arweave/Sia**:Storj公式ブログのIP filtering記事(404)。/24回避の定量的普及度。Arweave 2.6仕様、replica 2.9、2026年の稼働状況。Siaの10-of-30符号化と現行docsでのサブネット規則の記載。
- **BOINC等**:Taufer et al.のhomogeneous redundancy論文。動機・定着の査読研究本体(Nov, Arazy, Anderson 2011;Darch & Carusi 2010ほか)。Gridcoin導入後の参加規模・プロジェクト側の対応と2026年の状況。Folding@homeの最大規模(記憶では2020年4月に約2.4 exaFLOPS。未確認)。Anderson論文の掲載誌書誌(記憶ではJ. Grid Computing 18:99–122, 2020)。
- **Helium**:位置偽装の外部報道・独立分析、SEC関連、Multicoin "New Models for Utility Tokens"(2018-02-13)本体とBME批判。HIP 15/17の式(画像)。HIP 70・138は題名と状態のみ確認。Blockworks報告の発行日。Q3 2026の発行額のドル換算。
- **Ethereum/Bitcoin**:地理・クライアント多様性インセンティブ研究、発行曲線改定案。Bitcoinの半減期(記憶では210,000ブロックごと)と難易度調整(記憶では2,016ブロックごと)は未開封。
- **理論**:Yokoo, Sakurai, Matsubara (2004, Games and Economic Behavior)。Aziz, Bachrach, Elkind, Paterson (2011, JAIR;404)。Ohta et al. (AAMAS 2008;404)。Birnbaum (1969) 原典(DTICは保守中、Miziuła & Navarro論文はPDF取得失敗。記憶では I_B(i) = ∂h(p)/∂p_i = h(1_i, p) − h(0_i, p))。price of anarchy(Koutsoupias–Papadimitriou、Roughgarden–Tardos、Johari–Tsitsiklis、Vetta、Marden–Wierman)と価格機構(Spawn、Tycoon、Kelly)は未着手。クラウド連合・資源プールのShapleyゲーム。遅延測位のCBG、CPV、GoAT、RAFT(404/403)。Babaioff et al. "On Bitcoin and Red Balloons" と Ohrimenko et al. は冒頭のみ閲覧で主張は未確認。ICML版Data Shapley、VerLocの第2著者・掲載会議、Kwon et al.の掲載会議。
- **シミュレーション基盤**:全項目。
