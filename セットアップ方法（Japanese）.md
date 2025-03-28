# セットアップ方法
このページではDiscordConnectをBungeeCordプロキシに導入する方法を解説します。

1. [プラグインのインストール](#プラグインのインストール)
2. [configの編集](#configの編集)
3. [サーバーのテスト](#サーバーのテスト)
4. [LunaChat併用時の注意](#LunaChat併用時の注意)

## プラグインのインストール
1. プラグインの[最新バージョン](https://github.com/nova-27/DiscordConnect/releases)をダウンロードします。  
2. ダウンロードした`DiscordConnect-x.x.jar`をBungeeCordの`plugins`に入れます
3. BungeeCordを起動すると、`plugins`に`DiscordConnect`フォルダが作成されて、その中に`config.yml`及び`messages.yml`が生成されます。

## configの編集
`plugins/DiscordConnect/config.yml`を開きます。
```yaml
token: xxxx
chatChannelIDs:
  - 000000000000000000
playingGameName: サーバー稼働中！（{players}/{max}人）

toMinecraftFormat: "§9[Discord§7({channel_name})§9] §f<{name}> {message}"
toDiscordFormat: "*({server})* **{sender}** : {message}"

hiddenServers:
  - test

updateCheck: true
# この値は変更しないでください！ (Don't change the value!)
configVersion: 5
```
### token
Discordボットのトークンを入力します。  
**[Discord Developer Portal](https://discord.com/developers/applications/)で`MESSAGE CONTENT INTENT`を有効にする必要があります。**
![MESSAGE CONTENT INTENT](image/message_content_intent.png)
### chatChannelIDs
Minecraftとチャットを連携するDiscordチャンネルのIDを入力します。   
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
![playingGame](image/playing_game.png)
### toMinecraftFormat
DiscordのメッセージをMinecraftへ送信するときのフォーマットを設定します。    
{name}はDiscordのユーザー名に置き換えられます。（表示名ではありません）  
{channel_name}は送信元のチャンネル名に置き換えられます。  
{message}は本文や添付ファイルのリンクに置き換えられます。
![Minecraftへ](image/to_minecraft.png)
### toDiscordFormat
MinecraftのチャットメッセージをDiscordへ送信するときのフォーマットを設定します。   
{server}は送信元**Spigotサーバー名**に置き換えられます。    
{sender}はMinecraftのユーザー名に置き換えられます。  
{message}はメッセージに置き換えられます。  
![discordへ](image/to_discord.png)
### hiddenServers
チャットやアクティビティ（移動メッセージなど）をDiscordに転送しないSpigotサーバー名を設定します。  
サーバー名はBungeeCordの`config.yml`の`servers`に記載されているものを指定します。  
複数指定できます。
### updateCheck
起動毎にプラグインの新しいバージョンがあるか確認します。  
falseでこの機能を無効にできます。
### configVersion
configのアップデートを検知するために使用される値です  
**むやみに変更しないでください**

## サーバーのテスト
BungeeCordを再起動するかコンソールで`discon reload`してconfigを再読込し、コンソールにエラーが出ないか確認してください。  
これでセットアップは完了です。

## LunaChat併用時の注意
必ずLunaChatの`config.yml`の`globalChannel`にグローバルチャンネル名を入力してください。  
設定しないとメッセージが転送されません。  
**LunaChat導入時はhiddenServersの設定に関わらずglobalChannelのメッセージは全てDiscordに転送されるため、
隠したい場合はhiddenServers専用のLunaChatチャンネルを作成してください。**