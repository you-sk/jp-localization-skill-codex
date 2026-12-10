# テストハーネス

## 基本の考え方
- **テスト機能はテストビルドにだけ入れる。** `#ifdef <PREFIX>_TEST`／`build.bat test` で `build\test\` に出力する。
- **テストビルドに入れるもの。**
  - 一意のウィンドウ名。「XXJP-TEST <pid>」の形にする。SDL_WM_SetCaption をフックして付ける方法がある。
  - 入力の受け口。共有メモリ（TESTIO）か cmd.txt でコマンドを受け取る。
  - 画面ダンプ。
  - 描画文字のログ。
  - 環境変数での切り替え。
- **ハーネス本体。** `tools/win.py` に start [gog]／shot／click／fclick／key／stop／glshot を持たせる。`dosbox_ctl.py`、`game.py`、`tio.py` も同じ役割のハーネス。
- **作業者の操作を邪魔しない。** 前面化、SetForegroundWindow、実マウスの移動、全画面化は禁止。自分の PID のウィンドウだけを操作する。別のセッションが同じデスクトップで DOSBox などを動かしていることがある。

## 入力の注入（フォーカスなしで届く方法）
- **DOSBox/SDL 系**
  - テスト DLL 内の testio.c から SDL_PushEvent で送る。ウィンドウを最小化していても届く。
  - env `SDL_VIDEODRIVER=windib` を指定する。
  - BIOS キーバッファ 40:1A/1C/1E に WriteProcessMemory で書き込む。
  - テンキーは VK_NUMPAD とスキャンコードで送る。
  - test.conf には windowed と autolock=false を入れる。autolock を外さないと、最初のクリックが食われる。
- **DirectInput**
  - バッファデータを注入し、デバイスごとに SetEvent する（Dragonshard）。
  - Steam オーバーレイが DI をラップしている場合は、その vtable もパッチする（Elite）。
- **GetAsyncKeyState／GetKeyboardState のフック**（Dungeon Lords、ToEE）。
- **PeekMessage への注入**（HoMM3）。ホットキーは WM_CHAR で送る（Arcanum）。
- **仮想カーソル**
  - GetCursorPos／SetCursorPos／ClipCursor／ClientToScreen を偽装する。
  - クリックは「位置 → ±1 動かす → クリック」の順に送る（SpellForce）。
  - ダブルクリックは WM_LBUTTONDBLCLK で送る（HoMM4）。
- **新しめのエンジン**
  - Raw Input（Rewired）には魔法値の lParam を使う。
  - FingerGestures には偽の provider を作る（Fallout Shelter）。
  - Electron は CDP で操作する（Emerald Woods）。
  - SDL_PollEvent をラップする（IVAN）。
- **ポンプには再入ガードを付ける。** 無いとゲームが無言で落ちた（SpellForce）。
- **マウスの補正と癖**
  - 座標の補正：y×0.97、x を半分、INT33 の範囲に比例させる。
  - 相対マウスは小刻みに動かして校正する（slowcal.py）。
  - 押下は約 0.35 秒保持する。最初のクリックが無視されたら 2 回送るか、ホットキーを使う。
- **入力が届かない場合**
  - 自作 DLL がないとキーが届かない構成がある。英語版と比べるときは、空の翻訳表を持つ DLL（DQ_EMPTY）か、_EN=1 の英語表示スイッチを使う。
  - ワールドのクリックがハーネスでは効かない作品がある（W2 の戦闘、W3）。その場合は未検証として記録する。W3 ではワールドをクリックする前にキー 1 を押す。

## 画面の取得
- **DOSBox**
  - SDL_UpdateRects／SDL_Flip の中で SDL サーフェスを BMP に保存する。ちぎれたフレームを避けるため、更新処理の中で保存する。SDL_LockSurface を忘れない。
  - 撮影スレッドで SDL サーフェスをロックすると DOSBox が固まる。SDL_VIDEOEXPOSE で再描画させる（Stronghold）。
  - PrintWindow で撮ると白くなることがある。windib にすれば撮れる。openglnb の出力では PrintWindow(hwnd,dc,3) を使う（MOO2）。
  - OpenGL の出力は dump.req→out.bin でダンプする（glshot）。
  - サイトに載せるネイティブ画面は Ctrl+F5 で撮る。
- **D3D**：Present フックでバックバッファを取る。動画の再生中も撮れる（Dungeon Lords、SpellForce、LEGO）。
- **GL**：gdi32full!SwapBuffers をフックして glReadPixels で読む。隠れたウィンドウでも撮れる（Eschalon 2）。
- **その他の方法**：ffmpeg ddagrab、DXGI duplication、Steam F12。
- **本番 DLL を撮れない場合の代わり**：生存確認、ReadProcessMemory によるフックの確認、生成キャッシュの検査。
- **ムービー**：入力なしで動画フレームを保存するモード（MOVIE／MOVIEDUMP）を使う。字幕ありとなしで帯をダンプし、一致数を数える。

## ログと自動照合（ここが最も効く）
- **描画文字のログ**
  - drawn.txt：描画した JP 文字列と EN の幅を併記する。
  - overflow.txt：はみ出しを記録する。
  - UNTR|：未翻訳を記録する。
  - miss.txt：表に無い英文を記録する。
  - `draw@caller`：呼び出し元ごとに記録する。
  - これらを訳文と自動で突き合わせる（Geneforge、Eschalon、Fantasy Empires、Dungeon Lords、IVAN）。
- **TraceText と fopen ログ。** コピーガードの答えもログに出して、テストで突破する。
- **網羅的な検査**
  - 全マップを順にロードする（sweep.py）。
  - メニューを網羅する（check_menus.py）。
  - メモリ内の日本語を走査する（relcheck.py）。
  - 全文字列を描画シミュレーションにかける（texttest.py、wrapsim.py）。
- **リリース版にはログを入れない。** リリース版では、キーを押す回数を固定して操作する。

## 出しにくい場面を出す方法
- **ゲストメモリやセーブを直接書き換える**
  - poke.py：スクリプトを書き換えて NPC の場面を呼ぶ。
  - dpoke.py：条件分岐を jmp に変える。
  - tp.py：座標を書き換えて移動する。
  - セーブのバイトを書き換えて、アイテムや状態を作る。
- **環境変数で分岐や表示文を強制する**：EOBJP_DISPTEST、H2JP_ARTCOND、DVSWAP、test.conf の `cine N`。
- **確認したい長文を、すぐ行ける場所の文に一時的に入れてビルドする**（MM3）。
- **定型の経路を辿るスクリプトを使う**：to_menu.sh、go_*.py。
- **近道を使う**：マップの直接起動、開始セーブのコピー、ウィザードモード、章まとめ画面。

## よくあるハマり
- **タイトルやメインメニューで Esc を押すと終了する**（EoB3、Krynn、FoT、Demon Stone）。
- **キー再定義の画面でキーを送ると、割り当てが書き換わる**（DragonStrike）。
- **前面にないと止まる・最小化される・Present が止まる**（KOTOR、Batman 3、BTTF Ep5）。バックグラウンドで 0 除算を起こして終了する作品もある（Hexplore）。
  - 対策：`SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0`。
- **他のセッションが排他モードを握っている**：デバイスロストが起きる。偽 DirectDraw を使う（HoMM3、Darkest Hour）。
- **d3d9 の Reset／Present は vtable ではなくコード側にホットパッチする。** vtable だけでは実際に全画面化し、デスクトップの解像度を変えてしまった（Dragonshard）。
- **Steam オーバーレイが Present を張り直す**：監視スレッドで再パッチする。
- **GOG の ddraw ラッパは DllMain の後でフックを掛け直す**：unwrap する（HoMM4）。
- **古い作品の互換設定**：`__COMPAT_LAYER=DWM8And16BitMitigation`（Divine Divinity）。
- **字幕が既定で OFF になっている作品**：LEGO、BTTF。
- **初回起動だけ全画面になる・言語選択画面が出る作品**：W3、BTTF。
- **Ubisoft Connect などのランチャーが要る作品**：HoMM7。
- **steam_appid.txt を一時的に置く必要がある作品**：DA:O、LEGO、HoMM7。
- **SteamStub が再起動を挟む場合**：環境変数ではなくフラグファイルで設定を渡す（Wasteland）。
- **前回のプロセスが残って DLL をロックしている**：テスト前にプロセスを確認する。
- **画像の差分でクリックの成否を判定すると誤検知する**（HoMM3）。
- **fheroes2 は HOME を最初に読む**：Git Bash の環境ではテスト用の HOME を設定する。
- **Windows の予約名**：con.py はファイル名に使えない。
- **日本語の rem 行がある bat**：PowerShell から `chcp 65001` を付けて実行する。

## 後始末（毎回行う）
- **既存インストールを参照し、セーブと必要な変更対象だけ保全する。** ゲーム一式を既定で複製しない。複製が不可欠なら対象・容量・保存先・保持期間を確認する。Steam クラウドは %LOCALAPPDATA% のセーブも同期するため、テスト用セーブを分ける。
- **自分の変更だけを記録に基づいて戻す。** cfg、ini、My Games、Roaming／Local、DEFAULT.PTY などについて変更前とテスト後を照合する。対象は cleanup.txt に記録し、ユーザーの変更を上書きしない。レジストリは復旧を含め、具体的なキー・値・変更内容への事前の明示許可が必要（codex-workflow.md）。
- **自分が置いた一時ファイルだけを消す。** DLL や steam_appid.txt は元からあったものと区別する。既存ファイルを退避した場合は変更記録と照合して戻す。削除対象を固定したハーネスをそのまま実行しない。
- **タイトル画面に出る Steam ユーザー名は、公開する画像ではぼかす。** 認証トークン入りのキャプチャは削除する。
