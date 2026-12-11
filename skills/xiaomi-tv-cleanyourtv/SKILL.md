---
slug: xiaomi-tv-cleanyourtv
name: xiaomi-tv-cleanyourtv
displayName: 小米电视 CleanYourTV 净化部署
version: 1.3.0
summary: 让 AI 带你给小米电视装上 Apple TV 风格桌面，按需精简预装应用，规避 HyperOS OTA 卡开机，也能排查按主页键黑屏。
description: 适用于小米 Android 电视和兼容盒子（含 HyperOS 3/4）。把型号、系统版本和局域网 IP 告诉电脑上的 AI，它会指导你开启 ADB、备份现状、安装或升级 CleanYourTV，并验证遥控器主页键、音量键和开机桌面。可按需停用广告和预装应用，保留还原记录。
license: MIT
tags: [android-tv, xiaomi, hyperos, debloat, launcher, adb, cleanyourtv]
homepage: https://github.com/Gathin23/cleanyourtv
---

# 小米电视 CleanYourTV 净化部署

想给小米电视换一个 Apple TV 风格的桌面，或排查按主页键后黑屏？这个 skill 让电脑上的 AI 带你完成操作。电视和电脑连到同一局域网，准备好目标电视或盒子的型号、系统版本和局域网 IP。找不到这些信息时，可以先让 AI 指导你用遥控器查看。

你可以只安装桌面，也可以尝试将它设为默认桌面，或按需精简广告和预装应用。AI 会先检查兼容性、备份当前设置，再安装或复用已有桌面。能否接管主页键和开机画面取决于固件，两项分别实机验证。精简通过停用应用完成，可按变更记录还原。

[项目仓库与部署指南](https://gitee.com/ice-colaa/cleanyourtv)

## 红线（先读）

- 只用 `pm disable-user --user 0`，**永不 uninstall**，一个包一条命令；每批修改完包状态后执行 `sync` 落盘。
- 永不禁用 `com.android.*` / `com.google.android.*` / `com.android.sdksandbox` / `com.mediatek.*` 核心包、`com.android.tv.settings`、`com.android.systemui`、providers（详见 cleanyourtv 仓库 AGENTS.md，`tools/disable.sh` 会拒绝这类清单）。
- 绝对不禁用：`com.xiaomi.mitv.settings`（唯一完整设置 UI）、`mitv.service`（小米设置强依赖，停用后设置卡死崩溃）、`com.xiaomi.mitv.tvplayer`（HDMI/AV 信号源）、`com.xiaomi.mitv.smartpanel`（菜单键快捷面板）、蓝牙遥控、输入法（如 `com.sohu.inputmethod.sogou.tv`）、应用商店、**电视管家 `com.xiaomi.mitv.tvmanager`**（小爱“打开应用”依赖它的 provider）。
- **禁止在精简状态下直接做系统 OTA 升级**：已有 HyperOS 3 精简后保留 `com.xiaomi.mitv.upgrade` 触发静默升级 HyperOS 4 导致卡开机界面的实测案例（上游 `cleanyourtv#4619`，见 `docs/firmware-updates.md`）。精简后建议经机主确认停用 `com.xiaomi.mitv.upgrade` 防止自动更新；未来若需升级固件，**必须先恢复全部停用包（或先恢复出厂）再升级**。
- 不启动名字含 factory/test/fac 的包（会触发工厂模式，部分机型无法撤销）。
- 改动前必须备份；分批禁用、批间截图验证。
- 完成后建议重启电视或手动关闭 ADB（`ro.adb.secure=0` 时局域网内任何设备可免授权连接）。

## 1. 连接电视

电视端：设置 → 关于 → 连按“产品型号”7 次（开启开发者模式）→ 账号与安全 → **ADB 调试 → 允许**。

```bash
adb connect <TV_IP>:5555     # HyperOS 弹"允许 USB 调试"时勾选"一律允许"
adb devices                  # 确认 device
```

常见坑：
- **重启后 ADB 自动关闭**：HyperOS 3/4 固件每次重启会关闭 5555 端口，需在设置里重开；待机只断连不关授权，重连即可。
- **路由器与光猫 AP 隔离**：若电脑误连到开启了 AP 客户端隔离的光猫 Wi-Fi，ARP 表可能看得到电视 IP，但 ping 和 5555 端口全部超时。连不上时先确认电脑与电视连在同一子路由器 SSID / 同一网段（Windows 可查 `netsh wlan show interfaces`）。
- **小米 `adbd` 单客户端限制**：电视端 `adbd` 同时只服务一个客户端，在 `adb` 命令行与 `tools/tv.py` 之间切换前先执行 `adb kill-server`。
- 待机连不上时可发 WoL 魔术包唤醒；ping 不通不代表离线（小米电视常禁 ICMP），以 `adb connect` 的 refused/timeout 区分：refused=在线端口关，timeout=可能待机或跨网段隔离。

## 2. 同步与备份

从 https://github.com/Gathin23/cleanyourtv 获取最新代码（当前上游已迭代至 v3.7+）。已有工作区先检查分支、远端及本地修改，记录实际提交号。阅读对应提交的 AGENTS.md、PROMPT.md、docs/firmware-updates.md 和本机型说明。安装任务只需本地同步；维护 fork 时按机主指定的远端和分支单独处理。

任何变更前建立独立的时间戳备份目录。保存 getprop、用户 0 的完整包列表和已停用列表、三类 settings、dumpsys tv_input、桌面包启用状态、HOME 角色、候选和解析组件。逐项记录本次变更及原值，先生成还原脚本，并在每次成功变更后更新记录。备份、截图与设备标识只保存在本机。

## 3. 选择安装或诊断路径

先核对型号、完整固件号和 Android SDK。通过已授权的 ADB 连接执行以下只读查询：

```sh
adb shell cmd role get-role-holders --user 0 android.app.role.HOME
adb shell cmd package query-activities --brief --user 0 -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell cmd package resolve-activity --brief --user 0 -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell dumpsys window
```

已有 CleanYourTV 时，检查已知桌面组件能否直接打开、截屏是否正常。若主页黑屏，在按键后立即查 mCurrentFocus 和 logcat。如果进入 FallbackHome，优先检查默认 HOME 的选择与白名单包名。保留可用原厂桌面及设置入口，通过系统支持的默认桌面设置或按白名单方案切换。

首次安装或大版本升级时，按当前检出版本的 launcher 构建说明核对 JDK、SDK 和签名（HyperOS 3/4 需使用开机日志 `MitvConfigParser: [White]` 中 flags 含 Home 权限位 4 的白名单包名，如 `com.thunderstone.idun.dev` 或 `com.ts.launcher`）。安装一次并验证实际画面。若安装被固件拒绝或无法成为默认桌面，保留可用桌面，按机主要求继续精简。

## 4. 验证桌面

分别记录直接打开的画面、从其他应用按实体主页键后的前台窗口、音量加减键响应、`logcat -b crash` 是否有崩溃，以及重启后首次进入的桌面。模拟按键可辅助排查。只有实测过的项目才标记通过；ADB 重启后关闭时，请机主在电视设置中重开。若主页进入原厂桌面，记录“主页可用，自定义桌面尚未接管”。

**HyperOS 4 实测结论（MiTV-MFFU0 / `OS4.0.18.0.UFFMATV`）**：
- `MitvConfigParser: [White]` 仍放行 `com.thunderstone.idun.dev=511` 和 `com.ts.launcher=511`。
- 装好白名单包名版 CleanYourTV 并停用 `com.mitv.tvhome` 后，实测主页键、音量加减键、重启直达桌面均正常，且 `logcat -b crash` 为空（未出现部分其他 HyperOS 4 固件停用原厂桌面导致 SystemUI 崩溃的情况；但跨型号/新固件仍须逐项实测确认）。
- 若遭遇 OTA 卡开机界面且 Wi-Fi/ADB 均未启动，可通过 **Mi-Recovery**（断电重通电 + 蓝牙遥控器同时按住「确认 + 返回」→ 清空数据恢复出厂）救回，再在干净的新固件上重新部署。

## 5. 精简系统与防杀后台设置

用仓库清单作模板（`examples/<机型>/debloat.txt`，逐包核对当前固件和原始禁用状态），按类别分 2-3 批：

```bash
bash tools/disable.sh ../work/batch1.txt   # 遥测/云控
tools/tv.py --screenshot shots/01.png      # 批间截图验证
bash tools/disable.sh ../work/batch2.txt   # 广告/购物/推广
bash tools/disable.sh ../work/batch3.txt   # 偏好类（含自动更新），先问机主！
adb shell sync                             # 包状态修改后落盘
```

- 禁用前用 `dumpsys package <名>` 确认用途；流媒体/语音助手/投屏/系统更新**先列清单问机主**再动。
- **待机轮播广告元凶**：HyperOS 待机广告 = `com.xiaomi.mitv.hyper.screensaver`（普通 Activity 非 DreamService），禁用后不再弹待机广告。
- **防息屏杀后台与去广告设置**（按机主需要启用，记录原值以便还原）：
  ```sh
  adb shell settings put global disable_back_home_whitelist disable  # 防止息屏 2 秒后小米强杀第三方应用
  adb shell settings put secure screensaver_enabled 0                # 关闭系统屏保
  adb shell settings put system boot_ad 0                            # 关闭开机广告标记
  ```
- 完成后 `pm list packages -d` 复核并执行 `sync`；重启一次对比，防固件回滚。

## 6. 定制（改 `launcher/.../values/config.xml` 后重新构建安装）

- `dock_apps`：底栏 4-7 个应用（注意小米国行 `pi_config` 会拦截部分原包名如 `com.github.tvbox.osc`、`com.github.catvod`，改名重打包应用的真实包名用 `cmd package query-activities` 反查）。
- `input_action` + `input_sources`：小米 CN 固件 HDMI 切换需 `com.xiaomi.mitv.tvplayer.EXTSRC_PLAY` + 端口号（HDMI1/2/3=23/24/25，AV=2；`dumpsys tv_input` 核实，幽灵端口用 `-` 屏蔽）。
- `app_banners`：无横幅应用的磁贴美化，`包名=banner_xxx`（drawable 放 `res/drawable-nodpi/`，`res/raw/keep.xml` 已有 `tools:keep="@drawable/banner_*"` 防 R8 严格模式误删）。PatchWall 风格做法：从 APK（`pm path` → `adb pull` → `aapt2 dump badging` 找 icon）提取官方图标，取图标底色平铺磁贴、图形去底放大居中。
- `prefer_vendor_settings`（见本仓库 fork 的 `SystemSettings.java`）：让“设置”按钮单击直达小米完整设置（`com.xiaomi.mitv.settings`）而非 AOSP 设置。
- 壁纸与 `config.json`：推 `config.json` + `wallpapers/` 到 `/sdcard/Android/data/<启动器包名>/files/`，重启启动器生效；`ambient_glow:false` 可关掉聚焦染色，`wallpaper_true_color:true` 可消除暗色渐变色带。Windows PowerShell 下请用 `tools/b64push.py` 推 JSON，不要在命令行字符串里直接 `printf`（容易吞掉双引号）。

## 7. 还原

先恢复并验证一个可用的桌面和设置入口，再用变更记录逐项还原本次停用的包与修改的设置（例如 `tools/restore.sh` / `tools/restore.ps1`，若曾停用 `com.mitv.tvhome`、`com.xiaomi.mitv.upgrade`、`com.xiaomi.mitv.hyper.screensaver` 需一并 `pm enable --user 0`），最后执行 `sync`。原来就停用的包维持原状态。若初始 HOME 是 FallbackHome，明确标注原值可能重现黑屏，并提供恢复可用原厂桌面的单独入口。重启后复核结果。

HyperOS 3 与 HyperOS 4 的同机型实测参数与故障复盘见 [实测案例](references/xiaomi-s-pro-finch.md)。固件升级或换机型后务必重新采集状态并核对差异。
