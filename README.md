# ARS2 OpenWrt Feed

此仓库维护 EasePi ARS2 的用户态 OpenWrt 软件包。内核、DTS、驱动、升级和恢复逻辑仍由 `0ct/ars2` 管理。

## 软件包

- `luci-app-ars2-xfrpc` 提供 ARS2 的 xfrpc Lua CBI 页面。它依赖 `xfrpc` 和 `luci-base`，并通过 `CONFLICTS` 排除上游 `luci-app-xfrpc`。`0ct/ars2` 的构建补丁把该列表转换为 APK 负依赖。

## 引用此 Feed

在 OpenWrt `feeds.conf` 中使用固定提交，不要跟随分支头部：

```text
src-git ars2 https://github.com/0ct/ars2-feed.git^<commit>
```

运行 `./scripts/feeds update ars2`，再运行 `./scripts/feeds install luci-app-ars2-xfrpc`。产品集成和真机验收由 `0ct/ars2` 执行。
