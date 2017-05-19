# クラス

discord.pyで扱われているクラスとそのメソッドについてです。  
使用頻度の高いものを中心にまとめてあります。

## User(\*\*kwargs)

Discordのユーザーに関するクラス  

* `name` - ユーザー名 (str)
* `id` - ユーザーID (str)
* `bot` - ユーザーがBOTであるかどうかの判別 (bool)

## Message(\*\*kwargs)

Discordからのメッセージに関するクラス

* `author` - メッセージの送信者
* `content` - メッセージの内容 (str)
* `channel` - メッセージが送信されたチャンネル
* `server` - メッセージの送信されたサーバー
* `id` - メッセージのID (srt)
* `attachments` - メッセージの添付ファイルのリスト (list)
* `reactions` - メッセージのリアクション (list `Reaction`)
