# Windows UI ライブラリ (WinUI)  
https://docs.microsoft.com/ja-jp/windows/apps/winui/

# WinUI Web  
https://microsoft.github.io/microsoft-ui-xaml/

# 便利ツール  
https://docs.microsoft.com/ja-jp/windows/apps/design/downloads/

[WinUI 3 ギャラリー](https://www.microsoft.com/store/productId/9P3JFPWWDZRC)
[Fluent XAML Theme Editor](https://github.com/Microsoft/fluent-xaml-theme-editor/archive/master.zip)

# リソースファイルの使い方  
https://docs.microsoft.com/ja-jp/windows/apps/winui/winui3/localize-winui3-app

Package.appxmanifest　内の下記修正
```
  <Resources>
    <Resource Language="ja-JP"/>
    <Resource Language="en-US"/>
  </Resources>
```

[Strings] フォルダ配下に [言語フォルダ]/Resources.resw を作成
 
<img width="175" alt="image" src="https://user-images.githubusercontent.com/97685486/179852009-2007aac4-3e63-4fbe-b142-8b4bd47f28cf.png">

View内で参照する場合
```
　<ComboBox x:Uid="ChannelNoComboBox">
```

　リソースファイルに下記のような感じで設定する
```
　　ChannelNoComboBox.Header = ヘッダテキスト  
　　ChannelNoComboBox.Width = 100  
```

コントロール処理内で取得する場合  
```
　ResourceLoader _Resource = new()  
　_Resource.GetString( "LabelMeasureNo" )  
```

　AAA.BBB.CCC  を参照する場合は、AAA/BBB/CCC で取得が必要。（ . ⇒ / に置き換えて取得)  

# マウスイベント  
https://docs.microsoft.com/ja-jp/windows/apps/design/input/mouse-interactions

マウスイベント：
　PointerPressed
　PointerMoved
　PointerReleased

    PointerPressed イベントと PointerReleased イベントは、常にペアで発生するわけではありません。

    アプリでは、ポインターの押下を終了させる可能性のあるすべてのイベント

    (PointerExited、PointerCanceled、PointerCaptureLost など) をリッスンして処理する必要があります。

マウス情報取得：
```
　var p = args.GetCurrentPoint( sender as FrameworkElement );  
　p.Properties.IsLeftButtonPressed  
　p.Position  
　( args.KeyModifiers & VirtualKeyModifiers.Control ) == VirtualKeyModifiers.Control  
```

　マウスイベント外からの情報取得は不明。

コントロールのサイズ取得：

　ActualSize

　Height, Width は NaN が設定されてる。

リサイズイベント：SizeChanged


# x:Bind Mode=TwoWay

Checked, Unchecked イベント処理時には、データには反映されていない。
基本的には、イベント処理後に元データに反映されるでいいのかな？
```
<ToggleButton IsChecked="{x:Bind ConfigPlayer.DisplayPlayer, Mode=TwoWay}"
   Checked="PlayerDisplayToggleButton_ChangeChecked"
   Unchecked="PlayerDisplayToggleButton_ChangeChecked" />

private void PlayerDisplayToggleButton_ChangeChecked( object sender, RoutedEventArgs args )
{
   Log.Info( $"{ConfigPlayer.DisplayPlayer}={_PlayerDisplayToggleButton.IsChecked}" );
}
```

下記は元データにデータ反映後、イベント処理される。（確認分）

ListView_SelectionChanged


OneWay,TwoWayでデータ側の変更を通知するには  
わざわざ通知イベントの設定が必要なのか（確認中）  
https://docs.microsoft.com/ja-jp/windows/uwp/data-binding/function-bindings
