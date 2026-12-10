# jp-localization — ゲーム日本語化パッチ作成スキル

日本語のない PC ゲームの日本語化パッチを作るための Codex 用スキルです。Claude 向けの元スキルの事例集を引き継ぎ、モデルに依存しない翻訳手順と、Windows での容量・原本・レジストリ保護の手順を追加しています。

DOS/DOSBox の作品から、Windows ネイティブの作品、Unity・Unreal・Infinity Engine EE・Electron などの新しめのエンジンまで、約 100 本の日本語化で得た手法・判断・落とし穴をまとめました。

*A Codex skill (written in Japanese) for building Japanese fan-translation patches for PC games, adapted from a Claude-oriented workflow.*

## 内容

| ファイル | 内容 |
|---|---|
| `jp-localization/SKILL.md` | 守ること、作業全体の流れ |
| `references/codex-workflow.md` | Codex での着手、保存先、レジストリの許可、引き継ぎと検証 |
| `jp-localization/agents/openai.yaml` | Codex の表示名と呼び出し例 |
| `references/investigation.md` | 実行形式とエンジンの特定、テキストとフォントの所在、DOSBox のビルド差、SteamStub、版の違い、コピーガード |
| `references/injection.md` | 注入方式の優先順位、proxy DLL の選び方、文字列の再配置、リソースの再構築、エンジン別のランタイムフック、ムービー字幕 |
| `references/encoding-fonts.md` | 文字コードの選び方、ゲーム側の文字処理が壊す箇所、グリフの供給、自由フォント、高解像度オーバーレイ、字送り、改行と禁則 |
| `references/translation.md` | 抽出から並列翻訳、統合、表記統一までのパイプライン、訳してはいけない文字列、LLM 翻訳の落とし穴、検査スクリプト、音声の書き起こし |
| `references/testing.md` | フォーカスを奪わない入力の注入、画面の取得、描画文字ログによる自動照合、よくあるハマり、後始末 |
| `references/release.md` | 配布前チェックリスト、配布物の中身、不具合報告への対応と再発防止表 |
| `references/title-index.md` | エンジン・方式からタイトルを引く事例索引 |

（`references/` は `jp-localization/references/` のことです。）

## 使い方

Codex のユーザー用 `~/.agents/skills/jp-localization`、または対象プロジェクトの `.agents/skills/jp-localization` に、このリポジトリの `jp-localization` フォルダーを配置します。リポジトリ全体ではなく、`SKILL.md` を直接含むフォルダーが対象です。

Windows では、既存のチェックアウトをジャンクションで参照すると、更新のたびにコピーする必要がありません。PowerShell で実行する例です。`$skillSource` は実際のチェックアウト先に置き換えてください。既存の登録先がある場合は停止し、上書きしません。

```powershell
$skillSource = (Resolve-Path 'C:\path\to\jp-localization-skill-codex\jp-localization').Path
$skillRoot = Join-Path $HOME '.agents\skills'
$skillLink = Join-Path $skillRoot 'jp-localization'
if (Test-Path -LiteralPath $skillLink) { throw "登録先が既にあります: $skillLink" }
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
New-Item -ItemType Junction -Path $skillLink -Target $skillSource
```

登録後は、例えば次のように依頼します。

```text
$jp-localization を使って、○○の日本語化パッチを作りたい。
Steam版で、インストール先は D:\Games\○○。
まず版・エンジン・文字列形式を調べ、少数の訳文をゲームに表示するところまで進めて。
```

変更は自動検出されます。表示されない場合は Codex を再起動してください。配置と検出の仕様は [公式スキルガイド](https://developers.openai.com/codex/skills) を参照してください。

このリポジトリは手順書です。ゲームごとの抽出器、DLL、フォント、翻訳データは含みません。対象ゲームを調査して必要なものを実装します。人が読む手順書としても使えます。

## 注意

- 書いてある内容は、特定の作品・版・環境で確かめた経験則です。別の作品にそのまま当てはまるとは限らないので、必ず実機で確かめてください。
- パッチを作ったり配布したりするときは、各ゲームの利用規約（EULA）と著作権を守ってください。配布物には原作のプログラムやデータを含めず、フォントはライセンスが許すものだけを使ってください。オンライン要素のある作品では、特に注意が必要です。
- スクリプト名やフォルダ名（`extract.py`、`win.py`、`_jp/` など）は、作業での呼び名の例です。このリポジトリにツール本体は入っていません。

## ライセンス

[CC0 1.0 Universal](LICENSE)：自由に使い、改変し、再配布できます。
