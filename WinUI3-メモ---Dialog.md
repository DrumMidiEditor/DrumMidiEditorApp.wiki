# ShowDialog の代わり

<img width="495" alt="image" src="https://user-images.githubusercontent.com/97685486/180645014-cc9dec6c-2613-438b-bc2f-eeb472e2d775.png">

CompactOverlayPresenter,OverlappedPresenterを使用して  
WindowsFormのShowDialog で制御できないかと思ったが上手くいかなかった。  

> 上手くいかなかったのは  
> Windowのインスタンスを new() で作成していたことが原因なのかも。  
> AppWindow.Create を使用すれば行けるのかも？（未確認）  
>   
> ⇒winui3 では、ElementCompositionPreview.SetAppWindowContent(appWindow, appWindowContentFrame);  
> 　がサポートされていない模様。作成したウィンドウにコンテンツ（ページ）が設定できない・・・  

基本的には、ContentDialog の Content 項目に  
Page(入力内容) を設定して表示するのが正しいのかな？  

ただ、非同期処理になるので後続処理に注意が必要。

```C#
var page = new PageInputBpm
{
    Bpm = info_new.Bpm
};

XamlHelper.InputDialogYesCancelAsync
    (
        Content.XamlRoot,
        ResourcesHelper.GetString( "LabelBpm" ),
        page,
        new(() =>
        {
            // OKボタン押下時の後続処理
        })
    );
```

```C#
public static void InputDialogOkCancelAsync( XamlRoot aContentXamlRoot, string aTitle, object aPageContent, Action aAction )
    => InputDialogOkCancelAsync
        (
            aContentXamlRoot,
            ResourcesHelper.GetString( "Dialog/Input" ),
            aPageContent,
            ResourcesHelper.GetString( "Dialog/Ok" ),
            ResourcesHelper.GetString( "Dialog/Cancel" ),
            aAction
        );

public async static void InputDialogYesCancelAsync( XamlRoot aContentXamlRoot, string aTitle, object aPageContent, string aYesButtonText, string aCancelButtonText, Action aAction )
{
    var cd = new ContentDialog
    {
        Title               = aTitle,
        Content             = aPageContent,
        PrimaryButtonText   = aYesButtonText,
        CloseButtonText     = aCancelButtonText,
        XamlRoot            = aContentXamlRoot,
    };

    var result = await cd.ShowAsync();
        
    if ( result == ContentDialogResult.Primary )
    {
        aAction();
    }
}
```

# ファイル選択ダイアログ

FileOpenPicker を使用して、ファイルを開く。  

問題点として、初期ディレクトリに任意のフォルダを指定することができない。  
ユーザー個々のドキュメントフォルダやピクチャフォルダなどを指定する必要がある。  

上記で指定したルートフォルダのサブフォルダを指定することができないので  
初回はユーザー自身が指定のフォルダへ移動する必要がある。  

最後に選択した情報は保持され、次回開いた際にそのフォルダから開くことができる。  

Bgmフォルダと譜面フォルダが分かれているので、ファイルの種類ごとに選択情報を保持したい場合は、  
「FileOpenPicker.SettingsIdentifier」を指定する必要がある。  

https://docs.microsoft.com/ja-JP/uwp/api/windows.storage.pickers.fileopenpicker.settingsidentifier?view=winrt-22621#windows-storage-pickers-fileopenpicker-settingsidentifier[FileOpenPicker.SettingsIdentifier]

```C#
public async static void OpenShowDialogAsync
( Window? aOwnerWindow, List<string> aFileTypeFilters, GeneralPath aOpenFilePath, PickerLocationId aInitialLocation, string aSettingsIdentifier )
{
	var picker = new FileOpenPicker
	{
	    // 表示モード：リスト
	    ViewMode = PickerViewMode.List,
	    // 初期ディレクトリ（初回のみ）
	    SuggestedStartLocation = aInitialLocation,
	    // ピッカー識別子（前回開いたフォルダ情報などを共有する際に使用）
	    SettingsIdentifier = aSettingsIdentifier,
	};

	// ファイルタイプのフィルタ設定
	aFileTypeFilters.ForEach( item => picker.FileTypeFilter.Add( item ) );

	if ( picker.FileTypeFilter.Count == 0 )
	{
	    picker.FileTypeFilter.Add( "*" );
	}

	// WinUI3 だと手間が増えてる・・・
	// https://docs.microsoft.com/ja-jp/windows/apps/windows-app-sdk/migrate-to-windows-app-sdk/guides/winui3
	// https://docs.microsoft.com/ja-JP/windows/apps/develop/ui-input/display-ui-objects

	InitializeWithWindow.Initialize( picker, WindowNative.GetWindowHandle( aOwnerWindow ) );

	// ファイル選択
	var file = await picker.PickSingleFileAsync();

	if ( file != null )
	{
            // 非同期処理が必要
	    //aOpenFilePath.AbsoulteFilePath = file.Path;
	}
}
```



