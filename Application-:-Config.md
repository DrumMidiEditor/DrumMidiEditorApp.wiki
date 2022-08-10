# 画面からの設定  

## デバイス設定

<img width="382" alt="image" src="https://user-images.githubusercontent.com/97685486/183158476-3368ada9-39dd-4879-a02d-d1a593b37086.png">  

- Midi-Out デバイス  
　MIDI 出力先のデバイスを選択します。  

> 何が原因かわからないが、Windows11 or WinUI に移行したことにより  
> 「Microsoft GS Wavetable Synth」の音がならなくなった？  

- Midi-Out 遅延  
　Midi-Outイベント送信から実際に音が鳴るまでの遅延時間（秒）を設定します。  
　必須ではありません。  

　Superior Drummerより、下記の場合は 0.046(46ms) と指定します。  
　<img width="354" alt="image" src="https://user-images.githubusercontent.com/97685486/183290932-245e8755-ab84-4b4c-af46-2b27f59e1707.png">  


## ビデオ出力設定  

<img width="293" alt="image" src="https://user-images.githubusercontent.com/97685486/183291256-043087ad-7075-4fdc-b1a4-128980299de6.png">  

- ビデオエンコード  
　MP4作成時のエンコードを設定します。  

> MP4ファイルの作成は、[opencvsharp](https://github.com/shimat/opencvsharp)を使用しています。  
> エンコードの詳細については、そちらをご確認ください。  

- ビデオFPS  
　MP4作成時のFPSを設定します。（１秒間に何回描画するか設定）  

## プレイヤー共通設定  

<img width="360" alt="image" src="https://user-images.githubusercontent.com/97685486/183111881-05c4a0da-3f63-48e7-b1e6-6b1056aa4ceb.png">  

## プレイヤー固定設定  
