# 实测案例：小米电视 S Pro 65 Mini LED 2025（HyperOS 3 → HyperOS 4 全记录）

机型：L65MB-SP，实际型号 **MiTV-MFFU0**（代号 `finch`，MediaTek MT9655 / `mt5877` 平台，4 GB RAM）
当前固件：**`OS4.0.18.0.UFFMATV`**（HyperOS 4，构建日期 2026-10-29，Android 14 / SDK 34，中国版，`arm64-v8a` + `armeabi-v7a`）
历史固件：`OS3.0.115.0.UFFMATV`（HyperOS 3，与上游 `examples/xiaomi-mitv-mffu0/` 的 S Pro 100 同代号同固件）

## 演进时间线与两次卡蓝屏复盘

- **2026-10-26/27**：首次在 HyperOS 3（`OS3.0.115.0.UFFMATV`）完成 CleanYourTV v3.0 定制部署（底栏、HDMI 输入源映射、PatchWall 风格横幅、`prefer_vendor_settings` 直达小米设置），可用内存由 1.57 GB 提升至 2.15 GB。
- **2026-11-12**：fork 定制 rebase 到上游 v3.4.0（`versionCode 13`）。
- **2026-12-05（第一次卡蓝屏）**：HyperOS 3 精简状态下保留 `com.xiaomi.mitv.upgrade`，电视触发 HyperOS 4 静默 OTA 后**卡在蓝色星空开机画面**（Wi-Fi 与 ADB 均未启动），与上游 `cleanyourtv#4619` 一致。通过 **Mi-Recovery**（清空所有数据）救回至 `OS4.0.18.0.UFFMATV`。
- **2026-12-06**：在 `OS4.0.18.0.UFFMATV` 上重新部署 CleanYourTV v3.4 并停用 11 个系统包（含 `com.mitv.tvhome` 与 `com.xiaomi.mitv.upgrade`）。当次会话内测试主页键、音量键、崩溃日志均正常。
- **2026-12-11（第二次卡蓝屏 — 关键破案）**：离线关机后按机身实体电源键冷开机，**再次卡死在蓝色星空开机画面**（Wi-Fi/ADB 均未启动）。走 Mi-Recovery（第 4 项「清空所有数据」→ 第 1 项「重新启动」）救回后立即通过 ADB 检查 `getprop ro.build.display.id`，**版本号依然是 `OS4.0.18.0.UFFMATV`（2026-10-29 构建，未发生 OTA）**！
  - **关键结论**：在 `OS4.0.18.0.UFFMATV` 上，即使没有发生系统升级、且当次在线验证一切正常，**停用原厂桌面 `com.mitv.tvhome`（或之前批量停用的系统包）在后续冷重启时仍存在卡死开机动画的风险**。
- **2026-12-12（现行稳定方案）**：fork 定制 rebase 到上游最新 `main`（**CleanYourTV v3.7+**，`versionCode 16`）并编译装机；改用 **零禁用守卫模式（`stock_home_redirect` + `HomeKeyService` + `GuardRevival` + `guard_off_in_standby=true`）**，**0 个系统包被停用**（原厂桌面 `com.mitv.tvhome` 保持启用），实测主页键自动跳转 CleanYourTV v3.7、音量键无崩溃、遥控器短按关机恢复正常。

## HyperOS 4（`OS4.0.18.0.UFFMATV`）现行零禁用配置

- **系统包停用数**：**0 个**（`pm list packages -d` 为空，杜绝冷开机卡蓝屏与 OTA 冲突）。
- **守卫模式配置**（`config.json`）：
  ```json
  {"wallpaper": true, "wallpaper_rotation_minutes": 60, "wallpaper_true_color": true, "ambient_glow": false, "stock_home_redirect": "com.mitv.tvhome", "restore_key_services": true, "dock_apps": ["com.huawei.himovceie", "com.xiaodianshi.tv.yst", "com.netease.cloudmusic.tv", "com.starcor.mango"]}
  ```
- **守卫模式授权命令**：
  ```sh
  adb shell pm grant com.thunderstone.idun.dev android.permission.WRITE_SECURE_SETTINGS
  adb shell pm grant com.thunderstone.idun.dev android.permission.ACCESS_FINE_LOCATION
  adb shell cmd notification allow_listener com.thunderstone.idun.dev/com.gathin.tvhome.GuardRevival
  adb shell settings put secure enabled_accessibility_services com.thunderstone.idun.dev/com.gathin.tvhome.HomeKeyService
  adb shell settings put secure accessibility_enabled 1
  adb shell am start -W -n com.thunderstone.idun.dev/com.gathin.tvhome.MainActivity
  adb shell am broadcast -a com.gathin.tvhome.GUARD -n com.thunderstone.idun.dev/com.gathin.tvhome.GuardConfig -f 0x01000000 --ez guard_off_in_standby true
  ```
- **防息屏杀后台与去广告设置**（纯 settings 配置，不禁用系统包）：
  ```sh
  settings put global disable_back_home_whitelist disable
  settings put secure screensaver_enabled 0
  settings put system boot_ad 0
  ```

## 历史精简清单与红线参考（HyperOS 3 实测 / HyperOS 4 慎用）

- HyperOS 3 曾停用过遥测/广告/屏保等包，但在 HyperOS 4（`OS4.0.18.0.UFFMATV`）上批量停用（含 `com.mitv.tvhome`、`com.xiaomi.mitv.upgrade`、`com.xiaomi.mitv.hyper.screensaver`、`com.miui.tv.analytics`、`com.miui.misightservice`、`com.xiaomi.tvqs`、`com.mitv.cloudcontrol`、`com.xm.webcontent`、`com.xiaomi.mitv.shop`、`com.xiaomi.aitranslate`、`com.xiaomi.mitv.health`）后实测触发冷开机卡蓝屏。若后续仅需针对待机广告停用单个 `com.xiaomi.mitv.hyper.screensaver`，务必单包验证并当场冷重启确认。
- **绝对红线（禁止停用）**：
  - `com.xiaomi.mitv.tvmanager`（电视管家：小爱“打开应用”依赖其 `com.xiaomi.aicr.action.provider`，停用后语音会假应答）
  - `mitv.service`（小米设置强依赖，停用后设置卡死崩溃）
  - `com.xiaomi.mitv.settings`（唯一完整设置 UI）、`com.xiaomi.mitv.tvplayer`（HDMI/AV 信号源）、`com.xiaomi.mitv.smartpanel`（菜单键快捷面板）
  - `com.sohu.inputmethod.sogou.tv`（唯一输入法）、`com.mi.bluetooth`、`com.mitv.overseaservice`、`com.mitv.codec.update`、`com.xiaomi.mitv.mediaexplorer`
  - `com.android.sdksandbox` 及全部 `com.android.*` / `com.google.android.*` / `com.mediatek.*` 核心包

## 屏保与 HDMI / 信号源实测

- **屏保真相**：该系列固件不执行标准 DreamService 管道（`am startservice -a android.service.dreams.DreamService` 报缺 `BIND_DREAM_SERVICE`）；设置 `screensaver_enabled=0` 可关闭系统屏保触发，HyperOS 待机轮播广告本体为普通 Activity `com.xiaomi.mitv.hyper.screensaver`。
- **HDMI / 信号源**：`dumpsys tv_input` 实测 HDMI1=HW5、HDMI2=HW6、HDMI3=HW7、HW8 为幽灵端口、AV=HW2、DTMB=HW0、ATV=HW1。`config.xml` 配置：
  ```xml
  <string name="input_action">com.xiaomi.mitv.tvplayer.EXTSRC_PLAY</string>
  <string-array name="input_sources"><item>HW5=23</item><item>HW6=24</item><item>HW7=25</item><item>HW8=-</item><item>HW2=2</item></string-array>
  ```

## 底栏、横幅与定制项

- **底栏 `dock_apps`**：影视仓（改包名版 `com.huawei.himovceie`，国行 `pi_config` 会拦截 `com.github.tvbox.osc` / `com.github.catvod` 等原始包名）、云视听小电视 `com.xiaodianshi.tv.yst`、网易云音乐 `com.netease.cloudmusic.tv`、芒果 TV `com.starcor.mango`（兼容旧重打包版 `com.hunantv.license`）。改名应用用 `cmd package query-activities -c android.intent.category.LEANBACK_LAUNCHER` 反查真实包名。
- **自定义横幅（`app_banners`，PatchWall 风格）**：`banner_netease_music`、`banner_qqmusic`、`banner_changba`、`banner_quark`。
- **设置直达**：`SystemSettings.java` 增加 `prefer_vendor_settings` 开关（`config.xml` 设为 `true`），单击“设置”直达 `com.xiaomi.mitv.settings/.entry.MainActivity`。
- **壁纸**：放 `/sdcard/Android/data/com.thunderstone.idun.dev/files/wallpapers/`；Windows PowerShell 下推荐用 `adb push` 或 `tools/b64push.py` 推 `config.json`，避免命令行吞掉双引号。

## 网络 / 连接 / 构建避坑

- **AP 客户端隔离**：光猫 Wi-Fi 常开 AP 隔离，电脑若切回光猫 SSID 会“ARP 可见但 ping 和 5555 全超时”；确认电脑与电视同连子路由器 Wi-Fi。
- **重启关 ADB**：固件每次重启自动关闭 5555 端口；`ro.adb.secure=0` 时局域网任意设备可免授权连接（恢复出厂首次连接可能弹一次授权框），用完请关闭 ADB。
- **单 ADB 客户端**：小米 `adbd` 同时只服务一个客户端，在 `adb.exe` 和 `tools/tv.py` 之间切换前先执行 `adb kill-server`。
- **路径与构建**：Git Bash 下 `/sdcard` 路径加 `MSYS_NO_PATHCONV=1`；PowerShell 下传 Gradle `-P` 参数需加单引号（如 `'-PlauncherApplicationId=com.thunderstone.idun.dev'`）；push 结束后用 `git ls-remote` 校验双远端哈希一致。
