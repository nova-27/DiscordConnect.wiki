# セットアップの仕方
このwikiではセットアップの仕方を解説します。

1. [プラグインのインストール](#プラグインのインストール)
2. [configの編集](#configの編集)
3. [サーバーのテスト](#サーバーのテスト)

## プラグインのインストール
1. プラグインの最新バージョン（[こちら](https://github.com/nova-27/DiscordConnect/releases)）をダウンロードします。  
2. ダウンロードした`DiscordConnect-x.x.jar`をBungeecordの`plugins`に入れます  
3. プラグインの動作に必要な（[Discord Bot API - JDA](https://www.spigotmc.org/resources/discord-bot-api-jda.49783/)）をダウンロードします  
4. ダウンロードした`Discord_Bot_API_-_Vx.x.jar`をBungeecordの`plugins`に入れます  
5. BungeeCordを起動すると、`plugins`に`DiscordConnect`フォルダが作成されて、その中に`config.yml`及び`messages.yml`が生成されます。   
6. 生成されたのを確認した後、BungeeCordを停止します。  

## configの編集
`plugins/DiscordConnect/config.yml`を開きます。
```yaml
Token: xxxx
ChannelID: 000000000000000000
Prefix: !

toMinecraft: "§9[Discord] §f<{name}>"
toDiscord: "*({server})* **{sender}** : {message}"
PlayingGame: サーバー稼働中！（{players}/{max}人）
```
### Token
Spigotなどのサーバーにいるプレイヤーが0人になって、何分後にそのサーバーを閉じるかを設定します。  
BungeeCord自体は自動的に閉じません。
### SocketPort
BungeeCordとSpigotの情報通信に使うポート番号を指定します。  
通常はデフォルトのままでOKです。  
既に30000ポートが使われている場合は、変更してください。  
**そのポートを一般公開（ポート転送設定）しないでください！！**  
内部通信向けに作られた簡易的なものとなっているので、悪用される場合があります。

## サーバーのテスト
BungeeCordを起動し、コンソールにエラーが出ないか確認してください。  
発生していなければセットアップは完了です。