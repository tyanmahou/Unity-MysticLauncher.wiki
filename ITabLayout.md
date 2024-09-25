## 組み込みの `ITabLayout` 


### CustomLayout 
設定した`IElement`でレイアウトを構築します。

### FavoriteLayout
お気に入りアセットを表示します。

### HistoryLayout
直近開いたアセット履歴を表示します。

### PortalLayout
[プロジェクト設定](https://github.com/tyanmahou/Unity-MysticLauncher/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E8%A8%AD%E5%AE%9A#portal-layout)で設定したレイアウトを表示します。

### UserLayout
[ユーザー設定](https://github.com/tyanmahou/Unity-MysticLauncher/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%A8%AD%E5%AE%9A#user-layout)で設定したレイアウトを表示します。

## 独自の`ITabLayout`の実装

`ITabLayout`は自由に作成し、追加することが可能です。

```cs
using Mystic;
using System.Collections.Generic;
using System.Linq;
using UnityEditor;
using UnityEngine;

public class ScriptsLayout : ITabLayout
{
    public string Title => "Scripts";

    public Icon Icon => Icon.CreateUnityIcon("cs Script Icon");

    public void OnGUI()
    {
        _searchString = EditorGUILayout.TextField(GUIContent.none, _searchString, EditorStyles.toolbarSearchField);
        _scripts ??= FindScripts();
        EditorGUIUtil.DrawSeparator();

        using (var scroller = new EditorGUILayout.ScrollViewScope(_scroll))
        {
            foreach (var script in _scripts
                .Where(s => s.name.IndexOf(_searchString, System.StringComparison.OrdinalIgnoreCase) >= 0))
            {
                EditorGUILayout.ObjectField(script, typeof(MonoScript), false);
            }
            _scroll = scroller.scrollPosition;
        }
    }
    IReadOnlyList<MonoScript> FindScripts()
    {
        List<MonoScript> result = new List<MonoScript>();
        // 全てのMonoScriptアセットを検索
        string[] guids = AssetDatabase.FindAssets("t:MonoScript", new[] { "Assets" });

        foreach (string guid in guids)
        {
            string path = AssetDatabase.GUIDToAssetPath(guid);
            MonoScript script = AssetDatabase.LoadAssetAtPath<MonoScript>(path);
            if (script != null)
            {
                result.Add(script);
            }
        }
        return result;
    }
    string _searchString = string.Empty;
    IReadOnlyList<MonoScript> _scripts;
    Vector2 _scroll;
}

```

![image](https://github.com/user-attachments/assets/786588db-59d2-40b8-847e-58070486a771)