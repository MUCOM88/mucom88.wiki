本ページの以下のソフトウェアの情報についてまとめた物です。<br>
・MUSICLALF Ver.1.2(MUCOM88 Ver.1.7)<br>
・MUCOM88em 20191117<br>


## オリジナル(MUSICLALF Ver.1.2)からの主な変更点

- MUCOM88 Extendead Memory Edition (以下MUCOM88em)は、MUSICLALF Ver.1.2をPC-8801シリーズの拡張メモリ(64KB以上)に対応させた改良バージョンです。<br><主な特徴><br>
    - コンパイル・演奏可能な曲バイナリデータの最大サイズが従来の約8.5KBから32KBに増加。
    - 各機能のメモリ使用領域重複に起因する問題の解消により安全性が向上。
    - FMプリセット音色データの一部が破壊される仕様バグの修正。

### メモリマップの変更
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
|ワークエリア(FM音色処理用)|(無し)|MainRAM $C300-C34F<br>FMプリセット音色の@0・@1が破壊される問題への対応、及び拡張メモリに移動させたFMプリセット音色データを円滑にコンパイル処理する為に新設したワークエリア|

### 起動時のモジュールロード動作の変更
|対象領域<br>[モジュール名]|変更前<br>(MUCOM88 Ver.1.7)|変更後<br>(MUCOM88em 20191117)|
|:-|:-|:-|
|FM音色エディタ<br>[kbd]|MainRAMの$4800～にmlf88にてロード|MainRAMの$9A00～にmlf88で一旦ロードした後、本モジュールの後半の追加した転送処理(mlf88からキック)にてERAM#0/1の$4800～に転送。|
|FMプリセット音色データ<br>[voice.dat]|MailRAMの$6000～にmlf88にてロード|MainRAMの$C000～にmlf88で一旦ロードした後、FM音色エディタ[kbd]の後半に追加した転送処理(mlf88からキック)にてERAM#0/1の$6000～に転送。|
|(その他モジュール)|-|メモリマップの変更に伴い、不整合が発生しない様にmlf88からのロード処理(ロード順とロードアドレス)を変更。|



