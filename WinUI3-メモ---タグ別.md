# Window

## 複数ウィンドウ

問題点
* MainWindow 以外のウィンドウを作成する場合  
　アプリ終了時にエラーとなり、アプリが終了しない。
　<img width="693" alt="image" src="https://user-images.githubusercontent.com/97685486/180720732-eb5e2cbe-9838-4b58-a2cc-71c3e7b1c272.png">

* AppWindow.Create() でウィンドウ作成した場合  
　現状、ウィンドウに対してコンテンツが設定できないっぽい。  
　https://github.com/microsoft/microsoft-ui-xaml/issues/6755  

  ElementCompositionPreview.SetAppWindowContent( appWindow, page );  
  これのメソッドが winui3 にはない。  

* CoreApplication.CreateNewView() は UWPのみサポート

参考URL
https://docs.microsoft.com/ja-jp/windows/apps/design/layout/app-window





## タイトルバーのカスタマイズ

参考URL  
https://docs.microsoft.com/ja-jp/windows/apps/develop/title-bar?tabs=wasdk  
https://github.com/microsoft/microsoft-ui-xaml/issues/6993  

```
// 独自のタイトルバー設定
ExtendsContentIntoTitleBar = true;
SetTitleBar( AppTitleBar );
AppTitleTextBlock.Text = $"{Config.System.AppName}";
```

```
<Window>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="32" />
            <RowDefinition />
        </Grid.RowDefinitions>
        
        <Grid x:Name="AppTitleBar">
            <TextBlock
                x:Name="AppTitleTextBlock"
                Margin="0"
                Padding="10"
                VerticalAlignment="Center"
                Style="{StaticResource CaptionTextBlockStyle}"
                Text="App title"
                TextWrapping="NoWrap" />
        </Grid>

        <local:PageEditerMain Grid.Row="1" />

    </Grid>
</Window>
```

# NavigationView

## ページキャッシュ

参考URL  
https://docs.microsoft.com/ja-jp/uwp/api/windows.ui.xaml.controls.page.navigationcachemode?view=winrt-18362  

NavigationView で Viewを移動すると Pageが新規作成されてしまい、  
メンバ変数の情報がリセットされてしまう。  

ページをキャッシュする為に Pageタグの属性「NavigationCacheMode」を  
「Enabled」または「Required」に設定する。  

動作の違いは、フレームのキャッシュサイズ制限（CacheSize）を超えた場合  
* Enabled：キャッシュされない可能性あり  
* Required：サイズ制限に関係なく常にエントリを生成  

# NumberBox

## 必須入力チェック  

WinUI3 の NumberBox って必須入力チェックはタグの属性から制御できるのだろうか？  
取り合えず自前で実装しておこう

```XAML
<NumberBox x:Name="_MusicInfoBgmVolumeNumberBox" 
    x:Uid="MusicInfoBgmVolumeNumberBox"
    Value="{x:Bind _MusicInfo.BgmVolume, Mode=TwoWay}" 
    Minimum="{x:Bind _ConfigMedia.BgmMinVolume, Mode=OneTime}"
    Maximum="{x:Bind _ConfigMedia.BgmMaxVolume, Mode=OneTime}"
    ValidationMode="InvalidInputOverwritten"
    ValueChanged="NumberBox_RequiredInputValidation"
/>
```
```C#
private void NumberBox_RequiredInputValidation( NumberBox sender, NumberBoxValueChangedEventArgs args )
{
	if ( Double.IsNaN( args.NewValue ) )
	{
		sender.Value = args.OldValue;
	}
}
```

## 入力書式設定

```
_NoteHeightNumberBox.NumberFormatter
    = XamlHelper.CreateNumberFormatter( 1, 1, 0.1 );
```

```
public static INumberFormatter2 CreateNumberFormatter( int aIntegerDigits, int aFractionDigits, double aIncrement )
{
    // NumberBox の入力書式設定

    return new DecimalFormatter
        {
            IntegerDigits   = aIntegerDigits,
            FractionDigits  = aFractionDigits,
            NumberRounder   = new IncrementNumberRounder
            {
                Increment           = aIncrement,
                RoundingAlgorithm   = RoundingAlgorithm.RoundUp,
            },
            IsGrouped       = true,
            IsZeroSigned    = true,
        };
}
```

