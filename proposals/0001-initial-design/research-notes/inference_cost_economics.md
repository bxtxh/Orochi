# LLM推論のコスト経済性:市場価格・スループット・電力(2026-11-30時点)

**凡例** 【一次】=一次資料を開いて確認/【二次】=二次資料を開いて確認/【未確認】=検索結果の要約のみ・未開封/【推計】=本ノート作成者の導出値(出典の数値ではない)。**確認日は特記なき限り2026-11-30**。価格はUSD/100万トークン、「入力/出力」の順。為替は1 USD=159.54円(2026-11-30 00:02 UTC更新)【一次】[open.er-api.com](https://open.er-api.com/v6/latest/USD)。

## 1. API価格と消費者向けプラン

### Takeaway
オープンウェイトの低価格帯の出力価格は8B級$0.04〜0.08、24〜32B級$0.08〜0.40、65B以上$0.25〜0.79(qwen3.8-27bやmuse-spark-openのように$2〜4超の例もある)。商用小型モデルは出力$0.40〜0.50、最上位は$40で、同じ「100万トークン」でも3桁の幅がある。

### Cited Findings
商用API(standard tier)【一次】

| 提供元 | 上位モデル | 小型モデル |
|---|---|---|
| [OpenAI](https://developers.openai.com/api/docs/pricing) | gpt-6.2-astra 8.00/40.00、gpt-6.2-sol 2.00/10.00(272K以下の入力) | gpt-6-luna 0.10/0.50、gpt-5-nano 0.05/0.40 |
| [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) | Claude Fable 5.2 8/40、Opus 5.5 4/20、Sonnet 5.5 2/10 | Haiku 5.5 0.10/0.50(プロンプト10万トークン以下。超は0.50/2.50) |
| [Google](https://aistudio.google.com/docs/pricing) | Gemini 4 Neon 3.00/15.00、Gemini 4 Carbon 2.00/10.00(2026-12-01から4.00/20.00) | Gemini 3.5 Flash-Lite 0.30/2.50、Gemini 2.5 Flash-Lite 0.10/0.40。Gemma 4は無料枠のみ |

オープンウェイトの提供価格【一次】(出典:[DeepInfra](https://deepinfra.com/pricing)、[OpenRouter models API](https://openrouter.ai/api/v1/models)、[Together](https://www.together.ai/pricing)、[Fireworks docs](https://docs.fireworks.ai/serverless/pricing)、[Groq](https://console.groq.com/docs/models))。OpenRouterはAPIのモデル単位表示価格で、プロバイダ別最安とは限らない。

| 規模 | モデル@提供元 入力/出力 |
|---|---|
| 小(〜9B) | Llama-3.1-8B-Instruct-Turbo@DeepInfra 0.02/0.04;llama-3.1-8b-instruct@OpenRouter 0.05/0.08;gemma-3-4b-it@OpenRouter 0.04/0.05、@DeepInfra 0.05/0.10;llama-3.2-3b-instruct@OpenRouter 0.05/0.33;Qwen3.5-9B@DeepInfra 0.10/0.15、@OpenRouter 0.082/0.121、@Together 0.17/0.25;lfm-3-1.7b@OpenRouter 0.08/0.20(:free版あり);Fireworksのサイズ別料金(入出力同額)4B未満0.10、4〜16B 0.20 |
| 中(24〜32B) | Mistral-Small-24B-Instruct-2501@DeepInfra 0.05/0.08;gemma-3-27b-it@DeepInfra 0.08/0.16;Qwen3-32B@DeepInfra 0.08/0.28;gemma-4-26b-a4b-it@OpenRouter 0.09/0.30(:freeあり);gemma-4-31b-it@OpenRouter 0.20/0.40;Nemotron 3.5 Lightning 30B-A3B@Fireworks 0.05/0.20;qwen3.8-27b@OpenRouter 0.06/1.96、@Groq 0.80/4.00(450 T/s、preview);Fireworks 16B超 0.90 |
| 大(65B〜) | Llama-3.3-70B-Instruct-Turbo@DeepInfra 0.10/0.32、llama-3.3-70b-instruct@OpenRouter 0.59/0.79;Qwen2.5-72B@DeepInfra 0.36/0.40;gpt-oss-120b@OpenRouter 0.05/0.25、@Groq・Together・Fireworks 0.15/0.60(Groq 500 T/s);nemotron-3-super-120b-a12b@OpenRouter 0.075/0.40;ripple-65b-preview@OpenRouter 0.10/0.30;muse-spark-open(816B-A42B)@OpenRouter・Together・Fireworks 1.25/4.25 |

- Groqは`llama-3.1-8b-instant`(560 T/s)と`llama-3.3-70b-versatile`(280 T/s)の価格が「ContactSales」表示【一次】[Groq](https://console.groq.com/docs/models)。
- 消費者プラン【一次】:Claude Free $0(5時間・週次の「Limited usage」)、Pro $20/月(年払い$200)、Max $100(Pro比5倍)、Ultra $200(週次でPro比10倍)[claude.com](https://claude.com/pricing)。Gemini 無料、AI Plus $4.99(無料比2倍)、AI Pro $19.99(4倍)、AI Ultra $99.99/$199.99(Pro比5倍/20倍)。上限は計算量ベースで5時間ごと更新、回数の数値は非公表 [gemini.google](https://gemini.google/subscriptions/)。
- ChatGPT【一次】:Plus「$20/month」[help](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)、Pro 100/200/500=$100/$200/$500 [help](https://help.openai.com/en/articles/9793128-what-is-chatgpt-pro)。Freeは「Unlimited text chats」(濫用防止の制限つき、GPT Instantのコンテキスト27K)、画像・アップロード等は別上限で数値非公表 [pricing](https://chatgpt.com/pricing)、[FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq)。Goは2026-01-16発表時$8、無料・Goは広告テスト対象 [OpenAI](https://openai.com/index/introducing-chatgpt-go)。

### Inferences
- 【推計】8B級オープンモデルの出力価格($0.04〜0.08)は商用小型モデル($0.40〜0.50)の約1/5〜1/12。能力の同等性は未検証。

### Gaps
- ChatGPT Goの現行価格(料金ページは金額が取得できず)、GroqのLlama価格、Qwen3.5-4B/2B・Gemma 4 E2B/E4Bの従量提供価格(OpenRouterに掲載なし)。

## 2. 同一能力あたり価格の低下率

### Takeaway
推計は年5〜10倍(学術)、年約10倍(a16z)、年約13倍・直近SOTAは年75倍(Epoch 2026)と幅がある。最上位モデルの価格は下がっていない。

### Cited Findings
- 【一次】a16z(Guido Appenzeller、2024-11-12):同等性能のコストは「decreasing by 10x every year」。MMLU 42以上は$60(GPT-3、2021)→$0.06(Llama 3.2 3B)で3年1,000倍。MMLU 83は2023年3月以降約62倍。— [a16z](https://a16z.com/llmflation-llm-inference-cost/)
- 【一次】Epoch AI(2025-03-12):到達水準により年9〜900倍、GPT-4級の博士レベル科学問題は年40倍。— [Epoch](https://epoch.ai/data-insights/llm-inference-price-trends)
- 【一次】Epoch AI「The plunging price of thought」(2026-09-22、09-23更新):2023年以降、四半期あたり約47%低下(年約13倍)。SOTA到達直後は四半期66%(年75倍)、2年後は32%(年4.7倍)。GPQA Diamond 75%は$0.30/問(2025年1月)→約18か月後$0.0004(725倍)。— [Epoch](https://epoch.ai/publications/the-plunging-price-of-thought)
- 【一次】Gundlachら(arXiv:2511.23455、v2 2026-03-23):一定のベンチマーク性能の価格は年5〜10倍低下、アルゴリズム効率は年約3倍。一方フロンティアモデルの実行コストは年3〜18倍上昇。— [arXiv](https://arxiv.org/abs/2511.23455)
- 【一次】Du(arXiv:2603.28576、2026-03-30):2020〜2026年に約600倍低下。価格半減期は低価格帯1.10年、中価格帯1.55年、旗艦モデルは傾向なし(R²=0.031)。— [arXiv](https://arxiv.org/abs/2603.28576)
- 【二次】Fortune(2026-09-09):Rampの実効単価は3月の$1.15から$0.68へ約41%低下。OpenAIはGPT-5.6 Lunaを80%値下げ。— [Fortune](https://fortune.com/2026/09/09/ai-compute-tokens-cheaper-boom/)

### Inferences
- 【推計】年5〜13倍の低下が続くなら、今日の電気代ベースの優位は1年以内に消える水準の差しかない(§10)。

### Gaps
- Axios(2026-10-22)は403で未開封。Silicon Data指数・YipitDataの数値は【未確認】。

## 3. GPUレンタル価格(1GPU・1時間、オンデマンド)

### Takeaway
H100は$1.9〜8.0(提供元で約4倍の開き)、B200は$4.9〜14.2。RTX 4090は$0.34〜0.89、RTX 5090は$0.50〜1.39。

### Cited Findings
| 提供元【一次】 | H100 | H200 | B200 | RTX 4090 / 5090 |
|---|---|---|---|---|
| [AWS Capacity Blocks](https://aws.amazon.com/ec2/capacityblocks/pricing/) | 5.970 | 6.866(p5e)/7.895(p5en) | 14.208 | — |
| [CoreWeave](https://www.coreweave.com/pricing)(インスタンス価格÷GPU数) | 6.155 | 6.305 | 8.60 | — |
| [Lambda](https://lambda.com/pricing) | 4.59〜4.89(PCIe 3.79) | 掲載なし | 7.69〜7.99 | — |
| [RunPod](https://www.runpod.io/pricing) Secure/Community | SXM 4.39/2.69、PCIe 2.89/1.99 | 5.29/3.59 | 8.99/5.98 | 0.89/0.34、1.39/0.69 |
| [Together](https://www.together.ai/pricing) 専有 | 5.49 | 5.99 | 9.29 | — |
| [Fireworks](https://fireworks.ai/pricing) | 8.00 | 8.00 | 13.00 | — |
| [DeepInfra](https://deepinfra.com/pricing) 専有 | 2.90 | 3.49 | 4.89 | — |
| [Akash](https://akash.network/pricing/gpus/)(平均、ページ更新日2026-11-30) | 2.78 | 価格なし | 要申請 | 0.34 / 0.58(RTX 3090 0.16) |

- 【一次】Vast.ai公開API(2026-11-30 13:40 UTC、verified・rentable・1GPUの出品):RTX 4090 n=43、最安$0.374/中央値$0.610(割込み可の最低入札中央値$0.467)。RTX 5090 n=51、$0.495/$0.736。RTX 3090 n=30、$0.151/$0.243。H100 SXM n=3、$1.92〜4.21。H200 n=3、$3.69〜5.07。B200 n=4、$7.50〜11.89。— [Vast API](https://console.vast.ai/api/v0/bundles/)
- 【一次】AWS同ページの2025-03-20料金例はp5.48xlarge $31.464/時、現行は$47.757/時。— [AWS](https://aws.amazon.com/ec2/capacityblocks/pricing/)

### Inferences
- 【推計】AWSのH100予約単価は2025年3月の例から約52%上昇(47.757÷31.464)。トークン単価が下がる一方でGPU時間単価は下がっていない。

### Gaps
- GCP・Azureと、AWSの通常オンデマンド価格は未確認。Vast.aiのWeb価格ページは数値が取得できずAPIで代替。

## 4. スループット:バッチ処理のデータセンター対単一ストリームの民生機

### Takeaway
H100 1枚は8B級を同時250接続で約5,800〜11,500 tok/s処理する。M4 Mac miniの単一ストリーム(17〜21 tok/s)の約280〜680倍である。

### Cited Findings
- 【一次】Red Hat(2025-10-31、MLPerf Inference v5.1):vLLM 0.10.0、Llama-3.1-8B FP8、H100 1枚で5,777.08 tok/s(Offline)/5,103.99(Server)。L40Sは1,642.22/1,207.14。データは平均入力778・出力73トークン。— [Red Hat](https://www.redhat.com/en/blog/efficient-and-reproducible-llm-inference-red-hat-mlperf-inference-v51-results)
- 【一次】NVIDIA NIM 1.8.0(入力1000/出力1000トークン、日付記載なし):Llama 3.1 8B fp8・H100 1枚は同時1で220.1 tok/s、同時250で11,527.61 tok/s(bf16は152.84→7,435.16)。Llama 3.3 70B fp8・H100 2枚は53.37→4,167.39、4枚は71.26→6,918.63。— [NVIDIA](https://docs.nvidia.com/nim/benchmarking/llm/1.0.0/performance.html)
- 【一次】Microsoft(2025-08-26):ND-H100-v5(H100 8枚)、vLLM、Llama 3.1 8B、チャット負荷で生成約17,600 tok/s(同時接続数は非記載)。— [Microsoft](https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/-/4448355)
- 【一次】RTX 4090搭載PC(Ollama):llama3.2:3b 334.67 tok/s・ピーク261.9W、deepseek-r1:14b 92.49 tok/s・464.2W。— [geerlingguy/ai-benchmarks](https://github.com/geerlingguy/ai-benchmarks)
- 【一次・ベンダーブログ】M5 Max Mac Studio 64GB(2026年11月、Qwen3.8 27B 4bit、TensorFold+DFlash2):1ストリーム129 tok/s、8ストリーム合計353(同一プロンプト)/256(混在)。— [Petronella](https://petronellatech.com/ai/llm-benchmarks/hardware/mac-studio-llm-benchmarks/)

### Inferences
- 【推計】H100のバッチ化による総スループット増は約52倍(220.1→11,527.61)。上記Macの8ストリームは2.0〜2.7倍にとどまる。
- 【推計】H100 1枚が8B級を100%稼働で処理した場合、$2.69〜8.00/時で100万トークンあたり$0.065〜0.19(NIM値)、$0.13〜0.38(MLPerf値)。

### Gaps
- 2026年後半のvLLM実測は見つからず、上記は2025年の数値。NIMの「Throughput」が出力のみか合計かは未記載。

## 5. Apple Silicon:M1 Max(32GB)とM4(16GB)

### Takeaway
4bit量子化の生成速度は、M4が1B 76、3B 41、8B 17〜21、14B 9 tok/s。M1 Maxは1B 94〜125、3B 59、8B 36、14B 18〜20 tok/s。推論中の壁電力はM4 miniで約30W。

### Cited Findings
| 規模・条件 | M4(10コアGPU) | M1 Max(24/32コアGPU) | 出典 |
|---|---|---|---|
| Llama 3.2 1B Q4_K_M | 76.0(16GB) | 93.9 / 125(32GB) | 【一次】[LocalScore](https://www.localscore.ai/model/3) |
| llama3.2:3b(Ollama、量子化記載なし) | 41.31(32GB機) | 59.38(64GB機、GPUコア数記載なし) | 【一次】[Geerling](https://github.com/geerlingguy/ai-benchmarks) |
| Gemma 4 E4B Q4_K_M(ctx 8192) | 29.9(16GB) | — | 【一次・ベンダーブログ】[Petronella](https://petronellatech.com/ai/llm-benchmarks/hardware/mac-mini/)(2026-11-17) |
| Llama 2 7B Q4_0(`-p 512 -n 128 -ngl 99`) | 24.11 | 54.61 / 61.19 | 【一次】[llama.cpp #4167](https://github.com/ggml-org/llama.cpp/discussions/4167) |
| Llama 3.1 8B Q4_K_M | 16.9(16GB) | — / 35.9(32GB) | 【一次】[LocalScore](https://www.localscore.ai/model/1) |
| Qwen3.5 9B Q4_K_M(ctx 8192) | 18.0(16GB) | — | 同Petronella |
| Qwen2.5 14B Q4_K_M | 9.0(16GB) | 18.2 / 20.2(32GB) | 【一次】[LocalScore](https://www.localscore.ai/model/2) |

- LocalScoreは利用者投稿の集計で計測日の記載なし。llama.cpp表はビルド8e672ef(2023-11)の値、手順の最終更新は2026-08-25。
- 【一次】Apple公式(2026-09-21公開、壁コンセントで計測):Mac mini(2024、M4、16GB/256GB)アイドル4W・最大65W。Mac Studio(2022、M1 Max、10コアCPU/32コアGPU)アイドル11W・最大115W。「Max」はプロセッサ使用率を最大化するテストアプリ実行時。— [Mac mini](https://support.apple.com/en-us/103253)、[Mac Studio](https://support.apple.com/en-us/102027)
- 【一次】M4 Mac mini 32GBの実測(2024-11-20、計測器の記載なし、HDMIのみ接続):アイドル4.5W。推論ピークはllama3.2:3b 30.1W(41.31 tok/s)、llama3.1:8b 29.4W(20.95 tok/s)、llama2:13b 29.8W(13.60 tok/s)。— [Geerling #2](https://github.com/geerlingguy/ai-benchmarks/issues/2)
- 【一次・個人ブログ】Mac Studio M1 Max 64GBをワットチェッカーで16日間計測(2026-03-06〜22):アイドル5〜10W、平均11.6W、LLM推論時の最大50W(モデル名なし)。— [familykit](https://familykit-dev.pages.dev/guides/mac-mini-mac-studio-home-server-power-consumption/)
- 【一次・ベンダーブログ】M4 16GBはGPU推奨最大ワーキングセットが約12.7GB。Qwen3.5 9Bはctx 131,072で2.2〜3.3 tok/sに低下。— 同Petronella

### Inferences
- 【推計】メモリ容量の違いは速度にほぼ影響しない(M4の8Bは16GB 16.9、32GB 16.8 tok/s)。32GB/64GB機の値を16GB/32GB機に準用できる。

### Gaps
- M1 Maxで電力とtok/sを同時に測った資料はない。MLXの実測(両機種)とM1 Max 24コアGPUの8B値は確認できず。

## 6. 低価格デバイスとRaspberry Pi 5の国内価格

### Takeaway
Pi 5は3B級で4.6〜4.9 tok/s・12〜14W。最新フラッグシップスマホはGemma 4 E2Bで約50 tok/s。Pi 5の国内価格は8GB 36,300円、16GB 78,980円まで上昇した。

### Cited Findings
- 【一次】Pi 5(Ollama、llama3.2:3b、CPU):8GB 4.61 tok/s・ピーク13.9W、16GB 4.88 tok/s・11.9W。16GBのdeepseek-r1:14bは1.20 tok/s・13.0W。Intel N150ミニPC(GMKtec G3 Plus 16GB)は3bで9.06 tok/s・26.4W、14bで2.13 tok/s・30.3W。— [Geerling](https://github.com/geerlingguy/ai-benchmarks)
- 【一次】Gemma 4 E2B(LiteRT-LM、2/4/8bit混合、ファイル2,583MB、prefill 1024・decode 256トークン、ctx 2048)のdecode速度:Pi 5 16GB CPU 7.6 tok/s、Jetson Orin Nano GPU 24.2、Galaxy S26 Ultra GPU 52.1(CPU 46.9)、iPhone 17 Pro GPU 56.5(CPU 25.0)、Intel Lunar Lake GPU 48.4。— [HFモデルカード](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)
- 【一次・メディア実測】Beebom(2026-04-25、Gemma 4 E2B、256/256トークン、3回):iPhone Air(A19 Pro)GPU 51.28、Galaxy S26 Ultra(Snapdragon 8 Elite Gen 5)GPU 48.55、Vivo X300 Pro(Dimensity 9500)GPU 16.45、Pixel 10 Pro Fold(Tensor G5)CPU 10.42 tok/s。— [Beebom](https://gadgets.beebom.com/stories/i-tested-on-device-ai-on-android-and-iphone-results-not-even-close)
- 【一次】スイッチサイエンス(税込、在庫100+):Pi 5 8GB 36,300円、16GB 78,980円。2026-04-01付で「世界的なメモリ価格高騰」による価格見直しの注記。— [8GB](https://www.switch-science.com/products/9250)、[16GB](https://www.switch-science.com/products/10055)
- 【二次】米ドル定価の推移:2025-12-01に8GB $80→$95、16GB $120→$145 [PC Watch](https://pc.watch.impress.co.jp/docs/news/2067923.html)。2026-04-02に8GB +$50、16GB +$100、LPDDR4価格は2025年比7倍 [PC Watch](https://pc.watch.impress.co.jp/docs/news/2098450.html)。
- 【一次】Raspberry Pi公式(2026-02-02):8GB +$30、16GB +$60。原因はAIインフラ向け需要によるLPDDR4高騰で、値上げは「temporary」。— [raspberrypi.com](https://raspberrypi.com/news/more-memory-driven-price-rises)

### Inferences
- 【推計】3B級100万トークンの電力量はPi 5 8GBで0.84kWh、N150で0.81kWh、M4 miniで0.20kWh。Piは約4倍非効率。
- 【推計】本体価格÷生成速度は、Pi 5 8GBで約7,900円/(tok/s)、M4 mini(発売時94,800円)で約2,300円/(tok/s)。

### Gaps
- ミドルレンジスマホの実測、スマホの消費電力、Pi 5の1B級速度は確認できず。

## 7. 日本の家庭用電気料金

### Takeaway
目安単価は31円/kWh(税込)で2022年7月から据え置き。東京電力の第3段階は2026年11月から40.54円で、実際の限界単価は目安より高い。

### Cited Findings
- 【一次】家電公取協:「現在の目安単価は、令和4年7月22日に改定された31円/kWh(税込)です」。算定は電力取引報の全小売事業者の販売電力量・販売額に基づく。2026年の改定の記載なし。— [家電公取協](https://www.eftc.or.jp/qa/)
- 【二次】東京電力EP 従量電灯B(2026-11-01使用分から、税込):第1段階(〜120kWh)29.85円、第2段階(〜300kWh)36.45円、第3段階40.54円(各+0.05円)。基本料金30Aは935.25円→1,176.18円。30A・260kWhのモデルで月9,307円→9,561円。— [vegcale](https://vegcale.com/2026/10/19/tepco-ep-price-revision-202611/)(2026-10-19)
- 【二次】再エネ賦課金は4.18円/kWh。2026年10月・11月使用分に政府補助なし。— [セレクトラ](https://selectra.jp/energy/news/electricity-bill-record-high-november-2026)

### Inferences
- 【推計】モデル料金9,561円から逆算した燃料費調整は約−5.3円/kWh。第3段階の限界単価は約39.4円/kWh(40.54+4.18−5.33)、モデル世帯の平均は36.8円/kWh。

### Gaps
- 東京電力公式ページと経産省の賦課金発表は403で未開封。燃料費調整単価の公式値は未確認。

## 8. 小型オープンウェイトモデル(約4B以下)

### Takeaway
2026年もQwen3.5、Gemma 4、LFM2.5/LFM3、Granite 4.x、MiniCPM5など1〜4B級の公開が続き、多くがApache-2.0。マイコン向けは1MBのTinyStories級が実用下限である。

### Cited Findings
【一次】Hugging Face API(`https://huggingface.co/api/models/{repo}`)のsafetensors合計・ライセンスタグ・リポジトリ作成日。作成日は発表日と前後しうる。

| リポジトリ | パラメータ | ライセンス | 作成日 |
|---|---|---|---|
| [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)、-2B、-4B | 0.873B、2.274B、4.660B | apache-2.0 | 2026-02-27/28 |
| [google/gemma-4-E2B-it](https://huggingface.co/google/gemma-4-E2B-it)、-E4B-it | 5.123B、7.996B(合計値。Eは実効規模) | apache-2.0 | 2026-03-02 |
| [LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B) | 1.729B | other(lfm1.0) | 2026-10-23 |
| LiquidAI/LFM2.5-230M、-350M、-1.2B-Instruct、-2.6B | 0.230B、0.354B、1.170B、2.697B | other(lfm1.0) | 2026-06-24、03-31、01-06、07-28 |
| ibm-granite/granite-4.1-3b、granite-4.2-3b | 3.403B、3.660B | apache-2.0 | 2026-04-06、08-07 |
| openbmb/MiniCPM5-1B、-2B | 1.081B、2.517B | apache-2.0 | 2026-05-21、09-06 |
| microsoft/Aion-1.0-Instruct-2.3B | 2.289B | mit | 2026-11-18 |
| microsoft/FrogNano-4B-2609 | 4.660B | apache-2.0 | 2026-09-17 |
| nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16 | 3.975B | other(openmdw-1.1) | 2026-10-16 |
| CohereLabs/tiny-aya-global | 3.349B | cc-by-nc-4.0 | 2026-02-13 |
| ai21labs/AI21-Jamba2-3B | 3.029B | apache-2.0 | 2026-01-06 |
| tencent/Hy-MT3-1.8B(翻訳) | 1.791B | apache-2.0 | 2026-11-17 |
| google/gemma-3-270m、-1b-it、-4b-it | 0.268B、1.000B、4.300B | gemma(承認制) | 2025-08-05、03-10、02-20 |
| Qwen/Qwen3-0.6B、-1.7B、-4B | 0.752B、2.032B、4.022B | apache-2.0 | 2025-04-27 |
| microsoft/Phi-4-mini-instruct | 3.836B | mit | 2025-02-19 |
| HuggingFaceTB/SmolLM3-3B | 3.075B | apache-2.0 | 2025-07-08 |
| HuggingFaceTB/SmolLM2-135M、-360M、-1.7B-Instruct | 0.135B、0.362B、1.711B | apache-2.0 | 2024-10-31 |
| meta-llama/Llama-3.2-1B-Instruct、-3B | 1.236B、3.213B | llama3.2(承認制) | 2024-09-18 |
| mistralai/Ministral-3-3B-Instruct-2512 | 3.849B | apache-2.0 | 2025-10-31 |
| ibm-granite/granite-4.0-h-350m | 0.340B | apache-2.0 | 2025-10-07 |
| facebook/MobileLLM-R1-950M | 0.950B | fair-noncommercial-research(承認制) | 2025-09-10 |
| TinyLlama/TinyLlama-1.1B-Chat-v1.0 | 1.100B | apache-2.0 | 2023-12-30 |

- 【一次】[karpathy/tinyllamas](https://huggingface.co/karpathy/tinyllamas)(MIT、2023-07-26):stories260K.bin 1,056,540バイト(トークナイザ6,227バイト)、stories15M.bin 60.8MB、stories42M.bin 167.0MB、stories110M.bin 438.4MB。
- 【一次】[roneneldan/TinyStories-1M](https://huggingface.co/roneneldan/TinyStories-1M)ほか(2023-05-12、ライセンス欄なし):pytorch_model.binは1M 48.6MB、3M 66.7MB、8M 112.4MB、28M 241.5MB、33M 290.9MB。
- 【一次】ESP32-S3FH4R2(PSRAM 2MB)でstories260Kをllama2.c移植で実行し19.13 tok/s、RAM 1MBが必要。— [esp32-llm](https://github.com/DaveBben/esp32-llm)

### Inferences
- 【推計】商用利用に制約がないのはApache-2.0/MITの系列。Gemma 3、Llama 3.2、LFM、tiny-aya、MobileLLMは独自または非商用条件で、配布型ネットワークでは個別確認が要る。

### Gaps
- 各モデルの公式発表日と、ライセンス本文(lfm1.0、openmdw-1.1)の条項は未確認。

## 9. 遊休計算資源の定量研究とハードウェア損耗

### Takeaway
遊休の民生計算資源を定量化した信頼できる研究も、民生機の継続推論による損耗を測った研究も見つからなかった。

### Cited Findings
- 【二次】IEEE Spectrum(2026-09-01):Far Labs、Evolving Edge、Bless Network、Salad、Gradientが分散推論を提供。記事は遊休容量の推定・実測スループット・ノード数を示さず、民生機は「less powerful, more varied, and less reliably connected」とする。— [IEEE Spectrum](https://spectrum.ieee.org/ai-inference-distributed-computing)
- 【一次】Parallax(arXiv:2509.26182、2025-09-30):ボランティアGPU群でのLLM分散配信スケジューラ。要旨に容量推定・ノード数なし。— [arXiv](https://arxiv.org/abs/2509.26182)
- 【一次】減価償却の入力値:M4 Mac miniは94,800円(税込)から(2024-10-29発表)[Apple](https://www.apple.com/jp/newsroom/2024/10/apples-new-mac-mini-is-more-mighty-more-mini-and-built-for-apple-intelligence/)。Mac Studio(M1 Max)は249,800円(税込)から(2022-03-08発表)[Apple](https://www.apple.com/jp/newsroom/2022/03/apple-unveils-all-new-mac-studio-and-studio-display/)。

### Inferences
- 損耗は実測がないため、§10では購入価格の定額償却で代用する。既に所有する機器では過大評価になりうる。

### Gaps
- 遊休容量・損耗の数値はすべて【未確認】(末尾参照)。

## 10. 試算:100万出力トークンあたりの電気代(【推計】。以下はすべて上記入力からの導出)

### Takeaway
31円/kWhで、M4 Mac miniは3B級6.3円($0.039)、8B級12.1円($0.076)。M1 Max Mac Studioは8B級12.0〜27.6円($0.075〜0.173)。電気代だけで同級の最安市場価格と同水準か上回り、償却を足すと数倍になる。

### Cited Findings
入力値はすべて前節の出典つき数値:速度と電力(§5)、単価31円/kWh(§7)、為替159.54円(冒頭)、本体価格(§9)、市場価格(§1)。

### Inferences
計算式:kWh/100万トークン=電力W÷(3.6×tok/s)。費用=それ×単価。

前提:(a)単一ストリームで連続生成、稼働率100%。(b)プロンプト処理と待機時間の電力は含めない。(c)電力は推論中のピーク壁電力を平均とみなし、全量を推論に帰属(アイドル分を差し引かない)。(d)M4の電力・3B/8B/13B速度は32GB機の実測を16GB機に準用。(e)M1 Maxは電力と速度の同時計測がないため、実測ピーク50W(64GB機、モデル不明)と公式最大115Wの2ケース。(f)1B・14BのM4電力は他モデルの実測に基づき30Wと仮定。(g)単価39.4円は§7の導出値。

| 機種・モデル(tok/s、W) | kWh/100万 | 31円/kWh | 39.4円/kWh |
|---|---|---|---|
| M4 mini 1B(76.0、30仮定) | 0.110 | 3.4円 $0.021 | $0.027 |
| M4 mini 3B(41.31、30.1) | 0.202 | 6.3円 $0.039 | $0.050 |
| M4 mini 8B(20.95、29.4) | 0.390 | 12.1円 $0.076 | $0.096 |
| M4 mini 13B(13.60、29.8) | 0.609 | 18.9円 $0.118 | $0.150 |
| M4 mini 14B Q4_K_M(9.0、30仮定) | 0.926 | 28.7円 $0.180 | $0.229 |
| M1 Max 1B(125、50/115) | 0.111 / 0.256 | 3.4 / 7.9円 $0.022 / 0.050 | $0.027 / 0.063 |
| M1 Max 3B(59.38、50/115) | 0.234 / 0.538 | 7.3 / 16.7円 $0.045 / 0.105 | $0.058 / 0.133 |
| M1 Max 8B(35.9、50/115) | 0.387 / 0.890 | 12.0 / 27.6円 $0.075 / 0.173 | $0.096 / 0.220 |
| M1 Max 14B(20.2、50/115) | 0.688 / 1.581 | 21.3 / 49.0円 $0.134 / 0.307 | $0.170 / 0.391 |

同級の市場出力価格(§1)との比較:
- 3〜4B級:市場$0.05〜0.33(Fireworks 4B未満$0.10)。試算$0.039〜0.105。
- 8B級:市場$0.04〜0.25(最安DeepInfra $0.04、OpenRouter $0.08)。試算$0.075〜0.173。電気代だけで最安値の約2〜4倍。
- 14B級:参考市場はqwen3-14b@OpenRouter 0.12/0.24、phi-4@OpenRouter 0.07/0.14(【一次】[OpenRouter API](https://openrouter.ai/api/v1/models))。試算$0.118〜0.307。
- 商用小型モデル(出力$0.40〜0.50)よりは8B級で約1/2〜1/7。

償却込み(購入価格を4年定額、8B級):
- M4 mini 94,800円:稼働率100%で35.9円/100万($0.225)、25%で143円($0.90)。
- Mac Studio 249,800円:100%で55.2円($0.35)、25%で221円($1.38)。
- 電気代との合計は稼働率100%でもM4 mini 48円($0.30)、M1 Max 67〜83円($0.42〜0.52)で、8B級最安市場価格の約4〜13倍。

感度:アイドル4.5Wを差し引く限界電力ではM4 mini 8B級は0.330kWh、10.2円。稼働率が下がると待機電力(4〜11W)がトークン単価に上乗せされる。

### Gaps
- 入力トークンの処理コスト、回線、稼働率、品質差は試算に含めていない。

## 未確認・確認できなかった事項(unverified / could not confirm)

- **調査の中断**:Web検索・取得の上限に達し、以下は未開封または未着手。
- 価格:ChatGPT Goの現行価格と無料枠の数値上限/GroqのLlama系価格/Axios(2026-10-22、403)のSilicon Data指数「$1未満」とYipitData「年初来6%低下」【未確認】/Artificial Analysisは未参照。
- GPU:GCP・Azure・AWS通常オンデマンドの価格/H100の消費電力とデータセンターの電気代。
- Apple Silicon:MLXの実測(検索要約では「mlx-lm 0.32.2、Qwen3.5 9B 4bit、M4 mini 24GBで21.3 tok/s」【未確認】)/Towards Data Scienceの電力実測記事(403)。
- 低価格デバイス:Pi 5の1B級速度(検索要約ではgemma3:1b約10〜11.5 tok/s、別ブログは18〜22【未確認】)/arXiv:2511.07425、Armの「energy per token」教材、arXiv:2410.03613は未開封/ミドルレンジスマホとスマホの消費電力。
- Raspberry Pi価格:2026-11-02の値上げ(16GB $385、10月時点$305、8GB $180)はPhoronix・PCWorld等の検索要約のみ【未確認】/KSYの価格は取得できず。
- 電気:東京電力公式の単価表と燃料費調整単価(403)/経産省の2026年度賦課金発表(403)。
- 遊休資源:「遊休PC GPU 30億台」(Built In)、Salad「日次6万GPU」、Kuzco「GPUあたり年$3,000」は検索要約のみ【未確認】/BOINCの統計は取得できず。
- 損耗:Metaの54日間で予期しない中断419件中GPU故障148件(30.1%)・年率約9%、Googleアーキテクトの「1〜3年」、Datacenter Knowledgeの「物理5年超・経済2〜4年」は検索要約のみ【未確認】。民生機の実測研究は発見できず。
- 償却:Mac mini M4・Mac Studio M1 Maxの中古相場、Apple現行Mac miniの国内価格(ページから取得できず)。
