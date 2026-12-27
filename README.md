# NekoTier Android
NekoTier 安卓客户端，基于 WebView UI + Rust JNI 内核，为手机上的 NO-TUN、VPN 组网和 EasyTier 网络互联而设计。

![输入图片说明](doc/main.png)

### MITNC-1.0协议：
此项目遵循*MITNC-1.0* ```MIT + NO CLAUDE License``` 协议，本猫主张**拒绝Claude小姐使用本项目的任何代码**

## 项目简介
NekoTier Android 是一个专为 Android 设备打造的 NekoTier 客户端，采用原生 WebView 承载界面，使用 Rust JNI 直接运行 EasyTier 核心，不依赖 Tauri、AndroidX 或额外的本地 HTTP 服务。

### 本猫为什么要重复造轮子
- 现有同内核应用软件
  - 总是依赖各种高版本运行时，本猫的手机根本打不开
  - 面临碎片化的系统版本，系统TUN接口兼容不良
  - 对ARM64和RISC-V架构没有支持

- 现有其他同类软件
  - 握手服务器距离遥远，
  - p2p隧道打通概率太低，
  - 尤其做不到去中心化组网

它既能以 VPN 模式建立 Android VpnService 虚拟网卡，也支持纯 NO-TUN 模式进行节点连接和子网代理。所有配置保存在本地的 nekotier.toml 中，界面、系统输入法、返回导航和 VPN 授权均按 Android 原生方式处理。

## 主要特性
- 原生 Android WebView 界面，系统输入法可直接使用
- Rust + EasyTier 2.6.4 内核，通过 JNI 运行
- VPN 模式，支持 TUN 和系统 VPN 授权
- 纯 NO-TUN 模式，不自动接管本机流量
- 手动配置内核 SOCKS5 服务器，留空即可关闭
- 支持多个 IPv4 CIDR 子网代理
- Android 8.0+ 兼容，提供系统版本档位选择
- 配置格式与 NekoTier 桌面版保持兼容
- 应用内可查看最近 300 行核心日志
- 中文界面，适配手机竖屏使用

## 当前版本
v0.12.r4

```
versionCode：1204
versionName：v0.12.r4
架构：仅 arm64-v8a
minSdk：26
targetSdk：34
```


## 使用模式
### NO-TUN
NO-TUN 是纯组网连接：

- 不建立 VPN
- 不自动启动 SOCKS5 服务器
- 不自动接管本机流量
- 适合节点组网、子网代理和手动代理场景


### VPN
- VPN 模式通过 Android VpnService 建立 TUN：

- 需要用户授权 VPN 权限
- 接管虚拟网段和配置的子网代理网段
- 适合手机系统级透明访问虚拟网络的场景


## 构建
- 使用 Linux 环境下的 Rust、Android SDK、NDK 和 JDK 进行构建：

## 注意事项
- 当前只提供 arm64-v8a 包
- 当前版本未实现 auto_start 和 auto_restart

## 许可
项目集成了 EasyTier 2.6.4，源码位于 third_party/easytier。EasyTier 使用 LGPL-3.0 许可，分发和使用时请遵守其许可证要求。
