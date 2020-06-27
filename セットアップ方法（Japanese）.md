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

toMinecraft: "§9[Discord] §f<{name}> "
toDiscord: "*({server})* **{sender}** : {message}"
PlayingGame: サーバー稼働中！（{players}/{max}人）
```
### Token
Discordボットのトークンを入力します。  
トークンの取得についてはググってください...
### ChannelID
マインクラフトとチャットを連携するDiscordチャンネルのIDを入力します。  
そのチャンネルは全員が使えるように権限を設定しておくといいです。
#### チャンネルIDの調べ方
`ユーザー設定`を開き、左メニューから`テーマ`を選択します。    
`詳細設定`の`開発者モード`を有効にします。  
`ユーザー設定`を閉じます。  
![開発者モード](image/developer_mode.png)  
チャンネルIDを取得したいチャンネル上で右クリックをして、`IDをコピー` を選びます。   
![チャンネルIDのコピー](image/copy_channelid.png)  
これでクリップボードにIDがコピーされました。
### Prefix
Discord上のbotコマンドの接頭辞を設定します。  
!の場合、ヘルプコマンドは「!help」となります（**現在はコマンド未実装**）
### toMinecraft
DiscordのメッセージをMinecraftへ送信するときのフォーマットを設定します。    
{name}はDiscordのユーザー名に置き換えられます。  
### toDiscord
MinecraftのチャットメッセージをDiscordへ送信するときのフォーマットを設定します。   
{server}は送信元**Spigotサーバー名**に置き換えられます。    
{sender}はMinecraftのユーザー名に置き換えられます。  
{message}はメッセージに置き換えられます。  
![discordへ](image/to_discord.png)
### PlayingGame
ボットで`プレイ中`と表示する文字を設定します。  
{players}は接続中のプレイヤー数、{max}は最大接続可能人数に置き換えられます。  
例:「サーバーに{players}/{max}人います→サーバーに1/20人います（をプレイ中）」  
![プレイ中のゲーム](image/playing_game.png)

## サーバーのテスト
BungeeCordを起動し、コンソールにエラーが出ないか確認してください。  
発生していなければセットアップは完了です。