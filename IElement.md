## 組み込みの `IElement` 

### ActionElement
ボタンを作成し、`IToolAction`で登録した、アクションを実行します。

[IToolAction の詳細](https://github.com/tyanmahou/Unity-MysticLauncher/wiki/IToolAction)

### AssetElement
Unityアセットを登録できます。

### CategoryElement
`IElement`の一覧をカテゴライズしてまとめます。

### FolderElement
PC上のフォルダを登録できます。

### HorizontalElement
水平レイアウトの作成。

### MenuItemElement
UnityのWindow Menuのショートカットを登録できます。

### ProcessElement
PC上のファイル等を登録できます。

### RepositoryElement
リポジトリのローカルへのパスや、リモートのURLを登録できます。

### SettingServiceElement
UnityのProjectSettingsやPereferenceへのショートカットを登録できます。

### TextElement
テキストの表示に使用できます。

### ToolNaviElement
アイコン付きのナビゲーションを作成できます。
ボタンを押したときのアクションは`IToolAction`を指定します

### TreeElement
`IElement`のツリー表示でまとめます。
グループは`/`区切りのパスで登録できます。

### URLElement
URLを登録し、既定のブラウザで開きます。

### VerticalElement
鉛直レイアウトの作成。

## 独自の`IElement`の実装

`IElement`は自由に作成し、追加することが可能です。

![project_myelement](https://github.com/user-attachments/assets/8f3ae465-d1bc-412f-bc96-f0ac86faf2cc)

```cs:MyElement.cs
using Mystic;
using UnityEditor;
using UnityEngine;

public class MyElement : IElement
{
    public void OnGUI()
    {
        EditorGUILayout.LabelField("Log");
        _text = EditorGUILayout.TextArea(_text);
        if (GUILayout.Button("Submit"))
        {
            Debug.Log(_text);
        }
    }
    string _text = string.Empty;
}
```