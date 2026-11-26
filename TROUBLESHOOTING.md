# DalimaoShortcuts AE Plugin - 问题排查记录

## 问题 1：编译的插件无法在 AE 中显示菜单

### 现象
- 使用 VS 2022 编译的 DLL 转成 .aex 后，AE 正常启动但 Edit 菜单下没有 "Dalimao Hotbox" 选项
- 直接使用原始 DLL 重命名为 .aex 可以正常工作

### 原因
PiPL (Plugin Property List) 资源格式问题：
- Windows RC 编译器会将 PiPL 二进制数据编码为 **Unicode UTF-16** 格式
- AE 期望 PiPL 数据是 **ANSI** 格式（单字节）
- 导致 PiPL 数据大小翻倍（150 bytes → 300 bytes），AE 无法识别

### 解决方案
**已修复（2026-08-02）**：不要复制 .rsrc，改为让 RC 直接嵌入二进制：
1. `DalimaoShortcuts_PiPL_temp.rc` 内容为：

```rc
#include "winres.h"

16000 PIPL "pipl_data.bin"
```

2. `pipl_data.bin` 必须是单字节 ANSI 数据（150 字节，与原始可用插件的 PiPL 一致）。
   `RCDATA "文件"` 语法会原样嵌入文件字节，不会翻倍。
3. 资源类型必须是命名标识符 `PIPL`（AE 的加载器只认 "PIPL" 类型资源；
   用整数 RCDATA 类型时 AE 会报 "No loaders recognized this plugin" 并忽略插件）。
   不要给 PIPL 加引号，否则类型名会变成 `"PIPL"`（带引号字符），同样无法识别。
4. 重新编译即可，无需任何修补步骤。

---

## 问题 2：插件加载后崩溃

### 现象
- 使用修改后的源码编译的插件导致 AE 启动时崩溃
- 错误日志显示 `MEE_Plugins` 相关错误

### 原因
**真正原因（2026-08-02 定位）：不是编译器版本差异。**
是旧方案"从原始 DLL 复制 .rsrc 段到编译后的 DLL"损坏了 PE 文件：
- 修补后的 DLL 连 `LoadLibrary` 都会失败（`GetLastError=193`，`ERROR_BAD_EXE_FORMAT`）
- AE 加载这个损坏的 .aex 时崩溃（MEE_Plugins 相关错误）
- 证据：未修补的编译版 DLL 可正常 `LoadLibrary` 并完成入口函数注册；
  一旦复制 .rsrc 段，立即无法加载

### 解决方案
**已修复（2026-08-02）**：
1. 不再复制 .rsrc 段（`deploy.py` 中的该步骤已禁用）
2. 使用正确的 PiPL 二进制嵌入方式（见问题 1 的解决方案）
3. 重新编译后用 `LoadLibrary` 验证 DLL 可加载、PiPL 数据正确后再部署

VS 2022 (v143) 编译的插件本身可正常工作，无需 VS 2026。

---

## 问题 3：热盒配置文件无法读取

### 现象
- 插件菜单显示正常，但热盒没有读取 `hotbox_1.json` 配置
- 热盒显示默认的 N/NE/E/SE/S/SW/W/NW 标签

### 原因
插件源码中硬编码了旧的路径：
```cpp
g_plugin_dir = L"E:\\adobe\\Adobe After Effects 2023\\Support Files\\Plug-ins\\DalimaoShortcuts";
```

用户实际安装的是 AE 2024，路径为：
```
D:\Adobe\Adobe After Effects 2024\Support Files\Plug-ins\DalimaoShortcuts
```

### 解决方案
**已修复（2026-08-02）**：不再使用 Junction 映射。
插件在入口函数中用 `GetModuleHandleExW` + `GetModuleFileNameW` 解析自身 .aex
所在目录作为 `g_plugin_dir`，任何安装位置都能工作：
- 无需硬编码驱动器/版本路径
- 无需 E:\adobe 目录映射（该映射已移除）
- 配置文件（hotbox_config.json、hotbox_N.json）和 .jsx 脚本都从插件自身目录读取

### 重要警告（2026-08-02 事故记录）
移除 Junction 时**不要用 Move-Item 跨卷移动**：
- `Move-Item 'E:\adobe' -Destination 'D:\xxx'` 会跟随 junction 的目标，
  按"复制+删除"处理，可能把 D:\Adobe 的内容复制后从原位删除，
  甚至因磁盘写满中断，造成部分文件丢失
- 移除 junction 应使用 `Remove-Item -LiteralPath 'E:\adobe' -Force`（只删链接，不删目标）
- 同卷内的重命名/移动（rename）是安全的，不复制数据

---

## 问题 4：无法把菜单放进 AE 的 Help（帮助）菜单

### 现象
- 想减少 Edit 菜单被插件占用，把热盒菜单移到 Help 菜单下

### 原因
AE SDK 的 `AEGP_MenuID` 枚举**没有 Help 菜单**。
`AE_GeneralPlug.h`（AEGP Command Suite）中可插入的菜单只有：
APPLE / FILE / EDIT / COMPOSITION / LAYER / EFFECT / WINDOW / FLOATERS /
KF_ASSIST / IMPORT / SAVE_FRAME_AS / PREFS / EXPORT / ANIMATION / PURGE / NEW。
帮助菜单（字典中的 0011 组）不在官方 API 可插入范围内。

### 解决方案
**已处理（2026-08-03）**：改用 `AEGP_Menu_WINDOW`（窗口菜单）插入热盒命令，
调用位置在 `DalimaoShortcuts.cpp` 的 `EntryPointFunc` 中：
```cpp
AEGP_InsertMenuCommand(g_commands[i], g_menu_names[i],
    AEGP_Menu_WINDOW, AEGP_MENU_INSERT_SORTED);
```
不要尝试强行传非官方枚举值插入 Help——不在 SDK 支持范围内，有失败或崩溃风险。

---

## 问题 5：搜索面板改布局时必须同步的坐标清单

### 现象
- 搜索菜单从 10 行改为 6 行、删掉标题、压缩间距后，出现滚动条错位、
  鼠标移开区域不对、点击位置与文字不符

### 原因
搜索面板的坐标散落在多处，只改绘制位置会导致交互与视觉脱节。

### 解决方案
**经验（2026-08-03 记录）**：调整搜索面板布局时，以下位置必须一起改：
1. `HotboxSearchRender` 里的面板矩形 `panel`、页签文字/点击矩形、搜索行、分隔线、
   结果行 `RECT rr`、清空按钮、齿轮图标
2. `HotboxSearchUpdateScrollbar` 里的滚动条轨道 `g_hs_sb_track`（必须与结果行范围一致）
3. `HotboxWndProc` 的 `WM_MOUSEMOVE` 中"鼠标移出关闭"的 `zone` 矩形
   （目前为面板可视区域 `SP_LEFT/TOP/RIGHT/BOTTOM ± HS_LEAVE_MARGIN`，
   即 `{15, 7, 489, 285}`，改布局常量时必须同步）
4. 页签文字 y 坐标与 `g_hs_tab_rects` 的 y 范围要一致，否则点击区域偏移
5. 底部提示文字 y 坐标保持在面板底边之内

另外注意：搜索面板的底色现在是固定深色（RGB 28,28,28），
**不再跟随** `hotbox_config.json` 的 `fill` 颜色；热盒扇区才使用 `fill`。

---

## 问题 6：操作搜索里无法知道命令属于哪个菜单

### 现象
- 搜索"操作"页签时出现很多不明来源的命令（关于、退出 AE 等已过滤）

### 原因
AE 词典文件（`Support Files\Dictionaries\<locale>\after_effects_<locale>.dat`）
的 `$$$/AE/MenuID/` 条目只含命令显示名，不含菜单路径。

### 解决方案
**已处理（2026-08-03）**：解析词典时同时收集
`$$$/AE/MenuID/0003/Title/Edit=编辑(&E)` 这类 Title 行，得到
"菜单 ID → 本地化菜单名"映射（0003 → 编辑、0006 → 图层……），
再为每条命令生成前缀如 `编辑 > `。行内显示时前缀用较暗的灰色，
命令名用正常亮度；高亮行前缀略微提亮（190 灰）但仍明显暗于命令名。
`NoShortcut` 段跳过；约 658/1104 条命令能解析出顶层菜单名。
在 BuildCommandTable 里修改：`g_cmd_paths` 向量与 `g_cmd_names` 同步填充，
热盒搜索行和设置下拉的"操作"页签都会显示路径，路径也参与搜索匹配
（输入"编辑"能搜到"编辑 > 剪切"）。

---

## 问题 7：AE 启动慢（排查结论）

### 现象
- 用户感觉"某个功能之后 AE 启动明显变慢"，窗口白屏一段时间后闪出 UI，
  再出现插件加载读条

### 排查过程（2026-08-03）
1. 插件入口加计时日志：`EntryPoint timing` 显示插件全部初始化步骤
   0~16ms（读 3 个小 json + 注册 4 个菜单命令），插件自身极快
2. 机器上有 **393 个 .aex 插件**，AE 启动要加载全部插件，这是启动慢的大头
3. 实测对比：把 `DalimaoShortcuts.aex` 改名 `.bak` 禁用插件后，
   启动时间与带插件时**均为约 20 秒**——插件对启动速度无影响
4. 附带发现：`deploy.py` 之前每次部署都清除插件缓存条目，AE 检测到
   插件集变化会重建全部缓存，部署后首次启动更慢

### 结论
- 启动慢是 AE 加载 393 个插件的固有开销，与 Dalimao 插件无关
- `deploy.py` 默认不再清缓存（需要时用 `--clear-cache`），避免触发
  全量缓存重建
- 测试方法记录：改名 `.aex` → `.bak` 可临时禁用插件对比启动速度；
  改名后首次启动会重建缓存（偏慢一次），第二次才是稳定数据

---

## 问题 8：搜索菜单偶发卡死 / 鼠标移出不关闭 / Tab 落入 AE 合成链

### 现象
- 呼出搜索菜单后偶发整个面板卡死数秒、无响应（有时崩溃）
- 鼠标移出面板后不关闭，或鼠标快速移动时选项高亮不跟随
- 偶发按 Tab 时弹出 AE 自带合成链面板，而不是切换页签

### 原因（2026-08-06 定位）
1. `WM_MOUSELEAVE` 处理内重新布防 `TrackMouseEvent`，鼠标一离开就立即再布防，
   形成"离开→布防→立即离开"循环，每 500ms 产生上万条 0x2A3 消息洪流占满消息循环
2. 悬停渲染未限流，鼠标快速移动时大量 `UpdateLayeredWindow` 重绘阻塞消息处理
3. 进入搜索模式时窗口尺寸切换（`SetWindowPos` / `UpdateLayeredWindow`）时序不当，
   首次绘制隐式改尺寸卡顿
4. 消息循环过滤窗口消息（丢弃 AE 消息 / 按窗口过滤 `GetMessage`）会导致 Tab 崩溃

### 解决方案（最终方案）
- `TrackMouseEvent` 只在 `WM_MOUSEMOVE` 布防，`WM_MOUSELEAVE` 里绝不重新布防
- 悬停渲染节流 40ms
- 进入搜索模式前用 `SetWindowPos` 预缩放窗口，避免首次 `UpdateLayeredWindow` 隐式改尺寸
- 消息循环保持 `GetMessage(&msg, NULL, 0, 0)` 不过滤，仅跳过窄范围 `WM_TIMER`；
  热盒打开期间所有键盘消息改道到热盒窗口
- 热盒窗口为 AE 主窗口从属窗口（`WS_EX_LAYERED | WS_EX_TOOLWINDOW`），不覆盖其他应用
- 热盒显示后清空队列中预存的键盘消息，防止触发热盒的按键泄漏进搜索框
- 移出关闭判定用面板可视区域 ±25px 缓冲圈（`HS_LEAVE_MARGIN`）
- 取消键（`）字符判断跟随配置：反引号 + IME 点（0x00B7）、空格、字母大小写、数字
- 中文输入法把取消键（反引号）映射成 IME 点（0x00B7）时会发起组词会话：在组词开始、
  组词提交（GCS_RESULTSTR）与 WM_CHAR/WM_IME_CHAR 三层都做取消键判定，热盒圆环阶段
  直接关闭热盒，搜索阶段直接关闭搜索，不再误入搜索或把"·"插入搜索框

### 教训
- 不要为了"稳定"去丢弃 AE 主窗口消息或按窗口过滤 `GetMessage`——会导致 Tab 崩溃或合成链面板弹出
- 不要禁用 AE 主窗口来抢焦点——用户已要求撤回该方案
- 改搜索面板布局时，绘制坐标、滚动条轨道、移出关闭 zone 必须同步修改（见问题 5）

---

## 问题 9：设置窗口里的热盒页签点/拖不动，随后 **AE 无法正常关闭**（只能任务管理器）

### 现象
1. 设置窗口左侧预览卡顶部的「热盒 1 / 2 / 3 / 4」页签：单击不切换、拖动没反应；
2. 之后就**再也关不掉 AE**：点 × / Alt+F4 / 菜单退出都没反应，只能任务管理器结束进程；
3. 期间 AE 的表现很有迷惑性：进程 `Responding = True`、主窗口 `enabled = 1`、
   没有弹出任何对话框、`WM_NULL` 秒回 —— 但 `WM_CLOSE` / `WM_SYSCOMMAND(SC_CLOSE)` /
   `WM_QUERYENDSESSION` / 强制前台后的 `Alt+F4` **全部被接受却不退出**。

### 根因
`ShowSettingsDialog()` 打开设置窗口时会：

```cpp
EnableWindow(owner, FALSE);   // owner = AE 主窗口，禁用
... 自己的 modal loop（PeekMessage + Sleep(1)）...
```

**设置窗口开着的时候，AE 主窗口是禁用状态，禁用的窗口收到关闭消息会被忽略。**
所以只要设置窗口「关不干净」，AE 就永远关不掉。

而 v1.4.1 里加的「拖动热盒页签交换两个热盒的绑定」这一步，把原来的
「单击 = `SwitchHotboxTab`」改成了「按下先记候选拖动 + `SetCapture(hwnd)`，
松手时才处理」：

- 松手分支一旦没跑到（被别的拖动状态抢先、或鼠标移出后状态没复位），
  页签就**点了没反应、拖了也没反应**；
- `SetCapture` / 拖动标志残留时，设置窗口的点击（包括右上角 ×）不可靠，
  窗口关不掉 → AE 主窗口一直是 disabled → **AE 关不掉**。

### 修复
1. **整体回退** 这个拖动交换功能（commit `44ad7d0`）：
   - 删除 `g_sw_hb_drag` / `g_sw_hb_dragging` / `g_sw_hb_drop` / `g_sw_hb_drag_start`；
   - 删除 `LoadSectorFileInto()` / `SaveSectorFileFrom()` / `SwapHotboxBindings()`；
   - 删除落点高亮、`WM_MOUSEMOVE` 的拖动推进、`WM_LBUTTONUP` 的交换分支；
   - 热盒页签恢复成原来的「单击 = 切到那个热盒」，**不再 `SetCapture`**。
2. **加保险**（commit `9e33ae2`）：`SettingsWndProc` 的 `WM_DESTROY` 里强制
   `if (GetCapture() == hwnd) ReleaseCapture();`，任何情况下都不让 capture 残留。
3. `close_ae.ps1` 加三级兜底 + 诊断（commit `2b181ef`、`d9ba631`）：
   `WM_CLOSE`（每 10s 重发）→ `WM_SYSCOMMAND(SC_CLOSE)` → 强制前台后 `Alt+F4`
   → 仍不退则日志写「AE 接受了消息却拒绝退出，需要人工关闭」，**绝不 Stop-Process**。
   另有单实例互斥体（`Global\DalimaoCloseAE`）与 `-Probe`（只列对话框、不点击）。

### 以后怎么快速判断是"设置窗口没关掉"还是"AE 自己卡住"
1. 看日志 `debug\settings_debug.log` 最后几十行，应有成对的：
   `ShowSettingsDialog: enter` → `ShowSettingsDialog: window shown, entering modal loop`
   → `ShowSettingsDialog: modal loop exited`。**只有 enter 没有 exited，就是循环没退出**
   （设置窗口在禁用 AE 主窗口）。
2. 用 PowerShell 查 AE 主窗口是否被禁用：
   ```powershell
   $p = Get-Process AfterFX | Select-Object -First 1
   Add-Type -Name W -Namespace N -MemberDefinition '[DllImport("user32.dll")] public static extern bool IsWindowEnabled(IntPtr h);'
   [N.W]::IsWindowEnabled($p.MainWindowHandle)     # False = 被对话框禁用了
   ```
3. 用 `powershell -File close_ae.ps1 -Probe` 看有没有真正的模态对话框（只读，不点击）。

### 卡死后的恢复
1. 任务管理器 →「详细信息」→ 按 PID 找到 `AfterFX.exe` → 结束任务；
   或命令行 `taskkill /PID <pid> /F`；
2. 确认干净：`Get-Process -Name AfterFX`（无输出）；
3. 重新启动 AE。`deploy.py` 只要 AE 没运行就能正常部署。

### 教训（写在这里防止再犯）
- 在「会让 owner 走 modal loop 的窗口」里，**不要用 `SetCapture` 做可选项交互**；
  需要拖动时优先用中键或只在窗口内跟踪，并且每条退出路径都要 `ReleaseCapture`；
- 任何 `EnableWindow(owner, FALSE)` 都必须有确定的、可验证的 `TRUE` 路径——
  一旦对话框关不掉，用户会觉得整个 AE 死了；
- 这类改动必须在真机上测「打开设置 → 点/拖 → 关设置 → 关 AE」这一整条链路。

## 当前环境配置

| 组件 | 版本/路径 |
|------|----------|
| Visual Studio | VS 2022 Community (v143) |
| Windows SDK | 10.0.22621.0 |
| After Effects | AE 2024 (24.6) |
| AE SDK | 25.6.61 |
| 插件目录 | `D:\Adobe\Adobe After Effects 2024\Support Files\Plug-ins\DalimaoShortcuts\` |

## 临时解决方案
当前使用：
1. **VS 2022 编译的插件**（PiPL 已通过 `pipl_data.bin` 正确嵌入）
2. **运行时路径解析**：插件自动定位自身目录，不再依赖任何硬编码路径或目录映射
3. **deploy.py** 负责编译、部署脚本和配置文件（不再做 .rsrc 修补）

参考用 `DalimaoShortcuts.dll` 已移出插件目录（2026-08-04），插件目录只保留 `.aex` 与配置文件。
