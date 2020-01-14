本ページは以下のソフトウェアの情報についてまとめた物です。<br>
 - MUSICLALF Ver.1.0～1.2(MUCOM88 Ver.1.5～1.7)<br>
 - MUCOM88em 20191117 (Ver.0.30)

## メモリマップ(外部リンク)
- [MUSICLALF Ver.1.0～1.2](https://docs.google.com/spreadsheets/d/e/2PACX-1vS5-e7Flcc9qf5mHA0yZYCevdmtp5QDmjdfTo_xSKHoYvyPzPoI5Dg47CoHhZvlj56g5iRQi3OhDaFc/pubhtml)

MUCOM88emはメモリマップが大きく異なるため、別途[MUCOM88em メモリマップ](https://github.com/MUCOM88/mucom88/wiki/MUCOM88em-%E3%83%A1%E3%83%A2%E3%83%AA%E3%83%9E%E3%83%83%E3%83%97)を参照して下さい。<br>
### 補足
- メモリマップシート
    - 青のセルはシステム領域です。<br>
    - オレンジのセルは他の領域と重複しているため破壊される可能性がある領域です。<br>
    - 赤字の項目は従来の場所から移動させている領域です(MUCOM88emのみ)。<br>
- モジュール別外部参照アドレスシート<br>
    - 緑色のセルは自身のモジュール内のジャンプテーブル(若しくは直アドレス)です。<br>
    - グレーのセルはラベルはあるものの使用されていないものです。
    - グレーのセルでかつ取り消し線の物は明らかに不要なものです。