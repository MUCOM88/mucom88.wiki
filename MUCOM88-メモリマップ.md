本ページの以下のソフトウェアの情報についてまとめた物です。<br>
・MUSICLALF Ver.1.0(MUCOM88 Ver.1.5)<br>
・MUSICLALF Ver.1.1(MUCOM88 Ver.1.6相当)<br>
・MUSICLALF Ver.1.2(MUCOM88 Ver.1.7)<br>
・MUCOM88em 20191025 (Ver.0.20)

## メモリマップ・モジュール別外部参照アドレス(外部リンク)
- [MUSICLALF Ver.1.0～1.2](https://docs.google.com/spreadsheets/d/e/2PACX-1vS5-e7Flcc9qf5mHA0yZYCevdmtp5QDmjdfTo_xSKHoYvyPzPoI5Dg47CoHhZvlj56g5iRQi3OhDaFc/pubhtml)
- [MUCOM88em 20191025 (Ver.0.20) (拡張メモリ対応MUCOM88)](https://docs.google.com/spreadsheets/d/e/2PACX-1vS4gerbpMWBsy9ZMGgTeNeIJ9sn_NAp1_Q2K3e71VzJQOazJo_zBVjlW3SWPZ7VS8an69lN2tho45SG/pubhtml)
- [(参考)拡張メモリ非搭載機で32KBの曲バイナリデータを扱うためのメモリマップ案](https://docs.google.com/spreadsheets/d/e/2PACX-1vQVOnOsxq3lh7_vbMxCgxkuGCTTwkjPPpjBjAmj8JQKCX5TddL4b1CYj2e5tEo_kf8kUk7NMlKyNj0j/pubhtml?gid=0&single=true)


### 補足説明
- メモリマップシート：青のセルはシステム領域です。<br>
- メモリマップシート：オレンジのセルは他の領域と重複しているため破壊される可能性がある領域です。<br>
- メモリマップシート：赤字の項目は従来の場所から移動させている領域です(MUCOM88emのみ)。<br>
- モジュール別外部参照アドレスシート：緑色のセルは自身のモジュール内のジャンプテーブル(若しくは直アドレス)です。<br>
- モジュール別外部参照アドレスシート：グレーのセルはラベルはあるものの使用されていないものです。
