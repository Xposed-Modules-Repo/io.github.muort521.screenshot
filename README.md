# 反禁用截屏录屏 (Screenshot)

包名：`io.github.muort521.screenshot`

强制允许截屏与录屏的 LSPosed / Vector 模块：从 system_server 层面把窗口判定为非安全窗口，绕过 `FLAG_SECURE`；同时处理 Android 14+ 的图层级「跳过截屏」标记与「最近任务不给缩略图」两条隐藏拦截。对 OPPO / ColorOS 的投屏链路做了兼容——开启模块后「OPPO 互联 / 手机投屏到电脑」仍然能正常出画面。

## 功能

- Hook `WindowState.isSecureLocked`，系统层面强制窗口非安全，截屏 / 录屏不再被拦；
- Hook `SurfaceControl` / `ScreenCapture` 的抓屏入口，允许抓取原本标记为安全的内容；
- 清除 `SurfaceControl.Transaction#setSkipScreenshot(true)`：解决「屏幕上看得到、截出来是一块纯灰、`isSecure` 却仍是 false」的情况；
- 强制 `Activity#setRecentsScreenshotEnabled(true)`：最近任务里恢复真实缩略图，不再是一张白卡；
- 兼容一加 / OPPO 录屏、系统截屏、小布识屏、scrcpy 等需要抓取受保护窗口的场景；
- **不破坏投屏**：`com.oplus.cast`（手机投屏）、`com.oplus.linker`（OPPO 互联 / 设备互联）、Car+ 车联、`com.heytap.opluscarlink`、`com.hpplay*` 等投屏栈创建的虚拟显示不会被强制标记为 SECURE，也不会被改写显示尺寸，避免电脑端一直卡在「加载中」没有画面。

## 支持环境

- Android 12 – 17（SDK 31 – 37），ColorOS / OxygenOS 机型（一加、OPPO、真我）已实测，HyperOS / OneUI / Flyme 等做了对应适配；
- 框架：支持 libxposed API 102 的框架（Vector，或新版 LSPosed）；
- 模块作用域：`system`（必须）+ 需要截屏 / 录屏的应用。

## 作用域怎么勾

**作用域可以勾选任何应用，勾得越全越不容易踩坑。** 模块的客户端 hook 只会注入到被勾选的进程里，没勾的 App 处理不到。

- `system`：必需，负责 system_server 侧的窗口判定与抓取参数；
- 需要截屏 / 录屏的 App：建议全勾。特别是那种「界面自己画在 SurfaceView / SurfaceControlViewHost 里」或者「用了图层跳过截屏标记」的 App——这类拦截只有它自己的进程能改掉。
- 只勾 `system` / `com.android.systemui` / `com.oplus.screenshot` 能让系统截屏本身正常，但拦不住 App 自己创建的那些受保护图层。

**遇到某个 App 截出来还是灰的，先把它加进作用域，然后强杀该 App 重新打开再试。**

## 安装

1. 安装本模块 APK；
2. 在框架中启用模块，勾选 `system`，以及所有需要截屏的应用；
3. 重启或软重启系统后生效；之后新加作用域的 App 只需强杀重开。

## 说明

- 投屏类应用同时按调用包名与虚拟显示名判定；若个别定制系统仍出现投屏无画面，可临时执行
  `setprop persist.sys.screenshot.disable_secure_display 1` 后重启 system_server，用日志 tag `DisableFlagSecure` 定位问题。
- 更换包名后与旧包 `io.github.a422015028.screenshot` 属于两个独立应用，升级前请先卸载旧包，避免重复 hook。

## 源码

https://github.com/muort521/screenshot

## 下载

见 Releases 页面。