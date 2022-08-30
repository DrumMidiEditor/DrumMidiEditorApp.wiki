Welcome to the DrumMidiEditorApp wiki!  
<img width="854" alt="image" src="https://user-images.githubusercontent.com/97685486/184241378-1a4e0d80-f1b6-4f93-a5a3-163491a3dc04.png">  

### 実行環境  

<img width="284" alt="image" src="https://user-images.githubusercontent.com/97685486/182602780-22433054-0a64-4e2d-a41b-3394893d5f53.png">  

### 使用ライブラリ（WinUI3対応）  

| 使用パッケージ | メモ |
| --- | --- |
| Microsoft.Windows.SDK.BuildTools | |
| Microsoft.WindowsAppSDK | |
| Microsoft.Graphics.Win2D | Canvasの描画に使用 |
| Microsoft.ML | 機械学習に使用（活用できてません） |
| NAudio | BGM再生、周波数解析に使用 |
| OpenCvSharp4.Windows | MP4の動画出力に使用 |

### 更新履歴
| date | version | overview |
| --- | --- | --- |
| 2022.08.xx | 0.1.4.0 | [機能改善]<br>- プレイヤー専用アプリ作ろうかなと思い、Editerの処理と共通処理になりそうなところをClassLiblay化<br>- ColorPicker Flyout対応 |
| 2022.08.xx | 0.1.3.0 | [機能改善]<br>- Page.Edit シート移動時にFlyout表示で入力範囲を拡大<br>- Errorログ出力時に、既定でCallbackを呼び出すように修正<br>- TraceLogをファイル出力するように設定<br>- プレイヤー描画と音楽再生用のタスク起動に TaskCreationOptions.LongRunning を設定<br>[不具合修正]<br>- Json ファイル読み込み時に、Pointクラスの設定読込でエラーとなる不具合を修正 |
| 2022.08.23 | 0.1.2.0 | [機能改善]<br>- プレイヤー描画 垂直同期対応<br>[不具合修正]<br>- Page.Edit の小節番号ジャンプ機能にて、同一の小節番号を再選択した際にジャンプしない不具合を修正<br>- BGM再生開始位置の変更が反映されない不具合を修正 |
| 2022.08.13 | 0.1.1.0 | [機能追加]<br>- テスト用のPageDebugを追加<br>[不具合修正]<br>- MidiMapページのテーブル背景色スタイルを修正<br>- Player.Simuration 表示時にクラッシュする不具合を修正 |
| 2022.08.11 | 0.1.0.0 | [リリース]<br>- 未検証 |
