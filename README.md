# napcat_clone_fixed

**NapCat Shell R2 · Windows x64**
面向 QQNT `9.9.38-55723` 的非官方维护版，包含 WebUI、内置插件、Windows x64 原生组件和运行依赖。

**[下载 Windows x64 编译包（7.50 MiB）](https://github.com/Xiaoxiaoxiaolongbao/napcat_clone_fixed/releases/download/v0.0.0-local.55723.2/NapCat.Shell.Windows.x64-QQ9.9.38-55723-R2.zip)** · [查看发布说明](https://github.com/Xiaoxiaoxiaolongbao/napcat_clone_fixed/releases/tag/v0.0.0-local.55723.2) · [官方原仓库 NapNeko/NapCatQQ](https://github.com/NapNeko/NapCatQQ)

> 请下载以 `NapCat.Shell.Windows.x64` 开头的 ZIP。GitHub 自动生成的 Source code 压缩包只含本页说明。

## 使用方法

1. 将 ZIP 完整解压到独立、可写的目录，保留原有 NapCat 配置和数据。
2. 确认本机已安装 Windows x64 版 QQ。启动器读取现有 QQ 的安装路径，压缩包不含 QQ 客户端。
3. 双击 `launcher-user.bat`。Windows 10 用户也可使用 `launcher-win10-user.bat`。
4. 按本机控制台提示打开 WebUI 并登录。请妥善保管登录二维码、验证码和 WebUI 令牌。

## R2 更新

- 增加 QQNT `9.9.38-55723` 的 Windows x64 兼容数据，修复部分场景下构建号识别错误。
- 短暂掉线后，收到有效的重新上线通知即可同步 WebUI 状态。
- 区分模块缺失、系统依赖缺失及其他加载错误，减少登录日志中的敏感内容。
- 旧格式元数据解析复用已读取的文件，减少重复读取。

已完成构建、离线测试、压缩包完整性和依赖检查。真实账号登录、消息收发及长期运行尚未实测。

## 文件校验

`NapCat.Shell.Windows.x64-QQ9.9.38-55723-R2.zip` · 7,860,218 字节

**SHA-256**

```text
F8AD33D019C93A0F849FB6422EF72CA4BFD43F250140CB9BEE9B22169B6F1434
```

## 来源与许可

- **官方原仓库**　<https://github.com/NapNeko/NapCatQQ>
- 上游版本为 [`72912f29`](https://github.com/NapNeko/NapCatQQ/commit/72912f293924f43463b5976b01fc094a8ae11481)。原项目版权为 **Copyright © 2024 Mlikiowa**。
- Windows 兼容数据参考 [laowumdzz/NapCatQQ-Latest 的适配记录](https://github.com/laowumdzz/NapCatQQ-Latest/commit/ac14d7292914900ec67f246479b836d9e7ec980a)。
- 沿用上游 [Limited Redistribution License for NapCat](https://github.com/NapNeko/NapCatQQ/blob/72912f293924f43463b5976b01fc094a8ae11481/LICENSE)。完整许可文本随编译包内的 `LICENSE` 提供，第三方组件遵循各自许可。仅限非商业用途。

本仓库仅提供使用说明和编译包。包内包含运行所需的 JavaScript、启动脚本和依赖，不提供项目 TypeScript 源码或源码映射。
