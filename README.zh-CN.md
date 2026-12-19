# VODKA

[English](README.md) · [简体中文](README.zh-CN.md)

> **CUWF 构建（v0.8.1）：** 本分支包含额外的输入、本地化和性能修改。详见 [CUWF-BUILD.zh-CN.md](CUWF-BUILD.zh-CN.md)（[English](CUWF-BUILD.md)）。

**[💬 在 Fluxer 加入 VODKA 社区](https://fluxer.gg/KWtkSeP9)** · **[☕ 在 Ko-fi 支持作者](https://ko-fi.com/skuza)**

VODKA（由 **skuza** 开发）是 `larp` 的高性能独立 Windows x64 分支；`larp` 是一个 Xbox Series 兼容层。它运行你自行提供的游戏副本，重点是提高渲染帧率、稳定显存占用并简化 PC 端配置。

**本仓库及其发布 ZIP 不包含任何原始游戏文件、游戏代码、游戏资源、存档、缓存或专有 SDK 二进制文件。** 请自行提供 Xbox Series 游戏副本。本项目与游戏的开发商和发行商无关。该兼容层使用手写或改编自兼容层自身着色器转换输出的替换 HLSL。参见源码树中的 `shaders/replace/README.md`。

## 社区与支持

- 聊天、帮助与新闻：[VODKA on Fluxer](https://fluxer.gg/KWtkSeP9)
- 支持开发：[Ko-fi](https://ko-fi.com/skuza)
- 镜像（代码与发布版，GitHub 不可用时启动器使用）：[git.gtahub.st/skuza/vodka](https://git.gtahub.st/skuza/vodka)

## 系统要求

- **最低 GPU** 为 **NVIDIA RTX** 或 **AMD Radeon RX 6000+（RDNA 2+）**，两个系列均需 **8 GB 或更多显存**。NVIDIA RTX 是经过测试的 Windows 配置。不支持 mesh shader 的 GPU 可能出现物体缺失。
- ⚠️ AMD Radeon 支持为实验性（RDNA 2 或更新）。即使是高端 GPU 也可能崩溃、出现贴图缺失或无法启动。请先关闭 FSR 和帧生成再试。
- 部分 Radeon RX 7000 显卡默认启用汽车玻璃着色器。RX 6000、RX 9000 和未识别的 Radeon 设备会跳过它，因为部分驱动在编译时会挂起或崩溃。跳过时车窗可能发黑或闪烁。在启动启动器前设置 `LARP_AMD_GLASS_PREPASS=0` 可在其他 Radeon 显卡上禁用该着色器。
- Windows 10 或 11 x64，以及支持 AVX2 的 x86-64-v3 CPU。Linux 实验性支持见 [Linux 指南](linux/README.md)。
- 支持增强屏障（enhanced barriers）、Shader Model 6.6、用于直接描述符索引的 Resource Binding Tier 3，以及 32-lane wave 的 Direct3D 12 GPU 和驱动。硬件光线追踪需要 DXR。下方基准使用 RTX 3070 和 Series S 预设。其他 GPU、驱动和 Series X 预设可能表现不同。[Direct3D 12 描述符索引要求](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_DynamicResources.html#device-capability)。
- Windows 上需要可执行文件旁的 Microsoft Direct3D 12 Agility SDK 1.620.2。下载器也会提供你所用功能需要的 DLSS、FidelityFX、Streamline 和 SDL3。

## 快速开始

Windows 按用户安装：从同一发布页下载 `VODKA-Setup.exe` 和 `SHA256SUMS.txt`。运行前用 `Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe` 核对安装包哈希。选择一个专用的 VODKA 文件夹。

便携安装：从同一发布页下载 `vodka-win64.zip` 和 `SHA256SUMS.txt`。用 `Get-FileHash -Algorithm SHA256 .\vodka-win64.zip` 核对哈希，然后将 ZIP 解压到游戏目录之外的可写文件夹。

若想让启动器设置保存在可执行文件旁，在首次启动前于 `vodka-launcher.exe` 旁创建空文件 `vodka-portable.txt`。已有的存档和设置仍保留在原位。

新安装会跟随 Windows 显示语言。可在 **Settings → Launcher → Language** 切换语言或恢复 **System Default**。此设置只影响启动器。游戏本身有独立的文本和字幕设置。

连接多个控制器时，Auto 会检查重映射软件导致的重复输入。这可能使 PlayStation 按键和扳机延迟约 16 ms。两个控制器同时按键时可能看起来像重复输入。

如果 PlayStation 控制器无响应，在 **System → Runtimes** 安装 **SDL3**，然后在 **Settings → Controls → PlayStation controller input** 选择 **SDL**。重启游戏。**Native** 让控制器优先，并在其上报输入时暂停其他控制器。**Auto** 尊重你现有的环境变量覆盖。切换输入模式会保留你已保存的扳机和振动偏好。

如果使用控制器时鼠标指针仍然可见，尝试设置 `LARP_HIDE_PAD_CURSOR=1`。你也可以在游戏过程中编辑 `bindings.ini`。游戏会自动重新加载已保存的修改。

### GUI 启动器

将 `vodka-launcher.exe` 与 `vodka.exe` 放在同一目录。重新设计的单窗口启动器使用 H5 品牌和 Dawn 启动画面。

1. 在 **Settings → Launcher → Folders** 选择游戏文件夹。也可以在那里修改存档、设置和着色器缓存的路径。
2. 启动器会自动安装显卡推荐的缺失运行时。打开 **System → Runtimes** 安装可选组件，或对未通过校验的文件选择 **Repair**。如果想自行管理下载，可在 **Settings → Launcher** 关闭 **Install runtimes automatically**。
3. 在 **Settings → Graphics** 的 **Console quality** 选择主机配置档，并单独选择 **Quality preset**。**Undo** 只恢复本次会话中上次配置档或预设更改影响的设置。
4. 在 **Settings → Display** 设置分辨率、HDR 和帧率上限。在 **Settings → Controls → Key bindings** 重新映射按键。修改会自动保存。选择 **Play** 启动游戏。

如果启动器提示缺少 Microsoft Edge WebView2 Runtime，请安装或修复 Evergreen Runtime 后重新打开启动器。`vodka.exe` 命令行不依赖 WebView2。

想观看开场视频，请在启动游戏前关闭 **Settings → Game → Skip intro videos**。

**回到旧版本：** 在 **Settings → Launcher → Version → Other versions**。选择 v0.4.15 起符合条件的稳定版本，然后确认 **Install and restart**。这会同时更改 VODKA 启动器和运行时。游戏文件、存档和缓存保持不变。旧启动器可能忽略新设置，因此请备份自定义设置和着色器。使用 **Check for updates** 返回最新版本。

### 游戏内设置与性能

- **F9** 在精简覆盖层、完整覆盖层和关闭之间循环。两者都显示当前 VODKA 版本、FPS 和帧时间。完整视图绘制最近 120 帧，并用圆点和持续时间标记卡顿。
- **F10** 打开 **Graphics**、**Display**、**Controls**、**Key bindings** 和 **Advanced**。点击标签、滚动列表和拖动滑块，或使用 Tab 和方向键。使用控制器时可用肩键和方向键。信息面板会说明每项更改何时生效。请在启动游戏前于启动器中设置分辨率。
- 恢复单项设置：选择 **Reset to default**、按 Delete，或使用控制器的 X 键。橙色圆点标记与默认值不同的已保存值。

这些设置位于 **F10 → Display → Overlays**。启动器也提供性能覆盖层大小和提醒设置。

- **Performance overlay size** 将 F9 在 75% 到 200% 之间缩放（默认 100%）。在启动器中启用 **Performance overlay** 后可看到此大小控件。面板会缩小以适应。`LARP_PANEL_SCALE` 会覆盖已保存大小。
- **Performance overlay position** 可将 F9 移到任意角落，默认左上。将 `LARP_PANEL_POSITION` 设为 `top-left`、`top-right`、`bottom-left` 或 `bottom-right` 可覆盖 `panel_position`。
- **Settings menu size** 将 F10 在 75% 到 115% 之间缩放（默认 100%）。`LARP_MENU_SCALE` 覆盖 `menu_scale`。
- **Overlay opacity** 设置 F9、F10 和通知的背景不透明度（40% 到 100%，默认 80%）。`LARP_OVERLAY_OPACITY` 覆盖 `overlay_opacity`。这两个百分比覆盖值接受 `85`、`85%` 或 `0.85`。F10 会将这些选择保存到 `settings.ini`。
- 打开 **F10 → Display → Performance alerts** 可修改默认 **Auto** 模式。警告出现时按 **F11** 可关闭提醒直到重启游戏。**Always** 会在屏幕顶部显示限制 FPS 的因素；此模式下 **F11** 隐藏或显示该栏。选择 **Off** 可停止提醒。

### 第一人称视角

在游戏版本 1.0.2.1 中，打开 **F10 → Display → Camera** 或启动器 **Settings → Game → Camera** 下的 **First-person view**。**F7** 切换视角。**First-person field of view** 设置 16:9 下的水平角度，范围 70° 到 120°。缩放和镜头效果可能改变可见角度。用 F10 的 **Reset to default** 恢复原始角度。

### HDR

在 Windows 中开启 HDR，在 **Settings → Display** 启用 **HDR**，然后重启游戏。可在那里或在游戏中的 **F10 → Display → Brightness and HDR** 调整四个滑块。每项滑块都会覆盖游戏的 HDR 菜单，直到重置为默认。

- **Peak brightness**（`hdr_peak_brightness`）设置最亮高光。请与显示器峰值亮度匹配。可选 400 到 2000 尼特（步进 100），或 2500、3000、4000。游戏默认为 1000。
- **Black level**（`hdr_black_level`）控制阴影深度。数值越低，黑色越深。
- **Picture brightness**（`hdr_brightness`）控制峰值限制内的整体亮度。亮度和黑位均为 0 到 100，步进 5，默认 50。
- **HUD brightness**（`hdr_paper_white`）设置 HUD、菜单和覆盖层的亮度。可选 80、100、120、150（默认）、180、203、250、300、400 或 500 尼特。直接启动 `vodka.exe` 时也接受 80 到 500 的 `LARP_HDR_PAPER_WHITE`。启动器会清除此变量，因此从启动器启动时请使用滑块。

如果画面起初偏暗，在 **F10 → Display** 下修改 **Picture brightness** 后再改回来。游戏通常会在世界出现后不久进行一次单帧黑位调整以刷新 HDR 设置。设置 `LARP_HDR_REFRESH=0` 可禁用此启动变通供排查使用。

### Linux 启动器

Windows 和 Linux 共用同一个 Tauri 启动器。Linux 上需安装 GTK 3 和 WebKitGTK 4.1，将 `vodka-linux-x86_64.tar.gz` 解压到 Linux 文件系统，并在解压后的 `vodka` 目录中运行 `./vodka-launcher`。在 **System** 中选择使用 umu 的 Proton 或已初始化的 Wine prefix 作为 Windows 运行时，然后选择 **Check setup**。Linux 支持为实验性。依赖、手动更新和命令行辅助工具见 [Linux 指南](linux/README.md)。

### 命令行

在解压后的文件夹中打开 PowerShell。此示例下载 Direct3D 运行时、DLSS、Streamline、MFG-Unlocker（用于 RTX 20/30/40 的 DLSS 帧生成）、FidelityFX 和 SDL3。仅需 Direct3D 运行时可用 `-Components D3D12`。下载器会校验固定的 SHA-256 摘要，并将上游许可条款保存在旁边。

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'
.\vodka.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

运行 `.\vodka.exe config` 查看当前数据与缓存路径。Windows 上默认是 `%LOCALAPPDATA%\larp\data` 和 `%LOCALAPPDATA%\larp\cache`。如果 `vodka.exe` 旁已存在 `data` 或 `cache` 文件夹（如便携安装），则使用该文件夹，启动器首次运行也会识别。设置 `LARP_DATA_DIR` 和 `LARP_CACHE_DIR` 可在源码检出目录之外使用其他位置。

### DLSS 5 Neural Rendering

Neural Rendering 为实验性功能，默认关闭。需要原生 Windows、启用超分辨率以及较新的 NVIDIA 驱动。在 **System → Runtimes** 下安装模型。GeForce RTX 50 以及受支持的 RTX PRO Blackwell 工作站和笔记本 GPU 需要签名的 NVIDIA 模型并通过 NGX 确认。GeForce RTX 20/30/40 以及受支持的 RTX A 系列和 RTX Ada 工作站/笔记本 GPU 优先使用签名模型，也可在驱动 610.88 或更新版本上使用经 SHA-256 校验的 openNR 回退。仅凭型号（如 RTX 5000）不能确定架构。

### RTX 20/30/40/50 上的原生 DLSS 帧生成（内置 MFG-Unlocker）

在 NVIDIA RTX GPU（包括 RTX 20/30/40 系列）上，启动器将 [Universal MFG-Unlocker v1.7.3](https://github.com/dashdogy/MFG-Unlocker) 直接与 NVIDIA Streamline 集成，从而获得**原生 DLSS 帧生成（2×–4×）+ NVIDIA Reflex**，画质远高于 FSR 帧生成：

```ini
upscaler = dlss
upscaler_mode = quality
frame_generator = dlss
frame_generation = 2x
reflex = on
```

Game Default（TAAU）使用游戏自带超分辨率。1920×1080 下以 1280×720 渲染。已有的 `upscaler = off` 设置保持此行为。

`upscaler_mode` 可选 `native`（DLSS 下的 DLAA）、`ultra quality`、`quality`、`balanced`、`performance` 或 `ultra performance`。

Series S DLAA：选择不超过 2560×1440 的输出分辨率，然后选择 DLSS 和 Native / DLAA。如果 Auto 选择 DLSS 也可正常工作。Native 模式在 Series S 上为实验性，显存检查失败时回退到 Quality。

使用 DLSS、FSR 或 XeSS 时，Auto 在 Series S 选择 Quality，在 Series X 选择 Performance。缩放后的渲染尺寸按 16 像素 tile 取整，以保持反射缓冲对齐：1920×1080 下两种配置的 Quality 均以 1280×720 渲染，Performance 以 960×544 渲染（Series X 在 3840×2160 下的 Performance 为 1920×1088）。DLAA 使用精确输出分辨率。启动器会在每个模式旁显示预期输入尺寸。按 F9 查看游戏实际渲染尺寸和输出尺寸。单独的 DLSS model preset 会改变 DLSS 处理图像的方式。

**XeSS 帧生成**需要从 **System → Runtimes** 安装 **Intel XeSS**。在 **Settings → Graphics** 中将 **Frame generation** 设为 **2x**，然后在 NVIDIA 或 AMD 上于 **Frame generation type** 选择 **XeSS**。重启游戏。可以继续使用 DLSS 作为超分辨率。此模式选择 Intel 的交换链并跳过 MFG Unlocker，不会从外部 SM86 包加载独立的 XeSS 引擎。

FSR 也可用于超分辨率和帧生成（`frame_generator = fsr`、`frame_generation = 2x`）。下方基准数字统计的是关闭帧生成时的原生渲染帧。

### PC 建议与存档导入

打开 **System → Health → PC recommendations** 检查页面文件、GPU 选择、驱动、NVIDIA 着色器缓存配置、硬件加速 GPU 调度、游戏文件、控制器重映射器、覆盖层、RAM、磁盘空间和显存设置。**Apply all recommended** 会一起应用符合条件的修复。页面文件和 GPU 调度更改需要管理员批准并重启。

导入 LarpCity 存档：打开 **Saves**。启动器会在导入前备份当前 VODKA 存档。

### 模组

在启动器 **Mods → Folders** 点击 **Open folder**。将可信的 `.dll` 或 `.asi` 文件直接复制到 `vodka.exe` 旁的 `mods` 文件夹。返回启动器刷新列表。模组可以访问你的文件并在你的 PC 上运行代码。

切换模组开关前先关闭游戏。下次启动会使用已启用的文件。查看 **System → Logs** 了解加载错误。可选额外文件夹优先搜索。重名文件可能被跳过，ViceHook 会管理附近的 ASI 文件。

**Native mods** 与 **VISE** 相互独立。禁用 native mods 不会关闭 VISE。如果安装了 VISE，请在各自分区管理其加载器、插件和脚本。Luau 脚本需要 `vise-luau.asi`。启动器不会改动冲突文件。

命令行使用：`LARP_MODS_DIR` 添加搜索文件夹，`LARP_NO_MODS=1` 禁用 native mods。原生加载基于 LarpCity。

### 超宽屏（内置 VI-Ultrawide）

在 **Settings → Display** 开启 **Ultrawide**（或设置 `LARP_ULTRAWIDE=1`）即可按显示器自身分辨率游玩：21:9、32:9 或其他比例，HUD 和菜单会相应布局，加载画面也会适配。它是由 **outcome** 开发的 [VI-Ultrawide](https://github.com/outcome/VI-Ultrawide)，内置于 `vodka.exe`（无需 `dxgi.dll`）。其选项（固定 `res_x`/`res_y` 而非显示器分辨率、`fov_scale`、`hud_scale`、`disable_upscaling` 等）位于 `vodka.exe` 旁的 `ultrawide\uw-options.ini`，首次开启启动时创建。默认关闭；16:9 玩家无需设置。

**超宽屏和 16:10 显示器** — 在 **Resolution** 下选择 **3440×1440** 或 16:10 尺寸，或将 `LARP_RESOLUTION` 设为 `3440x1440` 之类的预设。即使关闭 Ultrawide 开关，这些预设也会自动使用 VI-Ultrawide 的分辨率、宽高比和 UI 修复，并忽略 `uw-options.ini`。要返回标准模式，请关闭 Ultrawide 并选择 Default 或 16:9 分辨率。

### 鼠标与键盘

使用 **F10 → Controls** 调整瞄准灵敏度、驾驶、**Extra PC keys** 和 **Button icons**。打开 **F10 → Key bindings** 重新映射操作。选择对应按键后按下新按键或鼠标键。Esc 取消，Delete 清除绑定。

额外 PC 按键包括 **H** 车灯、**G** 快速投掷或引爆、**X** 切换肩膀、**Ctrl** 俯冲、鼠标右键在载具中瞄准而不用刹车。控制方案改编自 `CNF-Mouse-Keyboard`、`Night6767/NativeKeyboardandMouse`、`Darner` 和 `larpcity/larp`（GPL-3.0-or-later）。

保留当前控制器方案。使用默认键盘绑定时，**Shift** 奔跑，**Space** 跳跃或手刹，**Ctrl** 蹲伏或侧身，**N** 鸣笛，**Enter** 确认菜单。若需自动连续点按，在 **F10 → Key bindings** 将 **Shift** 绑定为 **Auto-sprint**，并在 **F10 → Controls → Sprint input** 选择 **Tap**。要静音控制器反馈，在游戏控制器设置中将 **Vibration & Haptics Strength** 设为 **0**。

**部分扳机压力** — 对于需要稳定扳机压力的小游戏，按住 **U** 代表 LT，**O** 代表 RT。各自从 50% 开始。对单扳机提示、载具交互或不识别这些按键的小游戏，同时按住 **Alt**（默认 **RightStickMouse** 修饰键）。

| 按住 | 降低 | 提高 |
| --- | --- | --- |
| **U**（LT） | **7** | **8** |
| **O**（RT） | **9** | **0** |

使用数字键顶部一行。松开数字键可保持压力，再松开 **U** 或 **O** 释放扳机。两个扳机可保持不同压力。例如要稳定引擎转速，按住 **Alt + O**，点按 **9** 或 **0** 直到指针进入范围，然后继续按住 **Alt + O**。已有按键分配优先。在检测到的双扳机小游戏中，按住鼠标键时压力也会逐渐升高，松开则降低。

开启 **Keyboard vehicle controls** 时，飞行器使用 **W/S** 控制油门、**Shift/Ctrl** 俯仰、**Q/E** 偏航、**G** 起落架。油门跟随前进/后退绑定。在 **F10 → Key bindings → Aircraft** 或启动器 **Vehicles and aircraft** 中选择两个不冲突的俯仰键，以便这些键保留给油门。如果某个方向没有可用按键，前进/后退将改为控制俯仰。

**其他快捷键** · `F5` 临时使用步行控制 · `F6` 锁定或解锁光标 · `F7` 切换视角 · `F8` 切换载具镜头自动居中 · `[` / `]` 调整瞄准灵敏度 · `Alt+Enter` 切换无边框全屏。

### 拍照模式导出

在拍照模式使用游戏截图操作可保存全尺寸 SDR PNG。文件位于 Vodka 当前数据目录下的 `screenshots` 文件夹。运行 `vodka.exe config` 查看目录，或设置 `LARP_DATA_DIR` 选择位置。HDR10 截图会转换为 SDR PNG。

### 画面效果

启动器中位于 **Settings → Graphics → Effects**，游戏内位于 **F10 → Graphics → Effects**。也可直接编辑 `settings.ini`。

- **Motion blur**（`motion_blur`）为镜头和物体运动添加模糊。
- **Depth of field**（`depth_of_field` / `LARP_DEPTH_OF_FIELD=0`）关闭时所有内容保持清晰。
- **Vignette**（`vignette` / `LARP_VIGNETTE=0`）压暗四角。关闭后下次启动会重建约 13 个着色器。
- **Aim and speed vignette**（`aim_vignette` / `LARP_AIM_VIGNETTE=0`）在瞄准或高速驾驶时压暗四角并改变曝光。需要版本 1.0.2.1。
- **Dark screen edges**（`dark_edges` / `LARP_DARK_EDGES=0`）压暗边缘。若看到块状边缘请重新开启。
- **Heat haze**（`heat_haze` / `LARP_HEAT_HAZE=0`）在炽热表面上方添加热浪扭曲。关闭后天空和大气保持完整。

**Motion blur** 下方的五项效果为实验性，默认 **On**。

## 性能

测试平台：**RTX 3070 8 GB** + **Ryzen 5 7600（6C/12T）**，Xbox Series S 预设，**1920×1080**，**DLSS Quality（Preset K）**，**硬件光追 ON**，**Native / 帧生成 OFF**，8 个 subrender worker，热缓存：

### VODKA v0.4.0 vs LarpCity `v1.2.6-rc.2`（连续热运行，`-NoCardTimes`）

| 基准 | **VODKA v0.4.0** | LarpCity `v1.2.6-rc.2`（`06c7b857`） | 提升 |
| --- | ---: | ---: | ---: |
| **城市 — 中位数（120 s 开放世界）** | **`30.4 fps`**（`33.0 ms`） | `25.4 fps`（`39.4 ms`） | **+19.7%**（`+5.0 fps` / `-6.4 ms`） |
| **城市 — 匹配 draw 数（`8.4k–9.1k`）** | **`29.8 fps`** | `26.0 fps` | **+14.6%**（`+3.8 fps`） |
| **城市 — 1% Low（p99 帧时间）** | **`23.4 fps`**（`42.8 ms`） | `20.4 fps`（`49.1 ms`） | **+14.7%**（`+3.0 fps`） |
| **城市 — CPU 帧准备** | **`3.9 ms`** | `6.3 ms` | **-38.1%**（`-2.4 ms`） |
| **序章 — 中位数（2 次 `rc.2` 中最佳）** | **`47.0 fps`** | `43.2 fps` | **+8.8%**（`+3.8 fps`） |
| **序章 — 1% Low（p99 帧时间）** | **`36.2 fps`** | `33.0 fps` | **+9.7%**（`+3.2 fps`） |
| **序章 — 峰值显存** | **`6,122 MB`** | `6,414 MB` | **-292 MB** |

### 确定性序章过场（历史演进，`-NoCardTimes`）

| 指标 / Draw 区间 | 原始 `cnf` v2（`ce75e9b`） | **VODKA v0.2.2** | **VODKA v0.3.0（Fat LTO + PGO）** | 相比 `cnf` v2 提升 |
| --- | --- | --- | --- | --- |
| **整体中位数 FPS** | `40.20 fps`（`25.60 ms`） | `49.70 fps`（`20.10 ms`） | **`49.70 fps`**（`20.10 ms`） | **+23.6%**（`-5.50 ms`） |
| **整体平均 FPS** | `36.34 fps` | `45.59 fps` | **`47.11 fps`** | **+29.6%** |
| **500–2000 draws**（室内/近景） | `43.80 fps`（`23.90 ms`） | `52.50 fps`（`19.10 ms`） | **`55.20 fps`**（`18.10 ms`） | **+26.0%**（`-5.80 ms`） |
| **3000–4500 draws**（重负载室外/水面） | `27.60 fps`（`36.20 ms`） | `35.90 fps`（`27.80 ms`） | **`38.60 fps`** | **+39.9%** |
| **4500–7000 draws**（峰值复杂度） | `31.50 fps`（`31.70 ms`） | `35.90 fps`（`27.80 ms`） | **`36.90 fps`** | **+17.1%** |
| **进入世界耗时** | `60.5 s` | `52.4 s` | **`42.4 s`** | **-29.9%**（`-18.1 s`） |
| **峰值显存** | `7511 MB` | `7428 MB` | **`6415 MB`** | **-1096 MB** |

### 同路径同条件 `v0.2.2` → `v0.3.0` 演进（`LARP_CARD_TIMES=1`，`-Fast`）

| 构建（相同二进制路径与热缓存） | 整体中位数 | 平均 | 1% Low | CPU 准备中位数 | `500–2000` draws | `3000–4500` draws |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **VODKA v0.2.2** 基线 | `38.70 fps`（`26.00 ms`） | `39.67 fps` | `25.40 fps` | `6.20 ms` | `49.50 fps`（`22.00 ms`） | `30.20 fps` |
| **VODKA v0.3.0（Fat LTO + PGO）** | **`50.00 fps`**（`20.00 ms`） | **`47.14 fps`** | **`33.40 fps`** | **`3.00 ms`** | **`55.70 fps`**（`18.40 ms`） | **`37.60 fps`** |
| **v0.3.0 相对 v0.2.2 净提升** | **+11.30 FPS（+29.2%）** | **+7.47 FPS** | **+8.00 FPS（+31.5%）** | **-3.20 ms（>2×）** | **+6.20 FPS（-3.60 ms）** | **+7.40 FPS（+24.5%）** |

### 开放世界城市压力测试（`v0.3.0`，15 s 预热 + 120 s 测量，`-NoCardTimes`，7000+ draws）

- **整体：** **中位数 `33.00 fps`**（`30.30 ms`），**平均 `32.96 fps`**，**进入世界 `48.4 s`**，**峰值显存 `5867 MB`**（NVIDIA DXCache trimmer 回收最多约 **3.0 GB** 系统 RAM 工作集，`sendprep` 增加最多 **1.29 ms/帧** 的 CPU/GPU 重叠）。
- **按 draw 区间：** `3000–4500`：**`37.70 fps`** · `4500–7000`：**`33.10 fps`** · `7000+`：**`32.00 fps`**（`31.30 ms`）。

除 Sprint 1–8（将 D3D12 命令列表提交从 **152.5 降到 78 lists/帧**，并裁剪超过 28,000 条静态 DXIL 指令，同时保持 bit-exact 未融合 `SV_Position` 不变性）之外，`v0.3.0` 还加入了 Fat LTO + Prologue/City PGO（`x86-64-v3`）、移除 `RaytraceVBuffer` 引用计数并在 81 个计算 RT 着色器中使用 `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`、显存 `LiveSlab` + `PREFER_FAST_TRACE` DXR 加速、无锁描述符与区域热路径、按大小隔离的 8 GB 显存堆 + `ownedslab` + `placeline`、拆分 `sendprep` 提交、完整的 **Gimzzy v3.0.0** 音频爆音及 RAM/VRAM 泄漏修复包，以及 `larp-shader` 精确 mesh 输出计数与原生 f16/interp 修复。详见[更新日志](CHANGELOG.md)。

### 离线着色器预热

在启动前将着色器预转换到当前 `LARP_CACHE_DIR\shaders` 缓存（GUI 启动器也已集成）：

```powershell
.\vodka.exe prepare-shaders 'F:\Games\Xbox Series Title' --pipelines
```

在 **Settings → Advanced → Shader preparation** 选择。启动器默认 **Full**。**Balanced** 准备计算着色器和之前 draw 用到的图形着色器。**Fast** 只转换着色器而不准备管线。命令行使用 `--prepare-mode full`、`--prepare-mode balanced` 或 `--prepare-mode fast`。CLI 默认为 Fast。已有的 `--pipelines` 参数会选择 Full，不能与 `--prepare-mode` 同时使用。

## 长帧诊断

对于可复现的 GPU 崩溃，请再次启动前启用 **Settings → Advanced → GPU crash diagnostics**。这会增加诊断开销，收集日志后请关闭。命令行用户可在受支持设备上设置 `LARP_D3D12_DRED=hw` 以获取硬件 breadcrumb。

更新时请保留着色器缓存。升级到 v0.7.7 需要重新构建一次着色器。后续更新在 GPU 配置和设置与已验证着色器表匹配时可复用未变化的转换结果。首次启动可能较久，因为 VODKA 会刷新管线清单；当空闲 RAM 和 Windows commit 空间足够时，会加载之前使用过的管线和阴影投射器。

日志会报告启动后 65 ms 或更长的帧间隔。搜索 `hitch: frame interval` 和 `DLSS frame generation: paused`。时间单位为毫秒。准备、等待和呈现计数器可能重叠，因此相加可能高估延迟。

每条卡顿报告都会显示准备期间从游戏内存复制的数据量和时间（`copies_ms`、`copies_mb`）。`copyback_ms` 衡量比较和回写结果的时间，`copyback_mb` 统计发生变化的数据量。两对指标都衡量相邻呈现之间的活动。worker 活动可能跨帧，因此请比较同一视角下的多条报告，再将变慢归因于复制或流式加载。

下方是排查用可选环境变量。修改后请重启游戏。

| 变量 | 作用 |
| --- | --- |
| `LARP_HITCH_MS=100` | 记录 100 ms 或更长的帧。设为 `0` 禁用报告。 |
| `LARP_HOST_RAM_FLOOR_MB=768` | 当空闲系统内存低于 768 MiB 时跳过新的可选 GPU 复制。默认关闭。主机复制可能占用更多内存且更慢。 |
| `LARP_THIN_PRIORITY=normal` | 恢复之前的转换线程优先级和 Windows 电源策略。 |
| `LARP_THIN_PRIORITY=normal-unthrottled` | 保持转换线程为普通优先级，同时请求与默认 demand 模式相同的 Windows 电源策略。用于将优先级继承与电源节流分开测试。 |
| `LARP_REFLEX_CPU_SLEEP=always` | 当 Reflex 直接通过 NVIDIA 驱动运行时，让每个游戏 tick 都延迟。默认（`auto`）下，当处理器限制帧率且驱动报告 GPU 空闲时，VODKA 会跳过该延迟并暂停驱动的低延迟模式；当 GPU 成为瓶颈或驱动不报告时恢复两者。`never` 在 GPU 为瓶颈时也跳过。帧生成在所有模式下都保留延迟。Reflex 通过 Streamline 运行时无效。参见[哪种 Reflex 设置生效](#哪种-reflex-设置生效)。 |
| `LARP_BG_ECORES=0` | 在混合架构 CPU 上禁用后台能效核放置。 |
| `LARP_ADAPTIVE_MIP_LIMITS=1` | 实验性。连续两个慢帧后允许每帧最多四倍的纹理请求。保持游戏页面预算，并在 RAM 或 VRAM 压力下恢复正常。默认关闭。 |
| `LARP_IN_WORLD_PIPELINE_WORKERS=2` | 启动后将管线 worker 限制为两个，且不超过启动 worker 数。 |
| `LARP_LAZY_PIPELINES=1` | 跳过完整管线列表回放。计算、烘焙、剔除和之前使用过的图形管线仍会在启动时加载。关闭 Lazy Pipeline Compilation 可获得最流畅的首次场景访问。 |
| `LARP_PIPELINE_BANNER=startup` | 仅在启动时显示编译进度。启动器的隐藏选项仍然优先。 |
| `LARP_KEEP_GRAPHICS_PIPELINES=base` | 在 RAM 中保留额外基础管线。`all` 还会加入 quad 变体。两者都可能增加启动时间和内存占用。额外保留在物理内存或 commit 余量低于 4 GiB 时停止。留空则使用选择性预加载。 |
| `LARP_RR_PREWARM_SR=0` | 在高显存 GPU 上跳过提前创建回退超分辨率。 |
| `LARP_DLSS_KEEP_SR=1` | 在所有 GPU 上让 Super Resolution 与 Ray Reconstruction 同时常驻。默认情况下，DXGI 预算低于 10 GiB（或余量低于 1 GiB）的 GPU 在 Ray Reconstruction 稳定运行 3 s 后释放空闲 Super Resolution，以免重复占用显存；若游戏快速交替则退避 15 s。设为 `=0` 可在任何 GPU 上始终释放。 |

### 哪种 Reflex 设置生效

每个游戏 tick 前，第一条匹配的规则决定 Reflex 是否可以延迟它。Reflex 开启时帧标记始终继续。

1. **Reflex 关闭：** 没有延迟，也没有标记。DLSS 帧生成会在 Reflex 设为关闭时将其打开。XeSS 帧生成会暂停 Reflex，除非设置 `LARP_REFLEX_WITH_XEFG=1`。
2. **Reflex 通过 Streamline 运行：** 日志显示 `Reflex: through Streamline`。`LARP_REFLEX_CPU_SLEEP` 无效。
   1. `LARP_SL_REFLEX_SLEEP=1` 始终允许延迟，`LARP_SL_REFLEX_SLEEP=0` 始终跳过。
   2. 由 `LARP_SL_REFLEX_LIMIT` 设置的帧率限制会保留延迟。
   3. 当 DLSS 帧生成使用 MFG Unlocker 或 DLSS INT8 运行时跳过延迟。其他情况（包括原生 DLSS 帧生成）均保留。
3. **Reflex 直接通过 NVIDIA 驱动运行：** 请求或正在运行的帧生成会保留延迟，无论 `LARP_REFLEX_CPU_SLEEP` 如何设置。否则由 `always`、`never` 或 `auto` 决定。`LARP_SL_REFLEX_SLEEP` 和 `LARP_SL_REFLEX_LIMIT` 无效。

调度、管线保留和长帧诊断功能整合了 [recompdev/Tequila v0.1.0](https://github.com/recompdev/tequila/tree/b1bafc74a939a183e36f98b175cb277c15a50b1f) 在 GNU GPL 下的工作。

## 从源码构建

通过 rustup 安装 Rust，安装带 C++ x64 工作负载和 Windows SDK 的 Visual Studio Build Tools，以及 x64 DirectX Shader Compiler。本检出在 `rust-toolchain.toml` 中指定 Rust 工具链。设置 `DXC` 可选择特定编译器。启动器还需要 Node.js 24、pnpm 11 和 WebView2。Windows 安装包需要 NSIS。

在 PowerShell 中从仓库根目录运行检查。启动器检查会安装锁定依赖并在编译 Tauri 测试前构建 Web UI。这些检查不需要游戏文件。

```powershell
.\scripts\check.ps1                   # Runtime and launcher
.\scripts\check.ps1 -Scope Runtime    # Runtime only
.\scripts\check.ps1 -Scope Launcher   # Launcher only
.\scripts\tests\build-release.ps1     # Temporary packaging fixtures
```

移动构建时请将 `shader-replace` 与 `vodka.exe` 放在一起。如果使用自定义 Cargo target 目录，请选中该目录构建以放置匹配的着色器。也可以将 `LARP_SHADER_REPLACE` 指向已有编译着色器文件夹。

每个检出请使用独立的 Cargo 构建输出目录。多个检出共享 target 目录可能复用过期二进制，但 Cargo 注册表缓存仍可共享。替换着色器最多使用四个 DXC worker 并行编译。使用 `cargo build -j 1` 可串行编译。

打包干净检出请运行发布脚本。带未提交修改的本地测试构建请传入 `-AllowDirty`。

```powershell
.\scripts\build-release.ps1
```

脚本使用 `-C target-cpu=x86-64-v3` 构建 `vodka.exe`，并与 `vodka-launcher.exe` 和替换着色器打包。会在 `dist\` 下生成便携文件夹、ZIP、安装包和校验和。使用 `-SkipInstaller` 仅构建便携版（这会移除之前 `dist\` 中的安装包）。使用 `-TargetDir` 指定专用 Cargo 输出目录，或使用 `-SkipBuild` 重新打包已有的兼容发布构建。将生成的 ZIP 解压到检出目录之外并按照快速开始操作。

## 许可证与致谢

VODKA 使用 **GPL-3.0-or-later** 许可。第三方源码保留其上游声明。每个二进制发布版都须同时免费提供该确切构建的完整对应源码（包括构建脚本、着色器源码及适用时的启动器源码），或提供等价获取途径。参见 [LICENSE](LICENSE) 和 [GPLv3 第 6 节](https://www.gnu.org/licenses/gpl-3.0.html#section6)。

- **VIctory**（Marvisak 及贡献者）提供了原始 Xbox Series 兼容层。[VIctory](https://github.com/Marvisak/VIctory)。
- **XCL**（ivall 及贡献者）作为游戏行为的参考。由此得到的修复以 VIctory 代码编写。[XCL](https://github.com/ivall/xcl)。
- **[@frizzynero](https://github.com/nerofrizzy)**（GitHub nerofrizzy）提供了着色器缓存写入回退以及可选 sun-shadow tile packing 的思路与实现，改编自 [Whiskey v0.1.1](https://github.com/nerofrizzy/Whiskey/releases/tag/v0.1.1)。
- **[oVolkra](https://github.com/skuza-oss/vodka/pull/991)** 修正了 VODKA 和 [LarpCity](https://github.com/larpcity/larp/pull/4123) 中 3D 纹理 mip 级别跨深度块的布局。
- **[wh0am-i](https://github.com/skuza-oss/vodka/pull/1314)** 提供了跨配置保留热管线列表的设计。
- **[borxR](https://github.com/skuza-oss/vodka/pull/1324)** 提供了存档读取大小检查。
- **[YCX81](https://github.com/skuza-oss/vodka/pull/1327)** 提供了启动器对致命缺失导入的诊断。
- **[CreativeNa](https://github.com/skuza-oss/vodka/issues/1323)** 报告了两个替换着色器的编译器兼容性问题。
- **[VGLALALA](https://github.com/VGLALALA/vodka-rdna/pull/63)** 为可选 Radeon discard 变通识别了五个像素着色器。
- **[joshdude/PengVIn](https://git.gtahub.st/joshdude/PengVIn)**（GPL-3.0-or-later）提供了 Linux PCIe 与 Resizable BAR 诊断、忽略 ANSI 转义序列的日志搜索以及分片纹理布局缓存的基础。
- **[larp-more-better](https://github.com/larp-more-better/larp-more-better)**（GPL-3.0-or-later）：**EmanuelErnesto** 提供了单 pass mip-0 detiling 和直接读取普通文件的 DirectStorage 读取（larp-more-better PR #219）。
- **[geektechniquestudios](https://github.com/larpcity/larp/pull/2998)** 开发了雾 tile 边界修复，由 **[rinsrevenge](https://github.com/skuza-oss/vodka/pull/404)** 移植到 VODKA。
- **Darner**（TrustNo1 及贡献者）提供了键鼠绑定、1:1 鼠标视角、地图和菜单 hook，以及后处理着色器/hook 开关（`depth_of_field`、`vignette`、`aim_vignette`、`dark_edges`，最初来自 VIda 和 ZiZc3 的 VI-Patch），移植自 `v2026.12.04.01`。Darner 也提供了基准基线。[Darner](https://git.gtahub.st/TrustNo1/Darner)。
- **larp（CNF 构建）**及其贡献者为本分支提供了直接源码基础。[CNF-larp-GTA-6](https://github.com/roystonfernz21/CNF-larp-GTA-6)。
- **Community Enhanced larp**（`gamingwithhomie/larp`）及其贡献者提供了多项移植的正确性、稳定性、性能和画面效果开关（存档恢复、间接记录校验、BC7 字典解码、GPU 缓冲同步/回读、`Wait32BitValueX` 掩码、第一章卡死修复、上传去重、VRAM/RT/query 优化，以及 PR #591 画面效果接线）。[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)。
- **VI-Ultrawide**（outcome）提供超宽屏和任意分辨率支持及缩放 HUD（v0.1.9，作为 `crates/larp-ultrawide` 内置）。[outcome/VI-Ultrawide](https://github.com/outcome/VI-Ultrawide)。
- **Universal MFG-Unlocker**（`dashdogy/MFG-Unlocker`）由启动器和 `scripts/get-runtimes.ps1` 按需下载并校验固定 SHA-256，解锁 RTX 20/30/40 GPU 上的原生 Streamline DLSS 帧生成。[dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker)。
- **OceanDrive**（SpaYco 及贡献者，GPL-3.0）提供了异步深度测试几何/仅深度/阴影/quad-mask PSO 编译、慢 PSO 卡顿诊断、Series S 原生 TAAU 超分辨率回退，以及自动 NVIDIA 着色器堆配置。[OceanDrive](https://oceanport.site/SpaYco/OceanDrive)。
- **上游 `larpcity/larp`** 贡献者（GPL-3.0-or-later）提供了数十项移植进 `v0.3.0`–`v0.4.0` 的 CPU/GPU/DXR/着色器/正确性改进（包括 `#930`、`#1017`、`#1092`、`#1127`、`#1140`、`#1400`、`#1403`、`#1418`、`#1432`、`#1436`、`#1437`、`#1444`、`#1447`、`#1459`、`#1465`、`#1477`、`#1526`、`#1549`、`#1585`、`#1640`、`#1679`、`#1684`、`#1700`、`#1712`、`#1713`、`#1716`、`#1717`、`#1719`、`#1735`、`#1755`、`#1769`、`#1774`、`#1818`、`#1820`、`#1837`、`#1860`、`#1864`、`#1874`、`#1965`、`#2458`、`#3096`、`#3121`、`#3145`、`#3251`、`#3531`）。[larpcity/larp](https://github.com/larpcity/larp)。
- **GIMZZY**（`GimzzyLarpSrcV3.0.0`，GPL-3.0-or-later）提供了音频爆音修复套件（MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL`、x86_64 MXCSR FTZ+DAZ 非规格化数清零、60 ms XMA 提前解码缓冲、池化 XMA/Opus 缓冲、非阻塞补充、50 ms dry-hold）、RAM/VRAM 泄漏与停顿修复（`drivercache` NVIDIA DXCache 工作集 trimmer、`sweepfree`、`cardwait`、placed-view shape ring 与描述符归一化）、GPU 重叠/RT 改进（`sendprep`、`placeline`、`cullfirst`、`LARP_RT_FAST_TRACE`）以及 `larp-shader` pass（`meshexact`、`interphigh`、`f16native`）。
- **DropItLikeItsHot**（`RicerBoy/DropItLikeItsHot`，GPL-3.0-or-later）、**MiniXS**（`Androtim/MiniXS`，GPL-3.0-or-later）和 **Boxon**（`CaullenOmdahl/Boxon`，GPL-3.0-or-later）提供了 `LARP_FILLED_LEVELS`（`#764`）、`descriptor::remake` / `with_host_or_pending` 修复（`#469`/`#471`）、64-way 地址条带化 `watch.rs` + 4 KiB 脏跟踪 + 2 MiB `cold_skip` + 混合 `frame.rs` spin-sleep + 动态 MMCSS `"Games"` worker 加速（`MiniXS #482`）。
