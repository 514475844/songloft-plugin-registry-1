# Songloft 插件源

Songloft 社区插件的统一清单，托管在 `songloft-plugin` 组织下。

在 Songloft「插件商店 → 管理订阅源」中添加：

```
https://raw.githubusercontent.com/songloft-plugin/songloft-plugin-registry/main/registry.json
```

## 添加插件

向 `registry.json` 的 `plugins` 数组追加插件 `plugin.json` 的完整 URL，提交 PR 并通过审核后即可。宿主会自动拉取名称、版本、描述等信息；同一 `entryPath` 出现多次时保留版本号更高的条目。

```json
{
  "name": "Songloft 插件源",
  "plugins": [
    "https://raw.githubusercontent.com/owner/repo/main/plugin.json"
  ]
}
```

本源由 [Songloft 插件市场](https://github.com/songloft-plugin/songloft-plugin-market) 渲染展示。

## License

[Apache-2.0](LICENSE)
