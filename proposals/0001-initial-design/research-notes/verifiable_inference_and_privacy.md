# 非信頼ノードによるLLM推論の検証、分散推論のプライバシー・完全性、悪用とライセンス制約（2026-11-30時点）

凡例：【一次】一次資料を開いて確認／【二次】二次資料のみ／【未確認】。〈自〉開発元・著者の自己申告値（ベンダー主張）、〈独〉第三者の結果。括弧内の日付は資料の公開・改訂日、「取得」は2026-11-30に取得したページ。法的な記述は助言ではない。

## 1. 検証手法と、LLM規模での実測コスト

### Takeaway
ZK証明は2026年にLLM規模へ届いたが、最良の公表値でも「H100級GPUで平文の約70〜95倍のGPU時間、整数モデル・greedy・1,024トークン限定」であり、ボランティアの異種機材が証明者になる前提は置けない。安価な代替（opML、Verde、TOPLOC、DiFR、Proof of Sampling）は再実行に基づき、保証は「誠実な検証者が1者いる」「参加者が経済合理的」「統計的に検出できる」に留まる。TEEは2024〜2026年に物理・ファームウェア攻撃が続き、機材の所有者が攻撃者になり得る網では構成証明を信頼の根拠にできない。

### Cited Findings
- **FlashProve**（Anthropic Frontier Red Team、2026-11-02）: Llama 4 Maverick（400B MoE、公開4-bit重み）を H100 1枚（80GB、ホストRAM約290GB）で約110 tokens/s 証明。証明18.78MB/1,024トークン要求、検証17秒（24スレッド）、GPU時間は vLLM（H100×8）の約70〜95倍、モデルごとの準備約39分。対象は "an integer model under greedy decoding"、文脈1,024トークンまで、タイミング攻撃は対象外。コードはApache 2.0。【一次】〈自〉 — [Anthropic](https://www.anthropic.com/research/provable-inference)
- **DeepProve**（Lagrange、2026-05-30、CCS 2026）: 要旨では GPT-2 約174、Gemma 3 約86 tokens/分、検証1〜3.7秒、分散証明で最大1,855 tokens/分。README（日付なし）では24コア/504GB CPUサーバ1台・512トークンで GPT-2 7.6分（67 tokens/分、証明10.7MiB）、Gemma 3 19分（27 tokens/分、27MiB）。両者は一致せず、論文側のハード条件は未確認。【一次】〈自〉 — [ePrint 2026/1112](https://eprint.iacr.org/2026/1112)、[README](https://raw.githubusercontent.com/Lagrange-Labs/deep-prove/master/README.md)
- **zkLLM**（CCS 2024、2024-04-24）: LLaMa-2-13B・系列長2048の推論1回で証明803秒、証明188kB、検証3.95秒、コミット986秒（A100 40GB 1枚、EPYC 7413 12コア、RAM 124.5GB）。perplexity 6.520→6.528。【一次】〈自〉 — [arXiv 2404.16109](https://arxiv.org/abs/2404.16109)
- **zkGPT**（USENIX Security 2025）: GPT-2 を25秒未満、証明101KB（Xeon 6126 16コアCPU、系列長は未確認）。**zkPyTorch**（Polyhedra、2025-03-22）: Llama-3 で150秒/トークン（ハード不記載）。【一次】〈自〉 — [USENIX](https://www.usenix.org/system/files/usenixsecurity25-qu-zkgpt.pdf)、[ePrint 2025/535](https://eprint.iacr.org/2025/535)
- **EZKL**（汎用Halo2系、2024-02-09）: nanoGPT 0.20M〜1.01Mパラメータで証明5分2秒〜16分9秒、メモリ63〜173GB（i7-9700K、RAM 64GB＋swap 200GB）。【一次】〈独：Imperial College の測定〉 — [arXiv 2402.06414](https://arxiv.org/abs/2402.06414)
- **部分証明**（Sampled Layerwise Proofs、2026-09-23）: Llama-2-70B を2TB CPUホストで163チャンク中5チャンクのみ証明（1,259秒、4.34MiB、検証46.3秒）。不正チャンクが監査に当たる確率は3/161、固定小数点モデルの argmax 一致は84.8〜84.9%。【一次・要旨】〈自〉 — [arXiv 2609.27367](https://arxiv.org/abs/2609.27367)
- **opML**（2024-01-31）: 不正証明VM（MIPS、メモリ上限4GB）上の対話型紛争解決。「7B-LLaMA（約26GB）を32GBメモリ・GPUなしPCで」と述べるが、推論・証明時間の実測値はない。前提は "for every claim, there is at least one honest node"、決定性は固定小数点とsoftfloatで確保、"secured by economics"、プライバシー機能なし。原型のTruebit（2019-08-12）は検証ゲームと報酬層。【一次】〈自〉 — [arXiv 2401.17555](https://arxiv.org/abs/2401.17555)、[Truebit](https://arxiv.org/abs/1908.04756)
- **Verde / RepOps**（Gensyn、2025-02-26）: 複数提供者のうち1者が誠実なら正しい結果。演算順序を固定する RepOps のオーバーヘッドは Llama-3.1-1B 推論で58%（A100 40GB）/218%（T4）、Llama-3.1-8B 推論で98%（A100 80GB）。FP32限定、試験は NVIDIA GPU（T4、RTX 3090、A100）のみ、単一GPU構成のみ。【一次】〈自〉 — [arXiv 2502.19405](https://arxiv.org/abs/2502.19405)
- **TOPLOC**（Prime Intellect、v2 2025-05-30）: 最終層活性の top-k をLSH化し32トークンあたり258バイト。Llama-3.1-8B 等3モデル、A100/4090/2×4090 と複数のattention実装で、モデル・プロンプト・精度の変更を誤検知・見逃し0%で検出（著者評価）。検証者はモデルの再計算が必要。"Our method is not capable of detecting speculative decoding"、サンプリング改ざんは対象外、fp8 と KVキャッシュ圧縮は余裕が小さい。【一次】〈自〉 — [arXiv 2501.16007](https://arxiv.org/abs/2501.16007)
- **DiFR**（2025-11-25）: 共有seedの下で信頼できる参照実装と比較し、4-bit量子化を300出力トークン以内（Token）、2トークン（Activation）で AUC>0.999 検出。**VeriLLM**（v4 2026-01-22）: prefill 再計算による検証は推論時間の0.78%（Qwen2.5-7B、入力512/出力128、M4 と RTX 5090。論文内で最大3.5%と記述が揺れる）、検証者プールの誠実多数を仮定。**SVIP**（v3 2026-01-31）: 小型モデルへのすり替えを FNR<5%、FPR<3% で検出するが、信頼できる第三者が必要で "does not offer a strict security guarantee"。【一次】〈自〉 — [DiFR](https://arxiv.org/abs/2511.20621)、[VeriLLM](https://arxiv.org/abs/2509.24257)、[SVIP](https://arxiv.org/abs/2410.22307)
- **Proof of Sampling**（v3 2025-05-31）: 確率的に別ノードへ再実行させ、不一致なら仲裁と没収。合理的参加者を仮定したNash均衡で、追加計算0.736%は r=10% の例による理論値。出力比較は等値で許容誤差の定義がなく、両ノードが悪意なら "two incorrect but same results" を受け取り得る。【一次】〈自・理論値〉 — [arXiv 2405.00295](https://arxiv.org/abs/2405.00295)
- **複製・定足数**: BOINC は複製結果を厳密等値で照合するため、ホストを数値的等価クラス（粗い分類で約15、細かい分類で約80）に分け、同じクラスにだけ配る（2026-03-20）。出力だけの統計検定について Cai ら（2025-04-07）はソフトウェアのみの検出を "fundamentally unreliable" とする。【一次】 — [BOINC wiki](https://github.com/BOINC/boinc/wiki/Homogeneous-Redundancy)、[arXiv 2504.04715](https://arxiv.org/abs/2504.04715)
- **TEEの前提**: NVIDIA は GPU CC の CPU 側を TDX/SEV-SNP に依存させ、"Invasive package probing and fault injection are outside this GPU threat model"、"A successful GPU attestation does not validate the CPU TEE or the tenant's workload." と書く（日付表示なし）。Apple PCC（2024-06-10）は自社製サーバ、製造時検査、透明性ログ、特権アクセスの排除が前提。【一次】〈ベンダー文書〉 — [NVIDIA](https://docs.nvidia.com/confidential-computing/virtual-machines/threat-model)、[Apple](https://security.apple.com/blog/private-cloud-compute/)
- **TEE攻撃 2024〜2026**: BadRAM（S&P 2025、CVE-2024-21944、約$10）、Battering RAM（2025-09-30公開、DDR4、$50未満）、WireTap（CCS 2025、SGXの構成証明鍵を抽出）、TEE.fail（2025-10-28、DDR5、$1,000未満。TDX/SEV-SNP から鍵を抽出し、偽造TDX quote が検証を通過。NVIDIA GPU CC の構成証明は特定CVMに束縛されず中継できる）、DDRop（2026-09-14、CCS 2026、部品約$159、TDXで構成証明を偽造）、Mior（CVE-2026-0462、2026-11-10、物理改造なしに悪意ある hypervisor/UEFI からゲストメモリの読み書きと構成証明の偽造、修正ファームあり）。AMD は "physical vector attacks are out of scope for AMD SEV-SNP" とし、DDRop にも CVE と緩和策を出さない。【一次】〈独：学術。ベンダー告知でも確認〉 — [BadRAM](https://badram.eu/)、[Battering RAM](https://batteringram.eu/)、[WireTap](https://wiretap.fail/)、[TEE.fail](https://tee.fail/)、[DDRop](https://ddropattack.eu/)、[Mior](https://xca-attacks.github.io/mior/)、[AMD-SB-3040](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3040.html)、[AMD-SB-3048](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3048.html)、[AMD-SB-3059](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html)、[Intel 2025-10-28](https://www.intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html)
- **TEE内ソフトの脆弱性**: NEAR AI（2026-11-09）は推論エンジン SGLang のRCEで侵入され、confidential-mode の要求も観測され得たと報告。機密計算は "does not protect against a vulnerability in the software running inside the environment"。【一次：当事者報告】。CSAの整理と、SEV-SNP のレジスタ漏洩 Skyfall（CVE-2026-40671、AMD-SB-3061）の名称は【二次】（2026-11-13、11-16） — [NEAR AI](https://near.ai/blog/security-incident-report-sglang-vulnerability)、[CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-confidential-ai-inference-tee-limits-20261/)、[The Hacker News](https://thehackernews.com/2026/11/new-mior-and-skyfall-attacks-let-rogue.html)

### Inferences
- 異種ボランティア網が正直に名乗れるのは「サンプリング再実行による統計的・経済的な抑止」であり、「暗号学的に検証済み」ではない。ZKを使うなら証明者は運営側の専用GPUに限られる。
- Verde論文の「ZKは4桁以上高価」（2025-02）は FlashProve の約2桁で更新されたが、後者は単一設計の自己申告で、独立再現は確認できていない。
- TEE.fail の著者が勧めるのは機材の物理的所在の把握であり、所在を管理できない家庭の機材とは両立しない。

### Gaps
- ZKの数値はすべて自己申告で、系列長や「1回の推論か逐次生成か」が揃わず横比較できない。
- opML、Proof of Sampling、TOPLOC の実運用での不正検出実績は公表資料で確認できなかった。

## 2. 浮動小数点の非決定性と、整数推論のビット一致

### Takeaway
BF16/FP16 のGPU推論は、GPUの種類・枚数・バッチサイズで出力が変わる。同一SKU・同一ソフト構成ならビット一致するが、GPUアーキテクチャを跨ぐと一致しない。跨いで一致させるには演算順序を固定した専用カーネルか整数演算が必要で、LLM規模かつ異ベンダー間での公開実証は見つからなかった。

### Cited Findings
- Yuan ら（v2 2025-10-24）: DeepSeek-R1-Distill-Qwen-7B、AIME'24、greedy、vLLM、12構成（L40S/A100、2/4枚、バッチ8/16/32）で精度の標準偏差は BF16 9.15%、FP16 5.74%、FP32 0。応答長は最大約9,000トークン差。FP32 でも LiveCodeBench-Hard では24.39%が発散し "doesn't provide theoretical guarantees"。原因は浮動小数点加算の非結合性。【一次】〈独：学術〉 — [arXiv 2506.09501](https://arxiv.org/abs/2506.09501)
- Cankaya（MIRI、2026-06-05）: 未改変の vLLM 0.11.2 と HF Transformers は、GPUのSKU、重みと量子化形式、並列構成、ソフト版、バッチサイズを固定すればビット一致。A100 同士、H100/H200 同士は一致し、アーキテクチャ間は不一致。CPU上のエミュレータで A100/L40/L40S/H100 の中間値を再現（H100 の短系列では37.9%の要素が不一致という例外あり）。NVIDIA のみ試験。【一次】〈独〉 — [arXiv 2606.00279](https://arxiv.org/abs/2606.00279)
- EigenAI（2026-01-30）: 単一GPUアーキテクチャとドライバの固定、決定的カーネルで遅延増は約1.8%（バッチ8、系列1024）。"Determinism currently holds only within fixed GPU families"、A100 対 H100 のビット一致は0.0%。【一次】〈自〉 — [arXiv 2602.00182](https://arxiv.org/abs/2602.00182)
- 16bit精度の対策: HEAL（v2 2026-11-08）は "catastrophic output divergence across heterogeneous GPUs" を報告し、Q/K/V のINT16化などで対処。Cooper ら（2026-09-22）は固定構成GEMMで線形層出力が NVIDIA Ampere/Ada/Hopper 間でビット同一（線形層のみ）。【一次・要旨】〈自〉 — [arXiv 2606.21023](https://arxiv.org/abs/2606.21023)、[arXiv 2609.25624](https://arxiv.org/abs/2609.25624)
- 整数演算の仕様: TOSA v1.1.0 は "Integer operators shall be implementable in a bit-exact form with good efficiency on CPU, GPU and hardware targets."、整数プロファイルでは "individual integer operations within the graph must match exactly" とし、浮動小数点は誤差境界のみ。一方 LiteRT の8-bit量子化仕様は、ハードの制約で "implementations that are not bit-exact" になり得ると明記。【一次】（どちらも日付表示なし） — [TOSA](https://arm.github.io/tosa-specification/releases/v1.1.0/)、[LiteRT](https://developers.google.com/edge/litert/models/quantization_spec)
- 整数推論の実証: Raspberry Pi 4台（Cortex-A53/A72/A76）、TFLite＋XNNPACK のINT8で MobileNetV2 と ResNet50V2 の全中間値と出力がバイト一致し、FP32 は不一致（2026-07-25、査読中、CNNのみ）。Qwen3 のINT8推論は、重みスケールを2の冪に再量子化すると CUTLASS と Triton の2実装が全線形層でビット一致（196/196。元のスケールでは8/196）、生成列も 1.7B/8B/14B で8/8一致、perplexity の変化は±0.5%以内（2026-08-25、単著プレプリント、GPU種別は要旨に記載なし）。【一次・要旨】〈自〉 — [arXiv 2607.23227](https://arxiv.org/abs/2607.23227)、[arXiv 2609.00363](https://arxiv.org/abs/2609.00363)
- RepOps（§1）は演算順序の固定でビット再現を得るが、試験は NVIDIA 内。FlashProve、opML、zkLLM はいずれも整数・固定小数点化が前提。【一次】

### Inferences
- GPUベンダーの混在、CPU、Apple silicon を跨いでLLMをビット一致させた公開実証は見つからなかった。最も近いのは RepOps（NVIDIA内）と整数CNN（ARM内）。
- 整数のみの推論は仕様上ビット一致を要求できるが、実装ごとの飽和・丸めで崩れる。全ノードが同一の参照実装、または厳密一致の適合試験を通った実装を使うことが条件になる。
- ビット一致が得られない範囲は許容誤差つきの照合になり、§4のとおり許容幅が攻撃面になる。

### Gaps
- TFLite-Micro 参照カーネルや CMSIS-NN の異機種ビット一致を直接示す一次資料、決定的VM（zkVM、WASM）でのLLM規模の実測は確認できなかった。

## 3. 分散・層分割推論のプライバシー

### Takeaway
層分割推論の中間ノードは隠れ状態を平文で受け取る。重みが公開なら、2025〜2026年の攻撃は全層でほぼ完全にプロンプトを復元し、ノイズ、量子化、層の深さは防御にならない。Petals 自身が公開swarmで機微データを扱うなと明記している。暗号による秘匿推論は7B級で1トークンあたり数十秒〜数分かかり、高速LANと大型機が前提。

### Cited Findings
- Petals: wiki（最終編集2022-12-09）"please do not use the public swarm for processing sensitive data"、"it's technically possible for peers serving model layers to recover input data and model outputs"。現行README（取得）"For sensitive data, you can set up a private swarm among people you trust." 論文（v2 2023-03-02）"peers serving the first layers of the model can use their inputs to recover input tokens"、将来策にMPCと "privacy-preserving hardware" を挙げる。【一次】 — [wiki](https://github.com/bigscience-workshop/petals/wiki/Security,-privacy,-and-AI-safety)、[README](https://raw.githubusercontent.com/bigscience-workshop/petals/main/README.md)、[arXiv 2209.01188](https://arxiv.org/abs/2209.01188)
- AI Horde FAQ（取得）: ワーカーがプロンプトを見られるかは "Technically, yes"。ただし "they cannot see your user ID, username, or IP address"。利用者には "as if you were posting in a public forum" を勧める。【一次】 — [FAQ](https://aihorde.net/faq)
- Thomas ら（2025-05-23、ICML 2025 予定と記載）: 重み既知の攻撃者が隠れ状態からプロンプトを完全復元。Gemma-2-2B-IT は試験した全層（1〜26）で100%、Llama-3.1-8B は99.7〜100%（1,000件、50トークン、約2分/件）。置換による秘匿方式3種も97.6〜99.9%で破れ、8bit/4bit量子化では防げない。【一次】〈独：ただし著者はRitual所属〉 — [arXiv 2505.18332](https://arxiv.org/abs/2505.18332)
- Qu ら（v3 2025-05-02）: 4参加者の最終参加者（60層分を逆算）でも Llama-65B・Skytrax でトークン精度88.4%（従来最良22.8%）、ガウスノイズσ=1でも79.5%。実験はシミュレーション。PETALS 開発者へ開示済みと記載。【一次】 — [arXiv 2503.09022](https://arxiv.org/abs/2503.09022)
- Luo ら（v2 2025-05-23、CCS 2025 採択と記載）: Petals の設定を模したローカル環境。補助データがあれば全層で0.81〜0.98。補助データなし・クエリ制限下では浅い層0.87〜0.92、最深層0.13〜0.14（Phi-3.5、Llama-3.2）。【一次】 — [arXiv 2503.09291](https://arxiv.org/abs/2503.09291)
- Dong ら（USENIX Security 2025、2025-07-22）: Llama-3 の中間層から4,112トークンの医療プロンプトをF1 86.88で復元、4種の防御は完全には防げない。Fan ら（CCS'26 採択と記載、2026-05-22）はノイズ注入とスパース化の下でも高忠実度の復元を報告（要旨に数値なし）。【一次・要旨】 — [arXiv 2507.16372](https://arxiv.org/abs/2507.16372)、[arXiv 2605.23158](https://arxiv.org/abs/2605.23158)
- Cascade（Ritual、2025-07-07）: 暗号を使わないトークン分割。"generally requires a large number of non-colluding nodes for security"、第0層の埋め込みは即座に可逆、安全性は統計的。【一次】〈自〉 — [arXiv 2507.05228](https://arxiv.org/abs/2507.05228)
- MPC: PUMA（2023-07-24）は3者半誠実で LLaMA-7B、入力8トークンから1トークン生成に約200秒、通信1.794GB（128スレッド/1TB RAM機×3、帯域20GB、RTT 0.1ms）。SIGMA（PETS 2024）は半誠実2者＋ディーラで系列長128の Llama2-7B 23秒、13B 38秒（A6000 GPU/1TB RAM機2台、9.4Gbps、ping 0.05ms）。【一次】〈自〉 — [PUMA](https://arxiv.org/abs/2307.12533)、[SIGMA](https://petsymposium.org/popets/2024/popets-2024-0107.pdf)
- FHE: CKKS版 Llama-2-7B（2026-01-26）は RTX 4090×8 で、入力4,096トークンのうち末尾128のみ暗号化して生成33秒/トークン（ブロック時間×32層の算出値、精度はシミュレータ評価）。BERT-Base（系列128）の特性評価（2026-03-31）では MPC 5.3〜301秒（LAN 50Gbps〜WAN 70Mbps）、FHE 推定149秒。【一次】〈自／独〉 — [arXiv 2601.18511](https://arxiv.org/abs/2601.18511)、[arXiv 2604.00169](https://arxiv.org/abs/2604.00169)

### Inferences
- 「最初と最後の層を手元に置く」緩和は、重み公開モデルでは全層で復元できるという結果（Thomas、Qu）と整合しない。深さによる保護は主張できない。
- 現実的な緩和は、許可制swarm（身元と契約で縛った運用者）、機微情報を載せない利用規約、利用者側の匿名化であり、どれも技術的保証ではない。TEEは§1の理由で所有者に対する防御にならない。
- 学校・公的機関に対して「ノード運用者はプロンプトを見られない」とは言えない。言えるのは AI Horde と同じく「ノードは依頼者の身元を受け取らない」まで。

### Gaps
- 稼働中の Petals 網に対する実地攻撃の報告、最初の数層を手元に置いた場合の定量評価は見つからなかった。秘匿推論の平文比は多くの論文が明示していない。

## 4. 完全性（悪意ある中間ノード）

### Takeaway
悪意ある中間ノードは活性を書き換えて出力を壊すことができる。2026年の研究は、良性のハード誤差の範囲内の摂動で生成を止められ、活性ベースの監視が犯人を特定できないことを示した。特定の回答へ誘導する攻撃を分割推論で評価した研究は見つからなかった。

### Cited Findings
- Petals wiki（2022-12-09）: "A faulty or malicious server could give you incorrect outputs"。対策は2台以上へ送って比較するか private swarm で、自動検証と評判システムは将来計画。論文は誓約金、入出力テンソルのハッシュ公表、"bounty hunter" を提案するが "still leaves a chance of receiving wrong outputs"。【一次】 — [wiki](https://github.com/bigscience-workshop/petals/wiki/Security,-privacy,-and-AI-safety)、[arXiv 2209.01188](https://arxiv.org/abs/2209.01188)
- Hush-Up（2026-10-31）: 悪意あるワーカー1台（重み既知、他ワーカーは非支配）が、H100 と A100 の相対誤差の90パーセンタイル（0.38〜0.88%）以内の摂動を prefill 活性に加えてEOSを誘発。Qwen3.8-27B、Gemma-4-31B-IT など3モデルで課題成功率は平均2.96%に落ち、92.31%が30トークン以内に終了。同じ大きさのランダム摂動は無害。TopLoc、Activation-DiFR、TAO、SENTINEL は12構成中10で犯人の特定成功が0%。評価はEOS誘発のみ、BF16 中心。【一次】〈独：検証機構の第三者評価〉 — [arXiv 2611.01097](https://arxiv.org/abs/2611.01097)
- 活性操作の能力: Contrastive Activation Addition（v4 2024-07-05）は残差ストリームへのベクトル加算だけで Llama 2 Chat の挙動を "significantly alters"。【一次・要旨】 — [arXiv 2312.06681](https://arxiv.org/abs/2312.06681)
- 緩和は§1の再実行系。Hush-Up の著者は、実入力での再計算は誤帰属を減らすが、発生源で許容内に収まる摂動の犯人は特定できないと述べる。【一次】

### Inferences
- CAA の結果から、中間ノードによる意味的な誘導（特定の主張や偏り）は技術的に可能と考えられるが、分割推論での実証は確認できていない。
- 許容幅ゼロ（ビット一致）なら Hush-Up 型は検出できるが、§2の制約を受ける。独立経路での冗長実行は結託がなければ有効で、コストは複製数に比例する。

### Gaps
- 誘導型攻撃、結託ノード、量子化モデルでの評価は未確認。

## 5. 悪用と運用者の責任

### Takeaway
AI Horde が網全体で強制するのは画像のCSAM対策だけで、テキスト生成は検閲しない。規約はワーカー自身に自国法を守る責任を負わせる。ボランティア運用者の法的責任を直接扱う判例や公的分析は見つからず、Tor中継の類推に留まる。

### Cited Findings
- FAQ（取得）: "Horde-wide, we censor only one type of generation: CSAM"、"the horde does not censor text generations or images"。仕組みは (a) API受付時の非公開regex（未成年文脈と性的文脈が同時に出ると語を置換するか、拒否してIPを一時遮断）、(b) 各ワーカー上の CLIP 判定で "this cannot be disabled"。NSFWはワーカーのオプトイン。各ワーカーは "could cause legal issues for the worker operator based on their local laws" な語の censor list を任意に設定できる。【一次】 — [FAQ](https://aihorde.net/faq)
- 開発者ブログ（2023-03-10）: regex は回避されて "cat&mouse game" になったため画像判定を追加。"No such filter can ever catch everything"、アニメ調で誤検知。【一次】 — [dbzer0](https://dbzer0.com/blog/ai-powered-anti-csam-filter-for-stable-diffusion/)
- 規約（2023-01-07、準拠法ルクセンブルク）: 未成年の性的描写、ファシズム賛美、ヘイト、"benefit police forces or the prison-industrial complex" を禁止。"As a worker ... It is your own responsibility to ensure that your worker does not generate any images ... that are not allowed by your country's laws, and this service has no obligation to control the request as it passes through." 13歳未満は利用不可。【一次】 — [Terms](https://aihorde.net/api/v2/documents/terms?format=markdown)
- プライバシーポリシー（2024-03-18表示）: フィルタの拒否やワーカーのCSAM疑い報告があると、アカウント、IP、プロンプトを記録して人間のモデレータが審査。IPは30日で削除、365日で匿名化。【一次】 — [Privacy](https://aihorde.net/api/v2/documents/privacy?format=markdown)
- 用語集（取得）: trusted（1週間以上稼働）、suspicious、paused（悪意あるワーカーに偽ジョブを渡す）、flagged の段階制。Educator ロールは "always have the NSFW filter enabled"。"models whose licenses are incompatible with the AI-Horde's Software-as-a-Service model" は提供不可。【一次】 — [definitions.md](https://github.com/Haidra-Org/haidra-assets/blob/main/docs/definitions.md)
- 事件: AI Horde のワーカーや運営に対する逮捕・訴追・押収の文書化された事案は、2回の検索で見つからなかった。【未確認：不存在の証明ではない】
- 類推: EFF/Tor の法務FAQ（日付表示なし、米国法）は中継運用者の訴追例を "not aware" とする一方、誤認捜査と家宅捜索の例を挙げ、自宅での exit 運用を "risky and not recommended" とする。保護の根拠（Section 230、DMCA 512(a)）は法廷で未検証。【一次・類推】 — [Tor Project](https://community.torproject.org/relay/community-resources/eff-tor-legal-faq/)

### Inferences
- 推論ワーカーは通信を中継するだけでなく自機で生成を実行し、生成物が機材上に存在する。Tor中継より不利に評価される可能性がある。
- テキストLLMには Horde 全体のフィルタがない。学校向けには入出力フィルタ、利用者認証、ログ方針を網の外側で用意する必要がある。13歳未満不可の規約は小学校での利用と合わない。

### Gaps
- 日本、EU、米国の媒介者責任法制がボランティアの推論ノードにどう適用されるかは一次確認していない。

## 6. モデルライセンス（2026年11月時点）

### Takeaway
第三者による重みの再配布と公開提供をほぼ無条件に許すのは Apache 2.0 と MIT のモデル（Gemma 4、Qwen の中小型、DeepSeek V4系、Mistral Small 4/Large 3、Phi-4、gpt-oss、SmolLM3）。Llama 4 と Gemma 3 以前は利用制限の伝播義務を負う。2026年の最上位モデル（Qwen3.8 の Max と Flash-Next、Mistral Large 4、Kimi K3.1）は Model-as-a-Service 条項や収益上限を持つ。

### Cited Findings
以下はライセンス本文を取得して確認したもの【一次】。「メタ」は Hugging Face のライセンス表示のみを確認したもの【一次：メタデータ】。

| モデル（公開日） | ライセンス | 再配布・公開提供に関わる条項 |
|---|---|---|
| gpt-oss-120b/20b（2025-08-04） | Apache 2.0＋usage policy | "perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work"。"By using OpenAI gpt-oss-120b, you agree to comply with all applicable law." |
| Gemma 4（E2B〜31B、2026-04-02） | Apache 2.0 | "the first in the Gemmaverse to be released under the OSI-approved Apache 2.0 license" |
| DeepSeek V4-Pro/Flash、V4.1-Flash（2026-04〜10） | MIT | "without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies" |
| Phi-4 系（2024-12〜） | MIT | 同上の MIT 文言 |
| Qwen3.5/3.6/3.8-27B、Mistral Small 4/Large 3、SmolLM3-3B | Apache 2.0（メタ） | 本文は未取得 |
| Llama 4（2025-04-05） | Llama 4 Community License＋AUP | "non-exclusive, worldwide, non-transferable and royalty-free limited license"。提供時は "provide a copy of this Agreement" と "prominently display “Built with Llama”"。AUPを組み込み、月間7億MAU超は別許諾。マルチモーダルは "not being granted to you if you are an individual domiciled in, or a company with a principal place of business in, the European Union"（組み込み製品の利用者は除外）。違反時は Meta が終了でき、削除義務 |
| Gemma 1〜3n 等（規約 2026-04-01改訂） | Gemma Terms of Use | 配布に "making Gemma or its functionality available as a hosted service via API, web access" を含む。"You must include the use restrictions referenced in Section 3.2 as an enforceable provision in any agreement"。"Google reserves the right to restrict (remotely or otherwise) usage" |
| Mistral Medium 3.5（2026-03-31） | Modified MIT | "You are not authorized to exercise any rights under this license if the global consolidated monthly revenue of your company (or that of your employer) exceeds $20 million" |
| Mistral Large 4（2026-09-30） | Mistral Ecosystem Open-Weight License | "If the Licensee or any of its affiliates operates a Model as a Service business, the Licensee must enter into a separate commercial license with Mistral before using the Model or its derivative works for any commercial purpose." |
| Qwen3.8-2.4T-A95B、Qwen3.8-Flash-Next（2026-08） | Qwen3.8-Max License、Qwen Community License 1.0 | MaaS 等の事業者は "shall obtain a separate license from Qwen before Using the Software or its derivative works for any commercial purpose"（Max は関連会社込み12か月収益 US$50M 超の場合、Flash-Next は閾値なし） |
| Kimi K3.1-Pro（2026-11-02）、GLM-5.3（2026-08-25） | 修正MIT型 | MaaS 事業者で12か月収益 US$20M 超は別契約（Kimi）、US$10B 超は "security review"（GLM）。GLM-5〜5.2 は MIT（メタ） |

- MaaS の定義（Qwen。Mistral、Kimi、GLM もほぼ同文）: "giving a third party access to language model inference or fine-tuning (e.g., via API or a hosted endpoint) in a manner that allows such third parties to exercise meaningful control over the inputs, parameters, or training data"。"mere relaying of requests to models hosted by others" は除外。【一次】
- Hugging Face 上で Llama 4（2025-04）より新しい Llama の重みは見当たらない（HF API、取得）。【一次：メタデータ】
- 出典: [Llama 4 LICENSE](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/LICENSE)、[Llama 4 AUP](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/USE_POLICY.md)、[Gemma Terms](https://gemma.ai/resources/terms/)、[Gemma 4 発表](https://opensource.googleblog.com/2026/03/gemma-4-expanding-the-gemmaverse-with-apache-20.html)、[gpt-oss LICENSE](https://huggingface.co/openai/gpt-oss-120b/raw/main/LICENSE)、[gpt-oss USAGE_POLICY](https://huggingface.co/openai/gpt-oss-120b/raw/main/USAGE_POLICY)、[DeepSeek V4](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/raw/main/LICENSE)、[Phi-4](https://huggingface.co/microsoft/phi-4/raw/main/LICENSE)、[Qwen3.8 Max](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B/raw/main/LICENSE)、[Qwen3.8 Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/raw/main/LICENSE)、[Mistral Large 4](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/raw/main/LICENSE)、[Mistral Medium 3.5](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B/raw/main/LICENSE)、[Kimi K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/LICENSE)、[GLM-5.3](https://huggingface.co/zai-org/GLM-5.3/raw/main/LICENSE)

### Inferences
- ボランティア網は Gemma 規約の "Hosted Service" や各社の "Model as a Service" の定義に当たり得る。非営利の網が "business" や "commercial purpose" に該当するかの公的解釈は見つからないため、既定の提供対象は Apache 2.0 と MIT のモデルに絞るのが安全側。
- Llama 4 を載せるなら、表示義務、AUPの伝播、利用者への危険性の開示（AUPは "Fail to appropriately disclose to end users any known dangers of your AI system" を禁止）を網の規約に組み込む必要がある。
- ライセンスは世代ごとに変わる（Gemma は3から4で緩和、Qwen と Mistral の最上位は2026年に制限を追加）。モデル単位・版単位の許可リストで運用する必要がある。

### Gaps
- MaaS条項が無償・非営利のボランティア網に及ぶかは、条文からは確定できない。

## 確認できなかった事項（unverified / could not confirm）
- DeepProve 論文本文のハード条件・モデル規模（ePrint のPDFは取得不可）。zkGPT の系列長、zkPyTorch のハード、OpenLLM（ePrint 2026/1578）と NanoZK（arXiv 2603.18046、GPU値は推定）の実測値。GPT-2 規模以上での EZKL の実測。ZKの数値の独立再現。
- 学会採択の表示のうち検索結果でしか見ていないもの: TOPLOC（ICML 2025）、Yuan ら（NeurIPS 2025）、Cankaya と DiFR（ICML 2026）、Qu ら（IEEE S&P）。
- Truebit の詳細（要旨のみ）。RepOps の CPU・GPU 間デモ（脚注の言及のみ）。SIGMA の時間内訳（オンライン/前処理）。
- TFLite-Micro 参照カーネル、CMSIS-NN、決定的VMでのビット一致の一次資料。異ベンダー間でのLLMのビット一致の実証。
- Intel の DDRop 告知、Skyfall の論文、StackWarp・Heracles・RMPocalypse・Fabricked など他のTEE攻撃（未調査）。CSA のノートは二次資料。
- プロンプト反転への情報理論的防御（arXiv 2606.11592、検索結果のみ）。Dong らの防御4種の名称（二次）。CKKSで1秒/トークンとする NVIDIA フォーラム投稿（未査読、未確認）。Petals の2026年時点の保守状況。
- AI Horde: hordelib へのDMCA削除要請、CivitAI の悪意ある textual inversion の懸念（見出しのみ）。開発者がボランティアのリスクを "an existential risk" と述べたコメント（要約経由）。テキストワーカーの運用実態。Patreon の NSFW・blacklist 記事。
- 法制度: EU DSA 第4〜6条、日本の情報流通プラットフォーム対処法・児童ポルノ禁止法・個人情報保護法・文部科学省の生成AIガイドライン、米国 18 U.S.C. §2258A と Section 230 は、いずれも一次資料を開いていない。ボランティアの推論ノード運用者の責任を直接扱う判例・公的分析は発見できなかった。
- ライセンス: Llama 3.x 系の本文、Gemma Prohibited Use Policy の内容、Qwen3.5/3.6・Mistral Small 4/Large 3・SmolLM3 の LICENSE 本文（メタデータのみ）、NVIDIA Nemotron と IBM Granite の条件。
