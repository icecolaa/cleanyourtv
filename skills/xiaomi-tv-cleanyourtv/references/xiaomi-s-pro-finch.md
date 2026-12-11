# 实测案例：小米电视 S Pro 65 Mini LED 2025（HyperOS 3 → HyperOS 4 全记录）

机型：L65MB-SP，实际型号 **MiTV-MFFU0**（代号 `finch`，MediaTek MT9655 / `mt5877` 平台，4 GB RAM）
当前固件：**`OS4.0.18.0.UFFMATV`**（HyperOS 4，Android 14 / SDK 34，中国版，`arm64-v8a` + `armeabi-v7a`）
历史固件：`OS3.0.115.0.UFFMATV`（HyperOS 3，与上游 `examples/xiaomi-mitv-mffu0/` 的 S Pro 100 同代号同固件）

## 演进时间线

- **2026-10-26/27**：首次在 HyperOS 3（`OS3.0.115.0.UFFMATV`）完成 CleanYourTV v3.0 定制部署（底栏、HDMI 输入源映射、PatchWall 风格横幅、`prefer_vendor_settings` 直达小米设置），可用内存由 1.57 GB 提升至 2.15 GB。
- **2026-11-12**：fork 定制 rebase 到上游 v3.4.0（`versionCode 13`）。
- **2026-12-05**：精简状态下保留 `com.xiaomi.mitv.upgrade`，电视触发 HyperOS 4 静默 OTA 更新后**卡在蓝色星空开机画面**（Wi-Fi 与 ADB 均未启动），与上游 `cleanyourtv#4619`（`docs/firmware-updates.md#when-the-update-does-not-boot`）现象一致。通过 **Mi-Recovery**（断电重通电 + 蓝牙遥控器「确认 + 返回」→ 清空数据恢复出厂）救回。
- **2026-12-06**：在干净恢复出厂后的 **HyperOS 4（`OS4.0.18.0.UFFMATV`）** 上重新完整部署 CleanYourTV（包名 `com.thunderstone.idun.dev`），完成白名单、主页键、音量键、崩溃日志与防息屏杀后台全面实测。
- **2026-12-11**：fork 定制 rebase 到上游最新 `main`（**CleanYourTV v3.7+**，`versionCode 16`，含 36 种语言、542 款电视适配与冷启动存储等待修复等改进），对齐最新底栏包名并重新构建验证。

## HyperOS 4（`OS4.0.18.0.UFFMATV`）实测结论

- **桌面白名单机制未变**：`MitvConfigParser: [White]` 仍放行 `com.thunderstone.idun.dev=511` 和 `com.ts.launcher=511`（含 Home 权限位 4）。
- **停用原厂桌面无 SystemUI 崩溃**：安装 `com.thunderstone.idun.dev` 版启动器并停用 `com.mitv.tvhome` 后，实体主页键、音量加减键、重启直达桌面均正常，且 `logcat -b crash` 为空。
- **防息屏杀后台与去广告设置**：
  ```sh
  settings put global disable_back_home_whitelist disable
  settings put secure screensaver_enabled 0
  settings put system boot_ad 0
  ```
- **OTA 避坑结论**：精简状态下必须停用 `com.xiaomi.mitv.upgrade` 防止静默 OTA 卡开机；未来如需升级系统，**务必先恢复全部停用包**再放行更新。

## HyperOS 4 当前已停用的 11 个包（全部可逆）

- 原厂桌面：`com.mitv.tvhome`
- 自动系统更新：`com.xiaomi.mitv.upgrade`（防精简态静默 OTA 卡启动）
- 待机轮播广告屏保：`com.xiaomi.mitv.hyper.screensaver`（HyperOS 屏保本体为普通 Activity，禁用后待机直接息屏，不再弹广告）
- 遥测 / 诊断 / 云控：`com.miui.tv.analytics`、`com.miui.misightservice`、`com.xiaomi.tvqs`、`com.mitv.cloudcontrol`
- 推广 / 商城 / 偏好项：`com.xm.webcontent`、`com.xiaomi.mitv.shop`、`com.xiaomi.aitranslate`、`com.xiaomi.mitv.health`

> 注：HyperOS 3 时期清单里还有 `com.miui.analytics`、`com.duokan.videodaily`、`com.mitv.shoplugin`、`com.xiaomi.tv.gallery`、`com.xiaomi.gamecenter.sdk.service.mibox` 等包，跨大版本固件后部分包名有增删，执行前务必先 `pm list packages` 核对当前机内实际存在的包。每次改完包状态后执行 `sync` 落盘。

**绝对红线（禁止停用）**：
- `com.xiaomi.mitv.tvmanager`（电视管家：小爱“打开应用”依赖其 `com.xiaomi.aicr.action.provider`，停用后语音会假应答）
- `mitv.service`（小米设置强依赖，停用后设置卡死崩溃）
- `com.xiaomi.mitv.settings`（唯一完整设置 UI）
- `com.xiaomi.mitv.tvplayer`（HDMI/AV 信号源）
- `com.xiaomi.mitv.smartpanel`（菜单键快捷面板）
- `com.sohu.inputmethod.sogou.tv`（唯一输入法）
- `com.mi.bluetooth`、`com.mitv.overseaservice`（蓝牙遥控）、`com.mitv.codec.update`、`com.xiaomi.mitv.mediaexplorer`
- `com.android.sdksandbox` 及全部 `com.android.*` / `com.google.android.*` / `com.mediatek.*` 核心包

**按需保留**：小爱语音（`voicecontrol`/`wakeupservice`）、投屏（`miplay`/`smartshare`/`mi_connect`/`hyper_connect`）、米家（`com.xiaomi.smarthome.tv`）、应用商店。

## 屏保真相（实测）

该系列固件**不执行标准 DreamService 管道**：`secure screensaver_enabled/components/default_component/timeout` 全配好后空闲仍无 dream 窗口；`am startservice -a android.service.dreams.DreamService` 报需要 `BIND_DREAM_SERVICE` 权限。禁用 `com.xiaomi.mitv.hyper.screensaver` 并设 `screensaver_enabled=0` 后，待机 = 无广告直接息屏。

## HDMI / 信号源

`dumpsys tv_input` 实测：HDMI1=HW5、HDMI2=HW6、HDMI3=HW7、HW8 为幽灵端口（无物理口）、AV=HW2、DTMB=HW0、ATV=HW1。
`config.xml` 配置：

```xml
<string name="input_action">com.xiaomi.mitv.tvplayer.EXTSRC_PLAY</string>
<string-array name="input_sources"><item>HW5=23</item><item>HW6=24</item><item>HW7=25</item><item>HW8=-</item><item>HW2=2</item></string-array>
```

## 底栏、横幅与定制项

- **底栏 `dock_apps`**：影视仓（改包名版 `com.huawei.himovceie`，国行 `pi_config` 会拦截 `com.github.tvbox.osc` / `com.github.catvod` 等原始包名）、云视听小电视 `com.xiaodianshi.tv.yst`、网易云音乐 `com.netease.cloudmusic.tv`、芒果 TV `com.starcor.mango`（兼容旧重打包版 `com.hunantv.license`）。改名应用用 `cmd package query-activities -c android.intent.category.LEANBACK_LAUNCHER` 反查真实包名。
- **自定义横幅（`app_banners`，PatchWall 风格）**：`banner_netease_music`（亮红底白 logo）、`banner_qqmusic`（白底大黄音符）、`banner_changba`（珊瑚红底白“唱”）、`banner_quark`（亮蓝底白云）。图标来源：`pm path` → `adb pull base.apk` → `aapt2 dump badging` 找最大密度图标 → 解压提取。
- **设置直达**：`SystemSettings.java` 增加 `prefer_vendor_settings` 开关（`config.xml` 设为 `true`），单击“设置”直达 `com.xiaomi.mitv.settings/.entry.MainActivity`（AOSP 设置无“账号与安全”页和 ADB 开关）。
- **壁纸与 `config.json`**：壁纸放 `/sdcard/Android/data/com.thunderstone.idun.dev/files/wallpapers/`；`config.json` 示例：
  ```json
  {"wallpaper": true, "wallpaper_rotation_minutes": 60, "wallpaper_true_color": true, "ambient_glow": false, "dock_apps": ["com.huawei.himovceie", "com.xiaodianshi.tv.yst", "com.netease.cloudmusic.tv", "com.starcor.mango"]}
  ```
  Windows PowerShell 下推荐使用 `tools/b64push.py` 推送，避免命令行转义吞掉双引号。

## 网络 / 连接 / 构建避坑

- **AP 客户端隔离**：光猫 Wi-Fi 往往开启 AP 隔离，电脑若自动切回光猫 SSID 会出现“ARP 可见但 ping 和 5555 全超时”；确认电脑和电视同连子路由器 Wi-Fi。
- **重启关 ADB**：固件每次重启自动关闭 5555 端口；`ro.adb.secure=0` 意味着开着 ADB 时局域网任意设备可免授权连接，调试结束请重启或关闭 ADB。
- **单 ADB 客户端**：小米 `adbd` 同时只服务一个客户端，在 `adb.exe` 和 `tools/tv.py` 之间切换前先执行 `adb kill-server`。
- **路径与构建**：Git Bash 下 `/sdcard` 路径需加 `MSYS_NO_PATHCONV=1`；PowerShell 下传 Gradle `-P` 参数需加单引号（如 `'-PlauncherApplicationId=com.thunderstone.idun.dev'`）；Gradle 官方源偶发 SSL 断连时可换镜像。
- **上游同步**：大版本 fetch 若走 SSH 偶发卡顿，可临时切 HTTPS fetch 或先本地同步；push 结束后务必用 `git ls-remote` 校验双远端哈希一致。
