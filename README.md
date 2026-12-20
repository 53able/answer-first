<img src="assets/icon.svg" width="64" height="64" alt="">

# 「結局どうすればいい？」に、結論と最初の一手で答えるスキル

込み入った相談をAIにすると、論点が長く並ぶだけで、何から手をつければよいかが残らないことがあります。
`conclusion-first-problem-solving` は、Claude Code と Codex に、結論と次の行動を先に答えさせるスキルです。

同じ6つの相談で比べると、評価項目の合格率は、スキルなしで38%、スキルありで82%でした。
6件をモデルが採点した、初期の版での観測値です（Claude Sonnet、effort low、各1回）。効果を保証する数字ではありません。

## 何が変わるか

| | スキルなし | スキルあり |
|---|---|---|
| 冒頭 | 論点や前提の整理から始まる | 「何を、いつまでに、どうするか」から始まる |
| 示された選択肢 | A案かB案かの中で答える | 選択肢の外の案も1つ以上検討する |
| 原因や案の候補 | 候補ごとの論評で終わる | 候補ごとに「何を見れば当たり外れがわかるか」を書く |
| 次の行動 | 「〜を調査する」で止まる | やり方、判定基準、担当、期限まで書く |
| 数字 | もっともらしい値を1つ置く | 式を書き、根拠のない値には「仮置き」「推定」を付ける |
| 長さ | 相談の重さによらず長い | 「手短に」と言えば15行程度に収める |

![相談を受けると7ステップを内部で実行し、回答には結論、成り立つ条件、根拠、次のアクションの4つだけを残す](docs/images/how-it-works.svg)

考える手順は、問題定義、分解、優先順位付け、作業計画、分析、統合、ストーリー化の7ステップです。
7ステップは必ずすべて通りますが、途中の過程は回答に書きません。回答に残るのは、判断と行動に使うものだけです。

## インストール

[skills CLI](https://github.com/vercel-labs/skills) で入れます。

```bash
# Claude Code と Codex の両方に入れる
npx skills add 53able/conclusion-first-problem-solving --skill conclusion-first-problem-solving -a claude-code -a codex

# ユーザー全体で使う場合は -g を付ける
npx skills add 53able/conclusion-first-problem-solving --skill conclusion-first-problem-solving -a claude-code -a codex -g
```

## 使い方

相談文の前に、スキルを名前で呼びます。

| エージェント | 呼び方 |
|---|---|
| Claude Code | `/conclusion-first-problem-solving 月次解約率が半年で1.2%から2.1%に上がった。何から手をつけるべきか` |
| Codex | `$conclusion-first-problem-solving 月次解約率が半年で1.2%から2.1%に上がった。何から手をつけるべきか` |

名前で呼ぶのには理由があります。相談系の質問では、エージェントがスキルを使わずに直接答えることが多く、自動では呼ばれにくいためです。

向いている相談は、答えが1つに決まらないものです。たとえば、障害の原因の切り分け、受けるか断るかの判断、部門間の対立、投資方針などです。
1つの関数のバグ修正や事実の調べもののように、手順がはっきりした作業には向きません。

## どのモデルで使うか

普段は **Sonnet の effort low** を勧めます。誤りが高くつく判断では、**Fable の effort high** を勧めます。

12通りの組み合わせを、2つの採点者（Fable と Codex の Astra）で実測しました。
Fable の3種が上位を占め、Sonnet low は費用が Fable high の約5分の1で、意思決定マトリクスでは同点の首位でした。
Haiku は、必須項目をほぼ通過しませんでした。

![合格率と1回答あたりの費用。Fable の3種が上位で、Sonnet low は費用が Fable high の約5分の1。Haiku は費用がほぼかからないが合格率は63〜72%](docs/images/model-quality-cost.svg)

計測の方法、全組み合わせの数値、意思決定マトリクスは [docs/model-performance.md](docs/model-performance.md) にあります。
Codex のモデル（GPT 系）に回答させる計測は、していません。Astra は採点にだけ使いました。

## 限界

- **専門家の判断の代わりにはなりません。** 法務、医療、税務、投資、労務などの判断は、回答を材料の1つとして使い、専門家に確認してください。回答に基づく判断の責任は、利用者にあります。
- **計算の誤りは残ります。** 検算なしでは、計算・日付・論理の誤りを含む回答が31〜47%ありました（36回答を2回測定）。スキルは、数値や日付を含む回答を別の呼び出し（サブエージェント）に検算させてから出します。これで17%まで減りましたが、ゼロにはなりません。費用と時間は、およそ2倍です。サブエージェントを起動できない環境での効果は、測っていません。
- **「仮置き」の数字は根拠のない目安です。** 印が付いているだけで、妥当性は保証されません。
- **評価は小さな標本です。** 6つの相談を、モデルが採点した結果です。あらゆる相談で同じ効果が出るとは限りません。

## 構成

```
skills/conclusion-first-problem-solving/
  SKILL.md                 手順の本体
  references/
    modes.md               問題タイプ別の深さ
    toolkit.md             ロジックツリーの型と分析手法
    output-template.md     回答の形式
    verification.md        回答の検算と修正の手順
docs/model-performance.md  モデル別の性能と意思決定マトリクス
evals/cases.json           評価に使った6つの相談と13の評価項目
```

## 着想

問題解決を7つのステップで進め、問題の性質に合わせて各ステップの深さを変える考え方は、Charles Conn と Robert McLean の著書『Bulletproof Problem Solving』（Wiley、2018年）から着想を得ています。
このスキルは著者・出版社と関係がなく、承認も受けていません。スキルの文章は独自に書いたものです。

## ライセンス

[MIT](LICENSE)

Created in [T3 Code](https://t3.codes).
