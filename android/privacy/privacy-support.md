# 隐私保护支持

本文档提供有关用户隐私保护的实用功能及信息。

# SDK 禁用与恢复

为遵守数据隐私保护法规，可以使用以下方法完全停止或恢复 SDK 的数据采集功能。

## 禁用 SDK

禁用数据收集操作。调用此 API 后，SDK 将不再记录任何事件，并删除所有用户数据。

**[ Java ]**

```java
Adbrix.getInstance().disableSDK();
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().disableSDK()
```


## 启用 SDK

恢复 SDK 操作。如果 SDK 未处于禁用状态，则不执行任何操作。

**[ Java ]**

```java
Adbrix.getInstance().enableSDK();
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().enableSDK()
```


# 自动收集的数据

Adbrix 会自动收集以下信息。

## 会话分析

Adbrix 使用 [Activity 生命周期回调](https://developer.android.com/reference/android/app/Application.ActivityLifecycleCallbacks) 来分析会话。

## 设备信息

Adbrix 会自动收集以下设备信息。

> 根据应用的环境及已授予的权限，部分数据可能不会被收集。
>

| 项目 | 示例 |
| --- | --- |
| 设备型号 | SM-G973N |
| 设备操作系统 | 12 |
| 设备当前连接的运营商 | SKTelecom |
| 设备设置的语言 | ko |
| 设备设置的地区 | ko_KR |
| 设备设置的时区偏移 | 540 |
| 设备是否支持电话功能 | true |
| 设备当前连接的网络类型 | wifi |
| 设备制造商 | samsung |
| 设备分辨率 | 1080x2042 |
| 设备是否为竖屏模式 | true |
| 设备电池电量 | 100 |
| 设备是否正在充电 | true |
| 设备是否开启自动时间设置 | 1 |

## 应用程序信息

Adbrix 会自动收集以下应用程序信息。

| 项目 | 示例 |
| --- | --- |
| 应用程序版本 | 1.0.30 |
| 应用程序包名 | com.igaworks.adbrixdemo |
| 应用程序 Build ID | SP1A.210812.016 |
| 应用程序安装来源 | com.android.vending |
