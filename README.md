# EVE A 中文兼容与本地化项目

非官方的 EVE Burst Error A（Windows A 1.01，不是 R 版）兼容与本地化研究项目。本仓库不包含可直接运行的完整游戏、原版游戏资源、音乐、语音、图像或私人存档。原作及其商标归各自权利人所有。

## Android 0.1.3 Alpha

- 目标：Samsung Galaxy S23 Ultra / Android 8.0 (API 26) 及以上 ARM64。
- 游戏数据需要用户自行准备对应的 K1646 FINAL 中文版（完整合并 ZIP 或解压后的游戏目录）。APK 不自带资源。
- 已在云端 Android 8.1 x86_64 同源模拟器完成双线推进、保存、冷启动读档及资源缓冲区修复回归。实际 ARM64 / S23 Ultra、实际声音和全剧情尚未实测，属 Alpha 预览。
- 升级前请先导出进度；使用相同签名的旧版 0.1.1/0.1.2 可直接覆盖安装，不要卸载或清除数据。新安装请先导入资源再恢复进度。
- 详细安装、测试边界、对应源码及 APK 见 [Releases](https://github.com/xp90211-pixel/EVE-A-CN/releases)。

## Windows 与汉化

对应 Windows A 1.01 的完整汉化成果已形成 K1646 FINAL。发行包另行核对公开分发范围与授权；本仓库暂不提供完整游戏或补丁下载。官方日文 1.01 更新请从 [El Dia 官方页面](https://el-dia.net/eve/) 获取。

## 第三方来源

Android 适配基于 OpenBGI 及其分支，保留原有 GNU GPL v2、SDL2、stb、PL_MPEG 等许可与版权声明，详见对应源码包与 APK 内 NOTICE/COPYING。源代码及构建说明随发布文件提供。仓库不额外设置覆盖全部内容的统一许可证。
