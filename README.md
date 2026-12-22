# 我的AI工作台 · 桌面版（便携发布仓）

本仓库只存放**发布产物**，不含源码与业务数据。C# 源码留在本机 MyAIBrain 工程。

## 下载安装（免安装器、免管理员权限）

1. 下载 Release 中最新版 `MyAIWorkbench-desktop-v<版本>-win-x64.zip`
2. 解压到任意目录（解压根 = 你的工作区根 `MyAIWorkbench/`）
3. 运行 `MyApps/workbench/app/MyAIWorkbench.exe`

前置条件：Windows 10/11 + WebView2 Evergreen 运行时（绝大多数系统自带；缺失时下载微软官方 [MicrosoftEdgeWebview2Setup.exe](https://developer.microsoft.com/microsoft-edge/webview2/) 即可）。

## 程序化拉取

`latest.json`（仓库根固定路径，raw 直链）描述最新版本与双源下载地址：

- GitHub raw: `https://raw.githubusercontent.com/irdstudio/myaiworkbench-desktop/main/latest.json`
- 下载源：`zip_url_github` / `zip_url_gitee`（内容一致，双源兜底）
- 安装前请用 `SHA256SUMS.txt` 校验 zip 的 SHA256

## 便携布局（解压后）

```
MyAIWorkbench/
├─ MyApps/workbench/app/    # exe + .NET 9 self-contained 运行时
├─ MyApps/workbench/web/    # 网页壳
├─ MyApps/workbench/userdata/  # 用户数据（升级不覆盖）
├─ MyApps/data/             # 应用注册表（AI-only）
├─ MyObsidian/              # 各管家 Obsidian 库（工作目录）
└─ version.json
```

## 发版纪律

每个版本三件资产 + 双仓同步，缺一不发：zip、SHA256SUMS.txt、latest.json。
