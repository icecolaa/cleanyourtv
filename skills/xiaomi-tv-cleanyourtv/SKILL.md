---
slug: xiaomi-tv-cleanyourtv
name: xiaomi-tv-cleanyourtv
displayName: 小米电视 CleanYourTV 净化部署
version: 1.3.1
summary: 让 AI 带你给小米电视装上 Apple TV 风格桌面，提供 HyperOS 4 零禁用防卡开机方案，也能按需精简和排查黑屏。
description: 适用于小米 Android 电视和兼容盒子（含 HyperOS 3/4）。把型号、系统版本和局域网 IP 告诉电脑上的 AI，它会指导你开启 ADB、备份现状、用守卫模式或白名单安装 CleanYourTV，并验证遥控器主页键、音量键和冷重启。可按需精简应用并保留还原记录。
license: MIT
tags: [android-tv, xiaomi, hyperos, debloat, launcher, adb, cleanyourtv]
homepage: https://github.com/Gathin23/cleanyourtv
---

# 小米电视 CleanYourTV 净化部署

想给小米电视换一个 Apple TV 风格的桌面，或排查按主页键后黑屏？这个 skill 让电脑上的 AI 带你完成操作。电视和电脑连到同一局域网，准备好目标电视或盒子的型号、系统版本和局域网 IP。找不到这些信息时，可以先让 AI 指导你用遥控器查看。

你可以只安装桌面，也可以让它接管主页键，或按需精简广告和预装应用。AI 会先检查兼容性、备份当前设置，再按固件特性选择最稳妥的接管方式（HyperOS 4 强烈优先使用**零禁用守卫模式**，规避冷开机卡蓝屏风险）。能否接管主页键和冷重启直达取决于固件，两项分别实机验证。所有变更均保留还原记录。

[项目仓库与部署指南](https://gitee.com/ice-colaa/cleanyourtv)

## 红线（先读）

- 只用 `pm disable-user --user 0`，**永不 uninstall**，一个包一条命令；每批修改完包状态后执行 `sync` 落盘。
- 永不禁用 `com.android.*` / `com.google.android.*` / `com.android.sdksandbox` / `com.mediatek.*` 核心包、`com.android.tv.settings`、`com.android.systemui`、providers（详见 cleanyourtv 仓库 AGENTS.md，`tools/disable.sh` 会拒绝这类清单）。
- 绝对不禁用：`com.xiaomi.mitv.settings`（唯一完整设置 UI）、`mitv.service`（小米设置强依赖，停用后设置卡死崩溃）、`com.xiaomi.mitv.tvplayer`（HDMI/AV 信号源）、`com.xiaomi.mitv.smartpanel`（菜单键快捷面板）、蓝牙遥控、输入法（如 `com.sohu.inputmethod.sogou.tv`）、应用商店、**电视管家 `com.xiaomi.mitv.tvmanager`**（小爱“打开应用”依赖它的 provider）。
- **HyperOS 4 冷开机防卡死红线（重要）**：在 HyperOS 4（如 `OS4.0.18.0.UFFMATV`）实测发现，即使当次在线验证主页键、音量键和 `logcat -b crash` 均正常，**停用原厂桌面 `com.mitv.tvhome` 或批量停用系统包后，后续冷开机仍可能卡死在蓝色星空启动画面**（Wi-Fi 与 ADB 均不启动，且并非 OTA 导致）。因此 HyperOS 4 优先采用 **CleanYourTV v3.7+ 零禁用守卫模式**（保持 `com.mitv.tvhome` 及系统包启用）；若机主确需精简个别包，务必逐批操作并**当场执行一次真实冷重启验收**。
- **禁止在精简状态下直接做系统 OTA 升级**：已有 HyperOS 3 精简后 OTA 升级 HyperOS 4 卡启动的案例（上游 `cleanyourtv#4619`，见 `docs/firmware-updates.md`）；且部分小米机型上 `com.xiaomi.mitv.upgrade` 为 `persistent` 常驻包，`pm disable-user` 未必能阻止其运行。若停用了任何系统包，升级固件前**必须先恢复全部停用包（或恢复出厂）**。
- 不启动名字含 factory/test/fac 的包（会触发工厂模式，部分机型无法撤销）。
- 改动前必须备份；完成后建议重启电视或手动关闭 ADB（`ro.adb.secure=0` 时局域网内任何设备可免授权连接）。

## 1. 连接电视

电视端：设置 → 关于 → 连按“产品型号”7 次（开启开发者模式）→ 账号与安全 → **ADB 调试 → 允许**。

```bash
adb connect <TV_IP>:5555     # 弹"允许 USB 调试"时勾选"一律允许"并确认
adb devices                  # 确认 device
```

常见坑：
- **重启后 ADB 自动关闭**：HyperOS 3/4 固件每次重启会关闭 5555 端口，需在设置里重开；待机只断连不关授权，重连即可。
- **路由器与光猫 AP 隔离**：若电脑误连到开启了 AP 客户端隔离的光猫 Wi-Fi，ARP 表可能看得到电视 IP，但 ping 和 5555 端口全部超时。连不上时先确认电脑与电视连在同一子路由器 SSID / 同一网段（Windows 可查 `netsh wlan show interfaces`）。
- **小米 `adbd` 单客户端限制**：电视端 `adbd` 同时只服务一个客户端，在 `adb` 命令行与 `tools/tv.py` 之间切换前先执行 `adb kill-server`。
- 待机连不上时可发 WoL 魔术包唤醒；ping 不通不代表离线（小米电视常禁 ICMP），以 `adb connect` 的 refused/timeout 区分：refused=在线端口关，timeout=可能待机、跨网段隔离或系统未启动。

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

已有 CleanYourTV 时，检查已知桌面组件能否直接打开、截屏是否正常。若主页黑屏，在按键后立即查 mCurrentFocus 和 logcat。如果进入 FallbackHome，优先检查默认 HOME 的选择与白名单包名，先确保原厂桌面 `com.mitv.tvhome` 处于启用状态。

首次安装或升级时，按当前检出版本的 launcher 构建说明核对 JDK、SDK 和签名（HyperOS 3/4 可使用开机日志 `MitvConfigParser: [White]` 中 flags 含 Home 权限位 4 的白名单包名，如 `com.thunderstone.idun.dev` 或 `com.ts.launcher`）。

### HyperOS 4 推荐方案：零禁用守卫模式（`stock_home_redirect`，不禁用原厂桌面）

保留 `com.mitv.tvhome` 启用（0 系统包停用，彻底规避冷重启卡蓝屏、音量键 SystemUI 崩溃与短按电源键失灵），由 CleanYourTV v3.7+ 的无障碍守卫在开机/按主页键时自动跳回 CleanYourTV：

1. 在 `/sdcard/Android/data/<启动器包名>/files/config.json` 中加入：
   ```json
   {"stock_home_redirect": "com.mitv.tvhome", "restore_key_services": true}
   ```
2. 执行授权并启用守卫（含待机自恢复，参考上游 `docs/devices/xiaomi-mitv-astr0-blueplanet.md`）：
   ```sh
   adb shell pm grant <启动器包名> android.permission.WRITE_SECURE_SETTINGS
   adb shell pm grant <启动器包名> android.permission.ACCESS_FINE_LOCATION
   adb shell cmd notification allow_listener <启动器包名>/com.gathin.tvhome.GuardRevival
   adb shell settings put secure enabled_accessibility_services <启动器包名>/com.gathin.tvhome.HomeKeyService
   adb shell settings put secure accessibility_enabled 1
   adb shell am start -W -n <启动器包名>/com.gathin.tvhome.MainActivity
   adb shell am broadcast -a com.gathin.tvhome.GUARD -n <启动器包名>/com.gathin.tvhome.GuardConfig -f 0x01000000 --ez guard_off_in_standby true
   adb shell sync
   ```
   确认广播返回 `result=0, data="guard_off_in_standby=true"`。

## 4. 验证桌面与救砖

分别记录直接打开的画面、从其他应用按实体主页键后的前台窗口、音量加减键响应、`logcat -b crash` 是否有崩溃，以及**一次完整冷重启**后能否正常进桌面。只有实测过的项目才标记通过；ADB 重启后关闭时，请机主在电视设置中重开。

**卡蓝色星空开机页救回（Mi-Recovery）**：
- 若电视开机长期卡在蓝色星空画面、Wi-Fi 与 ADB 均未启动且遥控器无法重启：
  1. 断电重通电，通电瞬间**同时按住蓝牙遥控器「确认（OK）」+「返回」**，直到出现「小米电视系统恢复（THE MITV SYSTEM RECOVERY）」。
  2. 选第 4 项 **「清空所有数据（WIPE ALL DATA）」** 确认清空，完成后选第 1 项 **「重新启动（REBOOT）」**。
  3. 首次开机约 2-4 分钟；进入系统后连回正常 Wi-Fi 并重开 ADB，优先查 `getprop ro.build.display.id` 确认是否发生过 OTA，再改用零禁用守卫模式部署。

## 5. 防杀后台设置与可选精简

- **零禁用安全设置（推荐先做，无需停用任何系统包）**：
  ```sh
  adb shell settings put global disable_back_home_whitelist disable  # 防止息屏 2 秒后小米强杀第三方应用
  adb shell settings put secure screensaver_enabled 0                # 关闭系统屏保
  adb shell settings put system boot_ad 0                            # 关闭开机广告标记
  adb shell sync
  ```
- **可选精简（仅在机主明确需要且愿意做冷重启验收时）**：
  - 用仓库清单作模板（`examples/<机型>/debloat.txt`，逐包核对当前固件和原始禁用状态），按类别分批停用并批间截图验证。
  - 禁用前用 `dumpsys package <名>` 确认用途；流媒体/语音助手/投屏/系统更新**先列清单问机主**再动。
  - HyperOS 待机广告屏保为 `com.xiaomi.mitv.hyper.screensaver`（普通 Activity 非 DreamService），如需停用请单包操作并冷重启验证。
  - 完成后 `pm list packages -d` 复核并执行 `sync`；务必做一次真实冷重启验证，防止静默埋下启动卡死隐患。

## 6. 定制（改 `launcher/.../values/config.xml` 后重新构建安装）

- `dock_apps`：底栏 4-7 个应用（注意小米国行 `pi_config` 会拦截部分原包名如 `com.github.tvbox.osc`、`com.github.catvod`，改名重打包应用的真实包名用 `cmd package query-activities` 反查）。
- `input_action` + `input_sources`：小米 CN 固件 HDMI 切换需 `com.xiaomi.mitv.tvplayer.EXTSRC_PLAY` + 端口号（HDMI1/2/3=23/24/25，AV=2；`dumpsys tv_input` 核实，幽灵端口用 `-` 屏蔽）。
- `app_banners`：无横幅应用的磁贴美化，`包名=banner_xxx`（drawable 放 `res/drawable-nodpi/`，`res/raw/keep.xml` 已有 `tools:keep="@drawable/banner_*"` 防 R8 严格模式误删）。PatchWall 风格做法：从 APK（`pm path` → `adb pull` → `aapt2 dump badging` 找 icon）提取官方图标，取图标底色平铺磁贴、图形去底放大居中。
- `prefer_vendor_settings`（见本仓库 fork 的 `SystemSettings.java`）：让“设置”按钮单击直达小米完整设置（`com.xiaomi.mitv.settings`）而非 AOSP 设置。
- 壁纸与 `config.json`：推 `config.json` + `wallpapers/` 到 `/sdcard/Android/data/<启动器包名>/files/`，重启启动器生效；`ambient_glow:false` 可关掉聚焦染色，`wallpaper_true_color:true` 可消除暗色渐变色带。Windows PowerShell 下请用 `adb push` 或 `tools/b64push.py` 推 JSON，不要在命令行字符串里直接 `printf`（容易吞掉双引号）。

## 7. 还原

先恢复并验证一个可用的桌面和设置入口，再用变更记录逐项还原本次停用的包与修改的设置（例如 `tools/restore.sh` / `tools/restore.ps1`，若曾启用守卫模式则清空 `enabled_accessibility_services` 并撤销通知监听权限；若曾停用 `com.mitv.tvhome` 等系统包则 `pm enable --user 0` 恢复），最后执行 `sync`。原来就停用的包维持原状态。重启后复核结果。

HyperOS 3 与 HyperOS 4 的同机型实测参数与两次故障复盘见 [实测案例](references/xiaomi-s-pro-finch.md)。固件升级或换机型后务必重新采集状态并核对差异。
