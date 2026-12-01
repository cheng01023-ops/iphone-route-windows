# iPhoneRoute · Windows / OpenStreetMap 版

Windows 桌面端 Apple 设备定位模拟程序，使用 OpenStreetMap 底图。此仓库公开提供原作者交付的程序包及配套说明。

## 下载

在 [Windows 版下载页](https://github.com/cheng01023-ops/iphone-route-windows/releases/tag/windows-osm-2026.12.01) 下载 **iPhoneRoute-OpenStreetMap.zip**，完整解压后运行 `iPhoneRoute.exe`。

[使用指南](使用指南.txt) · [示例路线](示例路线.txt)

## 包含的功能

以下按原交付指南整理，本次发布未在 Windows 或真实 iPhone 上重新验证：

- OpenStreetMap 地图选点、WGS84 经纬度输入及固定定位。
- 按方向、距离、配速移动；地图自定义途经点、顺序调整。
- GPX / TXT 路线导入、平滑曲线、循环跑圈。
- 停止模拟并发送恢复真实定位指令。

EXE 包含 Python 依赖；查看底图需要联网。手机需用 USB 数据线连接、解锁、信任电脑并启用开发者模式。原指南的系统要求为 17.4 及以上；具体设备兼容性以原作者测试为准。

## 发布内容与源码状态

**当前仓库是程序发行仓库，尚未包含应用源代码。** 用户提供的 ZIP 和成品文件夹都只有 EXE、使用指南及示例路线；可供编辑和重新构建的原始项目尚未提供。

按用户要求，对外名称由 iPadRoute 改为 iPhoneRoute。本次仅修改压缩包名、EXE 文件名和说明中的名称，**没有修改 EXE 的任何字节**；程序内部界面文字沿用原版。要修改内部标题或完成源码开源，需要原作者提供打包前的项目。

本仓库不会将 Mac 版的源码许可自动套用到这个独立 Windows 程序。程序和内置依赖保留原有权利与许可；待原作者提供对应源码和许可后补充。

## 校验

Release 提供 `SHA256SUMS.txt`。EXE 改名前后的 SHA-256 均为：

```text
4d1853a69a802c34f0f8fa15bc8695e2cb9e5a7143a55f2350ea74e8c9d236df
```

```powershell
Get-FileHash .\iPhoneRoute.exe -Algorithm SHA256
```

本项目与 Apple、微信或第三方应用无隶属关系。
