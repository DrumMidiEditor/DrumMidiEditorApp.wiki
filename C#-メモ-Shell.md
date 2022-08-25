https://docs.microsoft.com/ja-jp/windows/apps/design/shell/  

# トースト通知  
<img width="342" alt="image" src="https://user-images.githubusercontent.com/97685486/186592526-5c837c7d-a66e-4fa9-aafc-c284eea18364.png">  

トースト通知は、ユーザーの画面の右下と通知センター (Windows 10のアクション センターと呼ばれます) に表示されるWindows通知  

## ローカルトースト通知

トースト通知のパターン  
https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/adaptive-interactive-toasts?tabs=builder-syntax  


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




# ツール

Notifications Visualizer  
https://docs.microsoft.com/ja-jp/windows/apps/design/shell/tiles-and-notifications/notifications-visualizer  

タイルとトースト通知の視覚的なプレビューが行える

