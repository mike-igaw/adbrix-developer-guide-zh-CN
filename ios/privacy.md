# 隐私保护

本文档提供有关用户隐私保护的实用功能及信息。

# SDK 禁用与恢复

为遵守数据隐私保护法规，可以使用以下方法完全停止或恢复 SDK 的数据采集功能。

## 禁用 SDK

停止数据采集。调用此 API 后，SDK 将不再记录任何事件，并删除所有用户数据。

**[ Swift ]**

```swift
AdBrix.shared.disableSDK()
```

**[ Objective-C ]**

```objectivec
[[AdBrix shared] disableSDK];
```


## 启用 SDK

恢复 SDK 操作。如果 SDK 未处于禁用状态，则不执行任何操作。

**[ Swift ]**

```swift
AdBrix.shared.enableSDK()
```

**[ Objective-C ]**

```objectivec
[[AdBrix shared] enableSDK];
```


# 自动收集的数据

Adbrix 会自动收集以下信息。

## 会话分析

Adbrix 使用 iOS 的应用生命周期 Notification（`UIApplication`）来分析会话。

## 设备信息

Adbrix 会自动收集以下设备信息。

> 根据应用的环境及已授予的权限，部分数据可能不会被收集。
>

| 项目 | 示例 |
| --- | --- |
| 设备型号 | iPhone10,6 |
| 设备操作系统 | 16.4.1 |
| 设备当前连接的运营商 | -- |
| 设备设置的语言 | KO |
| 设备设置的地区 | KR |
| 设备设置的时区偏移 | 540 |
| 设备是否为仅 WiFi | false |
| 设备当前连接的网络类型 | wifi |
| 设备分辨率 | 375x812 |
| 设备是否为竖屏模式 | true |
| 设备电池电量 | 100 |
| 设备是否正在充电 | false |

## 应用程序信息

Adbrix 会自动收集以下应用程序信息。

| 项目 | 示例 |
| --- | --- |
| 应用程序版本 | 1.0 |
| 应用程序 Bundle ID | com.igaowrks.AdbrixApp |
| 应用程序 Build ID | 20E252 |
| SDK 版本 | 3.0.0 |
| API 版本 | 6.0.0 |

## 标识符信息

以下标识符信息会被收集：

| 项目 | 说明 |
| --- | --- |
| IDFV | UUID |
| IDFA | 根据用户是否授权广告跟踪（ATT）来决定是否采集 |
| 广告跟踪限制状态（LAT） | true |
