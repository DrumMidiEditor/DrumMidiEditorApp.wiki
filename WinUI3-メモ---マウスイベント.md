# マウスイベント  
https://docs.microsoft.com/ja-jp/windows/apps/design/input/mouse-interactions

マウスイベント：  
　PointerPressed  
　PointerMoved  
　PointerReleased  

　PointerPressed イベントと PointerReleased イベントは、常にペアで発生するわけではありません。  
　アプリでは、ポインターの押下を終了させる可能性のあるすべてのイベント  
　（PointerExited、PointerCanceled、PointerCaptureLost など）をリッスンして処理する必要があります。  

マウス情報取得：
```C#
var p = args.GetCurrentPoint( sender as FrameworkElement );  
p.Properties.IsLeftButtonPressed  
p.Properties.IsRightButtonPressed  
p.Position  
( args.KeyModifiers & VirtualKeyModifiers.Control ) == VirtualKeyModifiers.Control  
```

マウスイベント外からの情報取得は不明。  


