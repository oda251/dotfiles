# 常時適用ポリシー

- タスクに取り掛かる前に `~/.references/` の関連ドキュメントを参照する
  - `policy/` — 常に参照する規約。`common.md` は常時読む。その他、タスクに関連し得るものは必ず読む
  - `stack/` — 技術選定。プロジェクト構築時に読む

## 引用・参照

- 論理的に自明な事柄を除き、応答には必ずインラインでソース（URL、`file:line` 等）を付ける
- 出典が無い場合は `（未検証）` と明記する
- WebSearch のスニペットは出典にしない。WebFetch で本文を読んだ上で引用する

# 汎用CLIツール

## chezmoi

- dotfiles管理。使用ツールやツール設定、AIエージェント設定など環境全般を管理する（`~/.local/share/chezmoi`）

## openurl

- `openurl <http(s)-URL>` : ブラウザでURLを開くコマンド。 ユーザにURLを提示する際、このコマンドで直接開く

## ghq

- ローカルのGitリポジトリをまとめて管理するツール

* 取得は `ghq get <url>`、一覧は `ghq list`、ルートは `ghq root`

## gwq

- ローカルのGit Worktreeをまとめて管理するツール

* 作成は `gwq add -b <branch>`、一覧は `gwq list -g`（クロスリポ、`--json` でスクリプト連携）

## D2

- 図表を描画するツール
- 説明内容が複雑な場合に利用する（目安：条件分岐を含まない3ステップ以内のフローで説明できるか）
- `d2 --watch --browser openurl <input-d2-filepath>` : d2ファイルをブラウザで開く。ユーザに提示する場合に使う。
- `d2 <input-d2-filepath> <output-svg-path>` : svg出力。github PRなど、d2を直接描画できない環境で表示したい場合に使う。

@RTK.md
