# セットアップの仕方（v2.0）
このwikiではセットアップの仕方を解説します。

1. [プラグインのインストール](#プラグインのインストール)
2. [configの編集](#configの編集)
3. [サーバーのテスト](#サーバーのテスト)

## プラグインのインストール
1. プラグインの[最新バージョン](https://github.com/nova-27/DiscordConnect/releases)をダウンロードします。  
2. ダウンロードした`DiscordConnect-x.x.jar`をBungeecordの`plugins`に入れます
3. BungeeCordを起動すると、`plugins`に`DiscordConnect`フォルダが作成されて、その中に`config.yml`及び`messages.yml`が生成されます。

## configの編集
`plugins/DiscordConnect/config.yml`を開きます。
```yaml
token: xxxx
chatChannelIDs:
- 000000000000000000
playingGameName: サーバー稼働中！（{players}/{max}人）

prefix: "!"
toMinecraftFormat: "§9[Discord§7({channel_name})§9] §f<{name}>"
toDiscordFormat: "*({server})* **{sender}** : {message}"
```
### token
Discordボットのトークンを入力します。  
トークンの取得方法についてはググってください...
### chatChannelIDs
マインクラフトとチャットを連携するDiscordチャンネルのIDを入力します。  
そのチャンネルは全員が使えるように権限を設定しておくといいです。  
複数指定できます。
#### チャンネルIDの調べ方
`ユーザー設定`を開き、左メニューから`テーマ`を選択します。    
`詳細設定`の`開発者モード`を有効にします。  
`ユーザー設定`を閉じます。  
![開発者モード](image/developer_mode.png)  
チャンネルIDを取得したいチャンネル上で右クリックをして、`IDをコピー` を選びます。   
![チャンネルIDのコピー](image/copy_channelid.png)  
これでクリップボードにIDがコピーされました。
### playingGameName
ボットで`プレイ中`と表示する文字を設定します。  
{players}は接続中のプレイヤー数、{max}は最大接続可能人数に置き換えられます。  
例:「サーバーに{players}/{max}人います→サーバーに1/20人います（をプレイ中）」  
![プレイ中のゲーム](image/playing_game.png)
### prefix
Discord上のbotコマンドの接頭辞を設定します（**v2.0時点では未実装**）  
!の場合、ヘルプコマンドは「!help」となります
### toMinecraftFormat
DiscordのメッセージをMinecraftへ送信するときのフォーマットを設定します。    
{name}はDiscordのユーザー名に置き換えられます。
{channel_name}は送信元のチャンネル名に置き換えられます。  
![Minecraftへ](image/to_minecraft.png)
### toDiscordFormat
MinecraftのチャットメッセージをDiscordへ送信するときのフォーマットを設定します。   
{server}は送信元**Spigotサーバー名**に置き換えられます。    
{sender}はMinecraftのユーザー名に置き換えられます。  
{message}はメッセージに置き換えられます。  
![discordへ](image/to_discord.png)

## サーバーのテスト
BungeeCordを再起動、またはコンソールで`discon reload`してconfigを再読込し、コンソールにエラーが出ないか確認してください。  
これでセットアップは完了です。