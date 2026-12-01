# 10. 推奨するリポジトリ構造と各ディレクトリの責務

> ラベルの意味は [README](./README.md#ラベルの凡例) を参照。この文書の構造案はすべて【提案】であり、採否は DEC-0001 として記録するまで確定しない。

## 10.1 設計の考え方

リポジトリに置くものを、性質の違う5つの層に分ける。層ごとに「誰が書けるか」「あとから書き換えてよいか」が違うので、混ぜると研究ノートと事業戦略が互いを汚染する。

| 層 | 問い | 書き換え | 該当ディレクトリ |
|---|---|---|---|
| 規範 | 何のためにやるのか | 人間の承認が必須 | `charter/` |
| 認識の台帳 | 何を問い、何を信じ、何が分かったか | 状態を更新する。過去の判定は消さない | `research/` `business/hypotheses/` |
| 証拠 | それをどう確かめたか | 追記のみ。生データと事前登録は改変しない | `experiments/` `business/customer-discovery/` |
| 構築物 | 何を設計し、作っているか | 自由に改訂する | `engineering/` `economics/` |
| 決定と計画 | 何を決め、次に何をするか | 決定は置き換え（supersede）で更新する | `decisions/` `roadmap/` `governance/` |

そのうえで、次の5つの規則を置く。

1. **知識はファイル、作業はIssue。** 「何が分かっているか・何を決めたか」はリポジトリ内のファイルを正本とする。「次に何をするか・誰がやっているか」はGitHub Issuesを正本とする。エージェントはファイルを読めば文脈を復元でき、会話の記憶に依存しない。
2. **1つの事柄に正本は1つ。** ほかの場所からはIDで参照し、内容を写さない。写すと必ずずれる。
3. **証拠は不変、解釈は改訂可能。** 生データと事前登録した実験計画は追記のみとする。解釈（知見）は、新しい証拠が出たら置き換える。
4. **孤立した成果物を作らない。** 実装タスクは必ず実験か決定に紐づく。実験は必ず仮説に、仮説は必ず研究課題に紐づく。紐づけ先のない実装は「独自開発そのものが目的」になっている兆候なので、着手しない。
5. **決まっていないものの置き場を先に作らない。** ディレクトリは決定の結果として作る。空の `protocol/` や `node/` を先に置くと、独自プロトコルや独自ノードを作ることが既定路線に見えてしまう。

## 10.2 たたき台からの変更点

| たたき台 | 提案 | 理由 |
|---|---|---|
| `vision/` と `docs/` | `charter/` に統合し、`docs/` は置かない | `docs/` は境界が曖昧で、置き場に迷ったものが集まる。規範（ミッション、原則、用語、やらないこと）だけを独立させる |
| `research/research-questions/` | `research/questions/` | 名称の短縮のみ |
| `engineering/` の `protocol/` `node/` `inference/` `observability/` | 当面作らない。`architecture/` `harness/` `firmware/` から始める | アーキテクチャが未決定（規則5）。既存ソフトウェアで足りる可能性が高い領域の置き場を先に作らない |
| `economics/contribution/` と `redundancy/` | `economics/valuation/` に統合 | 冗長性は貢献評価の一部として同じ評価関数で扱う方針を提案しているため（[08](./08-reward-roadmap.md)） |
| `economics/incentives/` | `economics/reward/` | 依頼文の4論点（原資・総量・配分・調整）をそのまま文書の単位にする |
| （なし） | `economics/participant/` を追加 | 参加者側の採算を、報酬設計とは別の分析として扱うという方針に対応 |
| `business/business-model/` と `financial-model/` | `business/model/` に統合 | 初期は1〜2文書で足りる |
| （なし） | `business/hypotheses/` を追加 | 事業仮説を研究仮説とは別の台帳・別の合格基準で管理する |
| `governance/` | 中に `decision-rights.md` `legal/` `safety-and-consent/` `network/` | プロジェクト自体の統治（今すぐ必要）と、ネットワークの統治（優先度を下げた論点）を分ける |
| `datasets/` | 置かない。入力は `benchmarks/`、出力は `experiments/*/runs/` | 現段階の「データ」は標準ワークロードと測定結果の2種類しかない。外部参加者のデータを扱う段階になったら、公開リポジトリの外に置き場を設計する |
| `benchmarks/` | 維持。指標の定義と標準ワークロードの正本 | 実験間で物差しを揃えるため |
| `tests/` | 置かない | コードのテストはコードの隣に置く。複数コンポーネントの結合テストが必要になったら追加する |
| `decisions/` | 維持。技術に限らず全領域の決定を記録 | 決定の根拠を横断的に追えるようにする |
| （なし） | `proposals/` を追加 | 今回のような、まとまった提案の置き場。採否は `decisions/` に記録する |
| `roadmap/` | 維持。`gates/` `open-questions.md` `risks.md` を置く | 計画、未解決論点、リスクを一か所で見られるようにする |
| （なし） | `tools/` を追加（中身は必要になってから） | IDとリンクの検査、雛形生成 |

## 10.3 提案するディレクトリ構成

```
orochi/
├── README.md                  # 入口。現在のフェーズ、読む順番、直近のゲート判定
├── AGENTS.md                  # 全エージェント共通の作業規約（正本）
├── CLAUDE.md                  # 「@AGENTS.md」の取り込みと、Claude Code固有の補足だけ
├── charter/                   # 規範
│   ├── mission.md             #   ミッションとビジョン
│   ├── principles.md          #   設計原則、優先順位、原則が衝突したときの解き方
│   ├── non-goals.md           #   当面やらないこと
│   └── glossary.md            #   用語集（2種類の「トークン」の区別など）
├── research/                  # 認識の台帳
│   ├── questions/             #   RQ-n.md
│   ├── hypotheses/            #   H-nnn.md
│   ├── findings/              #   F-nnn.md
│   ├── literature/
│   │   ├── references.bib     #     出典の正本
│   │   ├── notes/             #     <citekey>.md（何が実証されたか、確認状態）
│   │   └── surveys/           #     領域ごとの調査まとめ
│   └── methodology/           #   事前登録、測定と統計の方針、再現性チェックリスト
├── experiments/               # 証拠。1実験1ディレクトリ
│   └── EXP-01-mac-baseline/
│       ├── protocol.md        #     事前登録した計画。実行後は改変せず、修正は追記する
│       ├── config/            #     実行設定
│       ├── scripts/           #     この実験専用のスクリプト
│       ├── runs/<run-id>/     #     manifest.json、生ログ、測定値
│       ├── analysis/          #     解析コードと図表（再生成できるもの）
│       └── report.md          #     結果報告
├── benchmarks/                # 共通の物差し
│   ├── metrics.md             #   指標の定義と測り方
│   ├── workloads/             #   標準プロンプト集、負荷パターン、故障シナリオ
│   └── models.yaml            #   使用モデルの目録（取得元、リビジョン、ハッシュ、ライセンス）
├── engineering/               # 構築物（設計文書と再利用コード）
│   ├── architecture/          #   候補アーキテクチャ、比較、脅威モデル
│   ├── harness/               #   測定ハーネス（複数の実験で再利用するもの）
│   └── firmware/              #   ESP32（ESP-IDF）
├── economics/                 # 経済設計
│   ├── valuation/             #   貢献と冗長性の評価関数（定義、性質、反例）
│   ├── reward/                #   原資、総量、配分、調整の設計案
│   ├── participant/           #   参加者側の採算（電気代、通信費、消耗）
│   ├── tokenomics/            #   譲渡できるトークンを出す場合の検討（当面は検討のみ）
│   └── simulation/            #   シミュレーションの再利用コード
├── business/                  # 事業仮説の台帳と検証
│   ├── hypotheses/            #   BH-xnn.md
│   ├── customer-discovery/    #   INT-nnn.md（同意取得済み、匿名化済みの要約）
│   ├── market/
│   ├── competitors/
│   └── model/                 #   事業モデルと財務モデル
├── governance/                # ルール
│   ├── decision-rights.md     #   人間が承認する事項、エージェントが自律で進める事項
│   ├── legal/                 #   法制度メモ（法域、確認日、確認状態を必ず付す）
│   ├── safety-and-consent/    #   参加者の同意、データ保護、安全な運用
│   └── network/               #   将来のネットワーク統治（当面は論点メモのみ）
├── decisions/                 # DEC-nnnn.md（全領域共通の意思決定記録）
├── proposals/                 # まとまった提案。採否は DEC に記録する
├── roadmap/
│   ├── roadmap.md             #   フェーズとゲート
│   ├── gates/                 #   GATE-n.md（判定基準と判定結果）
│   ├── open-questions.md      #   未解決論点の台帳（OQ-nnn）
│   └── risks.md               #   リスク台帳（RISK-xnn）
├── tools/                     # リポジトリ運用ツール
├── .github/                   # Issueフォーム、PRテンプレート、ワークフロー
└── .claude/                   # agents/、skills/、rules/、settings.json
```

## 10.4 各ディレクトリの責務

| ディレクトリ | 置くもの | 置かないもの | 変更の承認 |
|---|---|---|---|
| `charter/` | ミッション、原則、用語、やらないこと | 設計案、計画、調査結果 | 人間 |
| `research/questions/` | 研究課題の定義、範囲、依存関係、現在の状態 | 実験手順、結果の数値 | 人間（追加・統合・廃止） |
| `research/hypotheses/` | 仮説、予測、反証条件、判定の履歴 | 生データ | 登録は人間、起草はエージェント |
| `research/findings/` | 実験から確定した知見と、どの仮説をどう判定したか | 事業上の含意（別欄に分け、別の担当が書く） | 人間 |
| `research/literature/` | 出典の正本、出典ごとのメモ、領域別まとめ | 出典のない主張 | レビュー後にエージェントが追加可 |
| `research/methodology/` | 事前登録の規則、測定と統計の方針 | 個別実験の計画 | 人間 |
| `experiments/` | 計画、設定、生データ、解析、報告 | 複数実験で使い回すコード（`engineering/` へ） | 計画の登録は人間、実行はエージェント可 |
| `benchmarks/` | 指標定義、標準ワークロード、モデル目録 | 測定結果 | 人間（定義の変更は全実験に影響する） |
| `engineering/` | 設計文書、再利用コードとそのテスト | 1回限りの実験スクリプト | PRレビュー |
| `economics/` | 評価関数、報酬設計案、採算分析、シミュレーションコード | シミュレーションの実行結果（`experiments/` へ） | PRレビュー |
| `business/` | 事業仮説、匿名化した聞き取り要約、市場と競合の分析、事業モデル | 個人を特定できる聞き取り記録の原本 | 仮説の判定は人間 |
| `governance/` | 意思決定権限、法制度メモ、同意と安全の方針 | 法的助言として扱う文書（専門家の確認前は「メモ」） | 人間 |
| `decisions/` | 決定、検討した選択肢、根拠、見直す条件 | 議論の経過（Issueに残す） | 人間 |
| `roadmap/` | フェーズ、ゲート、未解決論点、リスク | 個々の作業タスク（Issueへ） | ゲート判定は人間 |

`engineering/` と `economics/` が設計の置き場、`research/` が「それについて何を信じ、何が分かったか」の置き場という分担になる。たとえば冗長性の評価関数は次のように分かれる。

| 内容 | 置き場 |
|---|---|
| 評価関数の定義と数式 | `economics/valuation/redundancy.md` |
| 「この関数で配置が改善する」という仮説 | `research/hypotheses/H-501.md` |
| シミュレーションのコード | `economics/simulation/` |
| シミュレーションの実行と結果 | `experiments/EXP-08b-1-allocation/` |
| 確定した知見 | `research/findings/F-0xx.md` |
| それを受けた採用判断 | `decisions/DEC-00xx.md` |

## 10.5 ID体系と状態

| 種別 | ID | 状態の遷移 |
|---|---|---|
| 研究課題 | `RQ-1` | active → refined / parked / closed |
| 研究仮説 | `H-101`（先頭の桁がRQ番号） | draft → registered → testing → supported / refuted / inconclusive → superseded |
| 実験 | `EXP-01` | planned → registered → running → analysed → reported |
| 知見 | `F-001` | draft → reviewed → accepted → superseded |
| 決定 | `DEC-0001` | proposed → accepted / rejected → superseded |
| 事業仮説 | `BH-S01`（S供給、D需要、C競争優位、E経済性・法制度） | untested → testing → validated / invalidated / inconclusive |
| 聞き取り記録 | `INT-001` | — |
| 未解決論点 | `OQ-001` | open → promoted（RQ、H、BH、DECのいずれかへ）/ closed |
| リスク | `RISK-T01`（T技術、E経済、L法制度、P運営） | open → mitigated / accepted / closed |
| ゲート | `GATE-1` | pending → decided |
| 出典 | citekey（例 `borzunov2023petals`） | verified-primary / secondary-only / unverified |

各ファイルの先頭にYAMLのフロントマターを置き、リンクは**上流だけ**を書く。

```yaml
---
id: H-102
title: 遅いノードを推論の経路に加えると、処理量はそのノードの処理率に律速される
type: hypothesis
rq: RQ-1
status: registered
tested_by: [EXP-02]
depends_on: [H-101]
registered: 2026-12-10
---
```

- 仮説は `rq` を、実験は `tests`（仮説）を、知見は `from`（実験）と `verdicts`（仮説ごとの判定）を、決定は `based_on`（知見、出典、事業仮説）を書く。
- 逆方向の一覧（この仮説を検証した実験はどれか、など）は手で維持せず、ツールで生成する。ツールができるまでは各ディレクトリの `README.md` に小さな表を手で置く。
- IDは名前であり、意味を持たせすぎない。仮説を別のRQに付け替えてもIDは変えず、`rq` だけを直す。

雛形は [appendix/templates/](./appendix/templates/) に草案を置いた（研究課題 `RQ.md`、仮説 `H.md`、実験計画 `EXP-protocol.md`、知見 `F.md`、決定 `DEC.md`、事業仮説 `BH.md`、聞き取りの記録 `INT.md`、出典メモ `source-note.md`、実行記録 `manifest.json`）。採用後は、書く場所の隣（各ディレクトリの `_template.md`）に移す。

## 10.6 ご要望の仕組みへの対応

### 研究課題と実装タスクの関連付け

- Issueフォームに必須欄「何のための作業か」を設け、`EXP-02` や `DEC-0003` のようなIDを書かせる。題名の先頭にも `[EXP-02]` を付ける。
- GitHub Projectsにカスタム項目 `RQ` と `Gate` を置き、RQ別、ゲート別の表示を作る。
- `engineering/` の各ディレクトリは `README.md` の冒頭に「どの決定で作られたか」を書く。書けないディレクトリは作らない。

### 仮説と実験結果の関連付け

- 仮説は**実験の前に**予測と反証条件を書いて `registered` にする。
- 実験計画（`protocol.md`）は、検証する仮説、測定項目、判定に使う閾値、試行回数を含めて登録する。
- 知見（`F-nnn`）は、登録済みの反証条件に照らした判定を仮説ごとに書く。
- 結果を見たあとで基準を変えたい場合は、元の記述を消さずに `amendments` として理由つきで追記する。この追記はレビュー対象とする。

### 技術的な意思決定の記録

- `DEC-nnnn.md` に、背景、検討した選択肢、決定、根拠（知見や出典のID）、影響、**見直す条件**を書く。
- 「見直す条件」を必須にするのは、暫定的な決定が既成事実になるのを防ぐためである。
- 技術に限らず、研究方法、事業、統治の決定も同じ形式で記録し、`domain` で区別する。

### 事業仮説の検証状況の管理

- `BH-xnn.md` に、仮説、検証方法、**検証前に決めた合格基準**、証拠（`INT-nnn` や `F-nnn`）、状態を書く。
- `business/README.md` に状態の一覧表を置く。ゲートごとに更新する。
- 研究仮説とは台帳も合格基準も分ける。研究で「支持された」ことは、事業仮説の証拠の1つにはなるが、事業仮説の合格を意味しない。

### 実験データの保存とバージョン管理

10.7節に詳述する。

### 先行研究の引用・出典管理

10.8節に詳述する。

### 未解決論点の管理

- `roadmap/open-questions.md` に1行1論点の表で置く。項目は、ID、論点、領域、なぜ重要か、何を止めているか、決め方（実験、調査、人間の判断）、期限またはゲート、状態とする。
- 論点が具体化したら、研究課題、仮説、事業仮説、決定のいずれかに昇格させ、表には昇格先のIDを残す。
- 議論が必要なものはIssueを立て、表からリンクする。50行を超えたら領域別に分割する。

### AIエージェント間の作業分担

- 共通の規約は `AGENTS.md` に、役割ごとの書き込み範囲は `governance/decision-rights.md` に置く。詳細は [11](./11-agent-operating-model.md)。
- 役割の定義はリポジトリ内のファイルとし、特定のツールの記憶機能に依存しない。

### 開発タスクの依存関係の管理

- 作業の依存はGitHubのIssue依存関係（blocked by / blocking）と子Issueで表す。
  - 【事実】Issue依存関係は2025年8月21日に一般提供になった（[GitHub Changelog](https://github.blog/changelog/2025-08-21-dependencies-on-issues/)）。
  - 【事実】子Issue（sub-issues）とIssue typesは2025年4月に一般提供になった（[GitHub Changelog](https://github.blog/changelog/2025-04-09-evolving-github-issues-and-projects/)）。
- ゲートはマイルストーンとして表す。
- 知識の依存（この仮説はあの仮説の結果に依存する、など）はフロントマターの `depends_on` に書き、`roadmap/roadmap.md` に依存関係の図を置く。

### 実験・研究結果から事業戦略へのフィードバック

- 知見のフロントマターに `affects`（影響を受ける事業仮説、決定、リスク）を必須で書く。影響がなければ「なし」と明記する。
- ゲートごとに `roadmap/gates/GATE-n.md` を書く。新しい知見、事業仮説の状態の変化、それを受けた決定、ロードマップの変更を1か所にまとめる。
- **順序を固定する。** まず研究上の判定を、登録済みの基準だけで確定させる。事業上の含意はそのあとで、別の担当が別の欄に書く。事業に都合のよい解釈が研究上の判定に混入するのを防ぐためである。

## 10.7 実験データの保存とバージョン管理

**実行ごとの記録。** 実行IDは `YYYYMMDD-HHMMSS-<gitの短縮ハッシュ>` とし、`runs/<run-id>/manifest.json` に次を記録する。

| 項目 | 内容 |
|---|---|
| 実験 | 実験ID、`protocol.md` のコミットハッシュ |
| 機材 | 機種、チップ、メモリ、OSのバージョン、電源、測定器と校正の有無 |
| ソフトウェア | 推論ランタイムのコミット、ビルドオプション、ハーネスのコミット |
| モデル | `benchmarks/models.yaml` のキー、リビジョン、SHA-256、量子化 |
| ワークロード | `benchmarks/workloads/` のID |
| 環境 | 室温、同時に動いていたプロセス、ネットワーク条件 |
| 実行 | 開始と終了の時刻、実行者（人間かエージェントか）、計画からの逸脱 |

**生データと派生データ。** 生ログは追加のみとし、コミット後は変更しない。図表や集計は `analysis/` のスクリプトから再生成できる状態を保つ。

**容量の方針。**

- 1ファイル10MB以下、1実験でおよそ50MB以下なら、圧縮したテキスト（CSV、JSONL）のままGitに入れる。
- それを超えるもの（高頻度の電力波形など）は、集計値と要約をGitに入れ、原本は外部ストレージに置いてSHA-256を `manifest.json` に記録する。
- モデルの重みはコミットしない。`benchmarks/models.yaml` から参照する。
- 【事実】GitHubは50MiBを超えるファイルに警告を出し、100MiBを超えるファイルを拒否する（[GitHub Docs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)）。
- 【未決】Git LFSやDVCの導入は、最初の実験が上の方針を超えた時点で決める。初日には入れない。DVCは2025年11月にlakeFSが取得し、オープンソースとして継続すると発表されている（【事実、当事者の発表】[lakeFS](https://lakefs.io/blog/lakefs-acquires-dvc/)）。Git LFSの無料枠は今回確認できていない（【不明】）。

**個人データ。** 初期実験は自分の機材だけで閉じているので、個人データは発生しない。聞き取りの記録は実験データとは別に扱い、10.10節の規則による。外部の参加者が加わる段階では、参加者のデータをこのリポジトリに入れず、置き場と同意の取り方を先に `governance/safety-and-consent/` で決める。

## 10.8 出典管理

- `research/literature/references.bib` を唯一の正本とする。論文以外（リポジトリ、公式文書、法令、ブログ）も `@misc` で登録し、URLと閲覧日を必ず入れる。
- 出典ごとに `notes/<citekey>.md` を作り、次を書く。
  - 確認状態：`verified-primary`（一次情報を読んだ）、`secondary-only`（二次情報のみ）、`unverified`
  - 査読の有無、閲覧日、アーカイブURL
  - **実証されたこと**と**主張にとどまること**の区別。数値には条件（モデル、量子化、機材、ネットワーク）を付ける
  - 本プロジェクトへの含意と、再利用できる部分
- 知見、決定、事業仮説、規範の文書で外部の事実に触れるときは、citekeyを付ける。
- `unverified` の出典だけを根拠にした決定は認めない。
- エージェントが出典を追加するときは、そのセッションで一次情報を開いて確認し、閲覧日を記録する。レビュー担当は、決定の根拠になっている出典を全件、それ以外を抜き取りで開き直す。存在しない論文や数値の混入は、この手順で止める。

## 10.9 GitHub側の設定

| 項目 | 内容 |
|---|---|
| ラベル | `domain:research` `domain:engineering` `domain:economics` `domain:business` `domain:governance`、`type:experiment` `type:build` `type:survey` `type:analysis` `type:decision` `type:review`、`needs:human-decision`、`needs:review` |
| Issueフォーム | 作業、実験、決定の依頼、未解決論点の4種 |
| PRテンプレート | 関連ID、変更した層、ラベル（事実、仮説など）の確認、データを足した場合は `manifest.json` の有無、レビュー担当の所見 |
| ブランチ保護 | `main` へはPR経由のみ |
| CODEOWNERS | `charter/` `decisions/` `governance/` `roadmap/gates/` `research/findings/` `benchmarks/metrics.md` は人間の承認を必須にする |
| CI | 当初は入れない。実験を2〜3回まわして、実際に起きた不整合（リンク切れ、ID違い、生データの書き換え）から順に検査を足す |

## 10.10 公開範囲と機微情報

【事実】このリポジトリは、2026年11月30日時点で公開設定である。

【未決】今後も公開のまま進めるか、非公開にするか、一部だけを公開するかは未決定である（[17](./17-founder-decisions.md)）。

どちらに決めても困らないよう、次を最初から守ることを提案する。

- 聞き取りの原本（氏名、所属、連絡先を含むもの）はリポジトリに入れない。入れるのは匿名化した要約（`INT-nnn`）だけにする。要約には、匿名化を確かめた人と日付を残す（雛形は [INT.md](./appendix/templates/INT.md)、同意の説明文の草案は [appendix/interview-consent.draft.md](./appendix/interview-consent.draft.md)）。
- 法制度メモには、専門家の確認を受けていない旨を明記する。
- 認証情報、APIキー、機器の識別子は入れない。

## 10.11 段階的な導入

構造を一度に全部作ると、構造の維持が仕事になる。採用された場合の導入順を次のように提案する。

| 時期 | 作るもの |
|---|---|
| 採用の当日 | `README.md` `AGENTS.md` `CLAUDE.md`、`charter/` の4文書、`research/questions/` `research/hypotheses/` `research/literature/`、`decisions/DEC-0001`（この構造の採用）、`roadmap/` の3文書、`benchmarks/metrics.md` |
| EXP-00の開始時 | `experiments/EXP-00-…/`、`engineering/harness/`、`research/methodology/` |
| EXP-03の開始時 | `engineering/firmware/` |
| 評価関数の検討開始時 | `economics/valuation/` `economics/simulation/` |
| 聞き取りの開始時 | `business/hypotheses/` `business/customer-discovery/`、`governance/safety-and-consent/` の最小版（聞き取りの同意の説明文と、記録の方針。草案は [appendix/interview-consent.draft.md](./appendix/interview-consent.draft.md)） |
| 外部の参加者や資金が関わる前 | `governance/legal/`、`governance/safety-and-consent/` の残り（参加者の同意、データ保護、安全な運用） |
| IDが50件を超えるか、リンク切れが初めて起きたとき | `tools/` とCI |

今回の提案パッケージ自体は `proposals/0001-initial-design/` に置いている。採用後は、内容を上の正本の場所へ分解して移し、このパッケージは経緯の記録として残す。

## 10.12 単一リポジトリか複数リポジトリか

当面は単一リポジトリを提案する。ID参照が1つのリポジトリ内で完結し、エージェントが1回のチェックアウトで全体を読めるためである。

次のいずれかが起きたら分割を検討する。

- ファームウェアやノードのソフトウェアに外部の貢献者が現れる、またはリリースを切る必要が出る。
- 公開する部分と非公開にする部分を分ける必要が出る（研究とコードは公開、事業と法務は非公開、など）。
- 実験データでリポジトリが重くなる。
