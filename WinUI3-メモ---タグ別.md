# ComboBox

## ItemsSource の使い方

```C#
private ObservableCollection<string> _PlayerDisplayList = new();
```

```XAML
<ComboBox ItemsSource="{x:Bind _PlayerDisplayList, Mode=OneTime}">
    <ComboBox.ItemTemplate>
        <DataTemplate x:DataType="x:String">
            <TextBlock Text="{x:Bind}" />
        </DataTemplate>
    </ComboBox.ItemTemplate>
</ComboBox>
```

# Grid

## レイアウトの更新

x:Bind でグリッドのRow,Column位置更新はできなかった。  
コードから直接更新が必要。  

```XAML
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition x:Name="_PlayerRightColumn" 
            Width="{x:Bind ConfigPlayer.PlayerLayoutSize, Mode=TwoWay}" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition />
        <RowDefinition x:Name="_PlayerBottomRow" 
            Height="{x:Bind ConfigPlayer.PlayerLayoutSize, Mode=TwoWay}" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <local:PageMenuBar x:Name="_PageMenuBar" 
        Grid.Row="0" 
        Grid.Column="0" 
        Grid.ColumnSpan="2" />

    <local:PageNavigation x:Name="_PageNavigation" 
        Grid.Row="1" 
        Grid.RowSpan="1"
        Grid.Column="0"
        Grid.ColumnSpan="2" />
    
    <psurface:PagePlayer x:Name="_PagePlayer" 
        Grid.Row="2" 
        Grid.RowSpan="1"
        Grid.Column="0"
        Grid.ColumnSpan="2" />

    <local:PageStatusBar x:Name="_PageStatusBar" 
        Grid.Row="3" 
        Grid.Column="0" 
        Grid.ColumnSpan="2" />

</Grid>
```

```C#
public void UpdateGridLayout()
{
    try
    {
        int row;
        int rowspan;
        int col;
        int colspan;

        switch ( ConfigPlayer.PlayerLayoutModeSelect )
        {
            case ConfigPlayer.PlayerLayoutMode.Right:
                row     = 1;
                rowspan = 2;
                col     = 1;
                colspan = 1;
                break;
            case ConfigPlayer.PlayerLayoutMode.Bottom:
                row     = 2;
                rowspan = 1;
                col     = 0;
                colspan = 2;
                break;
            default:
                return;
        }

        // x:Bind経由では更新できなかったので直接設定
        Grid.SetRowSpan     ( _PageNavigation, rowspan );
        Grid.SetColumnSpan  ( _PageNavigation, colspan );

        Grid.SetRow         ( _PagePlayer, row );
        Grid.SetRowSpan     ( _PagePlayer, rowspan );
        Grid.SetColumn      ( _PagePlayer, col );
        Grid.SetColumnSpan  ( _PagePlayer, colspan );
    }
    catch ( Exception e )
    {
        Log.Error( $"{Log.GetThisMethodName}:{e.Message}" );
    }
}
```

下にプレイヤー表示  
<img width="850" alt="image" src="https://user-images.githubusercontent.com/97685486/181009224-2717d10f-0d6d-4e90-a6d1-426a1b4452a5.png">

右にプレイヤー表示  
<img width="850" alt="image" src="https://user-images.githubusercontent.com/97685486/181009346-dc0c4e95-3afd-4a7d-b6cc-74b950f95f47.png">


# GridView

## Header

GridViewの Header 項目はViewの左または右に表示されるので  
上に表示したい場合は、TextBlock で設定する。  

```XAML
<TextBlock x:Uid="InputJumpMeasure" />
                
<GridView>
</GridView>
```

## 変更イベント

選択内容の変更イベントは下記２つを拾う。  
- GridView_SelectionChanged  
- GridView_ItemClick  

## ドラッグ＆ドロップによる並び替え

ObservableCollection で ItemSourceを作成する必要あり。  

```XAML
<GridView x:Name="_MidiMapGroupGridView"
    ItemsSource="{x:Bind _TmpMidiMapGroupList, Mode=OneWay}"
    SelectionMode="Single"
    CanReorderItems="True"
    CanDragItems="True"
    AllowDrop="True"
    DragItemsStarting="MidiMapGroupGridView_DragItemsStarting"
    DragItemsCompleted="MidiMapGroupGridView_DragItemsCompleted">
```

```C#
/// <summary>
/// 編集中のMidiMapリスト
/// </summary>
private readonly ObservableCollection<MidiMapGroup> _TmpMidiMapGroupList = new();

/// <summary>
/// MidiMapGroup のドラッグ開始
/// </summary>
/// <param name="sender"></param>
/// <param name="args"></param>
private void MidiMapGroupGridView_DragItemsStarting( object sender, DragItemsStartingEventArgs args )
{
        if ( args.Items.Count != 1 )
        {
            return;
        }

        if ( args.Items[ 0 ] is not MidiMapGroup group )
        {
            return;
        }

        args.Data.RequestedOperation = DataPackageOperation.Move;
}

/// <summary>
/// MidiMapGroup のドラッグ終了
/// </summary>
/// <param name="sender"></param>
/// <param name="args"></param>
private void MidiMapGroupGridView_DragItemsCompleted( ListViewBase sender, DragItemsCompletedEventArgs args )
{
        switch ( args.DropResult )
        {
        	case DataPackageOperation.Move:
	                if ( args.Items.Count != 1 )
	                {
	                    return;
	                }

	                if ( args.Items[ 0 ] is not MidiMapGroup group )
	                {
	                    return;
	                }
	                break;
	        }
	}
}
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

```C#
_NoteHeightNumberBox.NumberFormatter
    = XamlHelper.CreateNumberFormatter( 1, 1, 0.1 );
```

```C#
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
                RoundingAlgorithm   = RoundingAlgorithm.RoundHalfAwayFromZero, // ★注意★
            },
            IsGrouped       = true,
            IsZeroSigned    = true,
        };
}
```

> RoundingAlgorithm を正しく設定しないと Minimum, Maximum の設定がうまく効かないので注意  

入力書式設定を行っていない状態で数値を上下すると下記のようになる。  
<img width="119" alt="image" src="https://user-images.githubusercontent.com/97685486/181017284-a446ecb4-625e-4754-864e-295d63c3ea97.png">

入力書式のRoundingAlgorithm に基づいて、数値が処理された後
Minimum, Maximumの範囲内かのチェックが行われるので  
RoundingAlgorithmによっては、Minimum, Maximumの値まで数値を入力できない場合がある。


# Window

## 複数ウィンドウ

問題点
* MainWindow 以外のウィンドウを作成する場合  
　アプリ終了時にエラーとなり、アプリが終了しない。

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

```XAML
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

