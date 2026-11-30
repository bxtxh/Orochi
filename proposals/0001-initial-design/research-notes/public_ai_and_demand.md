# 公共AIの現状と需要側エビデンス（分散型・コミュニティ運営AIの判断材料）

調査日 2026-11-30。ラベル：【一次】=一次資料を開いて確認／【二次】=二次資料・検索要約のみ／【未確認】。「＊」=ページ要約ツール経由で取得（原文の逐語目視は未実施）。日付は資料の日付、無い場合は閲覧日。モデル名等は資料の表記のまま。途中でWeb検索枠・取得枠が尽きたため、未確認事項は末尾に集約した。

## 1.「public AI」論：提案と実働、批判

### Takeaway
提案文書は多いが、誰でも使える推論として稼働するのは Public AI Inference Utility など少数で、寄付GPU・クラウド事業者のクレジット・広告補助に依存する。批判は「公費が民間大手に流れる value capture」と概念の曖昧さに集中する。

### Cited Findings
- 【一次＊】Public AI Inference Utility は "the public access point for public and sovereign AI models"。提供は Apertus と SEA-LION v4。"Free public access is supported by donated GPU time and advertising subsidies"、長期は "state and institutional contributions" を想定。利用実績は非公表 — [publicai.co/utility, 2025-09-02](https://publicai.co/utility)
- 【一次＊】運営は "a nonprofit, open-source project"、Metagov が fiscal sponsor、資金は Mozilla・Future of Life Institute・Center for Cultural Innovation — [publicai.co/about, ©2025](https://publicai.co/about)。自己報告では AWS Zurich から "about $124,000 in compute credits over 3 months"、同時接続目標 約2,500 — [publicai.co, 2026-06-16](https://publicai.co/stories/amazon-intel)
- 【一次】Bertelsmann Stiftung／Open Future 白書（Sieker, Tarkowski, Gimpel, Osborne、DOI 10.11586/2025040）："Public AI refers to AI systems developed with transparent governance, public accountability, open and equitable access to core components, such as data and models, and clearly defined public functions at their core." 6段階の "gradient of publicness" を提示。自ら "most initiatives requiring computing power will remain dependent on commercial providers, except in rare cases where public institutions maintain their own supercomputers" と限界を明記 — [白書PDF, 2025-05-20](https://www.bertelsmann-stiftung.de/fileadmin/files/BSt/Bibliothek/Doi_Publikationen/Public_AI_2025_01.pdf)
- 【一次＊】Mozilla：Public AI = "public goods, public orientation, and public use"、"We need a whole parallel AI ecosystem that can run on non-commercial incentives."。実働例は Common Voice・llamafile 等で推論サービスではない — [Mozilla, 2024-09-30](https://blog.mozilla.org/mozilla/ai/public-ai-counterpoint/)
- 【一次＊】"AI public option"（New America 円卓寄稿、schneier.com 掲載）：目的は "not to replace corporate AI but to serve as a counterbalance"。実働例の記載なし — [schneier.com, 2024-03-14](https://www.schneier.com/?p=68636)
- 【一次＊】Vanderbilt Policy Accelerator "The Global Rise of Public AI"（Sitaraman ほか）：4類型（outsourced provision／networked collaboration／state-corporate fusion／public options）、日本を含む9法域。"Some approaches are more likely than others to entrench monopolies and reduce competition."（告知ページ。PDF本文は未読）— [Vanderbilt, 2025-05-08](https://law.vanderbilt.edu/vpa-releases-new-paper-on-the-global-rise-of-public-artificial-intelligence)
- 【一次＊】Collective Intelligence Project "A Roadmap to Democratic AI"：該当ページに公的計算資源・公的モデルの提案はなく、活動は Alignment Assemblies 等の参加型プロセス — [CIP, 2024-03-18](https://cip.org/research/ai-roadmap)
- 【一次＊】図書館：Library of Congress・Metagov・Public Knowledge が Utah／New Jersey 州立図書館と公共図書館向けパイロット。稼働6館、"$1,000 per kiosk deployment per year"、成果数値なし — [Public AI Network, 2025–2026](https://publicai.network/libraries.html)
- 【一次】批判：Ada Lovelace Institute。value capture = "the risk of public investment primarily benefiting private interests"、"Simply providing hardware access, without addressing wider ecosystem constraints, is unlikely to achieve policy objectives" — [Policy briefing, 2024-10](https://www.adalovelaceinstitute.org/wp-content/uploads/2024/11/Policy-briefing-Mapping-global-approaches-to-public-compute.pdf)
- 【一次＊】批判：sovereignty は "Invoked loosely, it justifies almost any purchase."。Apertus は主権ではなく研究・標準形成に分類 — [Tech Policy Press, 2026-08-06](https://techpolicy.press/what-sovereign-ai-budgets-actually-buy)
- 【一次＊】欧州：OpenEuroLLM は Digital Europe Programme（grant agreement No 101195233）。サイトに推論サービスの記載なし — [openeurollm.eu, 2026-11-30閲覧](https://openeurollm.eu/)

### Inferences
- 「public AI」文献の主語は国家・公的機関の投資で、個人がGPUを持ち寄る分散型は主流構想に含まれていない。
- 汎用公開推論の Utility すら無償継続の財源が未確立で、公共性だけでは運営費は賄えない。

### Gaps
- AI Now 等による直接批判、白書6段階の全文、VPA本文は未確認。

## 2. 稼働中の公的・学術推論サービス

### Takeaway
稼働例は「利用者を学術・公務に限定／公的補助とHPCセンター／open-weight を自前GPUで運用」が共通。集中型の公的運営は少人数で成立しており、需要超過時には外部商用モデルが先に止まる。

### Cited Findings
- 【一次＊】GWDG Chat AI：Academic Cloud アカウントが必要。自前ホストの open-weight モデルは全利用者無料、OpenAI／Anthropic は "(External)"。"we guarantee that none of your chat histories or other user data is stored on our systems." — [GWDG docs, 2026-11-30閲覧](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/index.html)
- 【一次】同（古い数値）：KISSKI は "BMBF funded since 10/2022"、"12 Server with 4 H100 available in total"、"5 employees handle development, operation and support"、"Total over 160 different Unis"（"30% is Uni Göttingen"）、"70B LLMs require 4 NVIDIA H100 GPUs each" — [DFN 81. Betriebstagung, 2024-10-09](https://www.dfn.de/wp-content/uploads/2024/10/BT81_Forum_Cloud_GWDG_Chat_AI.pdf)
- 【一次＊】需要超過：Uni Marburg は "Aufgrund einer unerwartet hohen Nutzung und der damit verbundenen Überschreitung des Kostenrahmens" 外部商用モデルを一時停止、ローカルの open-source モデルは "uneingeschränkt und kostenfrei" 継続 — [Uni Marburg, 2026-10-15](https://www.uni-marburg.de/de/hrz/aktuelles/nachrichten/2026/ki-dienste-voruebergehende-abschaltung-externer-modelle)。GWDG も "stark gestiegene Nachfrage und … steigenden Kosten" を理由に外部モデルを制限 — [KISSKI, 日付なし ©2026](https://kisski.gwdg.de/en/aktuelles/nachrichten/)
- 【一次＊】Apertus：8B／70B、"15 trillion tokens across more than 1,000 languages"、CSCS が "over 10 million GPU hours"、ETH Board が資金。入手は Swisscom（法人）・Hugging Face・Public AI Inference Utility — [ETH Zurich, 2025-09-02](https://ethz.ch/en/news-and-events/eth-news/news/2025/09/press-release-apertus-a-fully-open-transparent-multilingual-language-model.html)。Apertus 1.5 は Apache 2.0、CSCS 推論は "all CSCS users and, by extension, the Swiss academic community" 向け。利用数値なし — [CSCS, 2026-07-24](https://www.cscs.ch/science/computer-science-hpc/2026/apertus-15-building-the-next-generation-of-open-ai-infrastructure)
- 【二次＊】SURF EduGenAI（参加大学のFAQ）：SURF 開発・NPuls 資金、"Both commercial models (accessed via Azure) and open-source models (hosted via SURF's AI hub) are offered."、"Around 100 different educational institutions"、パイロットは 2027-01-01 まで、"must not be used for scientific research" — [Utrecht University, 2026-11-30閲覧](https://www.uu.nl/en/organisation/ai-policy/teachers/edugenai/faq)
- 【一次＊】US NAIRR：研究者向け資源配分（対話・推論の一般提供ではない）。"more than 600 research teams and 6,000 students" — [NSF, 2026-03-19](https://www.nsf.gov/cise/updates/nairr-2-years-advancing-american-artificial-intelligence)。運営センターは SDSC 主導、pilot は "supported over 800 research projects" — [NSF, 2026-09-01](https://www.nsf.gov/cise/updates/nsf-establishes-operations-center-national-artificial)
- 【一次＊】TAIDE（NSTC 主導・NIAR 実施、最新 Gemma-3-TAIDE-12b-Chat-2602 は 2026-02-13）と SEA-LION（"supported by the National Research Foundation, Singapore"）はいずれもモデル配布型で、公式ホスト推論・採用数値の記載なし — [TAIDE, 2026-11-30閲覧](https://taide.stpi.niar.org.tw/en)／[SEA-LION README, 2026-11-30閲覧](https://raw.githubusercontent.com/aisingapore/sealion/main/README.md)

### Inferences
- GWDG は約5名・H100 48基規模で160超の大学に提供（2024年）。これは分散型の必要性に対する反証材料。
- Marburg／GWDG の事例は、予算超過時にも自前ホストの open モデルは残ることを示し、自前計算資源の価値を裏付ける。

### Gaps
- 各サービスの2025–2026年の利用者数・予算額は未確認。

## 3. 日本：政府・自治体・学校・大学・図書館

### Takeaway
国は集中型の「源内」（商用＋国産モデル、OSS配布、LGWAN対応版）を全府省庁に展開済み。自治体の障壁は価格ではなく正確性・人材・機密性であり、学校・大学は無償の商用サービスが既に入っている。

### Cited Findings
- 【一次】源内：2026年5月〜2027年3月に全府省庁 約18万人で大規模実証、2027年度から「本格的利用（利用省庁が予算措置）」。「約50種類のAIアプリケーションを提供。機密性２情報まで入力可能」。「2026年10月時点ではAWS社の「Nova Lite」、Anthropic社の「Claude Haiku 4.5」「Claude Sonnet 4.6」「Claude Opus 4.8」「Claude Opus 5.5」の5モデルから職員が選択可能。国産基盤モデル（5社）も試用中」 — [デジタル庁 資料集, 2026-11-27](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/cef0122b-0598-47f8-8a48-dc2c57d407c1/3f5556e6/20261127_policies_genai_guideline_01.pdf)
- 【一次】国産LLM：公募15件→7件選定、その後2社辞退し5社と契約（tsuzumi 2／Sarashina3 mini／cotomi v3／Takane 32B／PLaMo）。2026-07-10 から「ガバメントクラウドにおける唯一の国産クラウド」さくらのクラウド上で試用、有償調達は2027年度予定 — [デジタル庁, 2026-03-06＊](https://www.digital.go.jp/news/10d55c63-b3e1-42b9-9cc5-93a06943ae0e)・上記資料集
- 【一次】利用状況アンケート第1回（回答6,439人）：「満足」71.7%、週平均約1.83時間短縮（推計）。一方 回答者の31.2%が「ほとんど、または全く利用していない」、理由に「使い方がわからない」「源内以外の他のAIサービスを常時利用している」 — [デジタル庁, 2026-10-30](https://www.digital.go.jp/policies/genai/f9ed1b1c-b22f-4466-8e50-c1c9adf9f8eb)
- 【一次】自治体展開：源内OSSを2026年4月に無償公開（商用可）。ただし「クラウド利用料、AI利用料、システムの保守費用などが発生します」。大分市が LGWAN 上の「Oita GENAI」を2026-10-01導入（中核市初）、民間が「源内 for LGWAN」等を月額提供。国・地方AI共通サービス（自治体版バイバイン）は2026年10月に参加自治体を公募 — 上記資料集
- 【一次】総務省調査（1,788団体・回答率100%、2025-10-31時点）：導入済は都道府県・指定都市100%、その他市区町村45.6%（実証中・予定・検討中を含め約88%）。課題上位は「AI生成物の正確性への懸念がある」「取り組むための人材がいない又は不足している」「要機密情報流出の懸念がある」。導入コスト「0円」705件・ランニングコスト「0円」468件が各最多。上位は QommonsAI・LoGoAIアシスタント・自治体AI zevo・exaBase生成AI for 自治体。カスタマイズ390件（RAG 329、ファインチューニング19）。入力可能情報は「自治体機密性１に相当する情報」654件が最多 — [総務省, 2026-04-24](https://www.soumu.go.jp/main_content/001070295.pdf)
- 【一次】障壁：自治体機密性3Bは「ISMAP登録サービスは利用可」、機密性2以上は「画一的な約款等への同意のみで利用可能となるクラウドサービスでは…取り扱うことはできない」。LGWAN接続系からは LGWAN-ASP 経由・専用回線・庁内オンプレミス等。国外サーバは「現地の政府等による検閲や接収を受ける可能性」 — [総務省ガイドブック第4版, 2025-12](https://www.soumu.go.jp/main_content/001069305.pdf)
- 【一次】文科省：ガイドライン Ver.2.0（2024-12-26）は「一律に禁止・義務付けるなどの硬直的な運用は望ましくない」。パイロット校は R6 66校→R7 281校→R8 ユニーク149自治体・478校。校務で生成AIを「全く活用していない」学校は 76.7%(R5)→58.9%(R6)→16.3%(R7)（図からの読み取り）、「取組は道半ば」 — [文科省, 2026-04-30](https://www.mext.go.jp/content/20260430-kyoikushokuin-000049466_1-1.pdf)
- 【一次】大学：東北大学 Tohoku University GAI は Amazon Bedrock 上、アカウント約1,000名、利用料 月$2,500 — [NII シンポ資料, 2025-06-12](https://www.nii.ac.jp/event/upload/20250612-4_suzuki.pdf)。京都大学は全教職員約13,000名が Gemini アプリを「追加費用無しで利用可能」、「入力データを学習に利用しないことを確認」 — [同, 2025-05-15](https://www.nii.ac.jp/event/upload/20250515-2_komura.pdf)
- 【一次】図書館：NDL は「AIの活用も視野に入れたサービスの在り方を追求します」 — [利用者サービス基本計画2026-2030, 2026-04](https://www.ndl.go.jp/file/aboutus/policy/serviceplan2026.pdf)。現状は「生成AIを用いた業務やサービスの導入検討」段階＊ — [カレントアウェアネス CA2094, 2025-12-20](https://current.ndl.go.jp/ca2094)。国内導入例（AI蔵書探索、チャットボット、論文要約等）の列挙はあるが件数統計なし — [文科省検討会資料, 2026-02-05](https://www.mext.go.jp/content/20260205-mxt_jyohoka01-000048806_04.pdf)
- 【二次＊】宮崎県はデータ流出リスクを理由にオンプレミスのローカルLLM＋RAG基盤を構築 — [@IT, 2026-06-11](https://atmarkit.itmedia.co.jp/ait/articles/2606/11/news059.html)

### Inferences
- 匿名の第三者ノードが推論する分散型は、機密性2以上・LGWAN・ISMAP の要件と衝突する。自治体の導入コストは0円が最多で、価格訴求は効きにくい。
- 余地があるとすれば、機密性1相当の公開情報業務、未導入の小規模市区町村（約54%）、契約主体になれない個人・市民団体。

### Gaps
- NII・mdx・ABCI による大学共同の推論サービスは確認できず。児童生徒側の利用率も未確認。

## 4. ボランティア・コミュニティ運営AIの先例

### Takeaway
AI Horde は換金禁止の優先度クレジットと非営利法人化で4年間存続しているが供給は worker 数十台と薄い。Petals の公開 swarm は誘因がなく事実上停止している。

### Cited Findings
- 【一次】AI Horde 実測（API直取得、2026-11-30 13:40 UTC）：画像 worker 24・テキスト worker 40、待ち行列1,223件。テキストは日233,044件・月5,963,299件・累計313,702,206件、画像は日187,946枚・月4,116,549枚・累計194,828,819枚 — [status](https://aihorde.net/api/v2/status/performance)／[text](https://aihorde.net/api/v2/stats/text/totals)／[img](https://aihorde.net/api/v2/stats/img/totals)
- 【一次＊】過去値：2023年7月に "nearing 100 dreamers"（画像worker）、"~300K images generated per day" — [dbzer0, 2023-07-04](https://dbzer0.com/blog/tag/aihorde/page/2)
- 【一次】kudos 規約："The Kudos system used by this website is not a currency or meant to be one… It is meant as a method to efficiently prioritize requests."／"We allow you to transfer your Kudos to other accounts, but we reserve the right to modify Kudos amounts as we see fit"／"We do not allow exchanging Kudos for real world currency and reserve the right to remove all kudos from the users who are engaging in this practice." 暗号資産・NFT 用途も禁止。稼働は "AS IS"／"AS AVAILABLE"、責任上限100 EUR — [Terms, 2023-01-07改定](https://aihorde.net/api/v2/documents/terms?format=markdown)
- 【一次＊】創設者は換金を "thick red line" とし "even up to disabling kudos transfers altogether" と表明。有料フロントエンドは使用分の計算資源を還元すれば容認 — [dbzer0, 2023-05-07](https://dbzer0.com/blog/what-about-paid-services-on-top-of-the-ai-horde/)
- 【一次】プライバシー："Your Prompts are sent to the various workers of this service"。匿名利用可 — [Privacy, 2024-03-18改定](https://aihorde.net/api/v2/documents/privacy?format=markdown)
- 【一次＊】統治・資金：Haidra はルクセンブルクの非営利 ASBL、寄付と NLnet NGI0 Core 助成（2023-10開始）、有料枠は設けない方針 — [aihorde.net/mission, 2026-11-30閲覧](https://aihorde.net/mission)。2023年に "With my patreon funding significantly dwindling month-to-month, multiple of our backend developers dropping"、運営は "basically a full-time job for me" — [dbzer0, 2023-11-23／07-04](https://dbzer0.com/blog/tag/aihorde/page/2)
- 【一次＊】Petals：最終コミット 2024-08-25 — [commits](https://github.com/bigscience-workshop/petals/commits/main)。"Health website times out"（2025-05-28）— [#624](https://github.com/bigscience-workshop/petals/issues/624)。"Currently, nobody is contributing compute though."（2025-03-06）— [#483](https://github.com/bigscience-workshop/petals/issues/483)。"Is this project dead?"（2026-09-04）にメンテナの回答はなく、利用者が no active nodes と報告（2026-11-01）— [#633](https://github.com/bigscience-workshop/petals/issues/633)。health.petals.dev は 2026-11-30 の当方アクセスで HTTP 503／接続リセット。提供者への見返りは monitor への名前掲載のみ、"Your data will be processed with the help of other people in the public swarm." — [README](https://github.com/bigscience-workshop/petals)
- 【一次＊】Kwaai は volunteer-based の 501(c)(3)。KwaaiNet は "under active development"、v0.6.8（pre-release）、GitHub 28 stars、"Petals/Hivemind-compatible"。ノード数・報酬の実装は不明 — [GitHub, 2026-11-30閲覧](https://github.com/Kwaai-AI-Lab/KwaaiNet)

### Inferences
- 支持材料：月約600万テキスト要求・約410万画像を無償処理し続けており、換金禁止クレジット＋非営利法人＋助成金という組合せは機能している。
- 反対材料：画像 worker は約100（2023年）→24（2026年）で、創設者個人への依存と資金難の記録がある。プロンプトは第三者 worker に渡る。Petals は金銭・クレジット誘因なしで提供者が消えた。

### Gaps
- kudos の分布・滞留、登録ユーザー数、現在の寄付額は未確認。

## 5. 共有インフラのコモンズ統治

### Takeaway
長期存続した例（Guifi.net）は、ライセンス・法人・費用補償・制裁・紛争解決を備え、有償の専門事業者を組み込んでいる。善意のみの例（Tor）は存続するが供給が少数事業者に集中する。

### Cited Findings
- 【一次】Guifi.net（Baig 博士論文、UPC）："the Guifi.net model meets almost entirely the principles of long-enduring commons identified by Ostrom"。2019年9月に "more than 50,000 working nodes"、"more than 30 small and medium-sized enterprises (SMEs)"。"The incorporation of professional activity … has contributed to drastically reducing the dependency on volunteering work and has enabled unprecedented growth." 弱点は事業者の "increasing reluctance of professionals to share data"、技術愛好家主導の網は "have remained marginal projects"（古いデータ）— [博士論文, 2019-11-12](https://people.ac.upc.edu/rbaig/roger_baig_phd_thesis.pdf)
- 【二次＊】Tor（Dingledine の DEF CON 講演の報道）："The building block that Tor is based on is altruism"、relay 最大約9,000、"suddenly Hetzner is 20% of the Tor network"、"Today, the Tor network's biggest threat is centralization, not surveillance" — [Network World, 2026-08-10](https://www.networkworld.com/article/4207439/tor-still-runs-on-altruism-but-cheap-hosting-is-pulling-it-off-course.html)
- 【一次＊】relay 運営者の動機研究は乏しい："Very little research has been conducted so far focusing on Tor relay operators."（調査2件＋面接20件、結果は要旨に無し）— [Neumann & Custura, EASST-4S 2024-07-16](https://nomadit.co.uk/conference/easst-4s2024/paper/86380)
- 【一次＊】プラットフォーム協同組合の失敗例：The Drivers Cooperative は2022年までに9,000人超を募集したが2024年夏の常勤は50人未満。調達 USD 300,000＋USD 1.6M に対し基盤維持費が月約 USD 50,000、API料金未払いでアプリ停止。要因は資本制約・利害の分岐・時間圧力 — [Tortorici, Internet Policy Review 15(1), 2026-02-06](https://policyreview.info/articles/analysis/drivers-cooperative-new-york-city)

### Inferences
- 持続条件の候補：明確な境界とライセンス、資源台帳と監視、利用に比例した費用負担、法人格、有償事業者の組み込み。Guifi.net のライセンスは参加者が「数十人」の段階で策定されており、規模拡大後の合意形成は困難。

### Gaps
- Freifunk・NYC Mesh の数値、デジタルコモンズの Ostrom 型分析（Schweik & English 等）は未確認。

## 6.「資源提供で利用権を得る」経済の病理と対策

### Takeaway
実証された病理は「貯め込み」より、稼ぐ機会の不足（供給過剰・少数提供者への集中）と新規参加者の負債化。対策は一時的無料化・負債枠・適応的な発行調整。タイムバンク側は二次情報のみ。

### Cited Findings
- 【一次】Kash, Lai, Zhang, Zohar "Economics of BitTorrent Communities"（DIME 実測、109,891 users）：share ratio enforcement は "effectively introduces a currency"。"there is an excess supply of available upload bandwidth among active seeders that is not utilized except during free leech"。free leech 中はダウンロード50〜75%増。登録0–14日の利用者は中央値96時間後に参加（古参は11.3時間）し負債化しやすい。"if it is too easy to earn money, rational users feel 'rich' and decrease their willingness to work"。先行研究として "a majority of the uploading each day is contributed by ten percent of peers, possibly starving others" を引用（測定2010–2011年、古い）— [Microsoft Research PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/P2PCommunities_Netecon11.pdf)
- 【一次】Meulpolder ら（5コミュニティ・50万peer超）：比率強制のある private tracker は速度3〜5倍、seeder/leecher 比10倍以上、43%超が1日以上 seed。"it is most of all important that there is a ratio enforcement mechanism in place; the precise rules matter less"（古い）— [IPTPS 2010](https://usenix.org/event/iptps/tech/full_papers/Meulpolder.pdf)
- 【一次＊】Jia ら（IEEE TPDS 24(12), 2013, DOI 10.1109/TPDS.2012.332、要旨の要約）：クレジット不足の "crunch" と過剰の "crash" の双方が系を停滞させ得る。適応的クレジットを提案。供給過剰は後発者に不公平 — [TU Delft repository](https://repository.tudelft.nl/record/uuid:312ee2fd-733e-492d-bfab-02562f18d07b)
- 【一次＊】AI Horde の対処：kudos を通貨でなく優先度とし、運営が残高を修正可能（前掲規約）。画像1枚ごとに kudos を焼却する "horde tax"（+3）— [dbzer0, 2023-01-07](https://dbzer0.com/blog/tag/kudos/)
- 【二次】タイムバンク：独の8年間縦断研究が中核–周辺構造による "creeping decline" を報告（DOI 10.1007/978-3-030-71147-4_7、認証壁で本文未読）。「約70%が3年以内に消滅」は孫引き。Sardex の債務相殺で純内部債務約25%減（JRFM 13(12):295）も検索要約のみ。

### Inferences
- GPU推論は帯域共有より提供コストが高く、供給が少数者に偏りやすいため、稼げない層・新規者の負債化はより強く出る可能性がある。

### Gaps
- タイムバンク・相互信用の査読研究は一次確認できず。

## 7. 需要側：なぜ非商用・自前を選ぶのか

### Takeaway
open-weight／自前運用の動機は費用・データ統制で、これは自組織内で動かすことで満たされる。学校・大学には商用が無償で入っており、分散型に残る差別化は旧版モデルの維持（再現性）と事業者・法域への非依存に限られる。

### Cited Findings
- 【一次＊】Futurum（企業200社、2026年9月、北米中心、本番利用 N=83）：open-weight 本番運用42%（7月31%）。運用場所は self-managed cloud 46%、on-premises 42%。障壁は security/compliance 審査（パイロットの62%）、セルフホスト費用（50%）、非利用者の52%がスキル不足。別系列511社で戦略の中核とするのは14% — [Futurum, 2026-10-26](https://futurumgroup.com/insights/enterprises-embrace-open-weights-but-infrastructure-sellers-profit-most/)
- 【一次＊】Mozilla（開発者950人超、推進側の資料）："79% of developers use open models, yet only 51% have deployed them in production, versus 63% for closed models"、"Open models now power roughly a third of real-world AI usage, but capture only 4% of the revenue"。理由は cost と privacy — [Mozilla, 2026-07-14](https://blog.mozilla.org/en/mozilla/mozilla-state-of-open-source-ai-report/)
- 【一次】教育向け商用の無償提供："Gemini for Education is also included in all Google Workspace for Education editions free of charge"、"Your data is not human-reviewed or used to train AI models"、18歳未満向けの別体験あり — [Google, 2026-11-30閲覧](https://edu.google.com/ai/gemini-for-education/)。ChatGPT Edu は "An accessible option for universities"（価格非公開）— [OpenAI, 同](https://chatgpt.com/business/education/)。Copilot Chat は "included with eligible Microsoft 365 licenses"（教育向け条件は未確認）— [Microsoft Learn, 同](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)
- 【一次】モデル廃止：予告は "Generally available models: At least 6 months"、preview は "such as 2 weeks"。`gpt-5-2025-08-07` は 2026-12-11 停止（予告 2026-06-11）、`gpt-4`・`gpt-4-turbo`・`gpt-3.5-turbo`・`o1`・`o3-mini` は 2026-10-23 停止。`code-davinci-002`（Codex）は予告 2023-03-20→停止 2023-03-23 — [OpenAI Deprecations, 2026-11-30閲覧](https://developers.openai.com/api/docs/deprecations)
- 【一次＊】再現性："Current practices of commercial model deprecation, however, often remove all access to outdated models"。text-davinci-003 停止（2024-01-04）後は結果の再検証が不能 — [Johnson & Obradovich, Nature Communications, 2024-11-26](https://pmc.ncbi.nlm.nih.gov/articles/PMC11599761/)。"current closed models are generally ill-suited for scientific purposes, with some notable exceptions" — [Michaelov ら, arXiv 2603.26539, 2026-03-27](https://arxiv.org/abs/2603.26539)
- 【二次】検閲耐性：需要を測った調査は見つからず。Hugging Face 上の uncensored／abliterated モデル増加（Sokhansanj 2025 の8,608 repositories、NPR 2026-05-31 の "over 6,000 abliterated models"）は検索要約のみ。なお AI Horde 自身も規約で禁止用途を定めている（前掲、一次）。
- 【二次＊】災害：三井不動産・日立が SLM の「オフライン型災害対策支援システム」を開発・検証（約200棟、発表 2026-04-15）— [Impress Cloud Watch, 2026-04-16](https://cloud.watch.impress.co.jp/docs/news/2101930.html)。【一次＊】源内の熊本地震向け緊急提供（2026-07-29〜09-30）は登録325アカウント・148機関、実行1,305回で、クラウド型 — [デジタル庁, 2026-09-30](https://www.digital.go.jp/news/8ee2e00d-6a81-452a-9191-7796fba0ae77)。自治体によるオフラインLLMの避難所実証は見つからず。

### Inferences
- 他人のノードに推論を委ねる分散型は、データ統制の点で商用の教育向け契約（学習不使用の明示）より弱く、価格でも無償提供に勝てない。
- 通信を前提とする分散網は通信途絶時に機能せず、災害需要は手元で動くローカルモデルが満たす。
- 再現性は open-weight を保存すれば解決し、分散網が価値を持つのは旧版モデルの提供継続を約束できる場合に限られる。

### Gaps
- 日本の個人・組織が非商用AIを選ぶ理由の調査は未確認。

## 8. 商用AIの信頼性（「単一障害点なし」は実需か）

### Takeaway
商用の障害は実在し増えているが、公表稼働率は99.3〜99.97%で、現存するボランティア網の可用性はそれより低い。

### Cited Findings
- 【一次＊】OpenAI（2026年9〜11月）：APIs 99.97%、ChatGPT 99.33%、Codex 99.94% — [status.openai.com, 2026-11-30閲覧](https://status.openai.com/)
- 【一次＊】Claude：2026年11月に "Elevated errors for multiple models" 24分（11-25）、約1時間13分（11-16）など15〜75分級が複数。閲覧時 claude.ai は "Degraded Performance"。稼働率の数値は取得できず — [status.claude.com, 2026-11-30閲覧](https://status.claude.com/)
- 【二次＊】Ookla（米 Downdetector、471日、報告372万件）：大規模障害日は2025年Q1の6日→2026年Q1の51日（Claude 39、Gemini 7、Copilot 3、ChatGPT 2）。"These patterns are making AI a deeper single point of failure than cloud alone"。利用者申告で稼働率ではない — [Broadband Breakfast, 2026-06-10](https://broadbandbreakfast.com/ookla-ai-outages-are-becoming-a-business-reliability-problem.md)

### Inferences
- ChatGPT 99.33% は91日で約14.6時間、API 99.97% は約40分の停止に相当（当方計算）。複数の商用APIへの切替えで大半は回避でき、「単一障害点が無い」だけでは優位にならない。
- AI Horde は稼働を保証せず、Petals の監視サイトは2025年5月から不達、GWDG は予算超過で外部モデルを停止している（前掲）。

### Gaps
- Ookla 原典、同時多発障害（2026-09-03）の一次情報は未確認。

## 未確認・確認できなかった事項（unverified / could not confirm）
- 手続上の制約：Web検索枠（共有200回）と取得枠が途中で尽きた。「＊」の項目は要約ツール経由で、原文の逐語確認をしていない。
- 教育向け商用：Microsoft Copilot の教育機関向け価格・年齢条件（製品ページは404）、ChatGPT Edu の価格・割引、Claude for Education、デジタルハリウッド大学の全学 Claude 提供（検索要約のみ）。
- 公的推論：GWDG の2025–2026年利用者数、Claude Opus 4.6 停止（2026-04-17）、KI:Inferenz.nrw、SURF 自身の資料（AI hub／WiLLMa）、GPT-NL の現状、Swiss AI Initiative の予算額、TAIDE の採用数とライセンス、SEA-LION の公式API、NAIRR の予算額。
- 日本：NII・mdx・ABCI の大学共同推論サービス（存在を確認できず）、LLM-jp の現状、児童生徒の利用率、LGWAN環境での利用割合、三層分離の600自治体調査（@IT 2026-08-25、未読）、ISMAP登録の生成AIサービス、NDL自身の生成AI試行、情報通信白書の個人利用率、前年の市区町村導入率（検索要約間で28.8%と30%が併存）、源内アンケートの短縮実感率（54.4%と54.5%の表記揺れ）。
- ボランティアAI：AI Horde の登録者数・kudos 分布・寄付額・NLnet 助成額・FAQ本文、Petals の公式な終了表明と稼働ノード推移（当方の接続失敗がサイト停止か経路の問題かは切り分け不能）、Kwaai のノード数と資金。
- コモンズ：Tor relay 運営者の動機研究の結果（Huang & Bashir 2016、Neumann & Custura）、Tor 公式統計、Guifi.net の現在値（2019年のみ）、Freifunk・NYC Mesh、Schweik & English、ボランティア計算の動機研究（Nov らは紹介記事のみ）、プラットフォーム協同組合の量的研究。
- クレジット経済：Hales らの "credit squeeze" 原論文、タイムバンクの衰退・「70%消滅」・貯め込みの有無、Sardex／WIR、Capitol Hill Baby Sitting Co-op。Kash 論文の掲載会議名はファイル名からの推定。
- 需要：検閲耐性推論への需要調査（なし）、Venice.ai の利用者数（宣伝値のみ）、uncensored モデル研究の本文、arXiv 2510.25506 の再現結果、Codex 廃止の影響論文数、JSCE の避難所ローカルLLM論文、NRI 報告。
- 信頼性：Ookla 原典、2026-09-03 の同時障害、Claude の稼働率（99.4〜99.54%は二次）。
- public AI 論：AI Now 等による直接批判、Bertelsmann 白書の6段階全文、VPA・Mozilla の報告書本文、Public AI Network 白書本文。
