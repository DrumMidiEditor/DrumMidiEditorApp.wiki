https://docs.microsoft.com/ja-jp/windows/apps/windows-app-sdk/applifecycle/applifecycle-instancing  

# アプリのインスタンス化

Windows App SDKでは、既定で単一インスタンスアプリとなる。  
Windows App SDKは、[Microsoft.Windows.AppLifeycle.AppInstance]クラスで管理  

GetInstancesでは、キーが登録されているかどうかにかかわらず、  
AppInstance API を使用しているアプリの実行中のすべてのインスタンスが返されます。  
これには現在のインスタンスを含めることができます。  
現在のインスタンスを一覧に含める場合は、AppInstance.GetCurrent を呼び出します。  
同じアプリの異なるバージョンごと、および異なるユーザーによって起動されるアプリの  
インスタンスごとに別々のリストが保持されます。  

```C#
// GetInstancesに現在のインスタンスを追加と記載があったが
// 実行しないでも登録されている？
//AppInstance.GetCurrent();

// AppInstanceに登録されているインスタンスの一覧
foreach ( var instance in AppInstance.GetInstances() )
{
    Log.Info( $"ProcessId={instance.ProcessId}, Key={instance.Key}, IsCurrent={instance.IsCurrent}" );
}
```
