# CUWF 构建 — v0.8.1 分支

[English](CUWF-BUILD.md) · [简体中文](CUWF-BUILD.zh-CN.md)

本分支是基于上游 **v0.8.1**（`da4549a`）的 VODKA 个人构建，包含 PR #4336 的输入法/本地化工作，
以及一批已合入的上游开放性能 PR。F9 性能面板左上角标题显示为 `VODKA-CUWF-Build`，
用于与上游正式版区分。

## 本地修改

- **中文输入法修复** — 为游戏窗口禁用 IME 并拦截 IME 窗口消息（`larp-hle`），
  不再在游戏画面上出现输入法候选框。
- **F10/F9 显示语言切换** — 将 `larp-core::i18n` 与全部 11 份语言目录（英语、简体/繁体中文、
  德语、法语、西班牙语、意大利语、波兰语、巴西葡萄牙语、俄语、土耳其语）移植到 v0.8.x 覆盖层，
  包括新版 `larp-overlay` 文本渲染器的运行时 CJK 字体回退、`LARP_LANGUAGE` 设置、
  覆盖层与启动器中的语言选择，以及 v0.8.0 新增字符串的翻译。
- **PR #4336 review 修复**（格式模板转义、仅选中语言目录查找、英语下 UI 文案行为）。
- **F9 性能面板标识** — 标题改为 `VODKA-CUWF-Build`。
- **降雨修复同步大气预设** — Rain Fix 把潮湿天气类型换成基础雨天类型时，同时把该类型的 `ModAtmosphere`（`W_MOD_atmos_Hipr` / `W_MOD_atmos_Clear` 等晴天大气修饰符）替换为基础雨天类型的值，不再出现“下雨但天空还是晴天”；天气切换、任务/过场接管或关闭修复时用 CAS 原子还原原始 hash。
- **降雨修复同步降水强度** — 带 `W_MOD_precip_60/80/100_rain` 的阵雨天气改映射到 RAIN 基础类型，`HeavyRain` 标签映射到 THUNDERSTORM，`40_rain` 映射到 DRIZZLE，并让可见雨强跟随标签的 20–100 强度；不再出现满音量雨声却只有 0.2 的稀疏雨丝。

## 合入的上游 PR

| PR | 作者 | 内容 |
|---|---|---|
| #3688 | @hodenbaer | 大流式释放接近显存目标后裁剪未使用 mip 纹理 |
| #3687 | @hodenbaer | 按规模调整光追实例表预留，并回收空闲 slab cursor |
| #3033 | @fantastic-candy | 跳过被拒绝的 Ray Reconstruction 请求的 guide |
| #1666 | @hodenbaer | 模式切换时先释放空闲 DLSS feature 再分配替代项 |
| #3758 | @SlickAmogus | 4 KiB 页 tight alignment 下将 copy-slab 槽位放入 64 KiB 内（已针对 v0.8.1 `directslab`/`readback` 手动解决冲突） |
| #3819 | @MrHumanRebel | 按尺寸上限截断流式纹理，并根据显卡显存自动选择上限；同步更新启动器/覆盖层选项 |
| #3896 | @subbon | 降低上传纹理页与解码块的提交压力；`LARP_TEXTURE_PAGE_DECOMMIT=1` 可选纹理页 decommit |
| #3427 | @fantastic-candy | RAM 压力下释放空闲 mip 读取缓冲 |
| #3020 | @fantastic-candy | RAM 压力下释放空闲 GPU 上传 arena |

### 本构建的调整

- `texture_detail` 在 tight budget 显卡上默认 **Auto (by VRAM)**（显卡预算低于 7 GiB 时
  流式纹理封顶 2048 px）。仍可在覆盖层或启动器中修改。
- 修复 `pager.rs` 合并偏差：v0.8.1 的 `resting_small` 路径现在向 `retire_pages` 传入正确计数的页数。
- `LARP_TEXTURE_PAGE_DECOMMIT=1` 启用 64 KiB 纯纹理 arena 页 decommit；默认关闭。
- 已尝试并回滚的实验不包含在本分支：16 MiB 纹理池块、ownedslab 16 MiB kept copy-slab
  slack/trim 修改（16 MiB 块没有降低显存；激进堆裁剪导致流式卡顿）。

## 在已安装的 VODKA v0.8.1 上使用

1. 关闭游戏和启动器。
2. 打开你的 VODKA 安装目录（包含 `vodka.exe` 和 `vodka-launcher.exe` 的文件夹），
   先备份原始 `vodka.exe`（例如改名为 `vodka.exe.stock-0.8.1.bak`）。
3. 从 Release 下载 `vodka-0.8.1-cuwf-build.exe` 放到同一目录。可以直接改名为 `vodka.exe`
   覆盖使用（启动器默认使用同目录的 `vodka.exe`），也可以保留原名并在启动器中打开
   **Settings → Launcher → Folders → VODKA core** 选择该文件。
4. 保留 `vodka-launcher.exe`、`shader-replace\`、`scripts\`、运行时、`settings.ini`、存档和缓存不要删除。
   不要只把这个 EXE 放进空目录，它需要 v0.8.1 安装包里的其他文件。
5. 打开启动器点击 **Play** 启动游戏。F9 性能面板左上角应显示 `VODKA-CUWF-Build`。
   首次启动可能较慢，因为着色器/管线缓存需要刷新，请保留缓存。
6. 使用本构建期间不要点击启动器的 **Check for updates / Other versions**，它会下载上游核心并覆盖
   `vodka.exe`。要回到原版 v0.8.1，恢复备份的 `vodka.exe` 即可。

可选：设置用户环境变量 `LARP_TEXTURE_PAGE_DECOMMIT=1` 启用 64 KiB 纹理页 decommit，删除该变量即可关闭。
下载后可用 SHA-256 `32f8a5077ab590f49b84e6d15015f1095c52fb243172a7e87b15d662433da79f` 校验文件。

## 说明

- PR #4336（`feat/v0.8.1-ime-lang`）仍是可干净合入上游的子集（IME + 语言工作）；
  本分支额外包含上述合入的性能 PR 与构建专属调整。
- 本分支不提交任何二进制、个人设置、缓存或本地路径。
