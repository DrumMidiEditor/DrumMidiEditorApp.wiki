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


# RelativePanel  

現状、別ウィンドウを作成できないので、RelativePanel を使用して  
画面内で移動できるパネルを作成する。  

<img width="971" alt="image" src="https://user-images.githubusercontent.com/97685486/183244694-d3b9fbd1-8055-419b-b33e-27449828bb2f.png">  
  

- メインページ側で、RelativePanel を使用して、レイアウトを設定  

```XAML
<RelativePanel>

    <local1:PageMenuBar x:Name="_PageMenuBar" 
        RelativePanel.AlignTopWithPanel="True"
        RelativePanel.AlignLeftWithPanel="True"
        RelativePanel.AlignRightWithPanel="True" />

    <local3:PageNavigation x:Name="_PageNavigation" 
        RelativePanel.Below="_PageMenuBar"
        RelativePanel.Above="_PageStatusBar"
        RelativePanel.AlignLeftWithPanel="True"
        RelativePanel.AlignRightWithPanel="True" />

    <local2:PageStatusBar x:Name="_PageStatusBar" 
        RelativePanel.AlignBottomWithPanel="True"
        RelativePanel.AlignLeftWithPanel="True"
        RelativePanel.AlignRightWithPanel="True" />

    <local4:PagePlayer x:Name="_PagePlayer"
        RelativePanel.AlignTopWithPanel="True"
        RelativePanel.AlignBottomWithPanel="True"
        RelativePanel.AlignLeftWithPanel="True"                                
        RelativePanel.AlignRightWithPanel="True"
        Visibility="{x:Bind ConfigPlayer.DisplayPlayerVisibility, Mode=OneWay}" />

</RelativePanel>
```

RelativePanelの指定方法  

| 属性名 | 設定内容 |  
| --- | --- |  
| Align～WithPanel | Trueで、グリッド内の左右上下に引っ付ける |  
| Align～With | 入力したアイテム名の左右上下に配置 |  
| Above | 入力したアイテム名の上に配置 |  
| Below | 入力したアイテム名の下に配置 |  
| LeftOf | 入力したアイテム名の左に配置 |  
| RightOf | 入力したアイテム名の右に配置 |  

- 画面内で移動できるパネルの定義

```XAML
<Page
    PointerPressed="Page_PointerPressed"
    PointerMoved="Page_PointerMoved"
    PointerReleased="Page_PointerReleased"
    PointerCaptureLost="Page_PointerReleased"
    PointerCanceled="Page_PointerReleased"
    HorizontalAlignment="Left"
    VerticalAlignment="Top"
    Background="#00000000">
</Page>
```

```C#
/// <summary>
/// 表示位置調整用マージン
/// </summary>
private Thickness _PageMargin = new();

/// <summary>
/// マウスアクション
/// </summary>
private enum EActionState : int
{
	None = 0,
	PlayerMove,
	PlayerOff,
}

/// <summary>
/// マウスアクション状態
/// </summary>
private EActionState _ActionState = EActionState.None;

/// <summary>
/// ページ移動前の位置
/// </summary>
private Point _BeforePos = new();

/// <summary>
/// マウスダウン処理
/// </summary>
/// <param name="sender"></param>
/// <param name="args"></param>
private void Page_PointerPressed( object sender, PointerRoutedEventArgs args )
{
	if ( _ActionState != EActionState.None )
	{
		return;
	}

	// ページ内ではなく、メインページ基準でのマウスの入力情報を取得する
	var p = args.GetCurrentPoint( ControlAccess.PageEditerMain );
//	var p = args.GetCurrentPoint( sender as FrameworkElement );

	if ( p.Properties.IsLeftButtonPressed )
	{
		// フォーム移動
		_BeforePos = p.Position;

		_ActionState = EActionState.PlayerMove;
	}
        else if ( p.Properties.IsRightButtonPressed )
	{
		// 非表示
		DrawSet.DisplayPlayer = false;
		Config.EventUpdatePlayerDisplay();

		_ActionState = EActionState.None;
	}
}

/// <summary>
/// マウス移動処理
/// </summary>
/// <param name="sender"></param>
/// <param name="args"></param>
private void Page_PointerMoved( object sender, PointerRoutedEventArgs args )
{
	if ( _ActionState == EActionState.None )
	{
		return;
	}

	// ページ内ではなく、メインページ基準でのマウスの入力情報を取得する
	var p = args.GetCurrentPoint( ControlAccess.PageEditerMain );
//	var p = args.GetCurrentPoint( sender as FrameworkElement );

	switch ( _ActionState )
	{
		case EActionState.PlayerMove:
			SetPagePosition( p.Position );
			break;
        }
}

/// <summary>
/// マウスアップ処理
/// </summary>
/// <param name="sender"></param>
/// <param name="args"></param>
private void Page_PointerReleased( object sender, PointerRoutedEventArgs args )
{
	if ( _ActionState == EActionState.None )
	{
		return;
	}

	// ページ内ではなく、メインページ基準でのマウスの入力情報を取得する
	var p = args.GetCurrentPoint( ControlAccess.PageEditerMain );
//	var p = args.GetCurrentPoint( sender as FrameworkElement );

	switch ( _ActionState )
	{
		case EActionState.PlayerMove:
			SetPagePosition( p.Position );
			break;
        }

	_ActionState = EActionState.None;
}


/// <summary>
/// プレイヤー表示位置設定
/// </summary>
/// <param name="aMousePoint"></param>
private void SetPagePosition( Point aMousePoint )
{
	_PageMargin.Left	+= aMousePoint.X - _BeforePos.X;
	_PageMargin.Top		+= aMousePoint.Y - _BeforePos.Y;

	_BeforePos = aMousePoint;

	Margin = _PageMargin;
}
```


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

