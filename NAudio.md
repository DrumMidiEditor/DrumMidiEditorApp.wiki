<img width="521" alt="image" src="https://user-images.githubusercontent.com/97685486/184517514-2d501e75-fb70-4cd2-a14b-4d72ddc6dbfb.png">  

バージョンは 2.0.1 を使用しています。  
2.1.0 以降にバージョンアップするとBGMの再生位置が上手く指定できなくなります。  

AudioFileReader で mp3ファイルを読み込む時に  
今までは、「Mp3FileReader」が使われていたが  
2.1.0 以降は、「MediaFoundationReader」が標準となった。  

その結果、再生位置が上手く指定できなくなり  
ループ再生時に再生タイミングがずれまくった。  

> Bass.Netに戻そうかな  

