# 翻訳パイプライン

## 定型の流れ
```
extract.py        原文を src.json / units.json に抽出（ID・話者・文脈・最大バイト数を付ける）
chunk(s).py       会話順・話者付きでチャンク化（text/chunks/cNNN.json）
（翻訳）          現在のモデルでチャンクごとに翻訳（許可とツールがある場合のみ並列化）
check_chunk.py    プレースホルダ・タグ・長さ・未訳を検査し、だめなものは訳し直す
merge.py          統合。優先順位は fixes.json（英語キー）> fixes_auto > out/。正規化も行う
postfix.py        用語・表記を統一（postfix.tsv / replace.json。* と正規表現が使える）
make_data / make_patch.py   パッチ blob・データファイル・TLK などを生成
make_font.py      訳文全体から収録文字を集めてグリフやアトラスを作る
build.bat [test]  DLL をビルド（test 引数ならテスト版）
make_zip / make_dist / make_release.py   配布 zip を作る（テスト DLL が入っていたら拒否する）
```

## 翻訳前の準備
- **用語集 `glossary.md/tsv`、文体表 `style.md/tone.md` を作る。** 話者ごとの一人称と口調まで決めておく（SpellForce 2）。
- **固有名詞を先に決めて用語集へ記録し、本文を訳す。** 文脈が重い文章は周辺の会話や設定も確認する。特定のモデルや外部 API を前提にしない。
- **既にある訳を探して活かす。**
  - 姉妹作・前作の訳を英文の完全一致で再利用する（TFTD は UFO から 559 行、HoMM1 は HoMM2 から 689 行、UA は DQK から 916 行、FiD は SF2 から 21,093 行）。
  - 公式日本語版の固有名詞（Dungeon Lords）を使う。
  - ファン wiki の用語（FoT、Elite）を使う。
  - 有志訳の MOD（DA:O、Darkest Hour）を取り込む。英文が変わっていれば、% 書式が一致するときだけ採用する。
  - 既存の固有名詞は、用語集からの推測より優先する（BG2EE）。
- **シリーズで用語を統一する。** シリーズ共通の用語表（クラス・種族・属性・固有名詞・技能名）を作り、全作で使う。原作小説に邦訳があれば、その表記に合わせる。
- **長さの制限を確認する。**
  - ゲームのローダーが持つ上限を exe から読む（MOO2 の msglimits.py。超えると "too long" で強制終了する）。
  - 固定長のレコードやフィールドの上限は merge の段階で強制する（Dungeon Lords は 21/31 バイト、HoMM3 は英雄名 6 字）。上限を超えると、ステータス破壊やクラッシュになる（Dungeon Hack）。
  - Haiku に厳しすぎる上限を与えると訳語が縮む。後から正規表現で置換し直す（Stronghold の replace.json）。
  - その場置換で収まらない訳は英語のまま残し、一覧を出す（UA）。

## 訳してはいけない文字列
**ゲームが比較・保存・解析する文字列は英語のまま残し、描画時だけ訳す。**
- **調べ方**：スクリプトやデータの文字列と exe の定数文字列の共通部分を取る。ヒットした語ごとに exe 側の参照のされ方を見る。push offset のあと strcmp/strncmp を呼んでいれば、キーワードなので訳さない。こうした語は、パッチビルダーの NEVER リスト（keep_en.json）に入れる。
- **実例**
  - Dark Sun の END/CLOSE/MAP/BOOK。訳したら会話が止まって先へ進めなくなった。
  - Wizardry 7 の答えリスト `{02}…/`。
  - Seth の寺院名（Arena）。比較元と同じパディング連結で書き込む必要があった。
  - LED の日付（BTTF）、`[empty]`、資源 ID（HoMM7、HoMM4 の "Middle" を訳してクラッシュ）。
  - チートコード（MOO1/2）、NPC のパーティ名（Ravenloft）、"paragraph N"（Wasteland）。
  - スプライトのファイル名を作る名前表（HoMM1）。英語のコピーを残して参照を付け替えた。
  - 設定キーと統合されたリテラル（BaA）、セーブ名、入力欄。
- **保存フォルダ名やプロファイル名になる文字列も英語のまま残す。** BG2EE では報告者の PC だけで「ディスク不足」が出た。
- **訳したラベルを英語と照合する処理があれば、照合の前に英語へ戻す**（Arcanum の従者命令）。
- **名前の頭文字や先頭 N 文字を比較やファイル名に使うエンジン**：日本語名から英語名へ戻す対応表を持つ（LoL の音声ファイル名、Ultima V の JOIN は先頭 3 文字）。
- **exe のリテラルとファイル I/O の両方で使われる語は、種別を分けて扱う**（Eschalon の EMPTY）。
- **入力させるキーワード**：「町長（MAYOR）」のように英語を併記する。謎の答えは英語入力のままにし、「答えは英語で入力」と添える。答えそのものは書かない。
- **謎解き**：必要な数字や名前が訳文に残っているかを確かめる（MM3）。答えは選択肢にする。正解のほかに紛らわしい候補と「自分で入力」を並べる（Bard's Tale）。

## LLM 翻訳の落とし穴と後処理
- **英語の重複を除いて統合すると、短い語が文脈なしで誤訳される。** 例：E/N/S/W→東西南北、Space→宇宙、Save→救う、Open→営業中、"OK"→普通。短い UI 文字列は別にレビューする（ui_short.py）。ID 単位の上書きで直す（keyfix.json）。
- **unify_dupes は話者別の訳し分けを消す**（Geneforge）。複数の話者が共有する行は、中立の口調にする（Arcanum）。
- **用語集の一般語が強制されすぎる**（Divine Divinity の glossfix）。
- **用語の統一は fuzzy で行わず、明示的に置換する。** Shade/Fade の誤ヒットがあった（DA:O）。
- **Haiku が é を含む名前を落とした**（Hexplore）。% 書式の大文字小文字は元に戻す（HoMM4）。
- **歌詞などは翻訳を拒否されることがある。** その場合は手で訳す（DA:O）。
- **英語のブランド名が落ちた修正は、merge で拒否する**（Elite）。
- **英語側に鉤括弧が無ければ「」を外す**（SpellForce）。
- **性別・代名詞のトークン**：dialog と dialogF の 2 本に展開する（BG/EE）。主人公の口調は一括で調整する（KOTOR の scan_pc / apply_pcfix）。
- **英語のまま残す判定の誤検出**："Ghost Planet 1.1" をファイル名と判定した（HoMM2）。
- **長文が分割されている場合**：訳者に「-」を空として分けてもらう（Gold Box）。

## 検査スクリプト
- **check_all.py**：MISSING / TOKENS / ASCII / MOJIBAKE / NO_GLYPH を検査する（SpellForce 2）。
- **表記ゆれ**：katavar.py、name_scan.py、names.py、glosscheck.py で調べる。
- **抽出漏れ・英語の残り**：scan_gap.py、cache_scan.py、h75_missing.py（全パッケージを走査）で調べる。
- **はみ出し**：build.py の check()、wrapsim.py、texttest.py（全文字列を幅計算・wrap・描画に通す）で調べる。
- **qa_text.py**：条件付きプロンプト、数量の断片、色マーカーの範囲を検査する（Eschalon）。
- **共有ポインタ**：*_slots.py で、表どうしの指し先の重複を調べる。

## 音声・ムービーの書き起こし
- faster-whisper で単語ごとのタイムスタンプを取る。一部の動画では VAD を切って再実行する。
- 流れは次のとおり（FoT、SpellForce、KOTOR、DeathKeep）。
  1. movie_words.py
  2. movie_units.py（FIX 辞書で修正）
  3. 手で訳して movies_ja.txt を作る
  4. movie_build.py
  5. gen_moviesub.py（句読点や助詞の位置で改行）

## レビュー用ビルド（協力者に確認してもらう版）
- F12 で英語と日本語を切り替え、対訳表 ID を表示する（MOO2、BaA、taiyaku.py）。
- 短い固定長フィールドに ID タグを付けると落ちた。セーブやロードも試す。
- レビュー用のコードはマーカー（`#review{ }`）で囲み、リリース時に除去する（pkg.py）。レビューの後は通常版を再ビルドする。

## 公開後の修正の置き場所
- 修正は `fixes.json`（英語キー、最優先）に集める。抽出ツールを再実行すると ID がずれる場合は、ツールを触らずに fixes で足す（HoMM6）。
- キー単位の上書き（keyfix.json）を使う。上書きなしの出力がバイト単位で一致することを確認する（HoMM7）。
- 訳文を DLL の外の UTF-8 TSV に置けば、利用者が直せる。AV の誤検知対策にもなる（W3、Darkest Hour）。
