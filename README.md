# 大狸猫快捷键 · Dalimao ShortCuts

After Effects 径向热盒快捷键插件：4 个独立热盒、每个 8 个扇区，可绑定脚本 / 效果 / 动画预设 / AE 自带操作，外加搜索菜单、对齐、绑定、时间偏移等工具。

**本仓库只发布安装包，不含源码。**

## 下载

最新版本见 [Releases](../../releases/latest)。

## 安装

1. 下载 `DalimaoShortcuts_vX.Y.Z.zip`
2. 解压，得到 `DalimaoShortcuts\` 文件夹
3. 把整个文件夹放进 AE 的插件目录：

   ```
   C:\Program Files\Adobe\Adobe After Effects 20XX\Support Files\Plug-ins\
   ```

4. 重启 After Effects，从菜单 `Window → Dalimao ShortCuts` 呼出

> 写入 `Program Files` 需要管理员权限。zip 内的 `README.md` 有更细的说明和排错指引。

## 系统要求

- Windows x64
- After Effects 2024 及以上（在 AE 2024 / 2026 上验证）

## 完整性校验

每个版本的 Release 说明里都附有安装包的 SHA256，下载后可自行比对：

```powershell
Get-FileHash .\DalimaoShortcuts_v1.4.5.zip -Algorithm SHA256
```

## 说明

- 源码私有，本仓库仅分发编译产物（`.aex` + 脚本资源 + 配置）
- 问题反馈请开 Issue