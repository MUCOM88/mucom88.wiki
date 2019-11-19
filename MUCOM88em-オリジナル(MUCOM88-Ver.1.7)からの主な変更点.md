本ページの以下のソフトウェアの情報についてまとめた物です。<br>
・MUSICLALF Ver.1.2(MUCOM88 Ver.1.7)<br>
・MUCOM88em 20191117<br>



## 各MMLコマンドの初期値・補足情報

- OPEN MUCOM88公式の「[MMLリファレンス](https://github.com/onitama/mucom88/wiki/MML%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)」を補う事を目的としてまとめた情報になります。

- MMLコマンドのバグや制限に関する情報については「[MUCOM88 バグ・制限・補足情報](https://github.com/MUCOM88/mucom88/wiki/MUCOM88-%E3%83%90%E3%82%B0%E3%83%BB%E5%88%B6%E9%99%90%E3%83%BB%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1)」のページを参照下さい。


### メモリマップの変更点
- 64KB分の拡張メモリ(32KB×2バンク)を使用し、曲バイナリデータサイズの増量と安全性の確保を実現しています。<br>

|対象領域<br>[モジュール名]|変更前<br>(MUCOM88 Ver.1.7)|変更後<br>(MUCOM88em 20191117)|
|:-|:-|:-|
|MMLソース|MainRAM $0000-7FFF<br>$4800以降はFM音色エディタ[kbd]、SSGプリセット音色データ[ssgdat]、及びFMプリセット音色データ[voice.dat]の領域と重複|MainRAM $0000-7FFF<br>安全に32KBをフルに使用可能に|
|FM音色エディタ<br>[kbd]|MainRAM $4800-5AFF<br>MMLソース領域と重複|ERAM#0/1 $4800-5AFF<br>領域が破壊される危険性を解消|
|SSGプリセット音色データ<br>[ssgdat]|MainRAM $5E00-5EFF<br>MMLソース領域と重複|MainRAM $BE00-BEFF<br>領域が破壊される危険性を解消|
|FMプリセット音色データ<br>[voice.dat]|MainRAM $6000-7FFF<br>MMLソース領域と重複|ERAM#0/1 $6000-7FFF<br>領域が破壊される危険性を解消|
|曲バイナリデータ|MainRAM $C200-E3FF<br>$DE00以降は演奏モニタ[smon]、及びPCMデータアドレス情報と領域が重複|ERAM#0/0 $0000-7FFF<br>領域サイズを約8.5KBから32KBに増量、かつ安全に使用可能に|
|演奏モニタ<br>[smon]|MainRAM $DE00-E2FF<br>曲バイナリデータ領域と重複|MainRAM $DE00-E2FF<br>領域が破壊される危険性を解消|
|PCMデータアドレス情報|MainRAM $E300-E3FF<br>曲バイナリデータ領域と重複|MainRAM $E300-E3FF<br>領域が破壊される危険性を解消|
|コマンド処理・コンパイラ<br>[muc88]|MainRAM $9600-AAFF|MainRAm $9600-AAFF<br>$B7FFまで拡張可能に|
|N88BASIC拡張<br>[expand]|MainRAM $AB00-AFFF|MainRAM $B800-BDFF|
|演奏ルーチン<br>[music]|Main $B000-C1FF|MainlRAM $C000-D1FF<br>$DDFFまで拡張可能に|

