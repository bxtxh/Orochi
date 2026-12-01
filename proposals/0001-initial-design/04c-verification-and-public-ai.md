# 4c. 先行研究の詳細：検証とプライバシー、公共のAI、コモンズ

> ラベルの意味は [README](./README.md#ラベルの凡例) を参照。外部の事実は、調査メモ [verifiable_inference_and_privacy.md](./research-notes/verifiable_inference_and_privacy.md) と [public_ai_and_demand.md](./research-notes/public_ai_and_demand.md) に書かれていることだけを使った。確認日はすべて2026年11月30日である。全体の概要は [04](./04-prior-work.md) にある。法制度に触れる記述は助言ではない。

## 4c.0 要約

- 推論結果の暗号学的な証明は2026年にLLMの規模に届いたが、最良の公表値でも、H100級のGPUで平文の約70〜95倍のGPU時間がかかる（開発元の自己申告。整数モデル、greedy、文脈1,024トークンまでという条件つき）。有志の異種機材で使える検証は、再実行による統計的・経済的な抑止にとどまる。
- GPUのベンダーの混在、CPU、Apple siliconをまたいだLLMのビット一致は、公開された実証が見つかっていない（最も近い報告は、NVIDIAのGPUの中に限ったものと、ARMのCPUの間の画像認識モデルである）。中間の状態から入力を復元する攻撃は全層で報告されており、「ノードの運営者は入力を見られない」とは言えない。
- 公的・学術の集中型の推論サービスには、少人数で稼働している例がある（GWDG、2024年時点で5名）。日本の自治体の課題の上位は正確性、人材、機密性で、学校と大学には無償で使える商用サービスがすでにある。
- 有志の網の先例は評価が割れる。AI Hordeは換金を禁じたクレジットで月に約600万件のテキスト要求を処理しているが、ワーカーは数十台である。Petalsの公開の群れは、事実上止まっている（【二次】監視サイトの応答と利用者の報告による）。
- 【提案】利用者に説明できる信頼の前提は「抜き取りの再実行による抑止」と「ノードに依頼者の身元を渡さない」までである。公共向けは、身元の分かる機関どうしの連合に限って検討する（4c.14節）。

**読み方**

- 「自己申告」「当事者の報告」と書いた項目は、開発元や著者が自ら測って公表した値や説明である。メモは一次資料（論文、開発元の文書）を開いているが、第三者による再現は確認していない。凡例の「当事者の発表」に当たるので、【事実】ではなく【二次】と表示する。
- 4c.0節の要約にはラベルを付けていない。各項目の確かさと条件は、対応する節のラベルに従う。
- 出典リンクの直後の「＊」は、メモがページの要約ツール経由で取得した項目である。一次資料ではあるが、原文の逐語は目視していない。「要旨のみ」は、メモが論文の要旨だけを確認した項目である。
- メモの推論（Inferences）と要点（Takeaway）に由来する記述、および表の「何を保証するか」の列は、【推測】として扱う。モデル名と製品名は、メモの表記のままである。

## 4c.1 推論結果の検証方式の比較

対応する研究課題はRQ9である（[06](./06-research-questions.md)）。6方式への分類は作成者による【推測】で、メモの項目を割り振ったものである。数値の詳細は表の下に示す。

| 方式 | 何を保証するか | 公表された費用と条件 | 前提と限界 | 本番での利用 |
|---|---|---|---|---|
| ゼロ知識証明 | 指定したモデルで計算したことを、再実行なしに確かめられる | 【二次】最良の公表値で、平文の約70〜95倍のGPU時間（H100、整数モデル、greedy、文脈1,024トークンまで、自己申告） | FlashProveとzkLLMは、整数または固定小数点への変換が前提である。数値はEZKLを除いて自己申告で、条件が揃わず横比較できない | 【不明】メモに記載がない |
| 不正の申し立てに基づく方式（opML、Truebit） | 誠実な検証者が1者いれば、誤った結果は争って覆せる | 推論と証明の時間の実測値は示されていない | "for every claim, there is at least one honest node"。経済的な誘因に依存する。プライバシーの機能はない | 【不明】不正を検出した実績は確認できなかった |
| 審判つきの委任（Verde） | 複数の提供者のうち1者が誠実なら、正しい結果が得られる | 【二次】演算順序の固定による追加費用は58〜218%（Llama-3.1の1Bと8B、NVIDIAのGPU、FP32、自己申告） | 試験はNVIDIAの単一GPU構成だけである | 【不明】メモに記載がない |
| 統計的な照合（TOPLOC、DiFR、VeriLLM、SVIP） | モデルや精度のすり替えを、高い確率で検出できる | 【二次】32トークンあたり258バイトの記録（TOPLOC）。検証は推論時間の0.78%（VeriLLM、Qwen2.5-7B。論文内に最大3.5%という記述もある）。どちらも自己申告 | 検証者による再計算か、信頼できる第三者が要る。許容誤差の範囲内の改竄は対象外である（4c.4節） | 【不明】TOPLOCが不正を検出した実績は確認できなかった |
| 重複実行（Proof of Sampling、BOINCの定足数） | 独立した複数のノードの結果が一致することを確かめられる | 【二次】追加の計算0.736%は、著者が示す理論値である（抜き取り率10%の例）。【推測】全数の複製なら費用は複製数に比例する | 結託すれば誤った同じ結果を返せる。厳密な等値の照合には、数値的に同じ挙動の機材が要る | 【事実】BOINCは、数値的に等価なホストの組にだけ複製を配る運用を文書にしている。【不明】Proof of Samplingが不正を検出した実績は確認できなかった |
| 保護された実行環境（TEE） | 構成証明により、所定のソフトウェアが隔離された環境で動いていることを確かめられる | 費用の実測値はメモにない | 物理的な攻撃はベンダーの脅威モデルの外にある。機材の所有者が攻撃者になりうる網では、根拠にならない | 【事実】Appleの文書は、自社製のサーバーを運用の前提にしている。【二次】NEAR AIは2026年11月に侵入を報告した（当事者の報告） |

**ゼロ知識証明の公表値**（EZKLは第三者の測定で【事実】。ほかは開発元や著者の自己申告で【二次】）

| 系（日付） | 対象 | 証明の費用 | 機材 | 留意点 |
|---|---|---|---|---|
| [FlashProve](https://www.anthropic.com/research/provable-inference)（Anthropic、2026年11月2日） | Llama 4 Maverick（400B MoE、公開の4ビット重み） | 毎秒約110トークンを証明。1,024トークンの要求あたり証明18.78MB、検証17秒（24スレッド）。GPU時間はvLLM（H100×8）の約70〜95倍。モデルごとの準備に約39分 | H100 1枚（80GB）、ホストRAM約290GB | "an integer model under greedy decoding"。文脈は1,024トークンまで。タイミング攻撃は対象外。コードはApache 2.0 |
| DeepProve（[ePrint 2026/1112](https://eprint.iacr.org/2026/1112)は2026年5月30日、[README](https://raw.githubusercontent.com/Lagrange-Labs/deep-prove/master/README.md)は日付なし） | GPT-2、Gemma 3 | 要旨：毎分約174、約86トークン。検証1〜3.7秒。分散証明で最大毎分1,855。README：512トークンでGPT-2が7.6分（毎分67、証明10.7MiB）、Gemma 3が19分（毎分27、27MiB） | READMEは24コア・504GBのCPUサーバー1台。論文側は【不明】 | 要旨とREADMEの値が一致しない |
| [zkLLM](https://arxiv.org/abs/2404.16109)（2024年4月24日） | LLaMa-2-13B、系列長2048、推論1回 | 証明803秒、証明188kB、検証3.95秒、コミット986秒 | A100 40GB 1枚、EPYC 7413（12コア）、RAM 124.5GB | パープレキシティは6.520から6.528へ |
| [zkGPT](https://www.usenix.org/system/files/usenixsecurity25-qu-zkgpt.pdf)、[zkPyTorch](https://eprint.iacr.org/2025/535) | GPT-2／Llama-3 | 25秒未満、証明101KB／1トークンあたり150秒 | Xeon 6126（16コア）／記載なし | zkGPTの系列長は【不明】 |
| [EZKL](https://arxiv.org/abs/2402.06414)（2024年2月9日、Imperial Collegeによる第三者の測定） | nanoGPT、20万〜101万パラメータ | 証明5分2秒〜16分9秒、メモリ63〜173GB | i7-9700K、RAM 64GBとswap 200GB | 汎用の証明系での値 |
| [部分証明](https://arxiv.org/abs/2609.27367)（2026年9月23日、要旨のみ） | Llama-2-70B | 163チャンクのうち5チャンクだけを証明（1,259秒、4.34MiB、検証46.3秒） | 2TBのCPUホスト | 不正なチャンクが監査に当たる確率は3/161。固定小数点モデルのargmaxの一致は84.8〜84.9% |

**再実行に基づく方式の詳細**

- 【二次】opMLは、不正証明用のVM（MIPS、メモリ上限4GB）の上で対話型の紛争解決を行う。「7B-LLaMA（約26GB）を、32GBメモリでGPUのないPCで」動かせると述べるが、時間の実測値はない。決定性は固定小数点とsoftfloatで確保し、"secured by economics" とする（自己申告、2024年1月31日、[arXiv 2401.17555](https://arxiv.org/abs/2401.17555)）。原型は検証ゲームと報酬の層を持つ[Truebit](https://arxiv.org/abs/1908.04756)（2019年）である。
- 【二次】Verdeの演算順序を固定する部品（RepOps）の追加費用は、Llama-3.1-1Bの推論で58%（A100 40GB）と218%（T4）、Llama-3.1-8Bで98%（A100 80GB）と報告されている。FP32に限られ、試験はT4、RTX 3090、A100の単一GPU構成だけである（自己申告、2025年2月26日、[arXiv 2502.19405](https://arxiv.org/abs/2502.19405)）。
- 【二次】TOPLOCは、最終層の活性の上位k個をハッシュにして記録する。Llama-3.1-8Bなど3モデル、A100・4090・4090×2と複数のattention実装で、モデル、プロンプト、精度の変更を誤検知0%、見逃し0%で検出したとする（著者による評価、自己申告）。検証者はモデルを再計算する必要がある。"Our method is not capable of detecting speculative decoding" とし、サンプリングの改竄は対象外である。fp8とKVキャッシュの圧縮では余裕が小さい（[arXiv 2501.16007](https://arxiv.org/abs/2501.16007)）。
- 【二次】ほかの統計的な照合（いずれも自己申告）。
  - DiFRは、共有した乱数の種のもとで信頼できる参照実装と比べ、4ビット量子化へのすり替えを、出力300トークン以内（トークンの比較）または2トークン（活性の比較）でAUC 0.999超で検出する（[arXiv 2511.20621](https://arxiv.org/abs/2511.20621)）。
  - VeriLLMは、入力部分の再計算による検証が推論時間の0.78%で済むとする（Qwen2.5-7B、入力512・出力128トークン、M4とRTX 5090）。論文内に最大3.5%という記述もあり、揺れがある。検証者の集まりの過半が誠実であることを仮定する（[arXiv 2509.24257](https://arxiv.org/abs/2509.24257)）。
  - SVIPは、小さいモデルへのすり替えを見逃し5%未満、誤検知3%未満で検出するが、信頼できる第三者が必要で、"does not offer a strict security guarantee" とする（[arXiv 2410.22307](https://arxiv.org/abs/2410.22307)）。
- 【二次】Proof of Samplingは、確率的に別のノードへ再実行させ、不一致なら仲裁と没収を行う。合理的な参加者を仮定した均衡の議論で、追加の計算0.736%は抜き取り率10%の例による理論値である。出力の比較は等値で、許容誤差の定義がない。両方のノードが悪意を持てば "two incorrect but same results" を受け取りうる（自己申告、[arXiv 2405.00295](https://arxiv.org/abs/2405.00295)）。
- 【事実】BOINCは、複製した結果を厳密な等値で照合する。そのためホストを数値的な等価クラス（粗い分類で約15、細かい分類で約80）に分け、同じクラスにだけ仕事を配る（[BOINC wiki](https://github.com/BOINC/boinc/wiki/Homogeneous-Redundancy)）。出力だけを見る統計的な検定について、Caiらは、ソフトウェアだけによる検出を "fundamentally unreliable" としている（[arXiv 2504.04715](https://arxiv.org/abs/2504.04715)）。

**保護された実行環境の前提と攻撃**

- 【事実】NVIDIAは、GPUの機密計算のCPU側をTDXとSEV-SNPに依存させている。文書は "Invasive package probing and fault injection are outside this GPU threat model"、"A successful GPU attestation does not validate the CPU TEE or the tenant's workload." と書く（[NVIDIA](https://docs.nvidia.com/confidential-computing/virtual-machines/threat-model)）。
- 【事実】Apple Private Cloud Computeは、自社製のサーバー、製造時の検査、透明性ログ、特権アクセスの排除を前提にしている（[Apple](https://security.apple.com/blog/private-cloud-compute/)）。
- 【事実】2024〜2026年に、物理的な攻撃とファームウェアへの攻撃が続いた。学術の第三者による報告で、ベンダーの告知でも確認されている。
  - 安価な物理的攻撃：[BadRAM](https://badram.eu/)（約10ドル）、[Battering RAM](https://batteringram.eu/)（DDR4、50ドル未満）、[WireTap](https://wiretap.fail/)（SGXの構成証明の鍵を抽出）、[DDRop](https://ddropattack.eu/)（2026年9月14日、部品は約159ドル、TDXで構成証明を偽造）。
  - [TEE.fail](https://tee.fail/)（2025年10月28日、DDR5、1,000ドル未満）：TDXとSEV-SNPから鍵を抽出し、偽造したTDXの証明が検証を通った。NVIDIAのGPUの構成証明は特定の仮想マシンに束縛されず、中継できる。
  - [Mior](https://xca-attacks.github.io/mior/)（2026年11月10日）：物理的な改造なしに、悪意のあるハイパーバイザーやUEFIから、ゲストのメモリの読み書きと構成証明の偽造ができる。修正版のファームウェアがある。
- 【事実】AMDは "physical vector attacks are out of scope for AMD SEV-SNP" とし、DDRopにもCVEと緩和策を出していない。メモが挙げるベンダーの告知は、[AMD-SB-3040](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3040.html)、[AMD-SB-3048](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3048.html)、[AMD-SB-3059](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3059.html)、[Intelの2025年10月28日付の告知](https://www.intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html)である。どの告知がどの攻撃に対応するかは、メモに記載がない。【不明】IntelのDDRopについての告知は、確認できていない。
- 【二次】NEAR AIは、推論エンジンSGLangの遠隔コード実行の脆弱性で侵入され、機密モードの要求も観測されえたと報告した。同じ報告は、機密計算は "does not protect against a vulnerability in the software running inside the environment" だと述べている（当事者の報告、2026年11月9日、[NEAR AI](https://near.ai/blog/security-incident-report-sglang-vulnerability)）。
- 【二次】Cloud Security Allianceによる整理と、SEV-SNPのレジスタ漏洩（Skyfall）の報道がある（[CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-confidential-ai-inference-tee-limits-20261/)、[The Hacker News](https://thehackernews.com/2026/11/new-mior-and-skyfall-attacks-let-rogue.html)）。

**評価**

- 【推測】異種の有志の網が誠実に名乗れるのは、「抜き取りの再実行による統計的・経済的な抑止」である。「暗号学的に検証済み」ではない。ゼロ知識証明を使うなら、証明者は運営側の専用のGPUに限られる。
- 【推測】Verdeの論文は、ゼロ知識証明を「4桁以上高価」としていた（2025年2月）。FlashProveの値はこれを約2桁に更新したが、単一の設計の自己申告であり、独立の再現は確認できていない。
- 【推測】TEE.failの著者が勧める対策は、機材の物理的な所在の把握である。所在を管理できない家庭の機材とは両立しない。
- 【推測】メモの範囲で、再実行に基づく方式が抑止の根拠にしているのは、没収（Proof of Sampling）、経済的な誘因（opML）、誠実な参加者の存在（opMLは誠実なノードが1者、Verdeは提供者のうち1者、VeriLLMは検証者の過半）である。担保を取らずに抜き取りと評判だけで抑止できるか（H-901）に答える先例は、メモにはない。

## 4c.2 異種機材での非決定性と、整数演算のビット一致

**浮動小数点での非決定性**

- 【事実】同じモデルでも、GPUの種類、枚数、バッチの大きさで出力が変わる。DeepSeek-R1-Distill-Qwen-7B、AIME'24、greedy、vLLM、12構成（L40SとA100、2枚と4枚、バッチ8・16・32）で、精度の標準偏差はBF16が9.15%、FP16が5.74%、FP32が0だった。応答の長さは最大で約9,000トークン違った。FP32でも、LiveCodeBench-Hardでは24.39%が発散した。原因は浮動小数点の加算が結合則を満たさないことである（Yuanら、2025年10月24日版、[arXiv 2506.09501](https://arxiv.org/abs/2506.09501)）。
- 【事実】未改変のvLLM 0.11.2とHF Transformersは、GPUの型番、重みと量子化の形式、並列の構成、ソフトウェアの版、バッチの大きさを固定すればビット一致する。A100どうし、H100／H200どうしは一致し、アーキテクチャが違うと一致しない。試験はNVIDIAだけである（Cankaya、2026年6月5日、[arXiv 2606.00279](https://arxiv.org/abs/2606.00279)）。
- 【二次】EigenAIは、GPUのアーキテクチャとドライバを1つに固定し、決定的なカーネルを使うと、遅延の増加は約1.8%（バッチ8、系列長1024）だとする。"Determinism currently holds only within fixed GPU families" で、A100とH100のビット一致は0.0%である（自己申告、2026年1月30日、[arXiv 2602.00182](https://arxiv.org/abs/2602.00182)）。
- 【二次】16ビット精度では、"catastrophic output divergence across heterogeneous GPUs" の報告と、一部を16ビット整数にする対処がある（HEAL、[arXiv 2606.21023](https://arxiv.org/abs/2606.21023)）。構成を固定した行列積で、線形層の出力がNVIDIAの3世代の間でビット同一になったとの報告もある。線形層だけである（Cooperら、[arXiv 2609.25624](https://arxiv.org/abs/2609.25624)）。どちらも要旨のみ、自己申告。

**整数演算**

- 【事実】仕様の水準では立場が分かれる。TOSA v1.1.0は "Integer operators shall be implementable in a bit-exact form with good efficiency on CPU, GPU and hardware targets." とし、整数プロファイルでは個々の演算の厳密な一致を求める（[TOSA](https://arm.github.io/tosa-specification/releases/v1.1.0/)）。LiteRTの8ビット量子化の仕様は、ハードウェアの制約で "implementations that are not bit-exact" になりうると明記している（[LiteRT](https://developers.google.com/edge/litert/models/quantization_spec)）。
- 【二次】Raspberry Pi 4台（Cortex-A53、A72、A76）で、TFLiteとXNNPACKによる8ビット整数のMobileNetV2とResNet50V2は、すべての中間値と出力がバイト単位で一致し、FP32は一致しなかったと報告されている。対象は画像認識モデルだけで、査読中である（要旨のみ、自己申告、2026年7月25日、[arXiv 2607.23227](https://arxiv.org/abs/2607.23227)）。
- 【二次】Qwen3の8ビット整数の推論は、重みのスケールを2のべき乗に量子化し直すと、2つの実装（CUTLASSとTriton）が全線形層でビット一致したと報告されている（196層中196層。元のスケールでは196層中8層）。生成列も1.7B、8B、14Bで8件中8件が一致し、パープレキシティの変化は±0.5%以内だったとする。単著のプレプリントで、GPUの種別は要旨に記載がない（要旨のみ、自己申告、2026年8月25日、[arXiv 2609.00363](https://arxiv.org/abs/2609.00363)）。
- 【二次】4c.1節のRepOpsは、演算順序の固定でビット再現を得るとする（自己申告）。試験はNVIDIAの中に限られる。FlashProve、opML、zkLLMは、いずれも整数または固定小数点への変換を前提にしている。

**仮説H-902との関係**

H-902は「整数演算だけの量子化推論は、ESP32とMacでビット単位に一致する出力を再現できる」である。EXP-03で確かめる（[13](./13-experiment-design.md)）。

| | 内容 |
|---|---|
| 支持する材料 | 【事実】TOSAは整数演算のビット一致を仕様として求めている。【二次】ARMの3種のコアをまたいだ整数の画像認識モデルで、バイト単位の一致が報告されている。LLMでも、2つの実装の間の一致が報告されている（機種は要旨に記載がない）。どちらも要旨のみ、自己申告である |
| 反対の材料 | 【事実】LiteRTの仕様は、ビット一致しない実装がありうると明記している。【二次】Qwen3の例では、元のスケールのままでは196層中8層しか一致しなかった（要旨のみ、自己申告） |
| 確認できていないこと | 【不明】GPUのベンダーの混在、CPU、Apple siliconをまたいでLLMをビット一致させた公開の実証は、メモの調査では見つからなかった。マイコン向けの参照カーネル（TFLite-Micro、CMSIS-NN）の異機種でのビット一致を直接示す一次資料も、確認できなかった |

- 【推測】整数だけの推論は、仕様上はビット一致を要求できる。しかし、実装ごとの飽和と丸めの違いで崩れる。全ノードが同一の参照実装を使うか、厳密な一致の適合試験を通った実装を使うことが条件になる。EXP-03が「同じ参照実装」で比べる設計にしているのは、この条件に沿う。
- 【推測】H-902が支持されても、示せるのは「同じ参照実装による小さい整数モデルが、2つの機種で一致する」ことまでである。実用規模のモデルを浮動小数点とGPUで動かすノードどうしの照合には、そのままでは使えない。整数の参照実装で実用規模のモデルを動かす費用は、メモにはない。
- 【推測】メモで見つからなかったことは、存在しないことの証明ではない。EXP-03の結果を新しい知見として扱う前に、もう一度調べる必要がある（[05](./05-originality.md)）。ビット一致が得られない範囲では、許容誤差つきの照合になり、その許容幅が攻撃に使われる（4c.4節）。

## 4c.3 プライバシー

**PetalsとAI Horde自身の記述**

- 【事実】Petalsのwiki（最終編集は2022年12月9日）は "please do not use the public swarm for processing sensitive data"、"it's technically possible for peers serving model layers to recover input data and model outputs" と書いている（[wiki](https://github.com/bigscience-workshop/petals/wiki/Security,-privacy,-and-AI-safety)）。現行のREADMEは "For sensitive data, you can set up a private swarm among people you trust." とする（[README](https://raw.githubusercontent.com/bigscience-workshop/petals/main/README.md)）。
- 【事実】Petalsの論文は "peers serving the first layers of the model can use their inputs to recover input tokens" と認め、将来の対策として秘密計算と "privacy-preserving hardware" を挙げている（[arXiv 2209.01188](https://arxiv.org/abs/2209.01188)）。
- 【事実】AI HordeのFAQは、ワーカーがプロンプトを見られるかという問いに "Technically, yes" と答えている。ただし "they cannot see your user ID, username, or IP address" とし、利用者には "as if you were posting in a public forum" のつもりで使うよう勧めている（[FAQ](https://aihorde.net/faq)）。

**中間の状態から入力を復元する攻撃**（すべて【事実】）

| 研究 | 条件 | 結果 |
|---|---|---|
| Thomasら（2025年5月23日、[arXiv 2505.18332](https://arxiv.org/abs/2505.18332)） | 重みを知る攻撃者が、隠れ状態から復元する。1,000件、50トークン、1件あたり約2分。著者はRitualの所属 | Gemma-2-2B-ITは試験した全層（1〜26）で100%、Llama-3.1-8Bは99.7〜100%。置換による秘匿の方式3種も97.6〜99.9%で破れた。8ビット、4ビットの量子化では防げない |
| Quら（2025年5月2日版、[arXiv 2503.09022](https://arxiv.org/abs/2503.09022)） | 4者で分割した場合の最後の参加者（60層分を逆算）。Llama-65B、Skytrax。実験はシミュレーション | トークンの精度は88.4%（従来の最良は22.8%）。標準偏差1のガウスノイズを加えても79.5%。Petalsの開発者に開示済みと記載 |
| Luoら（2025年5月23日版、[arXiv 2503.09291](https://arxiv.org/abs/2503.09291)） | Petalsの設定を模したローカル環境。Phi-3.5、Llama-3.2 | 補助データがあれば全層で0.81〜0.98。補助データがなく問い合わせの回数に制限がある場合は、浅い層で0.87〜0.92、最も深い層で0.13〜0.14 |
| Dongら（2025年7月22日、[arXiv 2507.16372](https://arxiv.org/abs/2507.16372)、要旨のみ） | Llama-3の中間層。4,112トークンの医療のプロンプト | F1 86.88で復元。4種の防御は完全には防げない |
| Fanら（2026年5月22日、[arXiv 2605.23158](https://arxiv.org/abs/2605.23158)、要旨のみ） | ノイズの注入とスパース化のもと | 高い忠実度での復元を報告（要旨に数値はない） |

- 【推測】深い層ほど復元しにくいという結果（Luoら、補助データなしの場合）もある。しかし、重みが公開されたモデルでは全層で復元できるという結果（Thomasら、Quら）があるので、「最初と最後の層を手元に置けば安全」とは主張できない。
- 【不明】稼働中のPetalsの網に対する実地の攻撃の報告と、最初の数層を手元に置いた場合の定量的な評価は、見つからなかった。

**暗号的な手法の費用**（PUMA、SIGMA、CKKS版は自己申告で【二次】。BERT-Baseの比較評価は【事実】。メモは後の2件をまとめて「自己申告／第三者」と表示しており、どちらがどちらに当たるかは、この文書での読みである）

| 手法 | 条件 | 費用 |
|---|---|---|
| 秘密計算：[PUMA](https://arxiv.org/abs/2307.12533)（2023年、自己申告） | 3者、半誠実。LLaMA-7B。128スレッド・RAM 1TBの機材3台、帯域20GB、往復遅延0.1ミリ秒 | 入力8トークンから1トークンの生成に約200秒、通信1.794GB |
| 秘密計算：[SIGMA](https://petsymposium.org/popets/2024/popets-2024-0107.pdf)（自己申告） | 半誠実の2者とディーラー。系列長128。A6000とRAM 1TBの機材2台、9.4Gbps、往復遅延0.05ミリ秒 | Llama2-7Bで23秒、13Bで38秒 |
| 準同型暗号：[CKKS版Llama-2-7B](https://arxiv.org/abs/2601.18511)（2026年1月26日） | RTX 4090×8。入力4,096トークンのうち末尾の128だけを暗号化 | 1トークンあたり33秒（ブロックの時間×32層の算出値。精度はシミュレーターで評価） |
| 比較評価：[BERT-Base](https://arxiv.org/abs/2604.00169)（2026年3月31日） | 系列長128。LAN 50GbpsからWAN 70Mbpsまで | 秘密計算で5.3〜301秒、準同型暗号は推定149秒 |

- 【二次】Cascadeは、暗号を使わずにトークンを分割して秘匿する方式だが、"generally requires a large number of non-colluding nodes for security" とし、最初の層の埋め込みはすぐに逆算でき、安全性は統計的である（自己申告、[arXiv 2507.05228](https://arxiv.org/abs/2507.05228)）。
- 【推測】暗号による秘匿推論は、7B級で1トークンに数十秒から数分かかり、高速なLANと大型の機材を前提にしている。家庭の回線と機材の網には当てはまらない。平文との比は、多くの論文が明示していない。

**現実的な緩和策とその限界**（すべて【推測】。メモの推論による）

| 緩和策 | 限界 |
|---|---|
| 許可制の群れ（身元と契約で縛った運営者だけが参加する） | 技術的な保証ではない。運営者は依然として入力を見られる |
| 機微な情報を入力しないという利用規約 | 利用者の行動に依存する |
| 利用者の側での匿名化（ノードに依頼者の身元を渡さない） | 入力の本文に含まれる個人情報は保護されない |
| 保護された実行環境 | 4c.1節の理由で、機材の所有者に対する防御にならない |

## 4c.4 完全性

- 【事実】Petalsのwikiは "A faulty or malicious server could give you incorrect outputs" と書いている。対策は、2台以上に送って比べるか、私設の群れを使うことである。自動の検証と評判の仕組みは将来の計画とされる。論文は、誓約金、入出力のハッシュの公表、"bounty hunter" を提案しているが、"still leaves a chance of receiving wrong outputs" とする（[wiki](https://github.com/bigscience-workshop/petals/wiki/Security,-privacy,-and-AI-safety)、[arXiv 2209.01188](https://arxiv.org/abs/2209.01188)）。
- 【事実】Hush-Up（2026年10月31日、検証の仕組みに対する第三者の評価、[arXiv 2611.01097](https://arxiv.org/abs/2611.01097)）は、活性を監視する方式への攻撃を示した。
  - 条件：悪意のあるワーカーは1台で、重みを知っている。ほかのワーカーは支配していない。入力部分の活性に、H100とA100の間の相対誤差の90パーセンタイル（0.38〜0.88%）以内の摂動を加える。評価したのは生成を打ち切らせる攻撃だけで、BF16が中心である。
  - 結果：Qwen3.8-27B、Gemma-4-31B-ITなど3モデルで、課題の成功率は平均2.96%に落ちた。92.31%は30トークン以内に生成が終わった。同じ大きさのランダムな摂動は無害だった。
  - 検出：TopLoc、Activation-DiFR、TAO、SENTINELは、12構成のうち10構成で、犯人の特定に1度も成功しなかった。著者は、実際の入力での再計算は誤った帰属を減らすが、発生源で許容誤差に収まる摂動の犯人は特定できない、と述べている。
- 【事実】残差ストリームへのベクトルの加算だけで、Llama 2 Chatの挙動は "significantly alters" とされる（Contrastive Activation Addition、要旨のみ、[arXiv 2312.06681](https://arxiv.org/abs/2312.06681)）。
- 【推測】この結果から、途中のノードが特定の主張や偏りへ誘導することは、技術的には可能だと考えられる。ただし、分割推論での実証は確認できていない。
- 【推測】許容幅を0にする（ビット一致を求める）なら、Hush-Up型の攻撃は検出できる。しかし4c.2節の制約を受ける。独立した経路での重複実行は、結託がなければ有効で、費用は複製の数に比例する。
- 【推測】この攻撃面は、層で分割して中間の状態を他人に渡す構成に固有である。モデル全体を1つのまとまりに載せる構成（[07](./07-architecture.md)）には、途中のノードが存在しない。残るのは、まとまりの運営者自身による出力の改竄と、モデルのすり替えである。
- 【不明】誘導型の攻撃、結託したノード、量子化したモデルでの評価。

## 4c.5 悪用と運営者の責任

AI Hordeの運用について、メモで確認できた範囲を示す。

- 【事実】網全体で強制しているのは、児童の性的虐待コンテンツ（CSAM）への対策だけである。"Horde-wide, we censor only one type of generation: CSAM"、"the horde does not censor text generations or images"（[FAQ](https://aihorde.net/faq)）。仕組みは2段である。(a) APIの受付時の非公開の正規表現。未成年の文脈と性的な文脈が同時に現れると、語を置き換えるか、拒否してIPを一時的に遮断する。(b) 各ワーカーの上での画像の判定で、"this cannot be disabled" とされる。成人向けの生成はワーカーが選んで受ける。各ワーカーは、自国の法律で問題になりうる語の一覧を任意に設定できる。
- 【事実】開発者は、正規表現が回避されて "cat&mouse game" になったため画像の判定を足したと書き、"No such filter can ever catch everything" と認めている。アニメ調の画像では誤検知がある（[開発者ブログ](https://dbzer0.com/blog/ai-powered-anti-csam-filter-for-stable-diffusion/)、2023年3月10日）。
- 【事実】規約（2023年1月7日、準拠法はルクセンブルク）は、未成年の性的な描写、ファシズムの賛美、ヘイトなどを禁じている。責任はワーカーに置く。"It is your own responsibility to ensure that your worker does not generate any images ... that are not allowed by your country's laws, and this service has no obligation to control the request as it passes through." 13歳未満は利用できない（[Terms](https://aihorde.net/api/v2/documents/terms?format=markdown)）。
- 【事実】フィルタによる拒否や、ワーカーからのCSAMの疑いの報告があると、アカウント、IP、プロンプトを記録し、人間のモデレーターが審査する。IPは30日で削除、365日で匿名化する（[Privacy](https://aihorde.net/api/v2/documents/privacy?format=markdown)）。ワーカーには、trusted（1週間以上の稼働）、suspicious、paused（悪意のあるワーカーに偽の仕事を渡す）、flaggedの段階がある。教育者の役割は "always have the NSFW filter enabled" である（[用語集](https://github.com/Haidra-Org/haidra-assets/blob/main/docs/definitions.md)）。
- 【不明】AI Hordeのワーカーや運営に対する逮捕、訴追、押収の文書化された事案は、2回の検索では見つからなかった。存在しないことの証明ではない。
- 【事実】類推の材料として、Tor中継の運営者についての法務FAQ（米国法）がある。訴追の例を "not aware" とする一方で、誤認による捜査と家宅捜索の例を挙げ、自宅での出口ノードの運用を "risky and not recommended" とする。保護の根拠とされる規定（Section 230、DMCA 512(a)）は、法廷で検証されていない（[Tor Project](https://community.torproject.org/relay/community-resources/eff-tor-legal-faq/)）。
- 【推測】推論のワーカーは、通信を中継するだけでなく、自分の機材で生成を実行し、生成物が機材の上に存在する。Tor中継より不利に評価される可能性がある。
- 【推測】テキストの生成には、AI Horde全体のフィルタがない。学校向けには、入出力のフィルタ、利用者の認証、記録の方針を、網の外側で用意する必要がある。13歳未満を不可とする規約は、小学校での利用と合わない。
- 【不明】日本、EU、米国の媒介者の責任に関する法制度が、有志の推論ノードにどう適用されるか。直接扱う判例や公的な分析は見つかっていない。日本法の論点は [15](./15-risks.md) で扱う。

## 4c.6 モデルのライセンス

2026年11月時点。ライセンスの本文を取得して確認したものは【事実】である。「表示のみ」は、Hugging Faceのライセンス表示だけを確認したもので、本文は取得していない。**制限あり**は、サービスとしての提供（Model as a Service）を制限する条項があることを示す。

| 系列（公開） | ライセンス | 重みの再配布と第三者による提供の可否 | 注意点 |
|---|---|---|---|
| gpt-oss-120b、20b（2025年8月） | Apache 2.0と利用方針 | 可。複製、派生物の作成、再許諾、配布を許す | 利用方針が付く。"you agree to comply with all applicable law" |
| Gemma 4（E2B〜31B、2026年4月） | Apache 2.0 | 可 | Gemmaの系列で初めてApache 2.0になった |
| DeepSeek V4-Pro、V4-Flash、V4.1-Flash（2026年4〜10月） | MIT | 可。"without restriction" | — |
| Phi-4の系列（2024年12月〜） | MIT | 可 | — |
| Qwen3.5、3.6、3.8-27B、Mistral Small 4、Mistral Large 3、SmolLM3-3B | Apache 2.0（表示のみ） | 表示どおりなら可 | 本文は未取得 |
| Llama 4（2025年4月） | Llama 4 Community Licenseと利用規定 | 条件つきで可。契約書の写しの提供と "Built with Llama" の表示が要る。利用規定が組み込まれる | 月間の利用者が7億を超えると別の許諾が要る。マルチモーダルの権利は、EUに住む個人とEUに主たる事業所を置く会社には与えられない（組み込んだ製品の利用者は除く）。違反すればMetaが終了でき、削除の義務が生じる |
| Gemma 1〜3nなど（規約は2026年4月改訂） | Gemma Terms of Use | 条件つきで可。APIやWeb経由の提供も「配布」に含まれ、利用制限を、強制できる条項として相手との契約に入れる義務がある | "Google reserves the right to restrict (remotely or otherwise) usage" |
| Mistral Medium 3.5（2026年3月） | 修正MIT | 収益による制限。会社（または雇用主）の全世界連結の月間収益が2,000万ドルを超えると、権利を行使できない | 収益の上限であり、提供形態の制限ではない |
| Mistral Large 4（2026年9月） | Mistral Ecosystem Open-Weight License | **制限あり**。MaaS事業を営む者（関連会社を含む）は、商用目的で使う前に、別の商用ライセンスを結ぶ必要がある | — |
| Qwen3.8-2.4T-A95B（2026年8月） | Qwen3.8-Max License | **制限あり**。MaaSなどの事業者は、関連会社を含む12か月の収益が5,000万ドルを超える場合、商用目的で使う前に別の許諾が要る | — |
| Qwen3.8-Flash-Next（2026年8月） | Qwen Community License 1.0 | **制限あり**。同上。ただし収益の閾値がない | 小規模な事業者にも及ぶ |
| Kimi K3.1-Pro（2026年11月） | 修正MIT型 | **制限あり**。MaaS事業者で12か月の収益が2,000万ドルを超える場合は、別の契約が要る | — |
| GLM-5.3（2026年8月） | 修正MIT型 | **制限あり**。MaaS事業者で12か月の収益が100億ドルを超える場合は "security review" が要る | GLM-5〜5.2はMIT（表示のみ） |

出典：[gpt-oss LICENSE](https://huggingface.co/openai/gpt-oss-120b/raw/main/LICENSE)、[同 USAGE_POLICY](https://huggingface.co/openai/gpt-oss-120b/raw/main/USAGE_POLICY)、[Gemma 4の発表](https://opensource.googleblog.com/2026/03/gemma-4-expanding-the-gemmaverse-with-apache-20.html)、[DeepSeek V4](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/raw/main/LICENSE)、[Phi-4](https://huggingface.co/microsoft/phi-4/raw/main/LICENSE)、[Llama 4 LICENSE](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/LICENSE)、[Llama 4 AUP](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama4/USE_POLICY.md)、[Gemma Terms](https://gemma.ai/resources/terms/)、[Mistral Medium 3.5](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B/raw/main/LICENSE)、[Mistral Large 4](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/raw/main/LICENSE)、[Qwen3.8 Max](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B/raw/main/LICENSE)、[Qwen3.8 Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/raw/main/LICENSE)、[Kimi K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/LICENSE)、[GLM-5.3](https://huggingface.co/zai-org/GLM-5.3/raw/main/LICENSE)。

- 【事実】MaaSの定義（Qwen。Mistral、Kimi、GLMもほぼ同文）は、"giving a third party access to language model inference or fine-tuning (e.g., via API or a hosted endpoint) in a manner that allows such third parties to exercise meaningful control over the inputs, parameters, or training data" である。"mere relaying of requests to models hosted by others" は除かれる。AI Hordeは "models whose licenses are incompatible with the AI-Horde's Software-as-a-Service model" を提供できないとしている（[用語集](https://github.com/Haidra-Org/haidra-assets/blob/main/docs/definitions.md)）。
- 【事実】Hugging Faceの上で、Llama 4（2025年4月）より新しいLlamaの重みは見当たらない（Hugging FaceのAPIで取得したメタデータによる）。
- 【推測】有志の網は、Gemmaの規約の「ホストされたサービス」や、各社のMaaSの定義に当たりうる。非営利の網が "business" や "commercial purpose" に当たるかの公的な解釈は見つからない。条文からは確定できない。
- 【推測】ライセンスは世代ごとに変わる。Gemmaは3から4で緩み、QwenとMistralの最上位は2026年に制限を足した。モデル単位、版単位の許可リストで運用する必要がある。
- 【推測】Llama 4を載せるなら、表示の義務、利用規定の伝播、利用者への危険性の開示（利用規定は "Fail to appropriately disclose to end users any known dangers of your AI system" を禁じる）を、網の規約に組み込む必要がある。

## 4c.7 「公共のAI」の提案と批判

対応する研究課題はRQ7である。

**提案**

| 主体 | 主張 | 実際に動いているもの |
|---|---|---|
| Bertelsmann Stiftung、Open Future（[白書](https://www.bertelsmann-stiftung.de/fileadmin/files/BSt/Bibliothek/Doi_Publikationen/Public_AI_2025_01.pdf)、2025年5月） | 【事実】"Public AI refers to AI systems developed with transparent governance, public accountability, open and equitable access to core components, such as data and models, and clearly defined public functions at their core." 公共性を6段階の勾配で示す | 【事実】自ら限界を書いている。"most initiatives requiring computing power will remain dependent on commercial providers, except in rare cases where public institutions maintain their own supercomputers" |
| Mozilla（[記事](https://blog.mozilla.org/mozilla/ai/public-ai-counterpoint/)＊、2024年9月） | 【事実】"public goods, public orientation, and public use"。"We need a whole parallel AI ecosystem that can run on non-commercial incentives." | 【事実】例はCommon Voiceやllamafileなどで、推論サービスではない |
| "AI public option"（[寄稿](https://www.schneier.com/?p=68636)＊、2024年3月） | 【事実】目的は "not to replace corporate AI but to serve as a counterbalance" | 【事実】実例の記載はない |
| Vanderbilt Policy Accelerator（[告知](https://law.vanderbilt.edu/vpa-releases-new-paper-on-the-global-rise-of-public-artificial-intelligence)＊、2025年5月） | 【事実】4類型に分け、日本を含む9法域を扱う。"Some approaches are more likely than others to entrench monopolies and reduce competition." | 【不明】本文は未読である |
| Collective Intelligence Project（[記事](https://cip.org/research/ai-roadmap)＊、2024年3月） | 【事実】該当ページに、公的な計算資源や公的なモデルの提案はない。活動は参加型のプロセスである | — |
| Public AI Network（[図書館の試行](https://publicai.network/libraries.html)＊） | 【事実】米国議会図書館などが、2つの州立図書館と、公共図書館向けの試行を行っている | 【事実】稼働は6館、"$1,000 per kiosk deployment per year"。成果の数値はない |

**批判**

- 【事実】Ada Lovelace Instituteは、"the risk of public investment primarily benefiting private interests"（価値の取り込み）を挙げ、"Simply providing hardware access, without addressing wider ecosystem constraints, is unlikely to achieve policy objectives" とする（[Policy briefing](https://www.adalovelaceinstitute.org/wp-content/uploads/2024/11/Policy-briefing-Mapping-global-approaches-to-public-compute.pdf)、2024年10月）。
- 【事実】「主権」という語について、"Invoked loosely, it justifies almost any purchase." との批判がある。同じ記事は、Apertusを主権ではなく研究と標準形成に分類している（[Tech Policy Press](https://techpolicy.press/what-sovereign-ai-budgets-actually-buy)＊、2026年8月）。
- 【事実】欧州のOpenEuroLLMはDigital Europe Programmeの助成によるが、サイトに推論サービスの記載はない（[openeurollm.eu](https://openeurollm.eu/)＊）。

**評価**

- 【推測】「公共のAI」の文献の主語は、国家と公的機関による投資である。個人が機材を持ち寄る分散型は、主流の構想に含まれていない。本プロジェクトがこの語を使うなら、文献の用法との違いを説明する必要がある。
- 【推測】誰でも使える推論として動いている例（4c.8節のPublic AI Inference Utility）でさえ、無償で続けるための財源が確立していない。公共性だけでは運営費は賄えない。

## 4c.8 稼働している公的、学術の推論サービス

| サービス（運営者） | 対象者 | モデル | 資金 | 規模 | 種別 |
|---|---|---|---|---|---|
| Chat AI（ドイツ、GWDG。[文書](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/index.html)＊、[DFN資料](https://www.dfn.de/wp-content/uploads/2024/10/BT81_Forum_Cloud_GWDG_Chat_AI.pdf)） | Academic Cloudのアカウントを持つ者 | 自前で動かすオープンウェイトのモデル（全利用者に無料）と、外部の商用モデル | KISSKIは "BMBF funded since 10/2022" | 2024年10月時点："12 Server with 4 H100 available in total"（メモは計48基と読んでいる）、"5 employees handle development, operation and support"、"Total over 160 different Unis"（30%はゲッティンゲン大学）。"70B LLMs require 4 NVIDIA H100 GPUs each" | 【事実】 |
| CSCSの推論（スイス。[ETH](https://ethz.ch/en/news-and-events/eth-news/news/2025/09/press-release-apertus-a-fully-open-transparent-multilingual-language-model.html)＊、[CSCS](https://www.cscs.ch/science/computer-science-hpc/2026/apertus-15-building-the-next-generation-of-open-ai-infrastructure)＊） | "all CSCS users and, by extension, the Swiss academic community" | Apertus（8Bと70B。1.5はApache 2.0） | ETH Board | Apertusについて、CSCSが "over 10 million GPU hours" を提供（推論サービスの規模を示す値かどうかは【不明】）。利用の数値はない | 【事実】 |
| EduGenAI（オランダ、SURF。[参加大学のFAQ](https://www.uu.nl/en/organisation/ai-policy/teachers/edugenai/faq)＊） | "Around 100 different educational institutions"。研究には使えない | 商用（Azure経由）と、SURFが動かすオープンソースのモデル | NPuls | 試行は2027年1月1日まで | 【二次】 |
| Public AI Inference Utility（非営利のプロジェクト。[utility](https://publicai.co/utility)＊、[about](https://publicai.co/about)＊、[記事](https://publicai.co/stories/amazon-intel)＊） | 誰でも | ApertusとSEA-LION v4 | "donated GPU time and advertising subsidies"。Mozillaなどの資金。自己報告で、3か月に約12.4万ドル分のクラウドのクレジット | 同時接続の目標は約2,500（自己報告）。利用実績は非公表 | 【事実】。クレジットの額と同時接続の目標は自己報告で【二次】 |
| NAIRR（米国、NSF。[2年の報告](https://www.nsf.gov/cise/updates/nairr-2-years-advancing-american-artificial-intelligence)＊、[運営センター](https://www.nsf.gov/cise/updates/nsf-establishes-operations-center-national-artificial)＊） | 研究者 | 資源の配分であり、対話や推論の一般提供ではない | 【不明】予算額は未確認 | "more than 600 research teams and 6,000 students"。試行は "supported over 800 research projects"。運営センターはSDSCが主導する | 【事実】 |
| TAIDE（台湾）、SEA-LION（シンガポール）（[TAIDE](https://taide.stpi.niar.org.tw/en)＊、[SEA-LION](https://raw.githubusercontent.com/aisingapore/sealion/main/README.md)＊） | — | モデルを配布する型 | TAIDEはNSTCが主導しNIARが実施。SEA-LIONは "supported by the National Research Foundation, Singapore" | 公式の推論サービスと採用数の記載はない | 【事実】 |

- 【事実】GWDGは "we guarantee that none of your chat histories or other user data is stored on our systems." としている。
- 【事実】需要が予算を超えたとき、先に止まったのは外部の商用モデルである。マールブルク大学は、想定外に多い利用と費用枠の超過を理由に外部の商用モデルを一時停止し、ローカルのオープンソースのモデルは "uneingeschränkt und kostenfrei"（無制限かつ無料）で続けた（[Uni Marburg](https://www.uni-marburg.de/de/hrz/aktuelles/nachrichten/2026/ki-dienste-voruebergehende-abschaltung-externer-modelle)＊、2026年10月15日）。GWDGも、需要の急増と費用の上昇を理由に外部のモデルを制限した（[KISSKI](https://kisski.gwdg.de/en/aktuelles/nachrichten/)＊）。
- 【推測】GWDGは、約5名とH100 48基の規模で、160を超える大学に提供していた（2024年）。これは、公共向けに分散型が必要だという主張への反証の材料である。一方、マールブルクとGWDGの事例は、予算を超えても自前で動かすオープンなモデルは残ることを示す。自前の計算資源の価値を裏づけるが、その資源が分散している必要までは示していない。
- 【不明】各サービスの2025〜2026年の利用者数と予算額。

## 4c.9 日本：国、自治体、学校、大学、図書館

**国**（出典は断りのない限り [デジタル庁の資料集](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/cef0122b-0598-47f8-8a48-dc2c57d407c1/3f5556e6/20261127_policies_genai_guideline_01.pdf)、2026年11月27日）

- 【事実】「源内」は、2026年5月から2027年3月まで、全府省庁の約18万人で大規模な実証を行っている。2027年度から「本格的利用（利用省庁が予算措置）」に移る。約50種類のAIアプリケーションを提供し、「機密性２情報まで入力可能」である。2026年10月時点で、職員は商用の5モデル（AWSの1モデルとAnthropicの4モデル）から選べる。国産の基盤モデル（5社）も試用中である。
- 【事実】国産モデルは、公募15件から7件を選び、2社の辞退を経て5社と契約した（tsuzumi 2、Sarashina3 mini、cotomi v3、Takane 32B、PLaMo）。2026年7月10日から、さくらのクラウドの上で試用している。有償の調達は2027年度の予定である（[デジタル庁](https://www.digital.go.jp/news/10d55c63-b3e1-42b9-9cc5-93a06943ae0e)＊）。
- 【事実】利用状況の第1回アンケート（回答6,439人）では、「満足」が71.7%、短縮は週平均で約1.83時間（推計）だった。一方、回答者の31.2%は「ほとんど、または全く利用していない」と答えた。理由には「使い方がわからない」「源内以外の他のAIサービスを常時利用している」がある（[デジタル庁](https://www.digital.go.jp/policies/genai/f9ed1b1c-b22f-4466-8e50-c1c9adf9f8eb)、2026年10月30日）。
- 【事実】源内のソースコードは、2026年4月に無償で公開された（商用も可）。ただし「クラウド利用料、AI利用料、システムの保守費用などが発生します」。大分市は、LGWANの上の「Oita GENAI」を2026年10月1日に導入した（中核市で初）。民間が「源内 for LGWAN」などを月額で提供している。国と地方の共通サービスは、2026年10月に参加自治体を公募した。

**自治体**（[総務省の調査](https://www.soumu.go.jp/main_content/001070295.pdf)、1,788団体、回答率100%、2025年10月31日時点。すべて【事実】）

| 項目 | 値 |
|---|---|
| 導入済み | 都道府県と指定都市は100%、その他の市区町村は45.6%（実証中、予定、検討中を含めると約88%） |
| 課題の上位 | 「AI生成物の正確性への懸念がある」「取り組むための人材がいない又は不足している」「要機密情報流出の懸念がある」 |
| 費用 | 導入コスト「0円」が705件、ランニングコスト「0円」が468件で、それぞれ最多 |
| 上位の製品 | QommonsAI、LoGoAIアシスタント、自治体AI zevo、exaBase生成AI for 自治体 |
| カスタマイズ | 390件（RAGが329件、ファインチューニングが19件） |
| 入力できる情報 | 「自治体機密性１に相当する情報」が654件で最多 |

- 【事実】障壁は情報の区分にある。自治体機密性3Bは「ISMAP登録サービスは利用可」である。機密性2以上は「画一的な約款等への同意のみで利用可能となるクラウドサービスでは…取り扱うことはできない」。LGWAN接続系からは、LGWAN-ASP経由、専用回線、庁内のオンプレミスなどで使う。国外のサーバーには「現地の政府等による検閲や接収を受ける可能性」がある（[総務省ガイドブック第4版](https://www.soumu.go.jp/main_content/001069305.pdf)、2025年12月）。
- 【二次】宮崎県は、データ流出のリスクを理由に、オンプレミスのローカルLLMとRAGの基盤を構築した（[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2606/11/news059.html)＊、2026年6月11日）。

**学校、大学、図書館**

- 【事実】文部科学省のガイドラインVer.2.0（2024年12月26日）は「一律に禁止・義務付けるなどの硬直的な運用は望ましくない」とする。パイロット校は、令和6年度の66校から、7年度の281校、8年度の149自治体・478校へ増えた。校務で生成AIを「全く活用していない」学校は、76.7%（令和5年度）、58.9%（6年度）、16.3%（7年度）と減った（図からの読み取り）。同じ資料は「取組は道半ば」とする（[文部科学省](https://www.mext.go.jp/content/20260430-kyoikushokuin-000049466_1-1.pdf)、2026年4月30日）。
- 【事実】東北大学は、Amazon Bedrockの上で学内向けのサービスを運用している。アカウントは約1,000名、利用料は月2,500ドルである（[NII資料](https://www.nii.ac.jp/event/upload/20250612-4_suzuki.pdf)、2025年6月）。京都大学は、全教職員の約13,000名がGeminiアプリを「追加費用無しで利用可能」で、「入力データを学習に利用しないことを確認」している（[NII資料](https://www.nii.ac.jp/event/upload/20250515-2_komura.pdf)、2025年5月）。
- 【事実】国立国会図書館は「AIの活用も視野に入れたサービスの在り方を追求します」とする（[基本計画](https://www.ndl.go.jp/file/aboutus/policy/serviceplan2026.pdf)、2026年4月）。現状は「生成AIを用いた業務やサービスの導入検討」の段階である（[カレントアウェアネス](https://current.ndl.go.jp/ca2094)＊、2025年12月）。国内の図書館の導入例の列挙はあるが、件数の統計はない（[文部科学省の検討会資料](https://www.mext.go.jp/content/20260205-mxt_jyohoka01-000048806_04.pdf)、2026年2月）。

**評価**

- 【推測】匿名の第三者のノードが推論する分散型は、機密性2以上、LGWAN、ISMAPの要件と衝突する。自治体の導入費用は0円が最多で、価格での訴求は効きにくい。
- 【推測】余地があるとすれば、機密性1に相当する公開情報の業務、未導入の小規模な市区町村（約54%）、契約の主体になれない個人や市民団体である。
- 【不明】NII、mdx、ABCIによる大学共同の推論サービス（存在を確認できなかった）。児童生徒の側の利用率。

## 4c.10 有志、コミュニティ運営の先例

**AI Horde**

- 【事実】規模（APIから直接取得、2026年11月30日13時40分UTC）。ワーカーは画像24、テキスト40。待ち行列は1,223件。テキストは日に233,044件、月に5,963,299件、累計313,702,206件。画像は日に187,946枚、月に4,116,549枚、累計194,828,819枚（[status](https://aihorde.net/api/v2/status/performance)、[text](https://aihorde.net/api/v2/stats/text/totals)、[img](https://aihorde.net/api/v2/stats/img/totals)）。
- 【事実】2023年7月には、画像のワーカーが "nearing 100 dreamers"、生成は "~300K images generated per day" だった（[開発者ブログ](https://dbzer0.com/blog/tag/aihorde/page/2)＊）。
- 【事実】クレジット（kudos）の規約。"The Kudos system used by this website is not a currency or meant to be one… It is meant as a method to efficiently prioritize requests." 譲渡は認めるが、運営は残高を修正する権利を留保する。"We do not allow exchanging Kudos for real world currency and reserve the right to remove all kudos from the users who are engaging in this practice." 暗号資産やNFTの用途も禁じる。稼働は "AS IS"、"AS AVAILABLE" で、責任の上限は100ユーロである（[Terms](https://aihorde.net/api/v2/documents/terms?format=markdown)）。
- 【事実】創設者は、換金を "thick red line" とし、"even up to disabling kudos transfers altogether" と表明している。有料のフロントエンドは、使った分の計算資源を還元すれば容認する（[開発者ブログ](https://dbzer0.com/blog/what-about-paid-services-on-top-of-the-ai-horde/)＊、2023年5月）。
- 【事実】運営母体のHaidraは、ルクセンブルクの非営利法人である。資金は寄付とNLnetの助成（2023年10月開始）で、有料枠は設けない方針である（[mission](https://aihorde.net/mission)＊）。2023年には "With my patreon funding significantly dwindling month-to-month, multiple of our backend developers dropping"、運営は "basically a full-time job for me" と書かれている（[開発者ブログ](https://dbzer0.com/blog/tag/aihorde/page/2)＊）。
- 【事実】プライバシー方針は "Your Prompts are sent to the various workers of this service" と明記する。匿名での利用もできる（[Privacy](https://aihorde.net/api/v2/documents/privacy?format=markdown)）。

**PetalsとKwaai**

- 【事実】Petalsの最終コミットは2024年8月25日である（[commits](https://github.com/bigscience-workshop/petals/commits/main)＊）。"Currently, nobody is contributing compute though."（2025年3月、[#483](https://github.com/bigscience-workshop/petals/issues/483)＊）、"Health website times out"（2025年5月、[#624](https://github.com/bigscience-workshop/petals/issues/624)＊）。"Is this project dead?"（2026年9月）にメンテナの回答はなく、利用者が稼働中のノードはないと報告している（2026年11月、[#633](https://github.com/bigscience-workshop/petals/issues/633)＊）。監視サイトは、2026年11月30日のメモ作成者のアクセスで、HTTP 503または接続のリセットだった。サイトの停止か経路の問題かは切り分けられていない。
- 【二次】上の利用者の報告と監視サイトの応答から、公開の群れは事実上止まっていると判断した。公式の終了の表明は確認できていない。【推測】停止の原因が見返りの欠如にあるかは、確認できていない。
- 【事実】Petalsの提供者への見返りは、監視サイトへの名前の掲載だけである（[README](https://github.com/bigscience-workshop/petals)＊）。技術の詳細は [04a](./04a-distributed-inference.md) にある。
- 【事実】Kwaaiは有志による非営利団体である。KwaaiNetは "under active development" で、版はv0.6.8（プレリリース）、GitHubのスターは28、"Petals/Hivemind-compatible" とされる（[GitHub](https://github.com/Kwaai-AI-Lab/KwaaiNet)＊）。【不明】ノードの数と、報酬の実装。

**支持する材料と反対の材料**（すべて【推測】。上の事実からの評価）

| | 内容 |
|---|---|
| 支持する材料 | AI Hordeは、月に約600万件のテキスト要求と約410万枚の画像を、無償で処理し続けている。換金を禁じたクレジット、非営利法人、助成金という組み合わせは、少なくとも数年は機能している（メモの整理では4年） |
| 反対の材料 | 供給は薄い。画像のワーカーは約100（2023年）から24（2026年）に減った。創設者個人への依存と、資金難の記録がある。稼働は保証されず、プロンプトは第三者のワーカーに渡る |
| 反対の材料 | Petalsは、金銭もクレジットも誘因として持たず、提供者がいなくなった（停止は【二次】の判断である。原因が誘因の欠如にあるかは確認できていない） |
| どちらとも言えない点 | 【不明】kudosの分布と滞留、登録ユーザーの数、現在の寄付額。H-602（クレジットの偏在）を先例で確かめる材料は、メモにはない |

## 4c.11 共有インフラのコモンズ統治

| 事例 | 仕組み | 規模 | 示唆 | 種別 |
|---|---|---|---|---|
| Guifi.net（共有の通信網。[博士論文](https://people.ac.upc.edu/rbaig/roger_baig_phd_thesis.pdf)、2019年） | "the Guifi.net model meets almost entirely the principles of long-enduring commons identified by Ostrom"。有償の専門事業者を組み込む | 2019年9月に "more than 50,000 working nodes"、"more than 30 small and medium-sized enterprises (SMEs)" | 専門事業者の組み込みが "drastically reducing the dependency on volunteering work" につながった。弱点は、事業者の "increasing reluctance of professionals to share data"。技術の愛好家が主導する網は "have remained marginal projects" | 【事実】古いデータ |
| Tor（匿名通信網。[報道](https://www.networkworld.com/article/4207439/tor-still-runs-on-altruism-but-cheap-hosting-is-pulling-it-off-course.html)＊、2026年8月） | "The building block that Tor is based on is altruism" | 中継は最大で約9,000 | "suddenly Hetzner is 20% of the Tor network"。"Today, the Tor network's biggest threat is centralization, not surveillance" | 【二次】講演の報道 |
| The Drivers Cooperative（配車の協同組合。[論文](https://policyreview.info/articles/analysis/drivers-cooperative-new-york-city)＊、2026年2月） | プラットフォーム協同組合 | 2022年までに9,000人超を募集したが、2024年夏の常勤は50人未満 | 調達は30万ドルと160万ドル。基盤の維持費は月に約5万ドルで、API料金の未払いでアプリが止まった。要因は、資本の制約、利害の分岐、時間の圧力 | 【事実】 |

- 【事実】Tor中継の運営者の動機についての研究は乏しい。"Very little research has been conducted so far focusing on Tor relay operators."（[発表要旨](https://nomadit.co.uk/conference/easst-4s2024/paper/86380)＊、2024年7月）
- 【推測】長く続いた例（Guifi.net）は、ライセンス、法人、費用の補償、制裁、紛争の解決を備え、有償の専門事業者を組み込んでいる。善意だけに頼る例（Tor）は続いているが、供給が少数の事業者に集中する。
- 【推測】持続の条件の候補は、明確な境界とライセンス、資源の台帳と監視、利用に比例した費用の負担、法人格、有償の事業者の組み込みである。Guifi.netのライセンスは、参加者が数十人の段階で作られた。規模が大きくなってからの合意形成は難しい。
- 【推測】Torの例（講演の報道による）は、有志の網でも供給が安価なホスティングに集まりうることを示唆する。「同じ運営者」という故障の単位（[02](./02-mission-principles.md)）と同じように、同じホスティング事業者への集中も、同時に止まりうる範囲として扱う必要がありうる。
- 【不明】FreifunkとNYC Meshの数値。デジタルコモンズについてのOstrom型の分析。

## 4c.12 「資源を出して利用権を得る」経済の病理

- 【事実】Kashら "Economics of BitTorrent Communities"（コミュニティDIMEの実測、109,891ユーザー、測定は2010〜2011年。[PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/P2PCommunities_Netecon11.pdf)）。
  - 共有比率の強制は "effectively introduces a currency" である。
  - 供給は余っている。"there is an excess supply of available upload bandwidth among active seeders that is not utilized except during free leech"。一時的な無料化の期間中は、ダウンロードが50〜75%増えた。
  - 新規の参加者は不利である。登録から0〜14日の利用者は、中央値で96時間後に参加し（古参は11.3時間）、負債を抱えやすい。
  - "if it is too easy to earn money, rational users feel 'rich' and decrease their willingness to work"。先行研究として "a majority of the uploading each day is contributed by ten percent of peers, possibly starving others" を引いている。
- 【事実】Meulpolderら（5つのコミュニティ、50万を超えるピア。[IPTPS 2010](https://usenix.org/event/iptps/tech/full_papers/Meulpolder.pdf)）。比率を強制する会員制のトラッカーは、速度が3〜5倍、提供者と受け手の比が10倍以上で、43%超が1日以上提供を続ける。"it is most of all important that there is a ratio enforcement mechanism in place; the precise rules matter less"。
- 【事実】Jiaら（2013年、要旨の要約。[TU Delft](https://repository.tudelft.nl/record/uuid:312ee2fd-733e-492d-bfab-02562f18d07b)＊）。クレジットの不足（"crunch"）と過剰（"crash"）の両方が、系を停滞させうる。適応的なクレジットを提案している。供給の過剰は後発の参加者に不公平である。
- 【事実】AI Hordeの対処。kudosを通貨でなく優先度とし、運営が残高を修正できる（4c.10節）。画像1枚ごとにkudosを消却する "horde tax" がある（[開発者ブログ](https://dbzer0.com/blog/tag/kudos/)＊、2023年1月）。
- 【二次】タイムバンクについては、ドイツの8年間の縦断研究が、中核と周辺に分かれる構造による "creeping decline" を報告しているとされる（本文は未読）。【不明】「約70%が3年以内に消滅」という数字は孫引きで、確認できていない。相互信用の仕組み（Sardex）の効果も、検索の要約でしか見ていない。

**評価**

- 【推測】実証されている病理は、「貯め込み」よりも、稼ぐ機会の不足（供給の過剰、少数の提供者への集中）と、新規の参加者の負債である。対策として報告されているのは、一時的な無料化、負債の枠、適応的な発行の調整である。推論は、帯域の共有より提供の費用が高く、供給が少数の者に偏りやすい。稼げない層と新規の参加者の負債は、より強く出る可能性がある。
- 【推測】比率の強制がある網のほうが供給が多いという結果は、何らかの記録と強制に意味があることを支持する。一方、これらは帯域の共有についての古い測定であり、推論にそのまま当てはまるとは言えない。EXP-08b-3とH-602で、機会の不足と負債を測定の対象に含める（[08](./08-reward-roadmap.md)）。

## 4c.13 需要側の証拠

**自前運用の動機と、教育向けの無償提供**

- 【事実】企業200社の調査（2026年9月、北米中心、本番で利用している83社）。オープンウェイトのモデルの本番運用は42%（7月は31%）。運用の場所は、自社管理のクラウドが46%、オンプレミスが42%。障壁は、セキュリティと法令順守の審査（試行中の62%）、自前運用の費用（50%）、技能の不足（非利用者の52%）である。別の系列の511社で、戦略の中核とするのは14%である（[Futurum](https://futurumgroup.com/insights/enterprises-embrace-open-weights-but-infrastructure-sellers-profit-most/)＊）。
- 【事実】開発者950人超の調査（推進する側の資料）。"79% of developers use open models, yet only 51% have deployed them in production, versus 63% for closed models"。"Open models now power roughly a third of real-world AI usage, but capture only 4% of the revenue"。理由は費用とプライバシーである（[Mozilla](https://blog.mozilla.org/en/mozilla/mozilla-state-of-open-source-ai-report/)＊、2026年7月）。
- 【推測】自前運用の動機は費用とデータの統制で、これは自分の組織の中で動かせば満たされる。他人のノードに推論を委ねる分散型は、この動機に応えない。
- 【事実】教育向けには無償の商用サービスがある。"Gemini for Education is also included in all Google Workspace for Education editions free of charge"、"Your data is not human-reviewed or used to train AI models"。18歳未満向けの別の体験がある（[Google](https://edu.google.com/ai/gemini-for-education/)）。ChatGPT Eduは "An accessible option for universities" とするが、価格は非公開である（[OpenAI](https://chatgpt.com/business/education/)）。Copilot Chatは "included with eligible Microsoft 365 licenses" である（[Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)）。【不明】Copilotの教育向けの条件。
- 【推測】他人のノードに委ねる分散型は、データの統制の点で、商用の教育向けの契約（学習に使わないと明示）より弱い。価格でも無償の提供には勝てない。

**モデルの廃止と再現性、検閲への耐性**

- 【事実】OpenAIの廃止の予告は "Generally available models: At least 6 months"、プレビュー版は "such as 2 weeks" である。`gpt-5-2025-08-07` は2026年12月11日に停止する（予告は2026年6月11日）。`gpt-4`、`gpt-4-turbo`、`gpt-3.5-turbo`、`o1`、`o3-mini` は2026年10月23日に停止した。`code-davinci-002` は、2023年3月20日の予告で3月23日に停止した（[OpenAI Deprecations](https://developers.openai.com/api/docs/deprecations)）。
- 【事実】"Current practices of commercial model deprecation, however, often remove all access to outdated models"。text-davinci-003の停止（2024年1月4日）のあとは、結果の再検証ができない（[Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC11599761/)＊、2024年11月）。"current closed models are generally ill-suited for scientific purposes, with some notable exceptions"（[arXiv 2603.26539](https://arxiv.org/abs/2603.26539)、2026年3月）。
- 【推測】再現性の問題は、オープンウェイトのモデルを保存すれば解決する。分散網が価値を持つのは、旧版のモデルの**提供の継続**を約束できる場合に限られる。
- 【不明】検閲への耐性について、需要を測った調査は見つからなかった。制限を外したモデルの増加を示す数値は、検索の要約でしか確認していない。AI Horde自身も、規約で禁止用途を定めている（4c.5節）。

**災害**

- 【二次】三井不動産と日立が、小型のモデルによる「オフライン型災害対策支援システム」を開発し、検証している（約200棟、[Impress Cloud Watch](https://cloud.watch.impress.co.jp/docs/news/2101930.html)＊、2026年4月）。
- 【事実】源内の熊本地震向けの緊急提供（2026年7月29日〜9月30日）は、登録が325アカウント・148機関、実行が1,305回だった。クラウド型である（[デジタル庁](https://www.digital.go.jp/news/8ee2e00d-6a81-452a-9191-7796fba0ae77)＊）。【不明】自治体による、オフラインのLLMの避難所での実証は見つからなかった。
- 【推測】通信を前提にする分散網は、通信が途絶えると機能しない。災害時の需要を満たすのは、手元で動くローカルのモデルである。

**商用サービスの稼働率**

- 【事実】OpenAIの公表値（2026年9〜11月）は、APIが99.97%、ChatGPTが99.33%、Codexが99.94%である（[status.openai.com](https://status.openai.com/)＊）。
- 【事実】Claudeでは、2026年11月に "Elevated errors for multiple models" が24分（11月25日）、約1時間13分（11月16日）など、15〜75分級の障害が複数あった。稼働率の数値は取得できなかった（[status.claude.com](https://status.claude.com/)＊）。
- 【二次】米国の利用者の申告の集計（471日、372万件）では、大規模な障害のあった日が、2025年第1四半期の6日から、2026年第1四半期の51日に増えた。"These patterns are making AI a deeper single point of failure than cloud alone"。利用者の申告であり、稼働率ではない（[Broadband Breakfast](https://broadbandbreakfast.com/ookla-ai-outages-are-becoming-a-business-reliability-problem.md)＊、2026年6月）。
- 【推測】99.33%は91日で約14.6時間、99.97%は約40分の停止に当たる（メモ作成者の計算）。複数の商用APIを切り替えれば大半は避けられる。「単一障害点がない」というだけでは優位にならない。現存する有志の網の可用性は、これより低い。AI Hordeは稼働を保証せず、Petalsの監視サイトには届かない。

## 4c.14 本プロジェクトへの示唆

この節はすべて【提案】である。根拠は上の各節にある。

**信頼の前提として、利用者に誠実に言えることと言えないこと**

設計原則「誠実な説明」（[02](./02-mission-principles.md)）に対応する。「言えること」は、そのとおりに設計し、運用した場合に限る。

| 論点 | 言えること | 言えないこと | 根拠 |
|---|---|---|---|
| 入力が誰に見えるか | 処理を担当するノードの運営者は、入力と出力を見られる。ノードには依頼者の身元（ID、IPアドレス）を渡さない | 「運営者は入力を見られない」「分割しているので安全」「暗号で保護されている」 | 4c.3 |
| 結果の正しさ | 一部の結果を別のノードで再実行して照合している。不正は、ある確率で見つかる | 「暗号学的に検証済み」「改竄は必ず検出される」「改竄したノードを特定できる」 | 4c.1、4c.4 |
| 保護された実行環境 | 使わない。使う場合も、補助的な手段としてだけ説明する | 「TEEで保護されているので、機材の持ち主にも見えない」 | 4c.1 |
| モデル | どのモデルのどの版を、どのライセンスで提供しているか | 「どのオープンなモデルでも提供できる」 | 4c.6 |
| 可用性 | 稼働は保証しない。測定した稼働率を公表する | 「単一障害点がないので、商用サービスより止まりにくい」 | 4c.13 |
| 悪用への対処 | 何をフィルタし、何を記録し、誰が審査するか | 「不適切な生成は起きない」 | 4c.5 |

**検証とモデルの選択（RQ9）**

1. 検証の主力は、抜き取りの再実行と、身元の分かる参加者の評判に置く。ゼロ知識証明と保護された実行環境は、現段階では採用しない。前者は費用、後者は機材の所有者が攻撃者になりうることが理由である。
2. 照合の単位を、モデル全体を載せたまとまりの出力にする（[07](./07-architecture.md)）。中間の活性を他人に渡す構成は、4c.3節と4c.4節の攻撃面を自ら作る。
3. H-902（EXP-03）の結果は、「同じ参照実装による整数の小さいモデル」の範囲で解釈する。実用規模の照合に使えるかは、別の問いとして残す。
4. H-901は、メモの範囲では先例が見当たらない問いとして扱う。メモにある方式は、没収か、誠実な検証者の存在を前提にしている。EXP-08b-4で、身元の作り直しが無料の場合を必ず含める。
5. 既定の提供対象は、Apache 2.0とMITのモデルに絞る。モデル単位、版単位の許可リストで管理し、MaaSの条項を持つモデルは、解釈が確定するまで載せない。EXP-01のモデル系列の選定にも、同じ基準を使う。

**公共向けの位置づけ（RQ7）**

6. 匿名の有志の網を、学校、図書館、行政に向けて提案しない。機密性2以上の情報の要件、13歳未満の利用、責任の所在のいずれとも合わない。メモの証拠は、P-701の前半（障壁は性能より、データの取り扱いと責任の所在である）と部分的に整合する。機密性の区分と責任の所在が障壁になることは確認できる。ただし、自治体の調査で課題の最上位は正確性への懸念と人材の不足であり（4c.9節）、「性能より」とまでは言えない。後半（連合なら適合しうる）を支持する証拠は、まだない。聞き取りで確かめる（[09](./09-business-roadmap.md)）。P-701の判定は、機関との試行（09の段階B5）の前に行い、90日の範囲には入らない（[06](./06-research-questions.md)）。
7. 公的な集中運営（GWDG、源内）という、より単純な代替があることを、対外的な説明でも隠さない。公共向けに分散型を選ぶ理由が聞き取りで見つからない場合の扱いは、[16](./16-kill-pivot-criteria.md) の基準で判断する。
8. P-702の4つの価値のうち、メモの証拠が弱めるものを先に記録しておく。

| P-702の価値 | メモの証拠 | 現時点の見通し |
|---|---|---|
| (a) 同じモデルを使い続けられる | 商用モデルの廃止と再現性の問題は実在する。ただし、重みの保存で大半は解決する | 旧版の提供の継続を約束できる場合に限って、価値がある |
| (b) データが地域や組織の中にとどまる | 自前運用の主な動機である。ただし、自分の組織の中で動かせば満たされる | 匿名の網では成り立たない。身元の分かる機関どうしの連合なら成り立ちうるが、それを支持する証拠はメモにない |
| (c) 災害時に動き続ける | 通信が前提の網は、通信の途絶で止まる。実例はローカル型とクラウド型である | 弱い。手元で動くモデルのほうが適する |
| (d) 参加を通じた理解の広がり | メモに証拠がない | 【不明】 |

**運営と報酬**

9. クレジットは、AI Hordeの先例に従い、通貨ではなく優先度として定義し、換金を規約で禁じる案を第一の候補にする（[08](./08-reward-roadmap.md)）。この案は機能した実例があるが、供給が薄いという実例でもある。AI Hordeはアカウントの間の移転を認めている（4c.10節）ので、08の段階ではL3（寄付だけができるクレジット）に最も近い先行例として扱う（移転の範囲はL3より広い）。移転もできないクレジット（L1）の先行例にはならない。
10. 稼ぐ機会の不足と、新規の参加者の負債を、報酬設計の評価項目に入れる（EXP-08b-3）。
11. 運営の持続については、法人格、費用の負担の規則、有償の担い手の組み込みを、早い段階の論点として扱う（[17](./17-founder-decisions.md)）。Guifi.netとAI Hordeの記録は、善意と個人の労力だけでは続きにくいことを示唆している。

**留保**

- ここに挙げた不利な証拠の多くは、匿名の公開の網についてのものである。自分の機材だけの閉じた実験（現段階）には直接は当てはまらない。当てはまるのは、公開の網へ進むかどうかを判断する時点である。
- 有利な証拠（AI Hordeの存続、比率の強制の効果、自前の資源が予算超過時に残ること）も、分散型でなければ得られない利得を直接は示していない。持ち寄りの利得はRQ8で別に確かめる。

## 4c.15 確認できなかったこと

メモが未確認とする事項のうち、この文書の判断に関わるものを挙げる。全体は各メモの末尾にある。

- **検証方式**：ゼロ知識証明の数値の独立の再現。DeepProveの論文本文の機材条件とモデルの規模。zkGPTの系列長、zkPyTorchの機材。opML、Proof of Sampling、TOPLOCが実運用で不正を検出した実績。Truebitの詳細（要旨のみ）。IntelのDDRopについての告知。保護された実行環境へのほかの攻撃（未調査）。TOPLOC、Yuanら、Cankaya、DiFR、Quらの学会での採択（検索結果でしか見ていないので、本文には書いていない）。
- **ビット一致**：ベンダーや機種をまたいだLLMのビット一致の実証。TFLite-Microの参照カーネル、CMSIS-NN、決定的なVMでのビット一致の一次資料。RepOpsのCPUとGPUの間の実演（脚注での言及のみ）。整数の参照実装で実用規模のモデルを動かす費用。
- **プライバシーと完全性**：稼働中のPetalsの網に対する実地の攻撃。最初の数層を手元に置いた場合の定量的な評価。秘匿推論の平文との比。入力の復元に対する情報理論的な防御（検索結果のみ）。特定の回答へ誘導する攻撃の、分割推論での評価。結託したノード、量子化したモデルでの評価。
- **悪用と責任**：有志の推論ノードの運営者の責任を直接扱う判例や公的な分析。EU、日本、米国の関連法令の一次資料（このメモでは開いていない）。AI Hordeのテキストのワーカーの運用の実態。
- **ライセンス**：MaaSの条項が、無償で非営利の有志の網に及ぶか。Llama 3.xの系列の本文。Gemmaの禁止用途の方針の内容。Qwen3.5、3.6、Mistral Small 4、Large 3、SmolLM3のライセンス本文（表示のみ）。NVIDIA NemotronとIBM Graniteの条件。
- **公共のAIと公的な推論サービス**：AI Nowなどによる直接の批判。Bertelsmannの白書の6段階の全文。Vanderbiltの報告書の本文。GWDGの2025〜2026年の利用者数と予算。SURF自身の資料。スイスの取り組みの予算額。TAIDEの採用数とライセンス。SEA-LIONの公式のAPI。
- **日本**：NII、mdx、ABCIによる大学共同の推論サービス。児童生徒の利用率。LGWAN環境での利用の割合。ISMAPに登録された生成AIサービス。前年の市区町村の導入率（検索の要約の間で28.8%と30%が併存する）。教育向けの商用サービスの価格と年齢の条件。
- **有志の網**：AI Hordeの登録者数、kudosの分布と滞留、寄付額、助成額。Petalsの公式の終了の表明と、稼働ノードの推移。Kwaaiのノード数と資金。
- **コモンズとクレジットの経済**：Tor中継の運営者の動機の研究結果とTorの公式の統計。Guifi.netの現在の値（2019年のみ）。Freifunk、NYC Mesh。ボランティア計算の動機の研究。タイムバンクの衰退と「約70%が消滅」の出所。貯め込みの有無。相互信用の仕組みの査読研究。Kashらの論文の掲載会議（メモではファイル名からの推定）。
- **需要と商用の信頼性**：検閲への耐性に対する需要の調査。日本の個人や組織が非商用のAIを選ぶ理由の調査。避難所でのローカルLLMの実証。障害の集計の原典。Claudeの稼働率の数値（二次情報のみ）。
- **手続き上の制約**：メモの作成中に検索と取得の枠が尽きた。「＊」の項目は要約ツール経由で、原文の逐語を確認していない。
