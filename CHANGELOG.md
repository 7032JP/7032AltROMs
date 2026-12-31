# 更新履歴

## v1.0.15 — 2026-12-31

- BASIC ROM（`7tbasic3`）の SAVE・SAVEM が、テープの先頭に書く情報を標準の 20 バイトにしました。前の形のテープも、この ROM では引き続き読めます。
- SAVE・SAVEM が書く音の長さを短くしました。これまでの SAVE・SAVEM で作ったテープは、実機の FM-7 で読めないことがありました。
- SAVE が書くブロックの間を長くし、音を止めずに流したときに途中を取りこぼしにくくしました。その分、SAVE と、そのテープの読込みにかかる時間が延びます。

## v1.0.14 — 2026-12-19

- BASIC ROM（`7tbasic3`）で、PLAY の演奏が BREAK キーで止まらないことがあった点を直しました。Ready の行入力中と、PLAY 文が前の音の演奏を待っている間も、BREAK キーで止まります。Ready の行入力中の CTRL+C / CTRL+X でも演奏が止まります。
- BASIC ROM で、INPUT・LINE INPUT の入力待ちの間に BREAK キーを押すと、その後の入力を受け付けなくなる点を直しました。入力はそのまま続けられ、[RETURN] で入力を終えた後の文の切れ目で中断します。

## v1.0.13 — 2026-12-12

- 起動 ROM（`boot_bas` / `boot_dos`）で、ミニフロッピィディスクのインタフェースが無い FM-7 の構成（ほかの拡張カードはある構成）で、ディスクの読み込みの再試行を待ち続けて BASIC の起動に約 1 分かかっていた点を直しました。FDC の有無を先に調べ、無ければすぐに ROM の BASIC を起動します（DOS モードではすぐにブザーで止まります）。BASIC ROM（`7tbasic3`）のディスクの命令も、FDC が無いときは待ち続けずに Drive Not Ready になります。
- 起動 ROM（`boot_bas` / `boot_dos`、FM77AV 系の `initiate` / `initbase` / `initav1` / `initex` が内蔵するもの）で、ディスクを読み書きするたびにドライブレジスタを書き直さないようにしました。同じドライブでモータが回っているときは書き直しません。
- BASIC ROM（`7tbasic3`）のディスクの命令で、モータを回した直後はドライブが READY になるまで最大で約 1 秒待つようにしました。ヘッドを動かす間隔は起動 ROM と同じ 6 ms にしました。ディスクが入っていないときの Drive Not Ready は、この待ちの分だけ遅れて出ます。
- BASIC ROM で、演奏を中断するとき（RUN・LOAD・SAVE・カセットの操作を含む）に、PSG の R0〜R13 を 0 にしてから、ミキサ（R7）を初期値にするようにしました。
- 起動 ROM（`boot_bas` / `boot_dos`、FM77AV 系の `initiate` / `initbase` / `initav1` / `initex` が内蔵するもの）で、入口 `$FE08` の飛び先を `$FE05` にしました。
- サブシステム ROM（`subsys_c`）で、命令の処理の飛び先の表を、命令のコードの順に隙間なく並べました。
- サブシステム ROM（`subsys_a` / `subsys_b` / `subsys_c`）が作業に使うメモリの置き方を改めました。命令をまたいで保つ値はシステム変数領域に置き、塗りの作業値を共有 RAM の外へ移し、文字の出力のたびに書く値を減らしました。
- [LICENSE-FONT.md](LICENSE-FONT.md) の冒頭で、MIT License の対象を「第 4 節に写した上流のライセンス文を除く」と明記しました。

## v1.0.12 — 2026-11-21

- BASIC ROM（`7tbasic3`）で、SIN・COS・TAN・ATN が 0 に近い値（0.0001 前後）で誤った値を返すことがあった点を直しました。`1-1E-8` のような、結果がわずかに 1 を下回る加減算も正しい値になります。
- BASIC ROM で、ON ～ GOTO が無い行番号を選んだときに、何も表示せずにプログラムが終わっていた点を直しました。GOTO と同じく Undefined Line Number になり、ON ERROR GOTO で扱えます。
- BASIC ROM で、READ が次の DATA の行へ移った先で誤りになった後、続く READ がずれた位置の値を読んでいた点を直しました。同じ行の中で誤りになったときと同じく、誤った値から読み直します。
- [README.md](README.md) に「実機との主な違い（制限事項）」の項を設け、[docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) を制限事項と回避策の短い表にしました。機能ごとの詳しい対応表は [docs/COMPATIBILITY_DETAILS.md](docs/COMPATIBILITY_DETAILS.md) に分けました。
- [docs/LEGAL.md](docs/LEGAL.md) の字形の説明から、集計の細部を外しました。ROM に変わりはありません。

## v1.0.11 — 2026-11-18

- BASIC ROM（`7tbasic3`）で、DEF FN、VAL、数値の表示、AND、ASC、INPUT$、RIGHT$、DATE$、ERL、PRINT、PLAY、WHILE の動作を直しました。同じ名前の関数の再定義は Duplicate Definition になり、文字列定数の引数は正しく渡ります。AND は 2 つ以上つなげます。
- BASIC ROM で、テープへの SAVEM と、動作クロック 1.2 MHz でのテープの読み込みを直しました。
- BASIC ROM の PF6・PF9 の既定値を改めました。
- サブシステム ROM（`subsys_a` / `subsys_b` / `subsys_c`）で、文字で引く LINE の線の形、GCURSOR の数字キー、PAINT の塗り残しを直しました。PAINT は速くなりました。
- BASIC ROM とサブシステム ROM で、PF キーの割込み（ON KEY(n) GOSUB）を、キーを押す時期によって取りこぼすことがあった点を直しました。
- BASIC ROM で、`&` に続けて書いた 8 進の数（`&17` など）の最初の桁を読み落としていた点を直しました。プログラムの中の定数、VAL、DATA のどれでも `&O` を付けたときと同じ値になります。
- BASIC ROM の `VAL("&")` は 0 を返すようにしました（`&` の後に 8 進の数字が無いため）。
- 漢字 ROM の記号 7 字（… ‥ − ¬ ＝ ≠ ≡）の字形を直しました。

## v1.0.10 — 2026-11-04

- [docs/LEGAL.md](docs/LEGAL.md) と [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) の記述を改め、字形の設計とスクリプトの内部についての説明を外しました。
- 各文書とソースの注釈で、FM77AV のメイン CPU の ROM の呼び名を「イニシエータ ROM」に揃えました。ROM に変わりはありません。

## v1.0.9 — 2026-10-08

- BASIC ROM（`7tbasic3`）で、`10 GOTO 10` のように行の最初の文が行ジャンプになっているループが、BREAK キーで止まらなかった点を直しました。
- サブシステム ROM（`subsys_a` / `subsys_b`）、起動 ROM（`boot_bas` / `boot_dos`）、イニシエータ ROM、BASIC ROM のディスクの読み書きで、ハードウェアの手順 (描画の完了待ち、FDC の BUSY の確認など) を定めに合わせました。

## v1.0.8 — 2026-10-07

- [docs/LEGAL.md](docs/LEGAL.md) と [LICENSE-FONT.md](LICENSE-FONT.md) の記述を、配布物の実態に合わせました。ROM に変わりはありません。

## v1.0.7 — 2026-10-06

- [docs/LEGAL.md](docs/LEGAL.md) と [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) の字形と ROM の中身についての記述を、実際のデータに合わせました。ROM に変わりはありません。

## v1.0.6 — 2026-10-06

- [docs/LEGAL.md](docs/LEGAL.md) で、漢字 ROM の中で 0 で埋まる枠の説明を実データに合わせ（どの符号位置にも割り当てられない枠）、起動画面の構成と生成物の照合の説明を短くしました。ROM に変わりはありません。

## v1.0.5 — 2026-10-06

- [docs/LEGAL.md](docs/LEGAL.md) と [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) で、文字コード `$80`〜`$9F` の字形の説明を実際の字形（バーグラフ・罫線パーツ・斜線・市松）に合わせ、LEGAL.md から漢字 ROM の読み出しの重複した説明を 1 行外しました。ROM に変わりはありません。

## v1.0.4 — 2026-10-05

- サブシステム ROM（`subsys_c` / `subsys_a` / `subsys_b`）で、行末までの消去（`$05`）が 40 桁モードで 1 秒以上かかることがあった点を、描き直す範囲を縮めて速くしました。
- BASIC ROM（`7tbasic3`）でテープからの読込みに誤りがあったとき、エラーを出さずに `Ready` へ戻っていた点を直しました。データやヘッダのチェックサムが合わないときは `Device I/O Error`（53）、`LOADM` で機械語でないファイルを読んだときは名前の表示の直後に `Bad Data In File`（58）になり、`ON ERROR` で拾えます。名前の合うファイルが無いときは、これまでどおり BREAK キーを押すまで探し続けます。
- BASIC ROM の機械語 I/O サービス（OUTPUT / INPUT / INPUTC / KEYIN / SUBIN）が、サブシステムのエラーを RCBSTA とキャリーで返すようにしました。
- BASIC ROM の `BEEP` / `PLAY` が音源のミキサに書く値の上位 2 ビットを、定めの値に改めました。
- BASIC ROM の `CLS` が、サブシステムを Type-B に切り替えた後も、消去の後の地を背景色にするようにしました。
- FM77AV 用のイニシエータ ROM（`initav1`）で、起動イメージ（BASIC / DOS）をモード選択スイッチだけで選ぶようにし、初期化の順と、起動イメージへ移る処理を改めました。
- FM77AV 系のディスクからの起動で、ヘッドを戻した後に 20 ms 以上待ってから読むようにしました（`initav1` / `initbase` / `initiate` / `initex`）。
- [LICENSE](LICENSE) ほか 2 文書で、パブリックドメインの対象を、同梱フォントのうち該当する字形の範囲に限る表記に改めました。権利区分に変わりはありません。

## v1.0.3 — 2026-09-26

- BASIC ROM（`7tbasic3`）の機械語 I/O サービスのうち、キー入力（KEYIN）と文字入力（INPUT / INPUTC）が、サブシステムへ正しいコマンドを送っていなかった点を直しました。これらのサービスでキーを待つ機械語のプログラムが、キーを押しても進まないことがありました。
- `PUT@`（図形形式・キャラクタ形式）で、1 回の転送に収まらない大きさのパターンを送るとき、続きがあることをサブシステムへ知らせていなかった点を直しました。64×64 のような大きな図形の複製が上の十数行しか描かれない（v1.0.2）、または行がずれて崩れる（v1.0.1 以前）ことがありました。

## v1.0.2 — 2026-09-26

- サブシステム ROM（`subsys_c` / `subsys_a` / `subsys_b`）の矩形書込み（`$1C` / `$1E`）で、パターンを継続コマンド `$64` で分けて送ったとき、2 つめ以降に送ったパターンが描かれなかった点を直しました。
- 同じ矩形書込みで、継続フラグを 0 にして送ったパターンが矩形の大きさに満たないとき、来ない継続を待ち続けて以後のコマンドが描かれなかった点を直しました。足りない部分は 0 のビットとして描きます（コマンドの一覧は [docs/BUILD.md](docs/BUILD.md) §6.2）。

## v1.0.1 — 2026-09-23

- テープからプログラムや機械語ファイルを読み込むとき（`LOAD` / `LOADM` / `RUN "ファイル名"` / `MERGE` / `CHAIN`）、ヘッダブロックの内容（ファイル名・ファイル形式・属性）を 1 行表示してから読み込むようにしました。表示の形は `FILES "CAS0:"` の一覧と同じです（[docs/BASIC_REFERENCE.md](docs/BASIC_REFERENCE.md) §2）。
- `LOADM ,,R` のロード後の実行開始アドレスを、`EXEC` と同じ決め方に揃えました。実行アドレスが 0 で保存された機械語ファイルは先頭のロード先アドレスから実行し、1 バイトも読み込めなかったときは実行へ移らずエラーになります。
- 漢字フォントのライセンスの文書（[LICENSE-FONT.md](LICENSE-FONT.md)）の言い回しを改めました。フォントの出所と権利区分に変わりはありません。

## v1.0.0 — 2026-09-20

**独立実装の代替 ROM 一式（15 本）を収録しています**

- FM-7 / FM77AV 系のエミュレーター向けの独立実装です（実装の性質は [docs/LEGAL.md](docs/LEGAL.md)）。
- 収録は、起動・表示・グラフィック等を担う土台 ROM 11 本、BASIC インタプリタ本体 `7tbasic3.rom`（7T-BASIC 3.1）、データ ROM 3 本です。データ ROM は 16x16 漢字フォント ROM 2 本と辞書 ROM の枠 1 本で、かな漢字変換（日本語入力）は未対応です。一覧と役割、置き方は [docs/SETUP.md](docs/SETUP.md) にあります。
- BASIC プログラムは予約語の省略形を展開したアスキーテキストとして格納し、保存はアスキー形式（`SAVE ,A` と同じ形式。[docs/BUILD.md](docs/BUILD.md) §5.3）だけです。中間コード（バイナリ）形式で保存された BASIC プログラムは読み込めません。取込み方法は [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) にあります。
- サポートする文法は [docs/BASIC_REFERENCE.md](docs/BASIC_REFERENCE.md) にあります。
- アセンブラソースを持つ代替 ROM 12 本は MIT ライセンス・ソース公開です。ビルド済みバイナリを [roms/](roms/) に、ソースコードを [src/](src/) に同梱しています。漢字フォントの字形の出所と権利区分は [docs/LEGAL.md](docs/LEGAL.md) §9 と [LICENSE-FONT.md](LICENSE-FONT.md) にあります。
