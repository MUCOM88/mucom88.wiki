本項目はMUCOM88 Ver.1.5(MUSICLALF Ver.1.0)、及びMUCOM88 Ver.1.7(MUSICLALF Ver.1.2)についてまとめた情報です。<br>


### 各MMLコマンドの初期値・補足情報

OPEN MUCOM88公式の[MMLリファレンス](https://github.com/onitama/mucom88/wiki/MML%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)を補う事を目的してまとめた情報になります。

※初期化されないコマンドは未記述の場合、直前に再生した曲のパラメータを引き継いでしまうので注意が必要。

|コマンド|未記述時の初期値|コマンドの使用可能パート・補足|
|:-|:-|:-|
|C|128|[FM][SSG][ADPCM][RHYTHM]<br>内部的には各音符の音長パラメータに作用する。<br>※指定可能範囲<br>　0～255|
|t|初期化されない|[FM][SSG][ADPCM][RHYTHM]<br>実質的に設定必須。(もしくはTコマンドを指定)<br>内部的にはyコマンド(y38,n)に変換されている。<br>SSGパートへの記述は制限がある。|
|T|初期化されない|[FM][SSG][ADPCM][RHYTHM]<br>実質的に設定必須。(もしくはtコマンドを指定)<br>内部的にはCの値に基づいてタイマーBの値を算出してyコマンド(y38,タイマーB値)に変換されている。<br>SSGパートへの記述は制限がある。|
|@|-|[FM][SSG][ADPCM][RHYTHM]<br>設定必須。(もしくはEコマンドを指定(SSGの場合))|
|o|6|[FM][SSG][ADPCM]<br>内部的には各音符の音程パラメータに作用する。|
|v|FM:-4<br>SSG:0<br>ADPCM:-4<br>RHYTHM:全体音量は初期化されない、個別音量は全て0|[FM][SSG][ADPCM][RHYTHM]<br>実質的に設定必須。<br>ADPCMはタイ・スラーの途中では変化させられない。<br>※指定可能範囲<br>　FM:-4～15 (Total Level=54～2)<br>　ADPCM:-4～251 (Level Control=0～255)<br>|
|q|0|[FM][SSG][ADPCM][RHYTHM]<br>
|p|FM:3<br>ADPCM:3<br>RHYTHM:初期化されない|[FM][ADPCM][RHYTHM]<br>★RHYTHMは意図せず直前に再生した曲の影響を受けやすいので注意。|
|l|24クロック分<br>(例:C128ならl8.、C96ならl4)|[FM][SSG][ADPCM][RHYTHM]<br>付点も指定可。|
|%|24|[FM][SSG][ADPCM][RHYTHM]|
|D|0|[FM][SSG][ADPCM]<br>FMはF-Num値(0～2047)に直接作用。Block値(0～7)は変化しない。<br>SSGはFP値(4095～0)に直接作用。オクターブがo1から1上がる毎にFP値に対する変化量は半分になる。<br>ADPCMはDELTA-N値(0～65535)に直接作用する。<br>※指定可能範囲<br>　-65535～65535|
|{...}|-|[FM][SSG][ADPCM]<br>ポルタメントコマンドは内部的にはMコマンドの近似値(M1,?,?,255)に変換されている。<br>音程の移動可能範囲や精度はMコマンドに依存する為、期待する動作にならない場合がある。|
|[...]n|-|[FM][SSG][ADPCM][RHYTHM]<br>ループ回数の指定可能範囲は1～256。|
|K|0|[FM][SSG][ADPCM]<br>内部的には各音符の音程パラメータに作用する。|
|V|0|[FM][SSG][ADPCM][RHYTHM]<br>内部的にはvコマンドの値に作用する。(単独では意味を成さない。)<br>RHYTHMはvコマンドの全体音量に対して作用する。|
|k|0|[FM][SSG][ADPCM][RHYTHM]<br>(MUCOM88 V1.7のみ)<br>内部的には各音符の音程パラメータに作用する。|
|s|0|[FM][SSG][ADPCM][RHYTHM]<br>(MUCOM88 V1.7のみ)|
|H|初期化されない|[FM]<br>★意図せず直前に再生した曲の影響を受けやすいので注意。|
|R|0|[FM][SSG]<br>キーオフ時、キーオフの代わりに以下の計算式の音量に設定して発音を続ける。<br>FMの場合:int((現在の音量+リバーブ値+4)/2)-4<br>SSGの場合:int((現在の音量+リバーブ値)/2)
|RF|0|[FM][SSG]|
|Rm|0|[FM][SSG]|
|M|全て0|[FM][SSG][ADPCM]|
|MF|0|[FM][SSG][ADPCM]|
|S|初期化されない|[FM3]<br>★意図せず直前に再生した曲の影響を受けやすいので注意。|
|E|-|[SSG]<br>設定必須。(もしくは@コマンドを指定)|
|P|1|[SSG]|
|w|初期化されない|[SSG]|
|s|初期化されない|[SSG]<br>(MUCOM88 V1.5のみ)|
|m|初期化されない|[SSG]<br>(MUCOM88 V1.5のみ)|
|y|-|[FM][ADPCM][RHYTHM]<br>レジスタ番号の指定可能範囲は0～178。180～182の領域は指定できない。<br>SSGパートには記述出来ないが、SSGに関する領域は指定可能。<br>ADPCMに関する領域は指定不可能。|
|vm|0|[ADPCM]|
