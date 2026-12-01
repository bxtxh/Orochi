# 4b. 先行研究の詳細：分散型の計算網、ストレージ網、ボランティア計算、報酬設計

> ラベルの意味は [README](./README.md#ラベルの凡例) を参照。出典の確認状態は、調査メモ [計算とAIの網](./research-notes/decentralized_compute_ai_networks.md) と [冗長性と報酬設計](./research-notes/redundancy_valuation_and_incentives.md) にある。日付のないページは2026年11月30日に閲覧した。暗号資産の価格は扱わない。
>
> 本書では、言語モデルの処理単位を「LLMトークン」と書き、暗号資産は「暗号資産トークン」または「譲渡できるトークン」と書く。裸の「トークン」で暗号資産を指さない。〔主張〕は当事者の自己申告で、独立の裏づけがないことを示す。各表の「共通点」「相違点」「再利用できる技術」「新たに研究する必要のある領域」の4行は、事実ではなく、作成者の評価である。

## 4b.0 要約

1. 本番で報酬に結びついている検証は、保護された実行環境（TEE）の証明か、稼働と性能の確認である。再実行による照合が本番の報酬を決めている証拠は、調べた範囲では見つからなかった。
2. 計算系の網では、顧客からの収入は発行額の数%〜2割程度にとどまる（多くは二次情報）。需要に応じた報酬の調整が均衡に達したことを示す独立の証拠もない。
3. 場所、独立性、有用性を報酬や割り当てに結びつけた網（Helium、Storj、Filecoin）では、その規則が偽装や回避の的になった。Heliumは2026年に、存在に払う方式をやめ、実際の通信量に比例する報酬へ移った。
4. 理論上、身元の分割と結託の両方に耐える配分は「貢献に比例し、係数は総量だけで決まる」形に限られる（Chenらの公理のもとで、貢献が1種類の量である場合の結果。4b.6.2）。シャープレイ値は複製で取り分が増える。独立性や多様性への上乗せは、この制約の外にある。
5. 【推測】再利用できるのは個々の部品（正規化つきのクレジット、同一ネットワークの束ね、総量に対する逓減、同時故障への加重）である。推論の処理能力の冗長性を限界貢献で価値づけた例は、調査メモの範囲では見当たらない。

## 4b.1 暗号資産トークンで供給を集める計算とAIの網

出典について、先に3点を断っておく。

- Messariの報告書の本体は開けていない。Messari由来の数値は、すべて二次情報である。
- 出典に利益相反がある。CoinDesk Researchの報告はio.netの委託による。FalconXの報告の共著者はSubnetStatsを所有している。Own Your Mind（以下OYM）はAKTとGRASSの保有を開示している。
- 公式資料にある利用実績は、すべて〔主張〕として扱う。

### Gensyn

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 信頼できない供給者に機械学習の計算を任せたときに、結果を確かめること。【事実】現在本番で動いているのは、AIが決済する予測市場のDelphiである（[testnet overview](https://docs.gensyn.ai/testnet/overview.md)） |
| 技術的なアーキテクチャ | 【事実】Verde：複数の供給者に委任し、結果が食い違った箇所だけを仲裁する。"with a guarantee of obtaining the correct result if at least one of them is honest"。RepOpsが浮動小数点の演算順序を固定し、機種が違ってもビット単位で再現する（[arXiv 2502.19405](https://arxiv.org/abs/2502.19405)、2025-02-26）。【事実】現行の文書の作業単位はREE（同じモデルと入力から同じ出力を得て、receiptを発行する）である。receiptが保証するのは "reproducibility of computation, not the correctness of inputs" で、重みや実行した機械は証明しない（[receipts](https://docs.gensyn.ai/tech/ree/receipts.md)） |
| 実証されている性能（条件つき） | 【事実】Verdeの追加費用は "practical" としか書かれていない〔主張〕。【二次】testnetで230,000+ model trainings、Delphiに87,000+ traders〔主張〕（[Binance Research](https://www.binance.com/research/projects/aigensyn)、2026-05-26）。【事実】別の公式リリースは "2,000,000+ AI models trained"、"165,000+ users" としており〔主張〕、数が合わない（[Gensyn Foundation](https://www.aap.com.au/aapreleases/cision20251215en47107)、2025-12-15）。独立の測定は【不明】 |
| 経済モデル | 【二次】mainnetは2026-04-22、暗号資産トークンの発行は2026-04-29。供給は100億で固定（"no inflation"）、発行時の流通は13.08%。"No pure airdrop"（public sale 3%、testnet rewards 2%）。収入の記載はない（Binance Research）。【事実】販売はEnglish auction（供給の3%）で、testnetの参加度に応じて2%の枠からbonusが出る（Gensyn Foundation）。担保、没収、買い戻しの仕組みは【不明】 |
| 本プロジェクトとの共通点 | 【推測】異種の機材をまたいで計算結果を照合する問題（RQ9）を扱っている |
| 本プロジェクトとの相違点 | 【推測】対象は学習と検証つきの実行で、推論サービスの冗長性や貢献の価値づけは扱っていない。暗号資産トークンは発行済みである |
| 再利用できる技術 | 【提案】演算順序を固定して機種間で一致させる考え方は、H-902（整数演算の一致）の比較対象になる。食い違った箇所だけを仲裁する手順は、照合の費用を下げる候補である |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】Verdeが本番の報酬に使われている証拠は見つからなかった。担保を取らない網で、再計算による照合が抑止として成り立つか（H-901）は、自分で調べる必要がある |
| 保守状況とライセンス | 【事実】RL Swarmは停止中（"No official swarms are running at this time"）、BlockAssistとCodeAssistは終了した。文書の索引に、Verde、担保、没収、ノード要件のページはない（[索引](https://docs.gensyn.ai/llms.txt)）。ライセンスは【不明】 |

### Bittensor（ChutesとTargonを含む）

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 作業の内容をサブネットごとに定義させ、1つの発行をサブネットと参加者に配分すること。Chutes（SN64）はサーバーレスの推論、Targon（SN4）は秘匿計算を提供する |
| 技術的なアーキテクチャ | 【事実】Yuma Consensusは、担保で重みづけた中央値（kappa≈0.5）を超える評価を切り捨て、bonds（移動平均）で検証者への配当を決める。評価を付けられるのは、担保の重みの上位128だけである（[docs](https://www.bittensor.com/docs/concepts/emissions)）。【事実】Chutes："The chutes network is now TEE-exclusive"。GPUの作業者はIntel TDXの秘匿VMが必須で、以前の検証方式（GraVal）は廃止された。bare metalと固定IPが必須で、RunpodやVastは使えない。GPUはa10、t4から8×H100まで（[chutes-miner README](https://raw.githubusercontent.com/chutesai/chutes-miner/main/README.md)）。【二次】Targon：Intel TDXとNVIDIA Confidential Computingを使う。証明を担うTVMの層は非公開である（[OYM](https://ownyourmind.pages.dev/tokenomics/targon-bittensor-confidential-compute/)、2026-04-10、更新2026-10-06） |
| 実証されている性能（条件つき） | 【事実】64のサブネットのチェーン上のデータを分析した独立の研究は、報酬が "overwhelmingly driven by stake" で、品質と報酬が整合せず、担保と報酬の集中が顕著だと報告している（[arXiv 2507.02951](https://arxiv.org/abs/2507.02951)、2025-06-29）。【事実】Targonの設計論文は、abstractに実験結果がない（[arXiv 2607.21865](https://arxiv.org/abs/2607.21865)）。【二次】Chutesの補助なしの原価はLLMトークン100万あたり約1.41ドルで、市場は0.18〜0.88ドル（[Pine Analytics](https://pineanalytics.substack.com/p/the-bear-case-for-bittensor-tao)、2026-03-23）。推論の速度や稼働率の独立の測定は【不明】 |
| 経済モデル | TAOの上限は2,100万（調査メモの見出しにある記載で、出典の箇所は示されていない）。【事実】初回の半減（2025-12）のあとは0.5 TAO/block（約3,600 TAO/日）。サブネットの暗号資産トークンは、所有者18%、供給者（miner）41%、検証者と担保の提供者41%に配る。サブネット間の配分は、価格の移動平均の比に (1 − MinerBurned) を掛け、32番目の取り分を中点とする関門を通す（docs）。Chutesの報酬は、7日間の計算時間の合計と、初回提供のbountyで決まる（README）。【二次】配分の規則は2025-02〜2026-06の16か月で3方式を経た。2番目のTaoflow（資金の純流入の移動平均、2025-11）は、自分のサブネットを買って上乗せを得てから売り、別の自分のサブネットへ回る裁定を許したと説明されている（[FalconX](https://www.falconx.io/newsroom/state-of-bittensor-subnet-adoption-trends-network-mechanics-and-covenants-departure)、2026-05-13。[TAO Daily](https://taodaily.io/taoflow-is-gone-as-bittensor-ships-its-biggest-emission-mechanism-overhaul-yet/)、2026-06-23）。【二次】128のサブネットのうち67が、供給者向けの報酬の99%以上を焼却している（2026-04-16）。TAOの約70%が担保に入っている（FalconX）。顧客からの収入との比は4b.7(b) |
| 本プロジェクトとの共通点 | 【推測】異質な仕事への貢献を、1つの発行から配分しようとしている |
| 本プロジェクトとの相違点 | 【推測】配分は、検証者の採点と、担保や価格で決まる。本プロジェクトは測定した限界貢献で決めようとしている。Chutesは1台（1つのTEE）でモデル全体を動かす（Targonの実行の単位は、調査メモに記載がない）。ChutesのようにTEE、bare metal、固定IPを必須にする設計は、家庭の機材の多くを対象から外す |
| 再利用できる技術 | 【提案】規則そのものより、失敗の記録が参考になる。担保で重みづけた採点は品質から離れたと報告され、資金の純流入に連動する配分は自己売買による裁定を許したと説明されている（後者は二次情報） |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】主観的な採点にも価格にも頼らない配分（RQ4）。配分の規則が操作されないかを、運用の前に確かめる手順（EXP-08b） |
| 保守状況とライセンス | 稼働中。【二次】2026-04-09、72Bのモデルの分散事前学習を行っていたCovenant AIが離脱した。"decentralization theatre" と批判し、3人の多重署名による実効支配と、発行の停止を主張した。共同創業者は "I do not have the ability to suspend emissions" と否定したが、当該サブネットの暗号資産トークンの売却は認めた（[The Block](https://www.theblock.co/post/396959)、[The Block](https://theblock.co/post/397028/bittensor-co-founder-denies-suspending-subnet-emissions-after-covenant-ai-exit)）。【二次】稼働中のチェーンに評議や投票の機関はなく、特権操作は単一の管理者鍵による（[OYM](https://buttondown.com/ownyourmind/archive/whose-hard-cap-is-actually-in-the-code/)、2026-08-19）。ライセンスは【不明】 |

### Akash

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | コンテナとGPUを貸し借りする市場を、特定の事業者なしに作ること |
| 技術的なアーキテクチャ | 【事実】貸し出し（lease）の市場。家庭向けのHomenodeの対象は、RTX 3090、4090、5090、RTX Pro 6000を積んだデスクトップかサーバーで、モバイルだけの機材は使えない。担保の記載も、計算結果を検証する仕組みの記載もない（[Homenode](https://homenode.akash.network/)） |
| 実証されている性能（条件つき） | 【二次】2026年第1四半期：新規の貸し出し43,540件、GPUは平均で利用可能334基のうち84基が使用中（[Crypto Daily](https://cryptodaily.co.uk/2026/06/akt-after-ai-rally-decentralized-compute-utilization)、2026-06-03、Messariを引用）。稼働中の供給者は平均58（OYM、2026-08-19、Messariを引用）。【事実】H100の1 GPU時間の定価は約2.73ドル（2026-11-03、幅は2.04〜3.16ドル。Akashの自社公表）。【二次】同じページのAkashによる集計では、Vast.aiが約1.73ドルから、RunPodが1.99〜2.89ドル、AWSが約6.88ドル（2026-09-12、構成は同等ではない。[The Bid](https://akash.network/the-bid/h100-rental-price-2026-cost-per-hour/)） |
| 経済モデル | 【事実】BME（AEP-76、Mainnet 17、2026-03-23）：借り手がAKTを焼却して、譲渡できない米ドル連動のACTを発行する。決済のときにACTを焼却し、供給者にAKTを払う（金庫を優先し、不足分だけ新規に発行する）。担保率0.95で警告、0.90で発行を止める。価格が急落すると新規発行でインフレになりうることを、仕様が明記している（[AEP-76](https://akash.network/roadmap/aep-76/)）。Homenodeの手数料は30%。RTX 5090で年に約2,698ドル（稼働80%、1時間0.55ドル）〔主張〕（Homenode）。【二次】2026年第1四半期の貸し出し収入は253,250ドルで、前期比45%減（Crypto Daily）。【事実】累計の利用額は2026年第1四半期中に500万ドルを超えた〔主張〕（[Akash Q1 report](https://akash.network/blog/akash-network-q1-2026-report/)、2026-04-01） |
| 本プロジェクトとの共通点 | 【推測】家庭のGPUを供給に入れようとしている。需要側の単位を、譲渡できない安定した単位にしている |
| 本プロジェクトとの相違点 | 【推測】時間貸しであり、冗長性や貢献の価値づけはない。値付けは市場に委ねている |
| 再利用できる技術 | 【提案】需要側の単位と供給側の報酬を分ける構造。発行を止める閾値を仕様に書いておく書き方 |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】暗号資産トークンを持たない場合に、同じ分離が成り立つか（H-602）。市場の値付けに委ねる方式は、RQ4の対立する方式にあたる |
| 保守状況とライセンス | 【事実】AEP-76は2026-03-23にFinal。testnetで、警告を飛ばして停止に入る不具合を修正した（[Akash blog](https://akash.network/blog/what-burn-mint-equilibrium-means-for-akash/)、2026-03-18）。【二次】Homenodeは2026-08-11に公開ベータ（OYM）。2026年第2〜第3四半期のデータ、供給者側の担保の要件、ライセンスは【不明】 |

### Render（Saladを含む）

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | レンダリングとAI計算のジョブを、GPUの持ち主に配ること。Saladは家庭用GPUの網で、Renderのサブネットになることが承認された |
| 技術的なアーキテクチャ | 【事実】検証は、ベンチマークと定期的なproof-of-compute（GPUの利用可否、VRAM、PCIe、温度、ソフトウェアの完全性）による。対象はRTX 4090、5090、H100など。Appleは除外。回線は100/75 Mbps、OSはLinux（[RNP-021](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-021.md)、2025-11-04、Implemented）。【事実】Saladは、1日あたり約60,000基のGPUが生存を報告しているとする〔主張〕（[RNP-023](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-023.md)、2026-03-26、Approved） |
| 実証されている性能（条件つき） | 【二次】2026-07の焼却は105,025 RENDER（160,008ドル。最大の1件が71,998ドル）（[KuCoinが転載した集計](https://www.kucoin.com/news/insight/RENDER/6a6de0789bd794000857627b)、2026-08-01）。【推測】Saladの例示値では、GPU 1基あたりの売上は年に約72ドルである（430万ドル÷60,000基）。【二次】SaladのCEOは、家庭用GPUはVRAMが小さく家庭の回線を使うので、学習や低遅延の用途には向かず、画像生成、創薬、大規模データ処理のような費用重視の用途に向くと述べている（[Cointelegraph](https://cointelegraph.com/news/what-role-is-left-for-decentralized-gpu-networks-in-ai)、2026-01-30） |
| 経済モデル | 【事実】顧客は米ドルかRENDERでクレジットを買う。ジョブのあと、その95%で市場からRENDERを買って焼却し、5%はOTOYに入る。報酬は、ジョブ分（25 RENDER × 機種の倍率 × 稼働時間/168。RTX 4090が1、H200が5.0）と、稼働分（1期あたり2 RENDER、稼働率に比例）の2本立て。担保は要らず、収益の最初の100ドルを留保する（RNP-021）。【事実】発行は焼却量に連動しない定額で、最初の5年に厚い。2年目は5,905,580 RENDER（月に492,132）（[RNP-001](https://raw.githubusercontent.com/rendernetwork/RNPs/main/RNP-001.md)、[Knowledge Base](https://know.rendernetwork.com/basics/burn-mint-equilibrium)）。【事実】Saladの現行の報酬は米ドルで計上され、ギフトカードやPayPalなどに換える。例示では、1年目の収入が約430万ドル、「Chef」への報酬が月に約88,240 RENDERで、焼却が報酬を収入の約4%分上回る設計である（RNP-023） |
| 本プロジェクトとの共通点 | 【推測】稼働していることと、処理したことを、別々に報いている。担保を取らない |
| 本プロジェクトとの相違点 | 【推測】Appleの機材を除外しており、本プロジェクトの手元の機材（Mac）は対象にならない。稼働分の報酬は定額で、冗長性への寄与から計算したものではない |
| 再利用できる技術 | 【提案】稼働分と処理分の2本立て。担保の代わりに初期の収益を留保する方法 |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】待機への報酬の大きさを何から決めるか（RQ3）。Renderは稼働分から処理分へ比重を移す設計で、財団が稼働分を減額するか最大3倍に増額できる（RNP-021）。裁量ではなく測定から決める方法は示されていない |
| 保守状況とライセンス | 【事実】RNP-021はImplemented、RNP-023はApproved。ライセンスは【不明】 |

### io.net、Aethir、Golem、Nesa

| 項目 | io.net | Aethir | Golem | Nesa |
|---|---|---|---|---|
| 解決しようとしている問題 | GPUとクラスタの時間貸し | GPUコンテナの貸し出し | 仮想マシン上の計算の市場 | モデルを分割して異種のノードに配る推論 |
| 技術的なアーキテクチャ | 【事実】毎時のProof-of-Work（1時間に最大15分）で、実機かどうか、申告どおりの性能とVRAMかを確かめる。失敗すると "Not Block Reward Ready" になる（[docs](https://io.net/docs/guides/workers/proof-of-work)） | 【事実】Checkerが、生存（毎分）、品質（毎分）、容量（日次）を検査する（[checker](https://docs.aethir.com/checker-guide/what-is-the-checker-node/how-do-checker-nodes-work)） | 【事実】供給者がCPU時間あたりの値段を付ける。Linux x86-64と入れ子の仮想化が必要で、ARMとmacOSは使えない。選定は評判と価格などによる。結果の検証の記載はない（[provider FAQ](https://docs.golem.network/docs/providers/provider-faq)） | 【事実】BSNSでモデルを分割して異種のノードに配り、TEEを併用する。家庭用の機材が対象（[arXiv 2407.19775](https://arxiv.org/abs/2407.19775)、2024-07-29、査読は不明）。最低要件は多コアCPU、RAM 4GB、50GB（[docs](https://docs.nesa.ai/nesa/run-a-nesa-node/prerequisites)） |
| 実証されている性能（条件つき） | 【二次】AWSより約70%安いとしている〔主張〕（委託報告）。独立の測定は【不明】 | 【二次】利用料を払ったアドレスは累計61。米ドル建ての利用料は2026年第1四半期から第2四半期に約41%減った（[OYM](https://buttondown.com/ownyourmind/archive/aethir-hired-its-own-biggest-holder/)、2026-09-01、単一の出所） | 【不明】 | 【二次】"8.5M daily on-chain inference requests"、"170,000 miners" は自己申告〔主張〕。収入は非公開（[Our Crypto Talk](https://ourcryptotalk.com/blog/ai-needs-private-inference-can-nesa-deliver)、2026-11-16）。第三者の監査や測定は、検索では見つからなかった |
| 経済モデル | 【事実】担保はGPU 1基あたり 200 IO × max(1, 倍率)（H100が10、4070が0.25）。14日の待機期間がある。偽装などで没収し、1か月の再審のあと焼却する（[docs](https://io.net/docs/guides/staking/io-staking)）。【二次】上限8億のうち3億が供給者への報酬（約20年）。2026-06-11から、報酬を米ドル建ての目標で決める方式（IDE）（[CoinDesk Research](https://coindesk.com/research/the-incentive-dynamic-engine-a-new-era-for-io-net-tokenomics)、2026-06-12）。収入との比は4b.7(b) | 【事実】担保は機種ごとの値×係数（2025-12-22時点でH100が45,095 ATH、RTX 4090が6,324 ATH）。日次で30分を超える停止は利用料を没収。月次の稼働率が70%未満か、仕様の不一致なら担保の100%を没収。没収分は借り手の補償に回す（[staking](https://docs.aethir.com/aethir-cloud/aethir-cloud-host/operational-requirements-for-cloud-hosts/staking-as-cloud-host/staking-parameters.md)、[slashing](https://docs.aethir.com/aethir-cloud/aethir-cloud-host/operational-requirements-for-cloud-hosts/slashing-mechanism.md)）。計算報酬の発行の詳細は "will be released in the near future" のままである（[emissions](https://docs.aethir.com/aethir-tokenomics/compute-reward-emissions.md)） | 【事実】供給者の自由な値付け。"No earnings are guaranteed"。発行の有無は【不明】 | 【二次】mainnetは2026-05-09、暗号資産トークンの発行は2026-06-24頃。当初10億、インフレ率は約8%から下限1.8%へ。【事実】供給者の担保の記載はない |
| 本プロジェクトとの共通点 | 【推測】申告された能力を定期的に実測する。弱い機材の重みを小さくする | 【推測】供給者とは別の監視役が、稼働を外から測る。本プロジェクトの「証人」に近い | 【推測】一般の機材の持ち寄り | 【推測】最も近い。信頼できないノードへの単一モデルの分割、低い参加の下限 |
| 本プロジェクトとの相違点 | 【推測】担保と没収が前提 | 【推測】担保と没収が前提 | 【推測】結果の検証の記載がなく、冗長性の評価も見当たらない | 【推測】主張に独立の裏づけがない。暗号資産トークンは発行済み |
| 再利用できる技術 | 【提案】定期の実測で申告を確かめる方法 | 【提案】稼働率の閾値による段階的な扱い | 【提案】とくになし | 【提案】現時点では、再利用できる実測がない |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】担保なしで、偽の供給を抑える方法 | 【推測】監視役そのものをどう信頼するか | 【推測】とくになし | 【推測】分割が不利になる条件（[01](./01-critical-assessment.md) のB）が解決された証拠はない。H-101とH-104は自分で測る |
| 保守状況とライセンス | 【二次】2024-04に報酬目当ての偽装があった（"~1.8M fake GPUs attempting to connect"、[The Block](https://www.theblock.co/post/291315/solana-based-depin-io-net-ceo-claims-network-was-attacked-in-detailed-postmortem)、2024-04-28）。ライセンスは【不明】 | 【二次】建設の提携先の1社が、最大供給の約15%を保有または権利として持つ。焼却と可変の利用料は計画だけで、動いていない（OYM）。ライセンスは【不明】 | 【事実】2025-10以降のブログは3本で、GPUの供給者に関する記事は2024年が最後（[blog](https://blog.golem.network/)）。ライセンスは【不明】 | 【事実】ソフトウェアはベータ。分割が本番で使われている割合、没収の仕組み、ライセンスは【不明】 |

### そのほかの網

| 名称 | 対象と仕組み | 検証と信頼の前提 | 経済モデルと状況 |
|---|---|---|---|
| Prime Intellect | 【二次】LLMトークン単位で課金する計算の市場と、学習の基盤。INTELLECT-2の推論の作業者はRTX 3090×4で足りる（[Latent Space wiki](https://latent.space/wiki/prime-intellect/)、2026-09-17時点） | 【事実】TOPLOC：中間の活性値のハッシュで、モデル、プロンプト、精度の改変を検出する。証明は32 LLMトークンあたり258バイト。"no false positives or negatives in our empirical evaluations"〔主張〕（[arXiv 2501.16007](https://arxiv.org/abs/2501.16007)、2025-01-27） | 【二次】プロトコルはtestnet上で、試験用の暗号資産トークンによる担保と没収だけがある（[Galaxy](https://www.galaxy.com/insights/research/decentralized-ai-training)、2025-09-15）。2026-07に顧客6,000+、年換算の収入1億ドル超〔主張〕（Latent Space wiki）。暗号資産トークンの発行の有無は【不明】 |
| Nous Psyche | 【事実】Solana上の調整役のもとでの分散学習。許可制のtestnetから始めた（[Nous](https://nousresearch.com/nous-psyche/)、2025-05-14） | 【事実】witnessがBloom filterでほかの参加者を検証する（偽陽性がある）。"We've developed a theoretical model for verification, but a practical implementation is still an open problem."。重点を "from provability to performance" へ移した（[Nous](https://nousresearch.com/the-next-phase-of-psyche)、2025-09-29） | 【二次】報酬の仕組みは学習の実行で使われていない（Galaxy）。2026年の状況は【不明】 |
| Ritual | 【事実】AIの推論を1つのTEEの実行役で行い、証明をチェーンに登録する（[docs](https://docs.ritualfoundation.org/)） | 【事実】"The block builder only accepts results from registered executors with valid attestations"。重複実行をしない理由は、費用と、GPUの浮動小数点の機種差である。開始時点の実行役は許可リストによる | 【二次】mainnetと暗号資産トークンの発行は2026-10-26。当初100億、上限なし、年に約5%の発行、基本手数料を焼却、airdropは0.5%（[KuCoin blog](https://www.kucoin.com/blog/ritual-mainnet-ritual-tokenomics-airdrop)、2026-10-27） |
| Hyperbolic | 【事実】PoSP：抜き取りとゲーム理論による検証（[arXiv 2405.00295](https://arxiv.org/abs/2405.00295)、v3は2025-05-31） | 【事実】"Our protocol has a pure strategy Nash Equilibrium, compelling rational participants to act honestly"。参加者が合理的であることが前提で、abstractに結託への対策と実装の証拠はない | 2026年の状況は【不明】 |
| Cocoon（TON） | 【事実】"enables running AI models in trusted execution environments, while earning TON cryptocurrency for compute services"（[GitHub](https://github.com/TelegramMessenger/cocoon)） | 【事実】VMイメージのチェックサムを再現できる | 開始日と利用量は【不明】 |
| Ambient | 【二次】推論を仕事とするPoWのチェーン（[Crypto Briefing](https://cryptobriefing.com/ambient-layer-1-blockchain-ai-inference/)、2026-09-04） | 【二次】Proof of Logits | 【二次】暗号資産トークンなし。"134 billion tokens" を提供した〔主張〕 |
| Grass | 【二次】利用者が帯域を貸し、公開Webの収集に使われる。AIの計算ではない（[Weiss Ratings](https://weissratings.com/en/weiss-crypto-daily/this-ai-crypto-is-making-millions-here-s-the-catch)、2026-10-06） | — | 【二次】報酬はUSDCで、GRASSの保有は受給の条件ではない。報告された収入は計3,210万ドル（2025-03-14〜2026年上期）〔主張〕。監査ではない。収入とGRASSの需要を結ぶ仕組みは不明確とされる |
| Acurast | 【事実】スマートフォンのTEE、証明サービス、評判の仕組み（[arXiv 2503.15654](https://arxiv.org/abs/2503.15654)、v2は2026-01-08） | 同左 | 【事実】abstractにAIの性能の測定値はない。台数と収入は【不明】 |
| Gradient（Parallax） | 【事実】層を異種のGPUとMac（MLX、vLLM、SGLang）に割り当てるパイプライン並列。Apache-2.0（[GitHub](https://github.com/gradientHQ/parallax)） | 【事実】検証、信頼の前提、暗号資産トークンの記載はない。"real volunteer nodes" で評価し、信頼できないノードは扱わない〔主張〕（[arXiv 2509.26182](https://arxiv.org/abs/2509.26182)、2025-09-30） | なし |
| Inference.net（旧Kuzco） | — | — | 【事実】devnetの文書は、HTTP 301でSNSのアカウントへ転送される（2026-11-30に観測、[devnet docs](https://docs.devnet.inference.net/epoch-3/staking)）。ポイントが暗号資産トークンにならなかったとされる件は【不明】 |
| Pluralis、Fortytwo、Templar | 【二次】Pluralisは8Bのモデルを、4大陸の家庭用GPU（80 Mb/sの家庭回線）で学習した。Fortytwoは小さいモデル群による推論で、分割ではない。Templarはデータ並列の学習（Galaxy） | — | 【二次】Pluralisは所有と収益の分配が未定義。学習の網で暗号資産トークンによる報酬とチェーン上の没収が動いていたのはTemplarだけで、その後Bittensorを離れた |

- 【事実】Chutes、Ritual、Cocoon、io.net、Akash、Renderは、1台（1つのTEE）でモデル全体を動かす。
- 【推測】信頼できないノードの間での層の分割、暗号資産トークンによる報酬、独立の検証の3つを満たす本番の網は、確認できなかった。暗号資産トークンつきで単一モデルの分割の本番稼働を主張しているのはNesaだけである。
- 【二次】査読つきの文献レビューは、暗号資産トークンを使った経済設計の成果を定量的に検証した研究がほとんどないと指摘している。価格の下落、供給者の離脱、需要の減少が連鎖する "death spiral" と、需要側の制約を挙げ、報酬を法定通貨建てで固定する提案を紹介している（[Frontiers in Blockchain](https://www.frontiersin.org/journals/blockchain/articles/10.3389/fbloc.2025.1644115/full)、2026-03-09）。

## 4b.2 ストレージ網

### Filecoin

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 保持を装う不正を塞ぐこと。【事実】それ以前の証明は "only guarantee that a prover had possession of some data at the time of the challenge/response" である。防ぎたい攻撃は3つある。Sybil（"pretend to store (and get paid for) more copies than the ones physically stored by creating multiple Sybil identities, but storing the data only once"）、Outsourcing（"relying on quickly fetching data from other storage providers"）、Generation（"efficiently generating on-demand using a small program"）（[Filecoin 白書](https://filecoin.io/filecoin.pdf)、2017-07-19、§3） |
| 技術的なアーキテクチャ | 【事実】PoRepは、データが "its own uniquely dedicated physical storage" に複製されたことを証明する。PoStは、一定の期間、保持が続いていることを証明する（白書 §3）。WindowPoStは、1日を30分×48の締切に分ける（仕様書のSector Faults）。【事実】配信は別である。配信役は "not required to store pieces through time or generate proofs of storage" で、受け渡しは "without the network witnessing the exchange of file" で行われる。分割して送り、支払いを少しずつ行うことで代える（白書 §5.3）。**証明されるのは保持であって、配信の能力ではない** |
| 実証されている性能（条件つき） | 【不明】2026年の容量、利用率、検索の成功率は、原典を確認できていない（第三者の四半期報告の報道要約を、検索結果で見ただけである） |
| 経済モデル | 【事実】発行の30%は時間で減衰し、70%は網の容量に連動する（baseline minting。基準線は2.5 EiBから始まり、年率100%で伸びる。式は下）。報酬の重みは、容量×品質の倍率で決まる。倍率は、空の容量が1倍、通常の取引が1倍、認証された顧客の取引が10倍。空の容量と通常の取引を同率にする理由は "to make self dealing irrational"。認証は "a layer of social trust" と明記されている（[Sector Quality](https://spec.filecoin.io/#section-systems.filecoin_mining.sector.sector-quality)）。【事実】担保と罰：障害中は1日ごとに「2.14 days worth of block reward」（初日は猶予）、検出されたときは1.5日分、42日続くと強制終了、終了の手数料は90日分が上限。合意に対する違反は "loss of all pledge collateral" と停止で、通報者に報奨が出る。報酬は180日かけて線形に確定し、担保を兼ねる（[Sector Faults](https://spec.filecoin.io/#section-systems.filecoin_mining.sector.sector-faults)） |
| 本プロジェクトとの共通点 | 【推測】「1回だけ保存して複数分の報酬を得る」不正は、本プロジェクトの「1台を複数に見せかける」不正と同じ形をしている。保持と配信を分けている点は、[01](./01-critical-assessment.md) のDの区別と重なる |
| 本プロジェクトとの相違点 | 【推測】守る対象は、ほかに複製のない利用者のデータである。本プロジェクトの重みは公開されていて取り直せるので、保持の証明に大きな仕組みを割く理由は薄い。担保が前提である |
| 再利用できる技術 | 【提案】発行を網の成長に連動させる型。報酬の確定を遅らせて担保の代わりにする方法（EXP-08b-3のEP-3にあたる）。大きな倍率を、検証できない属性に掛けないという教訓 |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】「すぐ応答できる状態」の証明。Filecoinは配信を合意の層で証明していない。本プロジェクトで価値の中心になるのはこちらである（RQ3、H-301） |
| 保守状況とライセンス | 【事実】仕様書は2026-11-30に取得した。その後の改定で値が変わっている可能性があり、現行値は【不明】。ライセンスは【不明】 |

発行と担保の式（[Block Reward Minting](https://spec.filecoin.io/#section-systems.filecoin_token.block_reward_minting)、Sector Quality。原典の表記のまま）：

```
M∞ = 55%·FIL_BASE = 1.1×10^9 FIL,  λ = ln2/(6yr),  γ = 0.7
b(t) = b0·e^{g t},  g = ln(1+g_a)/31536000s
M_S(t) = M∞S·(1 − e^{−λt}),  M∞S = M∞·(1−γ),  M∞B = M∞·γ
R̄(t) = min{b(t), R(t)},  R̄_Σ(t) = ∫_0^t R̄(x)dx
θ(t) = (1/g)·ln( g·R̄_Σ(t)/b0 + 1 )
M_B(t) = M∞B·(1 − e^{−λθ(t)}),  M(t) = M_S(t) + M_B(t)
SectorInitialPledge = SectorInitialStoragePledge + SectorInitialConsensusPledge
SectorInitialStoragePledge = Estimated20DaysSectorBlockReward
SectorInitialConsensusPledge = 30% × FILCirculatingSupply × SectorQAP / max(NetworkBaseline, NetworkQAP)
```

- 【推測】baseline部分は、網の容量が基準線に届かない間は発行が遅れる仕組みである。連動する先は累積の容量（基準線で頭打ち）であって、需要でも有用性でもない。
- 【事実】優遇倍率の悪用：Filecoinの経済設計の研究班は、"Misuse of the datacap program is a critical problem. It undercuts data storage businesses by becoming the primary rational strategy"、"at least 1 of the 3 tools say that nearly 45% of the datacap allocated today has open disputes with no resolution" と書いている。対策の案は、検索の試験を条件にした割り当てと、段階的な罰である（[CryptoEconLab](https://hackmd.io/@cryptoecon/rknAqoOAh)、発行日は不明）。
- 【事実】公式も、"identify risks of incentive abuse" のための自動化が必要だと認めている。優遇の条件として、複数の供給者と複数の地域への分散した複製と、公開データの検索への応答を求め、botで監視している（[Filecoin blog](https://filecoin.io/blog/filecoins-growth-trajectory-the-role-of-fil-and-compliance)、2023-09-12）。
- 【推測】検証できるのは容量だけなので、有用性は「社会的な信頼」による倍率で補った。その倍率が攻撃の的になった。

### Storj、Sia、Arweave

| 項目 | Storj | Sia | Arweave |
|---|---|---|---|
| 冗長化 | 【事実】Reed-Solomon符号。本番の既定は `29/35/80/110-256B`（k/m/o/nの形式）（[config](https://raw.githubusercontent.com/storj/storj/main/satellite/metainfo/config.go)） | 【事実】消失訂正符号（[Sia 白書](https://sia.tech/sia.pdf)、2014-11-29）。符号の具体的な構成は【不明】 | 【事実】"Users pay upfront for the storage of 20 replicas for 200 years, at present costs"。packingで複製を一意にする（[Arweave 白書](https://www.arweave.org/files/arweave-lightpaper.pdf)、Draft 17、2023-12-26） |
| 同じネットワーク上のノードの扱い | 【事実】既定で、同じ/24（IPv6は/64）からは1セグメントにつき1片だけを置く（[config](https://raw.githubusercontent.com/storj/storj/main/satellite/overlay/config.go)）。"all nodes from the mask /24 are considered as only the one node… This filter doesn't applicable to the audits"（[forum](https://forum.storj.io/t/ip-filtering-deep-dive/1299)、2019-08-29） | 【事実】`IPv4FilterRange = 24`、`IPv6FilterRange = 54`。"Filter filters host addresses which belong to the same subnet to avoid selecting hosts from the same region"（[siad](https://raw.githubusercontent.com/SiaFoundation/siad/master/modules/renter/hostdb/hosttree/addressfilter.go)）。renterd v1.0.8は24/32で、`AllowRedundantIPs` の設定がある（[renterd](https://raw.githubusercontent.com/SiaFoundation/renterd/v1.0.8/internal/utils/net.go)） | 【事実】ネットワークの規則ではなく、採掘の効率の式で扱う。持っていないデータを足すほうが、持っているデータの複製を足すより得になる（式は下） |
| 監査と罰 | 【事実】確率的な抜き取りの監査。評判の既定値は `AuditLambda 0.999`、`AuditDQ 0.96`、`AuditCount 100`（[config](https://raw.githubusercontent.com/storj/storj/main/satellite/reputation/config.go)）。最初の9か月は、報酬の75%、50%、25%を留保する（[規約](https://www.storj.io/legal/supplier-terms-conditions/)、最終更新2026-09-25） | 【事実】"The storage proofs contain no mechanism to enforce constant uptime"（白書）。証明に失敗すると担保を没収して焼却する。稼働率が98%を下回ると評価が下がる（95%で0.91、90%で0.51、80%で0.03）（[docs](https://docs.sia.tech/hosting/about-hosting-on-sia)） | 【事実】証明の出題の半分を全区画にまたがらせ、完全な複製を優遇する。配信は "Karma and Optimistic Tit-for-Tat" などの相互主義で、プロトコルによる証明はない |
| 身元の水増しへの対処 | 【事実】身元はproof of workで作る。規約は "Operate more than one (1) Storage Node behind the same IP address" と、支払先の分割を禁じている | 【事実】期間を固定して預けるコイン | 【不明】 |
| 回避の記録 | 【事実】VPSやVPNの転送で/24の制限を回避する運営者がいることが、フォーラムで議論されている。"it is impossible to see if someone is using a VPN"。抑止になるのは、遅延が増えて競争に負けることと、VPNの費用だけとされる（[forum](https://forum.storj.io/t/nodes-uses-vpn-to-bypass-24-rule/20170)、2022-11-06）。広がりの程度は【不明】 | 【不明】 | 【不明】 |

Storjの耐久性と修復の式（[Storj 白書](https://www.storj.io/storjv3.pdf) §3.4、§7.1。α=1/MTTF、γ=1/MRT、mは修復の閾値）と、Arweaveの採掘効率の式（白書 §3.4）。どちらも調査の際にPDFの組版から再構成したものである。

```
P(D) = e^{−λ} Σ_{i=0}^{n−k} λ^i / i!,  λ = p·n
LR = [1/((m+1)·ln(n/m))]·[m!/(k−1)!]·(α/γ)^{m−k+2},  ED = n/k,  BR = α(n−m+k)/(k·ln(n/m))
perf_unique(n,m) = (1/2)(1 + n/m),  perf_copied(n,m) = (1/2)(1 + 1/m)
rmpe(n,m) = (2n + m + 1)/(m + 1) = 1 + 2n/(m+1)     # n→m, m→∞ で3
```

- 【推測】StorjとSiaは、独立でないことの判定を、IPアドレスの前半という安い目印に頼っている。抑止力の実体は、回避にかかる費用（VPNの費用と遅延）である。
- 【推測】Storjの規則は「報酬を減らす」のではなく、「割り当てを1ノード分に束ねる」形で逓減を実現している。Storjの耐久性の式は、故障が独立であることを前提にしている。

## 4b.3 ボランティア計算

### BOINC

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 有志の異種の機材で科学計算を行うこと。そのために、機種の違いをならしたクレジットを与え、申告の水増しを抑え、結果の正しさを確かめる |
| 技術的なアーキテクチャ | 【事実】重複実行による検証：同じジョブを2台に配り、一致しなければ追加して、定足数まで続ける。機種差への対処：数値が機種で変わる場合は、同じ類（OSとCPUのベンダー、またはCPUのモデルまで）の中だけで重複させる（homogeneous redundancy）。適応的な重複：（ホスト、アプリの版）の組ごとに、連続して検証に通った数が閾値を超えると、重複の確率を0に近づける（[Anderson、arXiv:1903.01699](https://arxiv.org/pdf/1903.01699)、2018-12-09付） |
| 実証されている性能（条件つき） | 【事実】約700,000台、400万CPUコア、560,000 GPU、平均93 PetaFLOPS（同論文の時点）。一方で "the volunteer population has gradually declined"。利用者は約100万から "200K or so" に減った。企業の名前を付けたクライアントは、長期の増加につながらなかった（同論文） |
| 経済モデル | なし。クレジットは計算量の記録である（調査メモの範囲に、換金の仕組みの記述はない）。【事実】クレジットは、実行時間×最大性能の申告を、アプリの版ごと、ホストごとに正規化して求める（式は下）。"PFC(J) is not reliable; cheaters can falsify elapsed time or device attributes"。ホストごとの正規化により、過大な申告は以後の縮小で打ち消される。1回だけの巨大な申告は妥当性の検査で、長いジョブだけを捨てる行為（"cherry picking"）は `scale_probation` で対処する（[CreditNew](https://raw.githubusercontent.com/wiki/BOINC/boinc/CreditNew.md)） |
| 本プロジェクトとの共通点 | 【推測】異種の機材を共通の尺度に載せる。申告を信用しない。換金できない記録で貢献を表す |
| 本プロジェクトとの相違点 | 【推測】待てる一括の計算であり、応答時間の基準も、冗長性の評価もない。クレジットが測るのは計算量（費用の側）であって、もたらした価値ではない |
| 再利用できる技術 | 【提案】ホストごとの正規化。評判に応じて重複の率を下げる方法。評判を（ホスト、版）の単位で持つこと。同じ類の機材の中だけで照合する方法（H-902が棄却された場合の代案になる） |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】応答時間の基準がある仕事での照合。計算量ではなく価値に基づく配分（RQ4）。金銭なしで参加が続く条件（利用者が減った事実は、RQ6にとって不利な証拠である） |
| 保守状況とライセンス | 【事実】wikiの文書は2026-11-30に取得できた。開発の頻度とライセンスは【不明】。論文の掲載誌の書誌は照合していない |

```
第1世代: C = H.whetstone * J.cpu_time
CreditNew: PFC(J) = T * peak_flops(J)
app_version.pfc_scale = (X/app_version.pfc_avg)                  # cross-version
host_scale = app_version.pfc_avg / host_app_version.pfc_avg      # host normalization, 上限10
C = F * cobblestone_scale,  cobblestone_scale = 200/86400e9
```

- 【事実】BOINCは、プロジェクト間の中立（"Project neutrality"）と機材間の中立（"Device neutrality"）が "inconsistent; we can't satisfy them both" だと認めている（[CreditNotes](https://raw.githubusercontent.com/wiki/BOINC/boinc/CreditNotes.md)）。
- 【事実】資料の間に不整合がある。論文は "one unit of credit represents one day of a CPU with a Whetstone benchmark of 1 GFLOPS" と書くが、wikiの係数では1 GFLOPSの1日が200クレジットになる。
- 【二次】参加者は "male, middle-aged, IT professionals" が多いという調査がある（Anderson論文 §10.6の引用。原典は開いていない）。

### GridcoinとFolding@home

- 【事実】Gridcoinは、BOINCのクレジットに暗号資産の報酬を載せた。報酬は、BOINCのRecent Average Creditから計算するMagnitudeで決まる。査読つきの論文が、"the second issue gives an attacker the ability to steal the work performed by a BOINC user, and thus effectively steal his Gridcoins" という欠陥と、全利用者のメールアドレスの露出を示し、開示のうえで修正案を出した（[Grothe ら、USENIX WOOT '17](https://www.usenix.org/system/files/conference/woot17/woot17-paper-grothe.pdf)）。
- 【推測】換金できない記録に金銭の価値を後から載せると、記録の仕組みが想定していなかった攻撃の動機が生まれる。
- 【不明】Gridcoinの導入が参加の規模に与えた影響。Folding@homeの規模と仕組み（調査メモに、確認済みの記述がない）。

## 4b.4 無線の網：Helium

Heliumは、無線の基地局の持ち主に、電波の届く範囲を証明させて報いた（Proof-of-Coverage、以下PoC）。2020年の時点で密度と重複に対する逓減を備えていたが、偽装との応酬が続いた。経過は次のとおりで、すべて【事実】である（出典は各HIP）。

| 日付 | 文書（状態） | 内容 |
|---|---|---|
| 2020-10-07 | [HIP 15](https://raw.githubusercontent.com/helium/HIP/main/0015-beaconing-rewards.md)（Deployed） | 望ましい冗長度Nを超える観測者がいても、総報酬をN+1単位に固定する。"no significant gain to be had by having the number of witnesses way above N" |
| 2020-10-20 | [HIP 17](https://raw.githubusercontent.com/helium/HIP/main/0017-hex-density-based-transmit-reward-scaling.md)（Deployed） | 区画（hex）の密度を、目標値から上限値の範囲で切り詰める。各解像度での「切り詰めた密度÷元の密度」の積を、送信の報酬の倍率にする（例：4/61で0.066） |
| 2020-11-04 | [HIP 20](https://raw.githubusercontent.com/helium/HIP/main/0020-hnt-max-supply.md)（Deployed） | 2年ごとの半減で最大2億2,300万HNT。焼却した分を、上限つきで再発行する（Net Emissions。当初の上限は1期あたり34.24 HNT） |
| 2021-09-27 | [HIP 40](https://raw.githubusercontent.com/helium/HIP/main/0040-validator-denylist.md)（Closed） | 拒否リスト（denylist）はNova Labsが運用している。分散させる案は採用されなかった |
| 2022-04-02 | [HIP 58](https://raw.githubusercontent.com/helium/HIP/main/0058-poc-distance-limit.md)（Deployed） | "One known gaming technique works by altering the information provided by beacon and witness packets to increase reported distances" |
| — | HIP 62（Closed）、HIP 72（Rejected） | VPNの後ろに隠れた "spoofing farms" への対策と、署名つきの受信機の案。どちらも採用されなかった |
| 2023-05-05 | [HIP 83](https://raw.githubusercontent.com/helium/HIP/main/0083-restore-first-to-witness.md)（Deployed） | 先着14の観測者に報いる方式。"make witness stuffing much harder" |
| 2023-05-12（HIP 85） | [HIP 85](https://raw.githubusercontent.com/helium/HIP/main/0085-mobile-hex-coverage-limit.md)（Deployed）、[HIP 105](https://raw.githubusercontent.com/helium/HIP/main/0105-modification-of-mobile-subdao-hex-limits.md)（Deployed） | 携帯通信：1つの区画で上位3つの信号だけに 1X、.75X、.25X を与え、4番目以下は0X。屋外Wi-Fiは 1.00、0.50、0.25、0.00 |
| 2024-08-15 | [HIP 131](https://raw.githubusercontent.com/helium/HIP/main/0131-bridging-gap-between-verification-mappers-and-anti-gaming-measures.md)（Deployed） | "malicious actors have moved their activities to areas outside Service Provider Boosted areas but within the highest Oracle Hex Boosted areas that are unrealistic deployment locations"。実際の通信の記録が1件以上あることを、報酬の条件にした |
| — | [HIP 119](https://raw.githubusercontent.com/helium/HIP/main/0119-closing-gaming-loopholes-within-the-mobile-network.md)（Approved） | 申告した位置と外部の測位との差で、信頼度を段階にする（屋内は0〜200 mで1.00、201〜300 mで0.25、301 m以上で0.00） |
| 2024-10-16 | [HIP 136](https://raw.githubusercontent.com/helium/HIP/main/0136-eliminate-iot-rewards-for-redundant-coverage.md)（Closed） | IoT：約350 m以内の重複した観測者を無報酬にする案。採用されなかった |
| 開始2026-06-02（調査メモの要約では2026年7月に承認） | [HIP 149](https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md)（Approved） | PoCを、携帯通信とIoTの両方で廃止した。基地局の持ち主への報酬は、配信したデータ量に比例する。36か月で約1億4,100万HNTを、運営の補填として新たに発行する（実効の上限は約2億600万から約3億4,700万へ）。理由は "Proof-of-Coverage pays for existing rather than for serving subscribers" |

HIP 149の補填の式（原典の表記のまま）：

```
D_target        = 0.5 × R_payer × bytes_GB / HNT_price
D_cap           = 3.0 × R_payer × bytes_GB / HNT_price
α               = mobile_percent_share × 0.70
top_up          = min(max(0, smoothed_hnt_burned − net_emissions_cap), max(0, (D_target − D_baseline) / α))
staker_overflow = max(0, deployer_pool − D_cap)
```

- 【事実】収入と発行の比（発行体寄りの資料による）：2026年第1四半期は、焼却356万ドルに対して発行245万ドルで、145.1%だった（2025年第4四半期は51.9%）。ただし、この時期の単価は協定による1 GBあたり0.50ドルである。第3四半期は実勢の約0.10ドルで、決済は71.8万ドル（第2四半期は335万ドル）、発行は1,358万HNT（第2四半期は202万HNT。大半が補填）。8月31日に統合先の事業者が離れ、7〜8月の報酬対象のデータの47%が失われた。主要な通信事業者1社が63%を占める（[Blockworks Advisory 第1四半期](https://blockworks.com/api/investor-report/investor-relations-report-q1-2026/pdf)、[同 第3四半期](https://blockworks.com/api/investor-report/helium-token-holder-report-q3-2026/pdf)）。
- 【推測】逓減の倍率は、重複の定義（区画、距離、順位）ごとに回避策を生み、不正は倍率の高い場所へ移った。最後には、報酬の根拠を需要側の実測（課金された通信量）に移した。
- 【推測】収入を内部の協定価格で数えると、過大になる（1 GBあたり0.50ドルと0.10ドルで約5倍の差）。
- 【不明】位置の偽装についての外部の報道と独立の分析。HIP 15とHIP 17の式（原典では画像）。

## 4b.5 EthereumとBitcoin

### Ethereum

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 担保を預けた検証者に、合意への参加を続けさせること。あわせて、(a) 参加の総量に応じて発行を調整し、(b) 同時に起きた違反を重く罰し、(c) 需要に応じて手数料を調整する |
| 技術的なアーキテクチャ | 【事実】(a) 個別の報酬を、担保の総量の平方根で割る。Altair以降は、報酬がほかの検証者の参加率にも比例する。(b) 相関ペナルティ：一定の期間（`EPOCHS_PER_SLASHINGS_VECTOR = 8192`）に没収された総量に比例して罰する。乗数は1から、Altairで2、Bellatrixで3になった。(c) EIP-1559：ブロックの使用量が目標を上回ると基本手数料を上げ、下回ると下げる（`BASE_FEE_MAX_CHANGE_DENOMINATOR = 8`、`ELASTICITY_MULTIPLIER = 2`）。このほか、合意が確定しない間は、不参加の検証者の残高を二次的に減らす仕組み（inactivity leak）がある。式は下 |
| 実証されている性能（条件つき） | 【事実】同じ運営者の集まりの中では、同時の欠席が偶然より有意に多い。同時の欠席を重く罰する提案の試算では、大規模な運営者の優位が約1.4倍から約1.3倍に縮む（[Buterin、ethresear.ch](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116)、2024-03-28）。EIP-7716の設計値では、同時の停止が1%で約9倍、5%で約39倍、10%で約78倍、20%で約154倍の罰になる。本番での効果の測定は【不明】 |
| 経済モデル | 上の(a)〜(c)そのものである。【事実】没収の初期の罰は `effective_balance // MIN_SLASHING_PENALTY_QUOTIENT` で、分母は128、64、32を経て、Electraで4096になった |
| 本プロジェクトとの共通点 | 【推測】「同時に落ちた量」で相関に課金する考え方は、本プロジェクトの「故障の単位」に対応する。総量が増えるほど単価が下がる点は、H-503の考え方と重なる |
| 本プロジェクトとの相違点 | 【推測】罰は担保から引くので、担保が前提になる。貢献は担保の額という同質の量で、異種の資源ではない。対象は合意であって、サービスの品質ではない |
| 再利用できる技術 | 【提案】総量の平方根による逓減。同じ時間窓の中の失敗の総量による加重。目標からのずれに比例した単価の調整 |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】担保のない網で、相関に重みを付ける方法（引けるのは報酬までである）。異質な貢献への拡張。ノードが少ない網での挙動（1件の停止が全体の大きな割合になる） |
| 保守状況とライセンス | 【事実】仕様は2026-11-30に取得した。EIP-1559は2019-04-13作成でFinal。日常の同時欠席に罰を広げるEIP-7716は2024-05-25作成で、Draftのままである。ライセンスは【不明】 |

発行の式（[phase0](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/phase0/beacon-chain.md)。`BASE_REWARD_FACTOR = 64`、`BASE_REWARDS_PER_EPOCH = 4`）と、Altair以降の式（[altair](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/altair/beacon-chain.md)）：

```
get_base_reward = effective_balance * BASE_REWARD_FACTOR // integer_squareroot(total_balance) // BASE_REWARDS_PER_EPOCH
get_base_reward_per_increment = EFFECTIVE_BALANCE_INCREMENT * BASE_REWARD_FACTOR // integer_squareroot(get_total_active_balance(state))
reward_numerator = base_reward * weight * unslashed_participating_increments
rewards[index] += reward_numerator // (active_increments * WEIGHT_DENOMINATOR)
```

相関した失敗への罰（phase0、[bellatrix](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/bellatrix/beacon-chain.md)、[electra](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/electra/beacon-chain.md)）と、EIP-7716の案（[EIP-7716](https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-7716.md)。`MAX_PENALTY_FACTOR = 256`、`PENALTY_SLOPE = 765`）：

```
adjusted_total_slashing_balance = min(sum(state.slashings) * PROPORTIONAL_SLASHING_MULTIPLIER, total_balance)
penalty = validator.effective_balance // increment * adjusted_total_slashing_balance // total_balance * increment
excess = offline_balance - min(offline_balance, state.smoothed_offline_balance)
penalty_factor = min(uint64(1) + PENALTY_SLOPE * excess // get_slot_reference_balance(state), MAX_PENALTY_FACTOR)
```

需要に応じた手数料の調整（[EIP-1559](https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-1559.md)）：

```
base_fee_per_gas_delta = max(parent_base_fee_per_gas * gas_used_delta // parent_gas_target // BASE_FEE_MAX_CHANGE_DENOMINATOR, 1)
expected_base_fee_per_gas = parent_base_fee_per_gas + base_fee_per_gas_delta      # 超過時。不足時は減算
```

- 【事実】inactivity leakは、Altair以降、不参加のたびに `inactivity_scores[index] += INACTIVITY_SCORE_BIAS`（=4）とし、`penalty = effective_balance * inactivity_scores[index] // (INACTIVITY_SCORE_BIAS * INACTIVITY_PENALTY_QUOTIENT_BELLATRIX)`（=2**24）を引く（altair）。
- 【事実】Buterinの提案の式は `p[i] = misses[i] / Σ_{j=i-32}^{i-1} misses[j]`、`p ← min(p, 4)` である。本文は「直近32スロットの平均で割る」と書いているが、式は総和になっている。EIP-7716は "without requiring the protocol to identify entities" としている。
- 【推測】個別の報酬は総量の平方根に反比例し、発行の総額は平方根に比例する。逓減が総量に掛かるので、名義を分けても回避できない（4b.6.2のChenらの結果と整合する）。
- 【推測】相関ペナルティは、期間内に没収された割合の3倍が1に達すると（つまり3分の1で）、全額の没収になる。EIP-1559は、1ブロックあたり最大±12.5%の比例制御である。

### Bitcoin

この節の出典は、2026年12月1日に開いて確認した。原論文（[Nakamoto, "Bitcoin: A Peer-to-Peer Electronic Cash System"](https://bitcoin.org/bitcoin.pdf)。PDFに日付の記載はない）、Bitcoin Coreのソース（GitHubのmasterブランチ。[chainparams.cpp](https://raw.githubusercontent.com/bitcoin/bitcoin/master/src/kernel/chainparams.cpp)、[validation.cpp](https://raw.githubusercontent.com/bitcoin/bitcoin/master/src/validation.cpp)、[pow.cpp](https://raw.githubusercontent.com/bitcoin/bitcoin/master/src/pow.cpp)、[params.h](https://raw.githubusercontent.com/bitcoin/bitcoin/master/src/consensus/params.h)、[amount.h](https://raw.githubusercontent.com/bitcoin/bitcoin/master/src/consensus/amount.h)）、開発者向けの文書（[Developer Guide: Block Chain](https://developer.bitcoin.org/devguide/block_chain.html)）、公式のFAQ（[bitcoin.org FAQ](https://bitcoin.org/en/faq)）である。原論文には、総量、半減の周期、難易度の調整の周期の数値はない。数値はすべてソースと公式の文書による。

| 項目 | 内容 |
|---|---|
| 解決しようとしている問題 | 【事実】信頼できる第三者なしに、二重支払いを防ぐこと。"the main benefits are lost if a trusted third party is still required to prevent double-spending. We propose a solution to the double-spending problem using a peer-to-peer network."（原論文、Abstract）。あわせて、身元の分からない参加者の間で、多数決の重みをどう決めるか。"If the majority were based on one-IP-address-one-vote, it could be subverted by anyone able to allocate many IPs. Proof-of-work is essentially one-CPU-one-vote."（原論文 §4） |
| 技術的なアーキテクチャ | 【事実】取引をハッシュに基づくproof-of-workの鎖に記録し、仕事が最も多く積まれた最長の鎖を正とする。"As long as a majority of CPU power is controlled by nodes that are not cooperating to attack the network, they'll generate the longest chain and outpace attackers"（Abstract）。ノードは身元を示さない（"They do not need to be identified"、§12）。【事実】難易度について、原論文は "the proof-of-work difficulty is determined by a moving average targeting an average number of blocks per hour. If they're generated too fast, the difficulty increases" と書くだけで、周期の数値はない（§4）。【事実】Bitcoin Coreでは、ブロックの目標の間隔が10分（`nPowTargetSpacing = 10 * 60`）、調整の期間が2週間（`nPowTargetTimespan = 14 * 24 * 60 * 60`）で（chainparams.cpp）、調整の間隔は両者の比、すなわち2,016ブロックである（params.hの `DifficultyAdjustmentInterval()`）。新しい目標値は、直前の目標値×実際にかかった時間÷2週間で、実際にかかった時間は2週間の1/4から4倍の範囲に切り詰める（pow.cpp。式は下）。【事実】開発者向けの文書は、1回の調整で難易度は最大300%上がり、最大75%下がるとする。実装の off-by-one により、2,016ブロックごとの更新に2,015ブロック分の時刻しか使っていない、とも注記している（Developer Guide） |
| 実証されている性能（条件つき） | 【事実】原論文が示すのは理論上の主張で、遅い攻撃者が追いつく確率は、後続のブロックが加わるにつれて指数的に下がるとする（§4）。【事実】公式のFAQは、ブロックは平均で約10分ごとに加わるが、発見は確率的で "there is no guaranteed minimum or maximum delay" としている。また、初期はCPUで採掘できたが、現在採算が合うのは専用の機材だけだとしている（FAQ）。どちらも公式の説明で、独立の実測ではない。採掘の集中、採算、採掘者の離脱、処理能力の実測は【不明】（調べていない） |
| 経済モデル | 【事実】各ブロックの最初の取引が、ブロックの作成者に新しい硬貨を与える。"This adds an incentive for nodes to support the network, and provides a way to initially distribute coins into circulation, since there is no central authority to issue them"。費やされるのは "CPU time and electricity" である。報酬は取引の手数料でも賄い、"Once a predetermined number of coins have entered circulation, the incentive can transition entirely to transaction fees and be completely inflation free"（原論文 §6）。【事実】Bitcoin Coreでは、1ブロックの発行額（subsidy）は50 BTCから始まり、`nSubsidyHalvingInterval = 210000` ブロックごとに半分になる。半減が64回に達すると0にする。コードの注記は "Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years" である（validation.cppの `GetBlockSubsidy`、chainparams.cpp）。【事実】総量について、公式のFAQは "only 21 million bitcoins will ever be created"、"issuance halts completely with a total of 21 million bitcoins in existence" と書く。一方、Bitcoin Coreの `MAX_MONEY`（21,000,000 BTC）は、注記によれば "*not* the total money supply, which in Bitcoin currently happens to be less than 21,000,000 BTC for various reasons, but rather a sanity check" である（amount.h）。【事実】ブロックの報酬は、発行額と、そのブロックに含めた取引の手数料からなる。発行を受け取る取引の出力は、100ブロックの間は使えない（Developer Guide）。【推測】発行の総和は 210,000 × 50 ×（1 + 1/2 + 1/4 + …）で、2,100万をわずかに下回る（satoshi単位の整数の右シフトで端数が切り捨てられるため） |
| 本プロジェクトとの共通点 | 【推測】身元を確かめない網で、名義の水増し（Sybil）に、名義の数ではなく資源の量で重みづけることで対処している。IPアドレスによる多数決を退けた理由（§4）は、IPアドレスの前半という安い目印に頼るStorjやSiaの規則の弱さ（4b.2）と同じ問題を指している。報酬を、登録や存在ではなく、検証できる仕事の証拠に結びつけている（4b.8の示唆1、2と同じ方向）。担保を取らない |
| 本プロジェクトとの相違点 | 【推測】(1) 合意形成と貢献の測定を、1つの仕組みで行っている。proof-of-workは、鎖の順序を決める票であると同時に、報酬を受け取る資格の証拠でもある。本プロジェクトは、両者を別の問題として扱う方針である（[01](./01-critical-assessment.md) の1.5節）。(2) 計算はそれ自体が有用な仕事ではない。ハッシュの探索が役立つのは、記録を書き換える費用を高くすることだけで、計算の結果はほかに使われない。本プロジェクトが報いる対象は、推論の処理、待機、保持のように、利用者に役立つ仕事である。(3) 発行は、需要と無関係に、ブロックの数（つまり時間）だけで減っていく。利用率や網の規模に応じて単価を動かす本プロジェクトの候補（H-503、H-505）とは考え方が逆である。(4) 報酬は、各ブロックで作成者1者に全額が入る。期待値では計算量に比例するが、限界貢献や冗長性への寄与は扱わない。偽装を抑えているのは担保ではなく、電力と機材の費用である |
| 再利用できる技術 | 【提案】難易度の調整は、供給の側の自動調整の例である。参加する計算量が増減しても目標の間隔（10分）を保つように、仕事1単位あたりの難しさを、一定の期間の実績と目標の比で直し、1回の変化の幅を切り詰める。本プロジェクトの単価の調整（EXP-08b-2の「利用率への比例制御」）の比較対象になる。ただし、Bitcoinが保つのはブロックの間隔であって、需要に対する供給の量ではない。発行の予定を規則として公開し、いつ、いくら出るかを誰でも計算できるようにする書き方は、報酬の予測しやすさ（EXP-08b-2の測定項目）の参照になる |
| 本プロジェクトが新たに研究する必要のある領域 | 【推測】合意形成と切り離した貢献の測定。Bitcoinは、仕事の証拠を「誰でも安く検証でき、偽造の費用が高い」ハッシュの探索に限ることで、測定の問題を解いた。推論のような有用な仕事では、結果の検証が安くないので、この解き方はそのままは使えない（RQ9、H-901）。需要に連動した発行や単価の決め方（Bitcoinは時間に連動させた）。家庭の機材の扱い：採算が合うのは専用の機材だけだという公式の説明は、費用で貢献を測る仕組みのもとで、汎用の機材による参加が残らなかった例として読める |
| 保守状況とライセンス | 【事実】Bitcoin Coreのソースの冒頭には "Distributed under the MIT software license" とある（pow.cppほか）。本書の値は、2026年12月1日時点のmasterブランチで確認した。開発の頻度、仕様の改定の手続き（BIP）、過去の改定の経緯は【不明】（調べていない） |

発行額と難易度の調整（validation.cpp、params.h、pow.cpp。原典の表記を要約。目標値が小さいほど、ブロックを作る難易度は高い）：

```
halvings = nHeight / nSubsidyHalvingInterval          # nSubsidyHalvingInterval = 210000
nSubsidy = (halvings >= 64) ? 0 : (50 * COIN) >> halvings
DifficultyAdjustmentInterval = nPowTargetTimespan / nPowTargetSpacing   # (14*24*60*60)/(10*60) = 2016
nActualTimespan = clamp(t_last − t_first, nPowTargetTimespan/4, nPowTargetTimespan*4)
bnNew = min(bnOld * nActualTimespan / nPowTargetTimespan, powLimit)
```

- 【推測】Chenらの結果（4b.6.2）との関係：報酬は各ブロックで総取りだが、ハッシュの試行が当たる確率は試行の回数に比例するので（Developer Guideは "Bitcoin assumes a linear probability" と書く）、期待値では比例配分になり、名義を分けても期待値は変わらない。これは、貢献が1種類の量（ハッシュの試行）で、安く検証できる場合の例である。本プロジェクトの貢献は、種類が複数で、検証に費用がかかる。
- 【事実】公式のFAQは、初期の参加者への偏りについて "it is hard to imagine how it could be less biased towards early adopters" と書いている〔主張〕。【推測】時間で減る発行は、構造上、早く参加した者に厚く払う形である。ただし、難易度も参加の総量で変わるので、計算1単位あたりの受取額は、参加の時期と総量の両方で決まる。初期参加者の扱い（EXP-08b-3のEP-0〜EP-4）の比較では、EP-1（参加日による倍率の逓減）に近い、時間に連動する逓減の一例として扱える。
- 【不明】Bitcoinの報酬を扱った理論（Babaioff ら "On Bitcoin and Red Balloons"）は、冒頭を見ただけで、主張は確認していない。

## 4b.6 理論

### 4b.6.1 シャープレイ値と、複製や身元の分割に対する性質

| 文献 | 確認できた内容（すべて【事実】） |
|---|---|
| Ghorbani & Zou, "What is your data worth? Equitable Valuation of Data", [arXiv:1904.02868v2](https://arxiv.org/pdf/1904.02868), 2019-06-10 | 厳密な計算は "requires exponentially large number of computations"。Truncated Monte CarloとG-Shapleyで近似する |
| Jia, Dao, Wang, Hubis, Hynes, Gurel, Li, Zhang, Song, Spanos, "Towards Efficient Data Valuation Based on the Shapley Value", AISTATS 2019, PMLR 89（[arXiv](https://arxiv.org/pdf/1902.10275)） | シャープレイ値は一般に "#P-complete to compute" で、厳密にはO(2^N)。順列の抜き取りでO(N² log N)回の学習（逐次に学習できるならO(N log N)）、group testingでO(N (log N)²)、疎であるという仮定のもとでO(N log log N) |
| Yokoo, Conitzer, Sandholm, Ohta, Iwasaki, "Coalitional Games in Open Anonymous Environments", [AAAI 2005](https://cdn.aaai.org/AAAI/2005/AAAI05-080.pdf) | "the Shapley value, the least core, and nucleolus are all vulnerable to false-name manipulations"。例では、偽名を使うと取り分が1/2から2/3に増える。対案はanonymity-proof core |
| Agarwal, Dahleh, Sarkar, "A Marketplace for Data: An Algorithmic Solution", ACM EC '19, 2019-06（[arXiv](https://arxiv.org/pdf/1805.08125)） | 同じ特徴を複製すると、シャープレイ値による配分が1/2から2/3に増える。対策は類似度による減衰 `ψ_n(m) = ψ̂_n(m)·exp(−λ Σ_{j∈[M]\{m}} SM(X_m, X_j))` |
| Han, Wooldridge, Rogers, Ohrimenko, Tschiatschek, "Replication Robust Payoff Allocation in Submodular Cooperative Games", IEEE Trans. AI（[arXiv:2006.14583v6](https://arxiv.org/pdf/2006.14583), 2022-11-15） | 劣モジュラなゲームで "the Shapley value is not replication robust, whereas the Banzhaf value and Leave-one-out are replication robust"。複製の数kを無限に増やすと、合計の取り分は、シャープレイ値ではv({i})へ増え、BanzhafとLeave-one-outでは0へ向かう |

連合学習での貢献評価の論文も2本ある（[Wang ら、arXiv:2009.06192](https://arxiv.org/pdf/2009.06192)、[Liu ら "GTG-Shapley"、arXiv:2109.02053](https://arxiv.org/pdf/2109.02053)）。どちらも概要しか確認していない。

### 4b.6.2 偽名に耐える配分とSybil攻撃

| 文献 | 確認できた内容（すべて【事実】） |
|---|---|
| Chen, Papadimitriou, Roughgarden, "An Axiomatic Approach to Block Rewards", [arXiv:1909.10645](https://arxiv.org/pdf/1909.10645), 2019-09-23 | Theorem 1：比例配分は、非負、強い予算均衡、対称、sybil-proof、弱いcollusion-proofを満たす唯一の規則である。Theorem 2：予算均衡を弱めると、`x_i(h) = c(Σ_j h_j)·h_i/Σ_j h_j`（cは非減少）の形だけが残る。Theorem 3：参加者がリスク回避的なら、両立する非零の規則はない |
| Kwon, Liu, Kim, Song, Kim, "Impossibility of Full Decentralization in Permissionless Blockchains", [arXiv:1905.05158v2](https://arxiv.org/pdf/1905.05158), 2019-09-01 | "it is almost impossible for a system without Sybil costs to achieve good decentralization"。Sybil costは、1主体が複数のノードを動かす費用と、複数の主体が1台ずつ動かす費用の差である |
| Brünjes, Kiayias, Koutsoupias, Stouka, "Reward Sharing Schemes for Stake Pools", [arXiv:1807.11218](https://arxiv.org/pdf/1807.11218), 2020-06-06版 | 上限つきの報酬と自己資金による抑制。`r(σ, λ) ∼ σ′ + α′λ`、`σ′ = min{σ, β}`、`β = 1/k`、`α′ = α·(σ′ − λ·(1 − σ′/β))/β`。身元を増やす主体は、身元の数に比例した資源を要する |
| Mazorra & Della Penna, "The Cost of Sybils, Credible Commitments, and False-Name Proof Mechanisms", [arXiv:2301.12813v3](https://arxiv.org/pdf/2301.12813), 2023-06-29 | 身元を作る費用cを変数にした統一的なモデル |
| J. R. Douceur, "The Sybil Attack", [IPTPS 2002](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf) | "without a logically centralized authority, Sybil attacks are always possible except under extreme and unrealistic assumptions of resource parity and coordination among entities"。重複実行が同じ主体に割り当てられると "defeating the redundancy" になる |

### 4b.6.3 相関した故障と、位置の証明の限界

| 文献 | 確認できた内容（すべて【事実】） |
|---|---|
| Ford, Labelle, Popovici, Stokely, Truong, Barroso, Grimes, Quinlan, "Availability in Globally Distributed Storage Systems", [OSDI 2010](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Ford.pdf) | Googleの1年間の記録。"37% of failures are part of a burst of at least 2 nodes"、"correlation among node failures dwarfs all other contributions to unavailability"。それまでのモデルは "all assume independent failures of chunks"。ラックを意識した配置で、ストライプのMTTFがおおむね3倍になる |
| Nath, Yu, Gibbons, Seshan, "Subtleties in Tolerating Correlated Failures in Wide-area Storage Systems", [NSDI 2006](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/nath/nath.pdf) | "under real-world failure traces with correlated failures, additional fragments/replicas result in a strongly diminishing return in availability improvement"。故障の規模の分布に、bi-exponentialのモデルを提案している |
| Weatherspoon & Kubiatowicz, "Erasure Coding vs. Replication: A Quantitative Comparison", [IPTPS 2002](https://oceanstore.cs.berkeley.edu/publications/papers/pdf/erasure_iptps.pdf) | 消失訂正符号は、同じ容量と帯域ならMTTFが "many orders of magnitude higher"。同じ耐久性なら、帯域と容量が1桁少ない（故障が独立であることが前提） |
| Haeberlen, Mislove, Druschel, "Glacier", [NSDI 2005](https://www.usenix.org/legacy/event/nsdi05/tech/full_papers/haeberlen/haeberlen.pdf)。Cidon, Rumble, Stutsman, Katti, Ousterhout, Rosenblum, "Copysets", [USENIX ATC 2013](https://www.usenix.org/system/files/conference/atc13/atc13-cidon.pdf) | "node failures are not independent in practice and constructing an accurate failure model is difficult"。無作為な複製の配置は、同時の故障で "almost guaranteed to lose data" |
| Gill, Ganjali, Wong, Lie, "Dude, where's that IP? Circumventing measurement-based IP geolocation", [USENIX Security 2010](https://www.usenix.org/legacy/event/sec10/tech/full_papers/Gill.pdf)。K. Kohls ほか, "VerLoc", [arXiv:2105.11928v3](https://arxiv.org/pdf/2105.11928), 2021-10-01 | 遅延に基づく測位に対して、攻撃者には "a clear trade-off between the accuracy and the detectability of an attack" がある。経路の構造を使う手法は "actually fare worse"。分散した往復遅延の三辺測量の実測は "median error of 60 km" |

- 【推測】個人単位の逓減する報酬は分割で、逓増する報酬は結託で回避される。逓減を掛けられるのは、総量か、偽装に費用のかかる属性（サブネット、位置、担保）だけである。その属性の偽装の費用が、実質的なSybil costになる。
- 【推測】シャープレイ値は同じ資源の複製で合計が増えるので、冗長性の評価にそのままは使えない。BanzhafやLeave-one-outの型か、類似度による減衰が候補になる。後者は類似度そのものの検証を要する。
- 【推測】測位の誤差が数十kmの規模なら、位置は都市や地域の粒度の独立性の判定にしか使えない。
- 【推測】本プロジェクトにとって不利な点である。独立性や多様性への上乗せは、Chenらの定理が許す形（貢献に比例、係数は総量のみ）から外れる。したがって、分割か結託のどちらかに対する耐性を、偽装の費用で補わなければならない。この定理は貢献が1種類の量である場合の結果で、異質な貢献にどこまで当てはまるかは調べていない。
- 【不明】信頼性工学のBirnbaum重要度（部品が系の信頼度に与える寄与の尺度）は、原典を開けていない。検索結果の要約では、部品の独立を前提とし、従属する場合は定義が分かれるとされる。

## 4b.7 横断的な整理

### (a) 本番で報酬に結びついている検証の方法

| 方法 | 例 | 確かめていること | 限界 |
|---|---|---|---|
| TEEの証明 | 【事実】Chutes、Ritual、Cocoon。【二次】Targon | 指定の環境で実行されたこと | 対応する機材が要る。Targonは証明の層が非公開 |
| 稼働と性能の検査 | 【事実】io.netの毎時の検査、AethirのChecker、Renderのproof-of-compute | 実機であること、申告どおりの性能、稼働 | 計算の結果の正しさは確かめない |
| 担保と没収 | 【事実】io.net、Aethir | 稼働、偽装、仕様の不一致 | 【推測】実資金の担保と没収が本番で動いている例の対象は、計算の正しさではない |
| 検証者による採点 | 【事実】Bittensor | サブネットが定める品質 | 【事実】報酬は担保の大きさに強く左右される |
| 保持の証明 | 【事実】Filecoin。Storjは抜き取りの監査 | データを持ち続けていること | 【事実】配信の能力は証明しない |
| 重複実行と定足数 | 【事実】BOINC | 結果の一致 | 金銭の報酬はない。機種差があると、同じ類の機材の中でしか照合できない |
| 再実行と仲裁、ハッシュの照合、抜き取りとゲーム理論 | Verde（Gensyn）、TOPLOC（Prime Intellect）、PoSP（Hyperbolic）、Psycheの学習の検証 | 論文や設計は【事実】として存在する | 本番の報酬の決定に使われている証拠は見つからなかった。Psycheは実用的な実装を未解決としている |
| 検証の記載なし | 【事実】Akash Homenode、Golem、Parallax | — | — |

### (b) 顧客からの収入と発行量の比

| 網 | 収入と発行 | 種別 |
|---|---|---|
| Bittensor（24のサブネット） | 顧客からの収入は年換算2,800万〜3,500万ドル（Lium 800万〜1,000万、Targon 550万〜600万、Chutes 400万〜500万）。発行は年3億ドル超。比は9〜12%（[Crypto Briefing](https://cryptobriefing.com/bittensor-subnets-annualized-revenue/)、2026-09-21）。2026-11は年換算約7,000万ドル（チェーン外の支払記録による推計、未監査。[Crypto Briefing](https://cryptobriefing.com/bittensor-revenue-run-rate-70m/)、2026-11-04）。別の推計では発行の最大6.4%（OYM、2026-08-19） | 【二次】 |
| Chutes | 発行は年に約5,200万ドル、外部からの収入は130万〜240万ドル（22〜40対1）（Pine Analytics、2026-03-23） | 【二次】 |
| Targon | 年換算の収入約1,040万ドルはチームの申告で、未監査〔主張〕。名前の出た顧客はBittensorの中のチームだけ。発行に占める割合は4.63%（2026-09-22）（OYM） | 【二次】 |
| Akash | 2026年第1四半期の貸し出し収入は253,250ドル。年換算で約100万ドル【推測】。"burns offset only a fraction of issuance"（[OYM](https://buttondown.com/ownyourmind/archive/compute-providers-are-climbing-the-stack/)、2026-06-15）。発行量との正確な比は【不明】 | 【二次】 |
| Render | 2026-07の焼却105,025 RENDERは、月の発行492,132 RENDERの約21%【推測】。年初来の純増は+2,878,319 RENDER（2026-08-01の集計） | 【二次】と【事実】からの導出 |
| io.net | 委託報告は、収入が約1,300万ドル、ブロック報酬が約450万ドルとしている〔主張〕。独立の分析（単一の出所）は、チェーン上の顧客の購入が供給者への支払いの約3%で、焼却の原資は実質的に発行だとする（[OYM](https://buttondown.com/ownyourmind/archive/what-ionets-new-token-burn-actually-runs-on/)、2026-06-22）。2つは矛盾したままである | 【二次】 |
| Helium | 4b.4のとおり。145.1%という値は、協定の単価による | 【事実】（発行体寄りの資料） |
| 分野全体 | 2025年のチェーン上の収入は約7,200万ドル、資金調達は約10億ドル（[Decrypt](https://decrypt.co/356349/depin-tokens-lag-but-revenues-rise-as-sector-shifts-to-fundamentals)、[Cointelegraph](https://cointelegraph.com/news/depin-revenues-grow-despite-token-losses)、2026-01-29。Messariの報告を引用） | 【二次】 |
| Aethir、Filecoin、Golem、Nesa | 【不明】 | — |

【推測】開いた資料の範囲では、計算系の網の顧客からの収入は、発行の数%〜2割程度である。価格は大手クラウドの定価より安いが、暗号資産トークンを持たない市場（Vast.ai、RunPod）と同じ水準なので、安さを暗号資産トークンの効果とは言えない。

### (c) 参加の下限と、低性能の機材の扱い

| 網 | 下限と扱い | 種別 |
|---|---|---|
| Render | RTX 4090、5090以上。Appleは除外。100/75 Mbps | 【事実】 |
| Akash Homenode | RTX 3090、4090、5090、RTX Pro 6000を積んだデスクトップかサーバー。モバイルだけの機材は不可 | 【事実】 |
| Chutes | Intel TDX、bare metal、固定IP。GPUはa10、t4から | 【事実】 |
| io.net | 4070の倍率は0.25で、H100（10）の40分の1 | 【事実】 |
| Golem | x86-64のLinux。ARMとmacOSは不可 | 【事実】 |
| Nesa | RAM 4GBで参加できるとするが、実働は確立していない | 【事実】 |
| Salad | 家庭用GPU。GPU 1基あたりの売上は年に約72ドル（例示値からの計算） | 【推測】 |
| Grass | スマートフォンやブラウザに払うが、対象は帯域で、AIの計算ではない | 【二次】 |
| Acurast | スマートフォンでの計算。AIの性能の測定値は示されていない | 【事実】 |

【推測】計算の網の参加の下限は、家庭用のデスクトップGPUである。スマートフォンやブラウザによるAIの計算の価値を示す測定は、見つからなかった。

### (d) 需給に応じた報酬調整の仕組みと、その実績

| 仕組み | 何に連動するか | 実績 |
|---|---|---|
| Render（BME） | 【事実】顧客の支払いの95%でRENDERを買って焼却する。発行は焼却と独立の定額 | 【二次】需要が弱いと純増になる（2026年の年初来+288万RENDER、2026-08-01の集計）。【事実】稼働分の報酬は、財団が減額するか最大3倍に増額できる |
| Akash（BME、ACT） | 【事実】借り手の支払いでAKTを焼却し、供給者にはAKTで払う | 【二次】稼働から8日で53,520 AKTを焼却。2026-06の時点で、焼却は発行の一部しか相殺していない |
| io.net（IDE） | 【二次】報酬を米ドル建ての目標で決める。収入÷供給者への支払いが1以上なら、発行の50%以上を焼却する | 【二次】委託の試算では、価格が50%下がると発行が約2倍になり、供給者の米ドル建ての収入を保つ〔主張〕。独立の観測では、期ごとの発行は一定で、需要に連動する部分は動いていない |
| Bittensor（サブネット間の配分） | 【二次】価格、次に資金の純流入、現在は root proportion × 価格の移動平均 ×（1 − miner_burn） | 【二次】16か月で3方式。2番目は自己売買で操作されて廃止された |
| Aethir | 【事実】担保の係数を、前月の全体平均の月次収入に連動させる（±5%を超えると更新） | 【不明】 |
| Helium | 【事実】焼却した分を上限つきで再発行する（HIP 20）。2026年からは通信量に比例する報酬と補填（HIP 149） | 【事実】2026年第3四半期の発行は、大半が補填である |
| Filecoin | 【事実】累積の容量に連動する。需要ではなく、供給の成長である | 【不明】 |
| Ethereum | 【事実】使用量が目標を超えると基本手数料を上げる。個別の報酬を総量の平方根で割る | 今回は実績を調べていない【不明】 |
| Bitcoin | 【事実】2,016ブロックごとに、実際にかかった時間と2週間の比で難易度を直す（1回の幅は1/4〜4倍に切り詰める）。発行額は210,000ブロックごとに半分になり、需要には連動しない（4b.5） | 今回は実績を調べていない【不明】。【推測】調整されるのはブロックの間隔で、報酬の額ではない |
| Chutes、Golem | 【事実】7日間の計算時間に比例。供給者の自由な値付け | 【不明】 |

【推測】報酬を米ドル建てで安定させる設計へ寄っている。ただし、原資が顧客からの収入でない限り、発行を増やして賄うだけになる。需要に応じて報酬が自動で調整され、均衡したことを示す独立の証拠はない。

### (e) 初期参加者への報酬と、その帰結

| 網 | 初期参加者の扱い | 帰結 |
|---|---|---|
| Render | 【事実】開始時の報酬を、それまでの支払いの約5倍に前倒しした。定額の発行は最初の5年に厚い（RNP-001） | 【推測】2026-07の焼却は、月の発行の約21% |
| io.net | 【二次】旧方式は、年12.6%から逓減する固定の予定表 | 【二次】2024-04に約180万台の偽のGPUが接続を試みた。2026-06に米ドル建ての目標へ変更 |
| Aethir | 【二次】報酬が初期に厚いと明記している（[調査メモ](./research-notes/decentralized_compute_ai_networks.md) 4章。出典のページは特定されていない） | 【二次】提携先の1社が最大供給の約15%を持つ |
| Bittensor | 【事実】半減型の発行 | 【事実】報酬は担保に強く左右される。【二次】67のサブネットが供給者向けの報酬の99%以上を焼却。サブネットの7日間の取引高の3分の1超が上位20の保有者。サブネット運営者の1つ（Covenant AI）が離脱 |
| Gensyn | 【事実】testnetの参加度に応じた販売のbonus。【二次】mainnetの7日後に暗号資産トークンを発行 | 【不明】 |
| Ritual、Nesa | 【二次】RitualはInfernetのノード運営者などにairdrop 0.5%、mainnetと同日に発行。Nesaはmainnetの約6週間後に発行 | 【不明】 |
| Helium | 【事実】2年ごとの半減 | 【事実】偽装との応酬のあとPoCを廃止し、実効の上限を引き上げた |
| Filecoin、Storj | 【事実】Filecoinは発行の30%が時間で減衰し、報酬は180日かけて確定する。Storjは逆に、最初の9か月の報酬の一部を留保する | 【不明】 |

【推測】報酬を接続や登録に払うと、偽の供給を招く（io.net）。担保や価格に払うと、品質と無関係になる（Bittensor）。供給者の離脱率を示す信頼できる数値は、見つからなかった。

### (f) 独立性、場所、多様性を報酬に結びつけた例と、偽装の記録

| 網 | 何に結びつけたか | 偽装や回避の記録 | その後 |
|---|---|---|---|
| Storj | 【事実】同じ/24のノードを1ノードとして扱う | 【事実】VPNやVPSによる回避が議論されている。検出はできないとされる。広がりは【不明】 | 【事実】規約は、同じIPアドレスの後ろでの複数ノードの運用と、支払先の分割を禁じている。/24の規則は現行の既定の設定に残っている |
| Sia | 【事実】同じ/24のホストを選ばない | 【不明】 | 【事実】renterd v1.0.8には、重複を許す設定がある |
| Arweave | 【事実】持っていないデータを足すほうが得になる式 | 【不明】 | 【不明】 |
| Filecoin | 【事実】物理的に別の複製であることの証明。有用なデータに10倍。優遇の条件に複数の供給者と地域への分散 | 【事実】経済設計の研究班の文書は、悪用が "the primary rational strategy" になったとし、3つの道具のうち少なくとも1つによれば、割り当ての約45%に未解決の異議があるとしている | 【事実】botによる監視。検索の試験を条件にする案 |
| Helium | 【事実】冗長度を超える分の総報酬を固定。密度による逓減。順位ごとの倍率。地域の上乗せ | 【事実】距離の偽装、観測者の水増し、VPNに隠れた集団、倍率の高い非現実的な場所への移動 | 【事実】実際の通信の記録を条件にし、最後はPoCを廃止した |
| Ethereum | 【事実】同時に没収された総量に比例する罰。日常の同時欠席への拡張はDraft | 今回は調べていない【不明】 | — |

## 4b.8 本プロジェクトの報酬設計への示唆

以下はすべて【提案】である。採否は [08](./08-reward-roadmap.md) で扱う。先例があることは、その設計が本プロジェクトで成り立つことを意味しない。先例の多くは担保と暗号資産トークンを前提にしており、本プロジェクトの現段階はどちらも持たない【方針】。

| # | 示唆 | 根拠にした事実 | 限界と、不利な証拠 | 検証 |
|---|---|---|---|---|
| 1 | 接続や登録には払わない | io.netの偽のGPU（4b.1）。Heliumの "pays for existing rather than for serving subscribers"（4b.4） | 待機（ウォーム）への報酬は、存在への報酬と区別しにくい。冗長性を優先する【方針】と緊張する。待機の報酬は、抜き打ちの要求に応答できたことに結びつける必要がある | EXP-06、EXP-08b |
| 2 | 申告ではなく、実証された貢献に払う | BOINCの "PFC(J) is not reliable"、io.netの毎時の実測、Heliumの通信記録の条件（4b.3、4b.1、4b.4） | 実測にも費用がかかる（io.netは1時間に最大15分）。採点を検証者に委ねると、担保の大きさが結果を左右した（Bittensor）。検査のときだけ応答する回避の可能性は確認できていない | H-901、EXP-08b |
| 3 | 需要側は換金できないクレジット、供給側の報酬は安定した単位で表す | AkashのACT、RenderのCredits、GrassのUSDC、Saladの米ドル、io.netのIDE（4b.1、4b.7(d)） | 原資が顧客からの収入でなければ、発行で賄うだけになる。均衡した実績はない。暗号資産トークンを持たない本プロジェクトでは、安定した単位は利用権になり、偏在の問題が残る | H-602、EXP-08b |
| 4 | 同じネットワーク上のノードを独立と数えない | StorjとSiaの規則（4b.2） | VPNで回避でき、検出は難しいとされる。抑止力は回避の費用だけである。位置の測定の誤差は数十kmある（4b.6.3）。同じ回線の後ろにある家庭内の複数台は1つに束ねられるが、これは「まとまり」を参加の単位にする案（[01](./01-critical-assessment.md) のB）と整合する | H-502、EXP-08b |
| 5 | 発行を網の成長に連動させる | Filecoinのbaseline minting（4b.2） | 連動する先は容量で、有用性ではない。有用性を倍率で補った結果、倍率が悪用された。実績の評価は確認できていない | H-503、EXP-08b |
| 6 | 総量が増えるほど単価が下がる曲線を使う | Ethereumの発行の式（4b.5）。ChenらのTheorem 2（4b.6.2） | 参加者がリスク回避的なら、両立する非零の規則はない（Theorem 3）。貢献が1種類の量である場合の結果である。個人や場所の単位の逓減は、分割や移動で回避された（Helium） | H-501、H-504、RQ5（初期参加者への効果はH-503） |
| 7 | 相関した失敗を重く扱う | Ethereumの相関ペナルティとEIP-7716（4b.5）。Fordらの実測（4b.6.3） | 担保がなければ、引けるのは報酬までである。EIP-7716はDraftで、日常の停止への適用の実績はない。同時の故障は、起きるまで観測できない | H-303、EXP-06、EXP-08b |
| 8 | 大きな倍率は、検証できる属性にだけ掛ける | Filecoinの10倍の優遇、Heliumの地域の上乗せ（4b.2、4b.4） | 独立性のように、価値はあるが検証しにくい属性に報いられなくなる。身元の分かる範囲に限って上乗せする案（[01](./01-critical-assessment.md) のE）との組み合わせになる | H-502 |
| 9 | 配分の規則は、運用の前に操作への耐性を試す | Bittensorが16か月で3方式を経たこと（4b.1） | シミュレーションで見つかるのは、想定した操作だけである。使う基盤は未調査（4b.9） | EXP-08b |
| 10 | シャープレイ値を、冗長性の評価にそのまま使わない | Hanら、Yokooら（4b.6.1） | BanzhafやLeave-one-outは、複製が増えると合計の取り分が0に向かう。冗長性に報いる【方針】と、そのままでは両立しない | EXP-07、H-401 |
| 11 | 異種の機材の尺度は、申告値の統計的な正規化と、抜き取りの重複実行で作る | BOINCのCreditNewと適応的な重複（4b.3） | BOINC自身が、2つの中立性は両立しないと認めている。測るのは計算量で、価値ではない。Ritualは、重複実行をしない理由に、費用とGPUの浮動小数点の機種差を挙げている（4b.1） | H-402、H-902 |
| 12 | 収入は実勢の価格で数える | Heliumの協定単価と実勢の差（4b.4） | — | RQ6 |

全体としての留保を3点書いておく。

- 金銭の報酬なしに大きな規模に達した例（BOINC）はあるが、その参加者は減っている。報酬の設計だけで参加が続くとは言えない。
- 待機や独立性に報いて、偽装に耐え、しかも担保を取らない、という組み合わせの先例は、調査メモの範囲では見つからなかった。これは未踏の領域であることも、成り立たないことも意味しうる。どちらであるかは、EXP-08bとその後の閉じた試験運用で確かめる。
- 研究上の独自性の評価は [05](./05-originality.md) で行う。本書は、その材料を並べたものである。

## 4b.9 確認できなかったこと

調査は利用上限で打ち切った。次の事項は、本書で事実として使っていない。

- **シミュレーション基盤**：暗号資産トークンの経済設計や報酬規則のシミュレーションに使う既存の基盤は、名称の候補が調査メモにあるだけで、保守状況も、戦略的に振る舞う参加者のモデルへの適性も、一切確認していない。EXP-08bの道具は、別に調べてから選ぶ必要がある。
- **Bitcoin**：採掘の集中、採算、採掘者の離脱の実績。仕様の改定の手続き（BIP）と過去の改定の経緯。Babaioff らの論文の主張。
- **Messariの原典**：分野全体の報告と、Akash、Filecoinの四半期報告。
- **Filecoin**：2026年の容量と利用率、検索の成功率の実測、検査のときだけ応答する回避の実態、仕様書以降の担保と手数料の変更、新しい保持証明の方式、研究班の文書の発行日。
- **Storj、Sia、Arweave**：/24の回避がどの程度広がっているか。Siaの符号の構成。Arweaveの新しい仕様と2026年の稼働状況。
- **BOINC、Gridcoin、Folding@home**：機種差への対処の原論文。動機と定着に関する査読研究の本体。Gridcoinの導入後の参加規模と2026年の状況。Folding@homeの規模。
- **Helium**：位置の偽装に関する外部の報道と独立の分析。HIP 15とHIP 17の式。焼却と発行の均衡という考え方の原論考と、それへの批判。発行体寄りの報告の発行日。
- **Ethereum**：地理やクライアントの多様性への誘因の研究。発行の曲線の改定案。相関ペナルティの本番での効果。
- **理論**：Birnbaum重要度の原典。利己的な選択と最適の差（price of anarchy）と価格による資源配分の文献。計算資源の持ち寄りを協力ゲームとして扱った文献。遅延による位置の検証のほかの方式。いくつかの文献の掲載誌や会議の書誌。
- **計算とAIの網**：GensynのVerdeが本番で動いているか、担保と没収の仕組み。Bittensorの2回目の半減の時期（資料の間で矛盾する）と、評価の写しの実測。Akashの2026年第2〜第3四半期と、発行と焼却の比。Renderの焼却の増減（資料の間で矛盾する）。io.netの収入に関する2つの数字の矛盾。Aethirの自己申告の収入と監視役の数。Golemの供給者数と発行の有無。Nesaで分割が実際に使われている割合。Prime Intellect、Nous Psyche、Hyperbolic、Ritual、Cocoon、Ambient、Inference.net、Gradientの2026年の状況。
- **そのほか**：供給者の離脱率（見つかった数値は出所が不明で採用していない）。この2本の調査メモでは、PetalsとVeriLLMの原論文を開いていない。調べていない網が多数ある（Livepeer、Nosana、Phala、Fluenceなど）。
- **ライセンス**：Parallax（Apache-2.0）を除き、各プロジェクトのライセンスは調査メモに記載がない。
- **出典の特定**：Aethirの報酬が初期に厚いという記述と、Saladの焼却の比率の区分は、調査メモから出典の箇所を特定できなかった。後者は本書に載せていない。
