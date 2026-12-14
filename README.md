# NewPipe 横屏全屏

在 NewPipe 中观看视频时，把手机横过来就会自动进入全屏。即使系统已关闭自动旋转，也能正常使用，无需更改系统设置。

## 安装和使用

1. 下载并安装 `NewPipeLandscape-1.3.apk`。如果已使用本地版，请先停用旧模块，避免重复加载。
2. 在 LSPosed 或 Vector 中启用「NewPipe 横屏全屏」，作用域只勾选 NewPipe（`org.schabi.newpipe`）。
3. 在系统应用信息中强行停止 NewPipe，再重新打开。播放视频时，将手机横放即可。

## 兼容范围

- 适配 NewPipe **0.29.3**。本地版已在 Pixel 5、Android 13、Vector 2.2 上验证关闭系统自动旋转后横屏自动全屏。
- 公开版 **1.3**（versionCode **4**）使用包名 `io.github.wuhua0871.newpipelandscape`。最低安装版本为 Android 9，使用 Xposed API 82。其他设备和 NewPipe 版本尚未验证。
- 模块无独立桌面入口，不申请联网权限，不修改系统自动旋转开关。

## 作者与反馈

- 署名 **wuhua0871**
- GitHub [wuhua0871](https://github.com/wuhua0871)
- 个人博客 [wuhua0871.com](https://wuhua0871.com)
- 应用资源站 [app.wuhua0871.com](https://app.wuhua0871.com)
- 反馈邮箱 [wuhua0871@live.cn](mailto:wuhua0871@live.cn)

反馈时请附手机型号、Android 版本、NewPipe 版本、框架版本及复现步骤。
