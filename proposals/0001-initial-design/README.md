# 提案 0001：分散型AIプロジェクトの研究・事業開発構造

- 状態：**提案**（採否は未定。採用された部分は `decisions/DEC-0001` に記録してから正本の場所へ移す）
- 作成日：2026年11月30日
- 範囲：設計、調査、計画の策定まで。実装、ブロックチェーンの構築、トークンの発行は含まない

## 前提とした解釈

- 成果物17点は、承認前の提案として、この1つのディレクトリにまとめた。提案しているディレクトリ構造そのものは、まだ作っていない。
- 法制度は日本を主たる法域として調べた。法的助言ではなく、専門家に相談する前の論点整理である。
- 調査は一次情報の確認を原則としたが、利用上限のため途中で打ち切った領域がある。確認できなかった事項は、各調査メモの末尾と [04](./04-prior-work.md) に明記した。

## ラベルの凡例

依頼文の指示に従い、すべての文書で次のラベルを使って、確かさの違うものを区別する。

| ラベル | 意味 | 依頼文の区分 |
|---|---|---|
| 【事実】 | 一次情報を開いて確認した事実。出典を付す | 確認済みの事実 |
| 【二次】 | 二次情報（報道、当事者の発表、第三者の集計）でのみ確認できたこと | 確認済みの事実（確度は低い） |
| 【方針】 | 依頼文で示された暫定的な方針 | 暫定的な方針 |
| 【仮説】 | 未検証の仮説。検証方法と反証条件を伴う | 未検証の仮説 |
| 【未決】 | 未決定の事項 | 未決定事項 |
| 【提案】 | この提案の作成者（Claude）からの提案。採否は未定 | あなたからの提案 |
| 【推測】 | 確認済みの数値からの導出や見積もり。測定値ではない | — |
| 【不明】 | 調べたが確認できなかったこと | — |

## 成果物の一覧

| # | 成果物 | ファイル |
|---|---|---|
| 1 | プロジェクトの構想に対する批判的評価 | [01-critical-assessment.md](./01-critical-assessment.md) |
| 2 | ミッション・ビジョン・設計原則の整理 | [02-mission-principles.md](./02-mission-principles.md) |
| 3 | 技術的・経済的・事業的論点の全体像 | [03-issue-map.md](./03-issue-map.md) |
| 4 | 先行研究と既存プロジェクトの初期調査 | [04-prior-work.md](./04-prior-work.md)（詳細は 04a、04b、04c） |
| 5 | 本プロジェクトの研究上の独自性に関する評価 | [05-originality.md](./05-originality.md) |
| 6 | 研究課題と検証すべき仮説の体系 | [06-research-questions.md](./06-research-questions.md) |
| 7 | 技術アーキテクチャの候補と比較 | [07-architecture.md](./07-architecture.md) |
| 8 | 報酬設計の研究ロードマップ | [08-reward-roadmap.md](./08-reward-roadmap.md) |
| 9 | 事業開発の仮説検証ロードマップ | [09-business-roadmap.md](./09-business-roadmap.md) |
| 10 | 推奨するリポジトリ構造と各ディレクトリの責務 | [10-repository-structure.md](./10-repository-structure.md) |
| 11 | AIエージェントを活用した開発体制 | [11-agent-operating-model.md](./11-agent-operating-model.md) |
| 12 | 最初の30日間および90日間のロードマップ | [12-roadmap-30-90.md](./12-roadmap-30-90.md) |
| 13 | 初期実験の具体的な設計 | [13-experiment-design.md](./13-experiment-design.md) |
| 14 | 追加購入が必要な機材の有無 | [14-equipment.md](./14-equipment.md) |
| 15 | 技術・経済・法制度上のリスク | [15-risks.md](./15-risks.md) |
| 16 | プロジェクトの中止・方向転換を判断する基準 | [16-kill-pivot-criteria.md](./16-kill-pivot-criteria.md) |
| 17 | 今後意思決定すべき論点の優先順位 | [17-founder-decisions.md](./17-founder-decisions.md) |

付録：

- [appendix/templates/](./appendix/templates/)：研究課題、仮説、実験計画、知見、決定、事業仮説、出典メモ、実行記録の雛形
- [appendix/AGENTS.draft.md](./appendix/AGENTS.draft.md)：AGENTS.md の草案
- [research-notes/](./research-notes/)：調査メモ8本（出典、日付、確認状態つき）

## 読む順番

時間が限られる場合は、次の順を勧める。

1. [01 批判的評価](./01-critical-assessment.md)：構想のどこが成り立ち、どこが成り立たないか
2. [17 意思決定すべき論点](./17-founder-decisions.md)：いま決めてほしいこと
3. [12 ロードマップ](./12-roadmap-30-90.md) と [16 中止・方向転換の基準](./16-kill-pivot-criteria.md)：何を確かめ、結果でどう分岐するか
4. [13 実験設計](./13-experiment-design.md)：最初の1か月に実際に行うこと

残りは、該当する論点を検討するときに参照する文書である。
