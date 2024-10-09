## 組み込みの `IToolAction` 


### MenuItemAction
UnityのWindow Menuのショートカットを実行します。

### OpenAssetAction
Unityアセットを開きます。

### OpenFolderAction
PC上のフォルダを開きます。

### OpenSettingServiceAction
ProjectSettingsやPereferenceを開きます。

### ProcessStartAction
PC上のファイル等を実行します。

### OpenURLAction
登録したURLを既定のブラウザで開きます。

## 独自の`IToolAction`の実装

`IToolAction`は自由に作成し、追加することが可能です。

```cs:MyLogAction.cs
using Mystic;
using UnityEngine;

public class MyLogAction : IToolAction
{
    [SerializeField] string _text;

    // 実行処理
    public void Execute()
    {
        Debug.Log(_text);
    }
    // ツールチップ
    public string Tooltip()
    {
        return "Log";
    }
}

```