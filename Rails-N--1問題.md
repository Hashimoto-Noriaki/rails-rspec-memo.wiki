2022年01月19日投稿
###　N + 1問題
***ループ処理の中でSQLを発行した際にSQLが大量に増えてしまうことです。***
言い換えるとデータベースのアクセス数が増えすぎてしまうことです。

###　N + 1問題の具体例
野球選手検索アプリがあると想定します。

チーム(teams)とそれに所属する選手(players)を例に説明します。

teamsテーブル

|id|name|
|---|-----|
|1|巨人|
|2|阪神|
|3|広島|

playersテーブル

|id|team_id|name|
|---|-----|-----|
|1|1|佐藤選手|
|2|1|田中選手|
|3|2|鈴木選手|
|4|2|渡辺選手|
|5|3|高橋選手|
|6|3|山田選手|

1チームに複数の選手が所属しているので1対多の関係です。


```app/models/team.rb
class Team < ApplicationRecord
  has_many :players
end
```

```app/models/player.rb
class Team < ApplicationRecord

end
```

各チームに所属する人選手の名前を出力します。
SQLのコメントも出しておきます。

```rb
#SELECT * FROM team; #全チームの選手のデータを取得
Team.all.each do |team|
  puts team.player
 #巨人
　　#阪神
　　　#広島

#SELECT * FROM team　　WHERE  team_id =1; #teamの巨人の選手　佐藤、田中選手を出力
#SELECT * FROM team　　WHERE  team_id =2; #teamの阪神の選手　鈴木、渡辺選手を出力
#SELECT * FROM team　　WHERE  team_id =3;　　#teamの広島の選手　高橋、山田選手を出力

#　ループ処理でどんどんSQLが発行されています。　
#チーム数が1000,2000チームになるとどんどんSQLは増えていってしまいます。


Team.players.each do |player|
     puts player.name

#佐藤選手
#田中選手
#鈴木選手
#渡辺選手
#高橋選手
#山田選手
end
end
```
***ループ処理でどんどんSQLが発行され***ています。　
チーム数が***1000,2000チームになるとどんどんSQLは増えて***いってしまいます。

###　　N + 1問題の対策

⚫︎```JOIN```
***SQLのjoinを使ってSQL1本で全てのデータを取ってくるイメージです。***

```rb
#SELECT * FROM Team INNER JOIN player ON team.id = player.team_id;
#teamテーブルにplayerテーブルをjoin(配列の要素を結合して一つの文字列にする)
Team.join(:player).all.each do |team|
   Team.players.each do |player|
end
end
```

⚫︎```EagerLoad(先にSELECT)```
***SQL1本で全てのデータを取ってくるのではなく一気にSELECTすることです。***

```rb
#SELECT FROM team;
#SELECT * FROM team WHERE team_id IN(1,2,3); #INで１、２、３を1本にする
Team.includes(:player).all.each do |team|
     Team.players.each do |player|
end
end
```

⚫︎補足
```LazyLoad(遅延SELECT)```と言うものもあります。
欠点としてはSQLが複数発行されてしまいます。

```rb
Team.all.each do |team|
  #SELECT * FROM team　　WHERE  team_id =1;
  #SELECT * FROM team　　WHERE  team_id =2;
   team.players.each do |player|
end
end
```

⚫︎注意点
上のやり方では2点注意があります。

・メモリがオーバー(スワップ)する
・件数を区切りながら処理する


⚫︎参考資料

https://qiita.com/massaaaaan/items/4eb770f20e636f7a1361
