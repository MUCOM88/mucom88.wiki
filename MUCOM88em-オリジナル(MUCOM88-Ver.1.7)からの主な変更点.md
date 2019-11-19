本ページの以下のソフトウェアの情報についてまとめた物です。<br>
・MUSICLALF Ver.1.2(MUCOM88 Ver.1.7)<br>
・MUCOM88em 20191117<br>



## 各MMLコマンドの初期値・補足情報

- OPEN MUCOM88公式の「[MMLリファレンス](https://github.com/onitama/mucom88/wiki/MML%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)」を補う事を目的としてまとめた情報になります。

- MMLコマンドのバグや制限に関する情報については「[MUCOM88 バグ・制限・補足情報](https://github.com/MUCOM88/mucom88/wiki/MUCOM88-%E3%83%90%E3%82%B0%E3%83%BB%E5%88%B6%E9%99%90%E3%83%BB%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1)」のページを参照下さい。

- メモリマップの変更点。

|対象領域<br>[モジュール名]|変更前|変更後|備考|
|:-|:-|:-|:-|
|MMLソース|MainRAM<br>$0000-7FFF<br>※$4800以降はFM音色エディタ[kbd]、SSGプリセット音色データ[ssgdat]、及びFMプリセット音色データ[voice.dat]と領域と重複|MainRAM<br>$0000-7FFF||
|FM音色エディタ<br>[kbd]|MainRAM<br>$4800-5AFF<br>※MMLソース領域と重複|ERAM#0/1<br>$4800-5AFF||
|SSGプリセット音色データ<br>[ssgdat]|MainRAM<br>$5E00-5EFF<br>※MMLソース領域と重複|MainRAM<br>$BE00-BEFF||
|FMプリセット音色データ<br>[voice.dat]|MainRAM<br>$6000-7FFF<br>※MMLソース領域と重複|ERAM#0/1<br>$6000-7FFF||

|曲バイナリデータ|MainRAM<br>$C200-E3FF<br>※$DE00以降は演奏モニタ[smon]、及びPCMデータアドレス情報と領域が重複|ERAM#0/0<br>$0000-7FFF|領域サイズが約8.5KBから32KBに増量|
|演奏モニタ<br>[smon]|MainRAM<br>$DE00-E2FF<br>※曲バイナリデータ領域と重複|MainRAM<br>$DE00-E2FF||
|PCMデータアドレス情報|MainRAM<br>$E300-E3FF<br>※曲バイナリデータ領域と重複|MainRAM<br>$E300-E3FF||

|N88BASIC拡張<br>[expand]|MainRAM<br>$AB00-AFFF|MainRAM<br>$B800-BDFF||
|演奏ルーチン<br>[music]|Main<br>$B000-C1FF|MainlRAM<br>$C000-D1FF||




