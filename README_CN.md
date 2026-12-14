# 个人 Rime（鼠须管 + 雾凇拼音）配置与迁移指南

本仓库基于雾凇拼音（`rime-ice`），**所有个人定制均通过 `default.custom.yaml` 和 `squirrel.custom.yaml` 的 `patch:` 覆写实现，不修改任何上游原始默认配置文件**（如 `default.yaml`、`squirrel.yaml`、`*.schema.yaml`），方便同步上游更新与跨电脑迁移。

适用场景：**macOS 系统仅保留「鼠须管（Squirrel）」一个输入法**，且中/英切换快捷键与 macOS 原生「ABC + 简体中文」保持一致。

---

## 一、换新电脑 / 重装系统配置步骤

按以下顺序操作即可完整还原输入法环境：

### 第 1 步：安装鼠须管并拉取本配置仓库

1. 安装 [鼠须管（Squirrel）](https://rime.im/)（或使用 Homebrew：`brew install --cask squirrel`）。
2. 将本仓库克隆到 `~/Library/Rime`：
   ```bash
   git clone https://github.com/aegena/Rime.git ~/Library/Rime
   ```

### 第 2 步：克隆 `plum` 并同步雾凇拼音数据

`plum/` 已在 `.gitignore` 中配置忽略，克隆在 `~/Library/Rime/plum/` 下不会影响本仓库的 Git 同步：

```bash
cd ~/Library/Rime
git clone --depth=1 https://github.com/rime/plum.git plum
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/full
```

### 第 3 步：在 macOS 中仅保留鼠须管输入法

1. 打开 **系统设置 → 键盘 → 文字输入（输入法）→ 编辑…**。
2. 点击 `+` 添加 **鼠须管（Squirrel）**。
3. 将其他输入法（如 ABC、系统自带简体拼音）按 `-` 移除，仅保留鼠须管。

### 第 4 步：关闭 macOS 系统级中/英与输入法快捷键（必做）

系统仅保留鼠须管时，必须关闭以下两项系统拦截，将 `中/英` 键和 `Control + Space` 完全交由鼠须管接管：

1. **关闭系统「中/英键切 ABC」**：
   - 路径：**系统设置 → 键盘 → 文字输入（输入法）→ 编辑…**
   - 关闭 **「使用中/英键切换“ABC”输入模式」**（部分系统版本显示为「使用大写锁定键切换“ABC”输入法」）。
2. **关闭系统「切换输入法」快捷键**：
   - 路径：**系统设置 → 键盘 → 键盘快捷键 → 输入法**
   - 取消勾选 **「选择上一个输入法 (`^Space`)」**。
   - 取消勾选 **「选择输入法菜单中的下一个输入法 (`^⌥Space`)」**。

#### 终端核对命令（确认第 4 步已生效）

```bash
# 应输出 0（已关闭中/英键切 ABC）
defaults read -g TISRomanSwitchState

# 60 (^Space) 与 61 (^⌥Space) 中的 enabled 均应为 0
defaults read com.apple.symbolichotkeys AppleSymbolicHotKeys | grep -A 10 -E "^    (60|61) ="
```

### 第 5 步：重新部署鼠须管并校验编译产物

点击右上角状态栏鼠须管图标选择 **「重新部署（Deploy）」**，或在终端执行：

```bash
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
```

部署完成后，执行以下命令校验配置已正确合并到编译产物中：

```bash
# 1. 检查 ascii_composer 是否生效（good_old_caps_lock: false、Caps_Lock: commit_code、Shift/Control 均为 noop）
grep -A 8 "^ascii_composer:" ~/Library/Rime/build/default.yaml

# 2. 检查 Control+space 是否已生效到方案中
grep "Control+.*space" ~/Library/Rime/build/rime_ice.schema.yaml

# 3. 检查鼠须管键盘布局配置（应为 default）
grep "^keyboard_layout:" ~/Library/Rime/build/squirrel.yaml
```

---

## 二、日常维护：使用 `plum` 同步雾凇拼音（`iDvel/rime-ice`）

`plum`（东风破）位于 `~/Library/Rime/plum/`，用于随时同步上游 [iDvel/rime-ice](https://github.com/iDvel/rime-ice) 的词库与默认方案，**不会覆盖任何 `*.custom.yaml` 个人配置**。

### 1. 常用同步命令

> 推荐加上 `plum_legacy=1`，直接使用本地 `~/Library/Rime/plum` 脚本运行，下载缓存统一收拢在 `~/Library/Rime/plum/package/` 内，无需额外安装外部二进制到 `~/.rime/bin`。

```bash
cd ~/Library/Rime

# 完整安装 / 更新（默认配置 + 全部词库 + Lua + OpenCC，不覆盖 *.custom.yaml）
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/full

# 仅更新全部词库（中英词库 + Emoji + 部件拆字词库）
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/all_dicts

# 按需单独更新某一部分
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/cn_dicts   # 仅中文词库
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/en_dicts   # 仅英文词库
plum_legacy=1 rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/opencc     # 仅 Emoji/OpenCC

# 如需同时更新 plum 本身
git -C ~/Library/Rime/plum pull
```

> 如需使用 `/plum/ 2.0`（`rime-cli`），去掉 `plum_legacy=1` 直接执行 `rime_dir="$HOME/Library/Rime" bash plum/rime-install iDvel/rime-ice:others/recipes/full` 即可（首次会自动安装 `rime` 到 `~/.rime/bin`）。

### 2. 同步后重新部署

每次同步完成后，**必须重新部署鼠须管**使新词库与配置生效：

```bash
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
```

---

## 三、个人配置覆写说明

### 1. `default.custom.yaml`（通用输入与快捷键覆写）

所有条目均严格缩进在 `patch:` 下，并使用路径覆写与 `/+` 追加语法，不破坏 `default.yaml` 的其他默认配置：

| 配置路径 | 配置值 | 说明 |
| --- | --- | --- |
| `menu/page_size` | `9` | 候选词个数为 9 |
| `ascii_composer/good_old_caps_lock` | `false` | `中/英`（Caps Lock）键切换中文与小写英文，不锁死大写 |
| `ascii_composer/switch_key/Caps_Lock` | `commit_code` | 正在输入拼音时按 `中/英` 键，先上屏已输入的编码再切到英文 |
| `ascii_composer/switch_key/Shift_L` | `noop` | 禁用左 `Shift` 切换中英文 |
| `ascii_composer/switch_key/Shift_R` | `noop` | 禁用右 `Shift` 切换中英文 |
| `ascii_composer/switch_key/Control_L` | `noop` | 禁用左 `Control` 单键切换中英文 |
| `ascii_composer/switch_key/Control_R` | `noop` | 禁用右 `Control` 单键切换中英文 |
| `key_binder/bindings/+` | `Control+space` → `toggle: ascii_mode` | 绑定 `Control + Space` 切换中英文（与 macOS 原生一致） |
| `key_binder/bindings/+` | `Control+Alt+space` → `toggle: ascii_mode` | 绑定 `Control + Option + Space` 切换中英文（与 macOS 原生一致） |

> **踩坑记录（为什么之前中/英切换会偶发失效）**：
> 1. `default.custom.yaml` 中如果把 `ascii_composer:` 写在顶层而未缩进在 `patch:` 下，Rime 部署时会直接忽略，导致实际运行的仍是 `default.yaml` 的 `good_old_caps_lock: true` 和 `Shift_L: commit_code`。
> 2. 在 `good_old_caps_lock: true` 模式下，一旦通过左 `Shift` 或 `app_options` 进入了英文状态，再按 `Caps Lock` 会被 `librime` 忽略（只切大小写、切不回中文）。
> 3. 仅保留鼠须管时，若未关闭 macOS 系统级的「中/英键切 ABC」与「`Control+Space` 切输入法」，系统会拦截这两个快捷键导致鼠须管收不到按键。

### 2. `squirrel.custom.yaml`（鼠须管前端样式与应用选项覆写）

所有条目均位于 `patch:` 下：

- `keyboard_layout: default`：在仅保留鼠须管的系统中，固定使用标准 US（ABC）底层键盘布局。
- `show_notifications_when: always`：始终显示状态通知。
- `style/*` 与 `preset_color_schemes/+`：横排候选框（`linear`）、内嵌编码（`inline_preedit: true`）、系统原生浅色/深色配色（`native`），以及通过 `/+` 追加合并的 4 套自定义主题（`mac_light`、`mac_dark`、`purity`、`Micosoft`），同时完整保留并可直接引用 `squirrel.yaml` 中的全部内置主题。
- `app_options/<BundleID>/ascii_mode: true`：以下 15 个应用切入时默认英文模式：
  - Spotlight (`com.apple.Spotlight`)
  - Alfred (`com.runningwithcrayons.Alfred`)
  - 终端 (`com.apple.Terminal`)
  - VS Code (`com.microsoft.VSCode`)
  - 腾讯柠檬 (`com.tencent.Lemon`)
  - Xcode (`com.apple.dt.Xcode`)
  - App Cleaner & Uninstaller (`com.nektony.App-Cleaner-SII`)
  - HapiGo (`com.xunyong.hapigo`)
  - Termius (`com.termius-dmg.mac`)
  - Raycast (`com.raycast.macos`)
  - IntelliJ IDEA (`com.jetbrains.intellij`)
  - Android Studio / EAP (`com.google.android.studio` / `com.google.android.studio-EAP`)
  - Maccy (`org.p0deje.Maccy`)
  - SourceTree (`com.torusknot.SourceTreeNotMAS`)

> **使用提示**：在上述默认英文的应用中刚切入窗口时，如果想切换为中文：
> - 按一次 `Control + Space` 会立即切回中文；
> - 若按 `中/英` 键（Caps Lock），因 `librime` 按 Caps Lock 灯状态（亮=英文、灭=中文）同步，首次可能需要按两下（亮 → 灭）。
