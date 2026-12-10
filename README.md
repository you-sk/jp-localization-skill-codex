# jp-localization-skill-codex — Codex 用ゲーム日本語化スキル

日本語のない PC ゲームの日本語化パッチを作るための Codex 用スキルです。Claude 向けの元スキルの事例集を引き継ぎ、モデルに依存しない翻訳手順と、Windows での容量・原本・レジストリ保護の手順を追加しています。

元スキルに収録された約 100 本の日本語化事例を参考資料として引き継いでいます。DOS/DOSBox、Windows ネイティブ、Unity・Unreal・Infinity Engine EE・Electron などを扱います。事例への掲載は、この Codex 版での動作確認を意味しません。

*A Codex skill (written in Japanese) for building Japanese fan-translation patches for PC games, adapted from a Claude-oriented workflow.*

## できること

- ゲームの版・エンジン・テキスト形式を調査し、日本語を表示する方法を選ぶ。
- 文字列を抽出し、用語集・文体表を使って翻訳・統合する。
- 文字コード、フォント、改行、表示幅を調整する。
- 実機で表示や操作を検証し、導入・取り外し手順を含むパッチを用意する。

これは Codex に作業手順を与えるスキルです。完成済みの日本語化パッチや、どのゲームにも使える自動翻訳ツールではありません。ゲームごとの抽出器、DLL、フォント、翻訳データは含まず、対象ゲームを調査して必要なものを実装します。

## Codex 版での変更

- Claude 固有のモデル名や Workflow を前提にせず、単一エージェントでも進められる翻訳手順に変更。
- Codex の表示名・呼び出し例を `agents/openai.yaml` に追加。
- 既存インストールの参照、必要最小限のバックアップ、追加容量の確認を明記。
- レジストリ変更は具体的な変更内容への事前の明示許可を必須とし、WSL 利用前の保存先相談を追加。
- 調査結果・対象版・検証範囲・残課題を記録し、次回の作業へ引き継ぐ手順を追加。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `jp-localization/SKILL.md` | 守ること、作業全体の流れ |
| `references/codex-workflow.md` | Codex での着手、保存先、レジストリの許可、引き継ぎと検証 |
| `jp-localization/agents/openai.yaml` | Codex の表示名と呼び出し例 |
| `references/investigation.md` | 実行形式とエンジンの特定、テキストとフォントの所在、DOSBox のビルド差、SteamStub、版の違い、コピーガード |
| `references/injection.md` | 注入方式の優先順位、proxy DLL の選び方、文字列の再配置、リソースの再構築、エンジン別のランタイムフック、ムービー字幕 |
| `references/encoding-fonts.md` | 文字コードの選び方、ゲーム側の文字処理が壊す箇所、グリフの供給、自由フォント、高解像度オーバーレイ、字送り、改行と禁則 |
| `references/translation.md` | 抽出・翻訳・統合・表記統一の流れ、訳してはいけない文字列、LLM 翻訳の落とし穴、検査スクリプト、音声の書き起こし |
| `references/testing.md` | フォーカスを奪わない入力の注入、画面の取得、描画文字ログによる自動照合、よくあるハマり、後始末 |
| `references/release.md` | 配布前チェックリスト、配布物の中身、不具合報告への対応と再発防止表 |
| `references/title-index.md` | エンジン・方式からタイトルを引く事例索引 |

（`references/` は `jp-localization/references/` のことです。）

## インストール

### 1. リポジトリを取得する

Git を使い、保存したい場所で次を実行します。既に取得済みなら、そのチェックアウトを使ってください。

```powershell
git clone https://github.com/you-sk/jp-localization-skill-codex.git
cd jp-localization-skill-codex
```

### 2. Codex に登録する

Codex のユーザー用 `~/.agents/skills/jp-localization`、または対象プロジェクトの `.agents/skills/jp-localization` に、このリポジトリの `jp-localization` フォルダーを配置します。リポジトリ全体ではなく、`SKILL.md` を直接含むフォルダーが対象です。

Windows では、既存のチェックアウトをジャンクションで参照すると、更新のたびにコピーする必要がありません。リポジトリのルートで PowerShell を開き、次を実行します。既存の登録先がある場合は停止し、上書きしません。

```powershell
$skillSource = (Resolve-Path -LiteralPath '.\jp-localization').Path
$skillRoot = Join-Path $HOME '.agents\skills'
$skillLink = Join-Path $skillRoot 'jp-localization'
if (Test-Path -LiteralPath $skillLink) { throw "登録先が既にあります: $skillLink" }
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
New-Item -ItemType Junction -Path $skillLink -Target $skillSource
```

ジャンクションはチェックアウトを直接参照するため、登録後もこのフォルダーを残してください。別の場所へ移動した場合は、登録先の参照も更新する必要があります。

変更は自動検出されます。表示されない場合は Codex を再起動してください。配置と検出の仕様は [公式スキルガイド](https://developers.openai.com/codex/skills) を参照してください。

## 使い方

ゲームごとの作業フォルダーを Codex で開き、タイトル・ストアと版・インストール先を伝えます。最初は少数の文字列で日本語表示を確認するところから始めます。

```text
$jp-localization を使って、○○の日本語化パッチを作りたい。
Steam版で、インストール先は D:\Games\○○。
まず版・エンジン・文字列形式を調べ、少数の訳文をゲームに表示するところまで進めて。
```

すでに作業中のパッチなら、ソースと調査メモの場所、再現手順を添えて依頼します。

```text
$jp-localization を使って、このパッチのメニューの文字化けを修正して。
ソースと調査メモはこの作業フォルダーにある。
設定画面を開くと、解像度の選択肢だけ文字化けする。
```

翻訳の並列化は必須ではありません。利用可能なツールと許可に応じて実行し、特定のモデルや並行数を固定しません。

## 更新

チェックアウト内で次を実行します。ジャンクションで登録している場合、再コピーは不要です。

```powershell
git pull --ff-only
```

自分で変更したファイルがある場合は、変更をコミットまたは保全してから更新してください。更新できない場合も、変更を破棄するコマンドを安易に実行しないでください。

## 検証状況

このフォークでは、スキルの基本形式、参照リンク、Windows での登録先と参照元の一致を確認しています。実ゲームでの日本語化・表示・操作は未検証です。対象タイトルと版ごとに、実機検証が必要です。

## 注意

- 書いてある内容は、特定の作品・版・環境で確かめた経験則です。別の作品にそのまま当てはまるとは限らないので、必ず実機で確かめてください。
- パッチを作ったり配布したりするときは、各ゲームの利用規約（EULA）と著作権を守ってください。配布物には原作のプログラムやデータを含めず、フォントはライセンスが許すものだけを使ってください。オンライン要素のある作品では、特に注意が必要です。
- スクリプト名やフォルダ名（`extract.py`、`win.py`、`_jp/` など）は、作業での呼び名の例です。このリポジトリにツール本体は入っていません。

## ライセンス

[CC0 1.0 Universal](LICENSE)：自由に使い、改変し、再配布できます。
