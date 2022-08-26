https://docs.microsoft.com/ja-jp/windows/apps/design/shell/  

パッケージの追加が必要  
<img width="515" alt="image" src="https://user-images.githubusercontent.com/97685486/186910327-1b5ce531-4fde-4aae-943c-b440ce3905f1.png">  

# トースト通知  
<img width="342" alt="image" src="https://user-images.githubusercontent.com/97685486/186592526-5c837c7d-a66e-4fa9-aafc-c284eea18364.png">  

トースト通知は、ユーザーの画面の右下と通知センター (Windows 10のアクション センターと呼ばれます) に表示されるWindows通知  

## ローカルトースト通知

トースト通知のパターン  
https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/adaptive-interactive-toasts?tabs=builder-syntax  


```C#
// 全てのトースト履歴をクリア
ToastNotificationManagerCompat.History.Clear();

// 対象グループのトースト履歴を削除
ToastNotificationManagerCompat.History.RemoveGroup( "GroupName" );

// 対象タグのトースト履歴を削除
ToastNotificationManagerCompat.History.Remove( "TagName" );

// 対象タグ・グループに一致するトースト履歴を削除
ToastNotificationManagerCompat.History.Remove( "TagName", "GroupName" );
```


# バッジ通知  
<img width="202" alt="image" src="https://user-images.githubusercontent.com/97685486/186592648-c18bea7a-3ad5-4a10-b72c-7f54fa13e7c8.png">  

アプリ特有の概要や状態情報を伝達する  
- ネットワーク接続状態  
- ユーザーの状態  
- 未読メールの数  
- ソーシャル メディア アプリでの新しい投稿数  
など  

通知バッジは、アプリが実行されているかどうかに関係なく  
アプリのタスク バーのアイコンとスタート タイルの右下隅に表示される  

- 数値バッジ
- グリフバッジ（アイコンで状態を表す）

# プッシュ通知  

Windows プッシュ通知サービス (WNS) を利用することで  
独自のクラウド サービスからトースト更新、タイル更新、バッジ更新、直接更新を送ることができる  

サービスの登録が必要で、めんどそう。  

# タスク バー  

アプリのタスク バーへのピン留めをアプリから促すことができる  

# タイトル バー

タイトルバーを自分でカスタマイズできるよって話かね  

# ライブタイル

タイルとは、[スタート] メニュー上でアプリを表すもの  
<img width="247" alt="image" src="https://user-images.githubusercontent.com/97685486/186593965-b5b63b99-26eb-40d4-a7c6-7dafa0a04352.png">  
<img width="286" alt="image" src="https://user-images.githubusercontent.com/97685486/186593998-2d563d2b-417c-445c-9e1b-347a1b4cfb2f.png">  

Package.appxmanifestで設定  
<img width="760" alt="image" src="https://user-images.githubusercontent.com/97685486/186594349-4a712856-1800-4e5f-973d-78af88ef75c2.png">

## ローカル タイル通知

URI をポーリングして、タイルの状態を更新したりもできるっぽい。

https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/sending-a-local-tile-notification  



# 通知・配信方法

https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/choosing-a-notification-delivery-method  

ローカル : タイル、バッジ、トースト  
　アプリが実行されている間、タイルやバッジを直接更新している間  
　またはトースト通知を送信している間に通知を送信する API 呼び出しのセットです。   

　* 音楽アプリでは、タイルを更新して "再生中" の音楽を表示  
　* ゲーム アプリでは、ユーザーがゲームから離れるとタイルを更新してユーザーのハイ スコアを表示  
　* グリフでアプリに新しい情報があることが示されたバッジは、アプリがアクティブ化されるとクリア  

スケジュール : タイル、トースト  
　指定した時間に更新が行われるように事前に通知をスケジュールする API 呼び出しのセットです。   

　* カレンダー アプリでは、予定されている会議用のトースト通知のアラームを設定  

定期的 : タイル、バッジ  
　クラウド サービスをポーリングして新しいコンテンツの有無を調べて  
　タイルとバッジを一定の間隔で定期的に更新する通知です。   

　* 天気予報アプリでは、予報を表示するタイルを 30 分間隔で更新  
　* "日替わりセール情報" サイトでは、本日のお買い得品を毎朝更新  
　* イベントまでの日数を表示するタイルでは、表示される日数のカウントダウンを毎日深夜 0 時に更新  

プッシュ : タイル、バッジ、トースト、直接  
　アプリが実行されていなくてもクラウド サーバーから送信される通知です。   

　* ショッピング アプリでは、トースト通知を送信して、ユーザーが注目している商品のセール情報  
　* ニュース アプリでは、ニュース速報が発生したときにタイルを更新  
　* スポーツ アプリでは、試合の進行中にタイルを更新  
　* 通信アプリでは、メッセージや電話の着信をアラートで知らせる  

# ツール

Notifications Visualizer  
https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/notifications-visualizer  

タイルとトースト通知の視覚的なプレビューが行える

