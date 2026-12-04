# 反禁用截屏录屏 (Screenshot)

包名：`io.github.muort521.screenshot`

强制允许截屏与录屏的 LSPosed / Vector 模块：从 system_server 层面把窗口判定为非安全窗口，绕过 `FLAG_SECURE` 的截屏与录屏保护，同时对 OPPO / ColorOS 的投屏链路做了兼容——开启模块后「OPPO 互联 / 手机投屏到电脑」仍然能正常出画面。

## 功能

- Hook `WindowState.isSecureLocked`，系统层面强制窗口非安全，截屏 / 录屏不再被拦；
- Hook `SurfaceControl` / `ScreenCapture` 的抓屏入口，允许抓取原本标记为安全的内容；
- 兼容一加 / OPPO 录屏、系统截屏、scrcpy 等需要抓取 FLAG_SECURE 窗口的场景；
- **不破坏投屏**：`com.oplus.cast`（手机投屏）、`com.oplus.linker`（OPPO 互联 / 设备互联）、Car+ 车联、`com.heytap.opluscarlink`、`com.hpplay*` 等投屏栈创建的虚拟显示不会被强制标记为 SECURE，也不会被改写显示尺寸，避免电脑端一直卡在「加载中」没有画面。

## 支持环境

- Android 12 – 17（SDK 31 – 37），ColorOS / OxygenOS 机型（一加、OPPO、真我）已实测，HyperOS / OneUI / Flyme 等做了对应适配；
- 框架：支持 libxposed API 102 的框架（Vector，或新版 LSPosed）；
- 模块作用域：`system`（必须）；另外把需要截屏 / 录屏的应用加入作用域。

## 安装

1. 安装本模块 APK；
2. 在框架中启用模块，勾选 `system` 作用域（以及需要截屏的应用）；
3. 重启或软重启系统后生效。

## 说明

- 投屏类应用同时按调用包名与虚拟显示名判定；若个别定制系统仍出现投屏无画面，可临时执行
  `setprop persist.sys.screenshot.disable_secure_display 1` 后重启 system_server，用日志 tag `DisableFlagSecure` 定位问题。
- 更换包名后与旧包 `io.github.a422015028.screenshot` 属于两个独立应用，升级前请先卸载旧包，避免重复 hook。

## 源码

https://github.com/muort521/screenshot

## 下载

见 Releases 页面。
