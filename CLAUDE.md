# CLAUDE.md — cogtre-app

4歳児向け認知トレーニング風ミニゲーム集(個人利用・非公開前提)。単一ファイル `index.html`(依存ライブラリなし)。

経緯・設計判断・次のタスクは @docs/HANDOFF.md、調査の詳細は docs/research.md、自作問題集(実装済み/実装可能な課題と例題)は docs/problem-bank.md を読むこと。

## 基本ルール
- 利用者は4歳児と保護者。文字が読めない前提で、UIは絵文字+音声(Web Speech API, ja-JP)。操作はタップのみ(ドラッグ禁止)、ボタンは大きく(約2cm以上)。
- 問題・イラストは**自作**。コグトレ書籍の問題文・図は転載しない(参考にするのは公開資料の「ねらい」と指示文の型のみ)。
- GitHubリポジトリは **private** 前提。公開・配布する場合は「コグトレ」名称(登録商標)と問題の独自性を再確認する。
- 効果を断定する表現(「学力が上がる」等)は書かない。
- 叱らないUX: 間違えたら「おしい! もういちど」、2回で正解提示。

## 実行・確認
    python3 -m http.server 8765   # http://localhost:8765/index.html
`file://` 直開きだと表示が古いまま残ることがあるのでサーバー経由で確認する。自動テストはなし(ブラウザで手動、またはJSでボット操作)。

## コード構造 (index.html)
- `GAMES[]` に課題を追加する。各課題は `{id, icon, name, tag, total, tip, async play(level, ui, idx)}`。`play` は「1回で正解したか(true/false)」を返す。
- `ui` が提供: `say`(読み上げ+表示) / `show` / `clear` / `sleep` / `choices(items, correctIdx, opts)`(2回まで間違い可)。
- レベルは1〜5(課題ごとに `maxLv` で上限指定可、既定5)。2連続正解で上昇、2連続不正解で下降。成績は `localStorage`(キー `cogtre4yo_v1`)。
- セッション中断は `token` の増加で判定(`Cancel` 例外)。非同期処理では `ui.chk()` を忘れない。
