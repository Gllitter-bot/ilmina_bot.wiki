# 基本的なBOTの作り方

かなり基本的なBOTの作り方についてです。  
プログラムの内容にも触れながら説明します。  

## 必要な記述

まずは、discord上でBOTを動かすのに最低限必要な記述についてです。
```py
import discord

client = discord.Client()

client.run('BOTのトークン')
```
これはdiscordというモジュールのインポートとBOTの起動を行っています。  
client.runについては、 __必ずプログラムの最後__ に記述してください。  
BOTのトークンは、[Discordの開発者ページ](https://discordapp.com/developers/)から取得することが出来ます。  
詳しい方法については後述する、かもしれません。
```py
# BOTの起動とログイン
@client.event
async def on_ready():
```
上記を含めたものが最も基本的なBOTのプログラムになります。
```py
# サンプル
import discord

client = discord.Client()

@client.event
async def on_ready():
    print("ユーザー名:", client.user.name)
    print("ユーザーID:", client.user.id)

client.run('BOTのトークン')
```
