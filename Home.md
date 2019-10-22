## NewTowelExtendedMagicSkillクラスの使い方
### 引数
`(string 【QRコードの文字列】, bool 【上級コースかどうかの真理値】, string 【敵の属性】, string 【データベースのパス】)`
### フィールド
`Spell1`：呪文１,`Spell2`：呪文２,`Attribute`：呪文の属性,`Power`：攻撃力
### 使用例
```C#
var nems = new NewTowelExtendedMagicSkill("https://line.me/hoge", true, "FIRE", Application.StreamingAssetsPath+"/spells.db");

string spell1 = nems.Spell1;
string spell2 = nems.Spell2;
string attribute = nems.nems.Attribute;
int power = nems.Power;
```
 データベースは現状、Assets/StreamingAssetsフォルダにあるため、Application.StreamingAssetsPathでStreamingAssetsフォルダを指定、以降 ___/から___ データベースファイル名を記述。<br>
 必要なら`using QRCodeTranslator;`を追加。<br>
 