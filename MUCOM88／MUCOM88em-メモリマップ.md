本ページは以下のソフトウェアの情報についてまとめた物です。<br>
 - MUSICLALF Ver.1.0～1.2(MUCOM88 Ver.1.5～1.7)<br>
 - MUCOM88em 20191117 (Ver.0.30)

## メモリマップ(外部リンク)
MUSICLALF Ver.1.0～1.2(MUCOM88 Ver.1.5～1.7)とMUCOM88em 201117(Ver.0.30)ではメモリ配置が大きく異なるため、個別の資料として掲載しています。
- [MUSICLALF Ver.1.0～1.2](https://docs.google.com/spreadsheets/d/e/2PACX-1vS5-e7Flcc9qf5mHA0yZYCevdmtp5QDmjdfTo_xSKHoYvyPzPoI5Dg47CoHhZvlj56g5iRQi3OhDaFc/pubhtml)
- [MUCOM88em 20191117 (Ver.0.30)](https://docs.google.com/spreadsheets/d/e/2PACX-1vS4gerbpMWBsy9ZMGgTeNeIJ9sn_NAp1_Q2K3e71VzJQOazJo_zBVjlW3SWPZ7VS8an69lN2tho45SG/pubhtml)
    - [MUCOM88em 201912xx (次期バージョン)](https://docs.google.com/spreadsheets/d/e/2PACX-1vTKJ4k_tyhEFgX0FbMlxetc-5MQA-5Rvum4qy1n4hgHfbACd_uqh_Cb05mOxkeqKB--bmeH8Yvo_HLX/pubhtml)
### 補足
- メモリマップシート
    - 青のセルはシステム領域です。<br>
    - オレンジのセルは他の領域と重複しているため破壊される可能性がある領域です。<br>
    - 赤字の項目は従来の場所から移動させている領域です(MUCOM88emのみ)。<br>
- モジュール別外部参照アドレスシート<br>
    - 緑色のセルは自身のモジュール内のジャンプテーブル(若しくは直アドレス)です。<br>
    - グレーのセルはラベルはあるものの使用されていないものです。
    - グレーのセルでかつ取り消し線の物は明らかに不要なものです。