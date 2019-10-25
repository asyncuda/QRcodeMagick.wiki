## NewTowelExtendedMagicSkillクラスの使い方
### 引数
`(string 【QRコードの文字列】, int 【ステージ難易度】, string 【敵の属性】, string 【データベースのパス】)`<br>
__10/25(Fri)追記__ ステージ難易度は１～４。ステージ難易度が1(, 4)の場合、敵の属性を定義しないためnullを指定。
### フィールド
`Spell1`：呪文１, `Spell2`：呪文２, `Attribute`：呪文の属性, `Power`：攻撃力
### 使用例
属性をつける(ステージ難易度2以上の)場合
```C#
var nems = new NewTowelExtendedMagicSkill("https://line.me/hoge", 3, "FIRE", Application.streamingAssetsPath+"/spells.db");

string spell1 = nems.Spell1;
string spell2 = nems.Spell2;
string attribute = nems.nems.Attribute;
int power = nems.Power;
```
__10/25(Fri)追記__ 属性を付けない(ステージ難易度1の)場合のインスタンス化
```C#
var nems2 = new NewTowelExtendedMagicSkill("https://line.me/hoge", 1, null, Application.streamingAssetsPath+"/spells.db"); //上述の通り第3引数がnullであることに注意
```
 属性をつけない場合、インスタンスのフィールドAttributeを参照してもnullが返るので注意。<br>
 <br>
必要なら`using QRCodeTranslator;`を追加。<br>
 