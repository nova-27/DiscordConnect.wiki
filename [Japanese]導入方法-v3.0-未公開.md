# 導入方法 v3.0
このページでは導入方法を説明します。

1. [プラグインのインストール](#プラグインのインストール)
2. [Botの作成](#Botの作成)
3. [開発者モードの有効化](#開発者モードの有効化)
4. [configの編集](#configの編集)
5. [サーバーのテスト](#サーバーのテスト)
6. [LunaChat併用時の注意](#LunaChat併用時の注意)

## プラグインのインストール
1. プラグインの [最新バージョン](https://github.com/nova-27/DiscordConnect/releases) をダウンロードします。  
2. ダウンロードした`DiscordConnect-x.x.jar`をBungeeCordの`plugins`に入れます
3. BungeeCordを起動すると、`plugins`に`DiscordConnect`フォルダが作成されて、その中に`config.yml`及び`messages.yml`が生成されます。

## Botの作成
[Botアカウントの作成](https://discordpy.readthedocs.io/ja/latest/discord.html) などのページを参考にBotを作成します。  
Botの招待リンクを作成する時、`OAuth2 URL Generator`の`SCOPES`で`applications.commands`にチェックを入れてください。  
Discordのスラッシュコマンド機能を利用するために必要です。  

## 開発者モードの有効化
チャンネルIDのコピーを行うためには、開発者モードを有効化する必要があります。    
`ユーザー設定`を開き、左メニューから`テーマ`を選択します。    
`詳細設定`の`開発者モード`を有効にします。  
`ユーザー設定`を閉じます。  
![開発者モード](image/developer_mode.png)  

## configの編集
`plugins/DiscordConnect/config.yml`を開きます。
```yaml
token: xxxx
chatChannelIDs:
- 000000000000000000
playingGameName: サーバー稼働中！（{players}/{max}人）

globalCmdAlias: "discon"
adminRole: "admin"
toMinecraftFormat: "§9[Discord§7({channel_name})§9] §f<{name}>"
toDiscordFormat: "*({server})* **{sender}** : {original}"
updateCheck: true

# LunaChat使用時にのみ有効 (Only when using the LunaChat plugin)
japanizeFormat: "*({server})* **{sender}** : {original} ({japanized})"

# この値は変更しないでください！ (Don't change the value!)
configVersion: 5
```
### token
Discordボットのトークンを入力します。  
[Botの作成](#Botの作成) で作成したBotのtokenを入力します。  

### chatChannelIDs
マインクラフトとチャットを連携するDiscordチャンネルのIDを入力します。  
そのチャンネルは全員が使えるように権限を設定しておくといいです。  
複数指定できます。
#### チャンネルIDの調べ方
チャンネルIDを取得したいチャンネル上で右クリックをして、`IDをコピー` を選びます。   
![チャンネルIDのコピー](image/copy_channelid.png)  

### playingGameName
ボットで`プレイ中`と表示する文字を設定します。  
{players}は接続中のプレイヤー数、{max}は最大接続可能人数に置き換えられます。  
例:「サーバーに{players}/{max}人います→サーバーに1/20人います（をプレイ中）」  
![プレイ中のゲーム](image/playing_game.png)

### globalCmdAlias
Discord上のbotコマンドのグローバルコマンドを設定します。  
`discon`の場合、ヘルプコマンドは`/discon help`となります

### adminRole
管理者専用コマンドを実行できる役職名（ロール名）を入力します。  
reloadコマンド等は、adminRoleに指定されたロールを持っている人のみが実行できます。  

### toMinecraftFormat
DiscordのメッセージをMinecraftへ送信するときのフォーマットを設定します。    
{name}はDiscordのユーザー名に置き換えられます。
{channel_name}は送信元のチャンネル名に置き換えられます。  
![Minecraftへ](image/to_minecraft.png)

### toDiscordFormat
MinecraftのチャットメッセージをDiscordへ送信するときのフォーマットを設定します。   
{server}は送信元**Spigotサーバー名**に置き換えられます。    
{sender}はMinecraftのユーザー名に置き換えられます。  
{original}はメッセージに置き換えられます。  
![discordへ](image/to_discord.png)

### updateCheck
起動毎にプラグインの新しいバージョンがあるか確認します。  
falseでこの機能を無効にできます。

### japanizeFormat
**（LunaChatを使っている場合のみ有効）**  
LunaChatのグローバルチャンネルに送信されたメッセージをJapanize変換した文字を、Discordに転送するときのフォーマットを設定します。

`{server}`は送信元Spigotサーバー名に置き換えられます  
`{sender}`はMinecraftのユーザー名に置き換えられます。  
`{original}`はJapanize変換前のメッセージに置き換えられます。  
`{japanized}`はJapanize変換後のメッセージに置き換えられます。  

![LunaChat](image/lunachat.png)

### configVersion
configのアップデートを検知するために使用される値です  
**むやみに変更しないでください**

## サーバーのテスト
BungeeCordを再起動、またはコンソールで`discon reload`してconfigを再読込し、コンソールにエラーが出ないことを確認してください。  
これでセットアップは完了です。

## LunaChat併用時の注意
必ずLunaChatの`config.yml`の`globalChannel`にグローバルチャンネル名を入力してください。  
設定しないとメッセージが転送されません。