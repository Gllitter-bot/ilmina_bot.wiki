# 基本的なBOTの作り方

かなり基本的なBOTの作り方についてです。  
プログラムの細かい部分にも触れながら説明します。  

## 必要な記述

まずはdiscord上でBOTを動かすのに最低限必要な記述についてです。
```py
import discord

client = discord.Client()

client.run('BOTのトークン')
```
これはdiscordというモジュールのインポートとBOTの起動を行っています。  
インポートはプログラムの途中でも問題ありませんが、client.runについては必ずプログラムの最後に記述してください。  
BOTのトークンは[Discordの開発者ページ](https://discordapp.com/developers/)から取得することが出来ます。  
詳しい方法については後述する、かもしれません。
```py
#BOTのログイン
@client.event
async def on_ready():
```
上記を含めたものが最も基本的なBOTのプログラムになります。

## よく使う記述  

更新予定。
