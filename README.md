# Mobile Onboarding

モバイルアプリの初回オンボーディングを設計し、実装するためのスキルです。アプリの内容とコンセプトを深く理解した上で、ページ形式で「何のためのアプリか」と「基本的な使い方（スリーステップ）」を伝え、ワクワクしながら早く使いたいと思わせる初回体験をつくります。

## このスキルが守ること

| 原則 | 具体的なルール |
| --- | --- |
| 1ページ1主張 | 1画面に言いたいことを2つ以上載せない。ページ枚数は増えてよい。詰め込むより割る |
| コンセプトから作る | アプリの内容を読まずにページ案を作らない。コンセプトを一文で言えない場合は、候補を作って確認してから進める |
| スリーステップで使い方を届ける | 基本的な使い方はちょうど3ステップ、1ステップ1ページで示す |
| 見せて、参加させる | アニメーションは意味がある場合だけ使う（内容を伝える／操作に反応して褒める／注意を誘導する／つながりと状態を示す）。意味のない装飾アニメーションは付けない。質問と結果は別ページに分け、質問ページに「次へ」は置かず、選択で自動で結果へ進む。答えは後の内容や初期設定に反映する |
| 選ばせて、ぴったりで返す | 悩みや希望を原則3択（具体的な2つ＋逃げ道）で選ばせ、選んだ言葉を映して「そんなあなたにはこのアプリがぴったり」と宣言する。宣言後の価値の並びも選択に合わせて変える |
| 押したら、褒める | 意味のある押下には、強さ3段階で返す。アニメーションと触覚は全段階で必須、称賛の文は中と大で必須（小では受け取りの印でよい） |
| テンポよく、早く本体へ | スキップを常に見せ、説明で終わらず本体の最初の小さな成功へつなぐ。進捗は窓ドット（最大5つ表示）で示し、総ページ数を数えさせない |

## 達成したい4つ

1. 何のためのアプリかがわかること
2. 基本的な使い方がスリーステップでわかること
3. ワクワクすること
4. 早くアプリを使いたいと思わせること

## インストール

このリポジトリを取得し、`skills/mobile-onboarding-design-skill` フォルダをスキルディレクトリへコピーしてください。

- Codex の場合は通常 `~/.codex/skills/` へコピーします。同名の既存スキルがある場合は、内容を確認してから置き換えてください。スキル一覧を更新するには、セッションの再起動が必要な場合があります。`SKILL.md` 冒頭の frontmatter（name / description）が Codex 側の登録情報になります。呼び出し名はフォルダ名と同じ `mobile-onboarding-design-skill` です。
- Muse の場合は `~/workspace/custom-skills/mobile-onboarding-design-skill/` へコピーします。Muse 側ではメタデータを `skill.yaml` が担うため、取り込み時に frontmatter を外し、出典（版数を含む）の行を冒頭へ付けます。本文の内容は同一に保ちます。

## 使い方

対象アプリと、希望する範囲（設計まで、実装まで）を添えて依頼します。

> `$mobile-onboarding-design-skill` を使って、このアプリのオンボーディングを作って。まずはコンセプトの読み取りとページ地図まで。

> `$mobile-onboarding-design-skill` を使って、既存のオンボーディングを見直して。1ページ1主張、スリーステップ、インタラクションを入れて、実装と検証まで進めて。

## 内容

- `skills/mobile-onboarding-design-skill/SKILL.md` — スキルの入口（依頼の範囲、絶対のルール6つ、原則、衝突時の優先順位と削る順番、手順）。140行前後に保つ
- `skills/mobile-onboarding-design-skill/references/choice-and-match.md` — 悩み・希望の選択、マッチ宣言、インタラクション、試し操作、「あとで試す」の詳細
- `skills/mobile-onboarding-design-skill/references/reactions.md` — 押したら褒める（3段階、称賛、反応と次ページの順番、触覚）。時間の数値は初期値
- `skills/mobile-onboarding-design-skill/references/implementation.md` — 実装、アクセシビリティ、プライバシー、計測、多言語
- `skills/mobile-onboarding-design-skill/references/market-patterns.md` — 市場の実例から得た型（流派、王道フローの骨格、場面別の型、課金まわり）
- `skills/mobile-onboarding-design-skill/references/page-patterns.md` — 9つのページ型（フック／選択／マッチ／アイデンティティ／価値／ステップ／インタラクション／期待／接続）と、選択とマッチの流れ、反応の段階表、テンポ・演出の設計
- `skills/mobile-onboarding-design-skill/references/copy-guide.md` — 見出し、補足、スリーステップ、選択肢の文言の手引き
- `skills/mobile-onboarding-design-skill/references/page-map-template.md` — ページ地図の様式（列の定義、空の様式、架空アプリでの記入例）
- `skills/mobile-onboarding-design-skill/references/checklist.md` — 出荷前のチェックリスト（主張の数、4条件、テンポ、インタラクション、実装と運用、人間の確認）
- `skills/mobile-onboarding-design-skill/agents/openai.yaml` — Codex 向け表示情報

正本：反応の段階・称賛の必須範囲・反応と次ページの時間は `reactions.md`、テンポと窓ドットの計算式とアニメーションの意味は `page-patterns.md`、選択とマッチの詳細は `choice-and-match.md`、文言の型は `copy-guide.md`。SKILL.md と参照資料が食い違う場合は、正本側を優先します。

時間・ミリ秒・割合などの数値は **初期値** です。実機と人間の観察で調整する前提で、範囲外だけでは不合格にしません。

Muse などへ取り込む際に付く定型の節（コネクタ検索の案内など）は、このスキルの本文に含めません。
- `evaluations/` — 架空の入力による回帰評価（ケースA〜K）と、人間が採点する体験ルーブリック
- [CHANGELOG.md](CHANGELOG.md) — 版と変更履歴（現在の版は 0.11.0）

## 関連スキル

- [concept-driven-ux-skill](https://github.com/TaigaShinohara/concept-driven-ux-skill) — コンセプトを軸にしたUX設計の本体。コンセプトの読み取りと最終照合を連携できます。

## ライセンス

[MIT License](LICENSE)
