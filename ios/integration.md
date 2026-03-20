# 集成指南

# 开始之前

本文档介绍如何将 Adbrix iOS SDK 集成到 iOS 应用中。

如需了解更多信息，请参阅[资源与示例](https://adbrix.gitbook.io/developer-guide/common/resource-and-sample)。

### SDK 支持环境

- iOS 12.0 +
- Xcode 16.1 +

# SDK 安装

Adbrix iOS SDK 支持 CocoaPods、Swift Package Manager（SPM）和手动安装。

<details>
<summary>CocoaPods</summary>

**1. 安装 CocoaPods**

请[安装](https://guides.cocoapods.org/using/getting-started.html#installation)最新版本的 CocoaPods。

**2. 添加依赖**

在 Xcode 项目文件夹中添加 `Podfile`，然后在 Podfile 中添加 Adbrix SDK 依赖。

```
target 'YourAppTarget' do
    pod 'adbrix2.0'
end
```

**3. 安装依赖**

在终端中执行以下命令安装 SDK。

```
pod install
```

</details>

<details>
<summary>Swift Package Manager (SPM)</summary>

**1. 在 Xcode 中添加 Package 依赖**

**2. 输入 Adbrix SDK GitHub 仓库地址**

仓库地址为 https://github.com/IGAWorksDev/adbrix-ios-sdk 。

**3. 输入 Dependency Rule 并将 Adbrix 添加到 Target**

Adbrix SDK 遵循 [语义化版本 (Semantic Versioning) 2.0](https://semver.org/) 规范。

</details>

<details>
<summary>手动安装</summary>

**1. 下载 Framework**

请从[此处](https://github.com/IGAWorksDev/adbrix-ios-sdk/releases/)下载最新的 Framework。

**2. 将 Framework 添加到项目**

在 Xcode 中依次点击 Targets → General → Frameworks, Libraries, and Embedded Content → + → Add Others... → Add Files...，添加下载的 Framework。

</details>

# SDK 初始化

### 修改 AppDelegate

**[ Swift ]**

在 AppDelegate.Swift 文件中按如下方式导入 SDK。

```swift
import AdbrixSDK
```

在 AppDelegate 类中添加 SDK 初始化代码。

```swift
@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

        Adbrix.shared().sdkInit(appkey: "APP_KEY", secretKey: "SECRET_KEY")

        return true
    }
}
```

**[ Objective-C ]**

在 AppDelegate.m 文件中按如下方式导入 SDK。

```objective-c
#import <AdbrixSDK/AdbrixSDK.h>
```

在 AppDelegate 类中添加 SDK 初始化代码。

```objective-c
@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [[Adbrix shared] sdkInitWithAppkey:@"APP_KEY" secretKey:@"SECRET_KEY"];

    return YES;
}
```


# SDK 配置

## 启用日志

如需查看调试日志，请在 `ABConfig.LOG_LEVEL` 中设置 `ABLogLevel`。根据设置的日志级别，日志将显示在 debug console 中。日志的 Subsystem 为 (BundleIdentifier).adbrixLoggerV2。

| ABLogLevel | 值 | 说明 |
|---|---|---|
| `ABLogLevel.verbose` | verbose | 输出所有日志 |
| `ABLogLevel.debug` | debug | 输出调试及以上级别日志 |
| `ABLogLevel.info` | info | 输出信息及以上级别日志 |
| `ABLogLevel.warning` | warning | 输出警告及以上级别日志 |
| `ABLogLevel.suppress` | suppress | 不输出任何日志 |

示例：

**[ Swift ]**

```swift
Adbrix.shared().sdkInit(
    appkey: "APP_KEY",
    secretKey: "SECRET_KEY",
    extraConfig: [ABConfig.LOG_LEVEL: ABLogLevel.verbose]
)
```

**[ Objective-C ]**

```objective-c
[[Adbrix shared] sdkInitWithAppkey:@"APP_KEY"
                  secretKey:@"SECRET_KEY"
                  extraConfig:@{ABConfig.LOG_LEVEL: @(ABLogLevelVerbose)}];
```


# 深度链接打开分析

请根据应用的生命周期添加以下代码。

在 iOS 中，可以通过[深度链接（Custom URL Schemes）](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app)和 [Universal Links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app) 来打开应用。Adbrix SDK 会分析通过这些链接打开应用的行为。

## 集成 Universal Links（可选）

如需使用 Universal Links，请在 Xcode 中进入 `Signing & Capabilities` 选项卡，点击 `+ Capability` 添加 `Associated Domains`。

### 自定义域名设置

在 Adbrix 控制台的 `归因分析（성과측정）> 归因设置（효과측정설정）> 域名设置（도메인 설정）` 中，使用自定义（品牌、ABX）域名设置主域名。

> ℹ️ **INFO**
> 归因链接（Tracking Link）的原始域名不能用作 Universal Links。如果没有自定义域名，请创建新域名。
>

### 注册 Application Identifier

在 Adbrix 控制台的 `归因分析（성과측정）> 归因设置（효과측정설정）> 广告落地页设置（광고 랜딩페이지 설정）` 中注册 Application Identifier。

### 注册 Associated Domains

在 `Associated Domains` 中，以 `applinks:your-domain.com` 格式注册控制台中设置的主域名。

> ℹ️ **INFO**
> 品牌域名需要部署 Apple 的 [apple-app-site-association](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app) 文件。
>

### 归因链接示例

```
https://click2.igaworks.com/api/v1/click/mHZ.....
```

### 配置示例

```
applinks:click2.igaworks.com
```

## AppDelegate

**[ Swift ]**

```swift
//DeepLink
func application(_ app: UIApplication,
                 open url: URL,
                 options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {

    Adbrix.shared().deepLinkOpen(url: url)

    return true
}

// Universal Link
func application(_ application: UIApplication,
                 continue userActivity: NSUserActivity,
                 restorationHandler: @escaping ([any UIUserActivityRestoring]?) -> Void) -> Bool {

    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let universalLinkUrl = userActivity.webpageURL else {
        return false
    }

    Adbrix.shared().deepLinkOpen(url: universalLinkUrl)

    return true
}

```

**[ Objective-C ]**

```objective-c
// DeepLink
- (BOOL)application:(UIApplication *)app
            openURL:(NSURL *)url
            options:(NSDictionary<UIApplicationOpenURLOptionsKey,id> *)options {

    [[Adbrix shared] deepLinkOpenWithUrl:url];

    return YES;
}

// Universal Link
- (BOOL)application:(UIApplication *)application continueUserActivity:(NSUserActivity *)userActivity restorationHandler:(void (^)(NSArray<id<UIUserActivityRestoring>> * _Nullable))restorationHandler {

    if ([userActivity.activityType isEqualToString:NSUserActivityTypeBrowsingWeb] && userActivity.webpageURL) {
        [[Adbrix shared] deepLinkOpenWithUrl:userActivity.webpageURL];
        return YES;
    }

    return NO;
}
```


## SceneDelegate

**[ Swift ]**

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {

    // DeepLink
    if let deepLinkUrl = connectionOptions.urlContexts.first?.url {
        Adbrix.shared().deepLinkOpen(url: deepLinkUrl)
    }

    // Universal Link
    if let userActivity = connectionOptions.userActivities.first,
       userActivity.activityType == NSUserActivityTypeBrowsingWeb,
       let universalLinkUrl = userActivity.webpageURL {
        Adbrix.shared().deepLinkOpen(url: universalLinkUrl)
    }

    guard let _ = (scene as? UIWindowScene) else { return }
}

// DeepLink
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    if let deepLinkUrl = URLContexts.first?.url {
        Adbrix.shared().deepLinkOpen(url: deepLinkUrl)
    }
}

// Universal Link
func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let universalLinkUrl = userActivity.webpageURL else { return }

    Adbrix.shared().deepLinkOpen(url: universalLinkUrl)
}

```

**[ Objective-C ]**

```objective-c
- (void)scene:(UIScene *)scene willConnectToSession:(UISceneSession *)session options:(UISceneConnectionOptions *)connectionOptions {

    // DeepLink
    UIOpenURLContext *firstURLContext = connectionOptions.URLContexts.allObjects.firstObject;
    if (firstURLContext.URL) {
        [[Adbrix shared] deepLinkOpenWithUrl:firstURLContext.URL];
    }

    // Universal Link
    NSUserActivity *firstUserActivity = connectionOptions.userActivities.allObjects.firstObject;
    if ([firstUserActivity.activityType isEqualToString:NSUserActivityTypeBrowsingWeb] && firstUserActivity.webpageURL) {
        [[Adbrix shared] deepLinkOpenWithUrl:firstUserActivity.webpageURL];
    }
}

// DeepLink
- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts {
    UIOpenURLContext *firstURLContext = URLContexts.allObjects.firstObject;
    if (firstURLContext.URL) {
        [[Adbrix shared] deepLinkOpenWithUrl:firstURLContext.URL];
    }
}

// Universal Link
- (void)scene:(UIScene *)scene continueUserActivity:(NSUserActivity *)userActivity {
    if ([userActivity.activityType isEqualToString:NSUserActivityTypeBrowsingWeb] && userActivity.webpageURL) {
        [[Adbrix shared] deepLinkOpenWithUrl:userActivity.webpageURL];
    }
}

```


## SwiftUI

```swift
import SwiftUI
import AdbrixSDK

@main
struct SwiftUIApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    Adbrix.shared().deepLinkOpen(url: url)
                }
                .onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { userActivity in
                    if let universalLinkUrl = userActivity.webpageURL {
                        Adbrix.shared().deepLinkOpen(url: universalLinkUrl)
                    }
                }
        }
    }
}
```

# 处理延迟深度链接（Deferred Deep Link）

延迟深度链接用于在用户点击链接后安装应用时自动执行深度链接。如需手动处理延迟深度链接，可以调用以下方法阻止自动深度链接执行，并自行控制行为。

## 设置 Delegate

将采用 AdbrixDeferredDeepLinkDelegate 协议的类传递给 Adbrix 实例，并实现延迟深度链接回调方法。

**[ Swift ]**

```swift
class AppDelegate: UIResponder, UIApplicationDelegate, AdbrixDeferredDeepLinkDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        ...
        Adbrix.shared().setDeferredDeepLinkDelegate(self)
        return true
    }

    func didReceive(deferredDeepLink: AdbrixDeepLink) {
        if let deepLink = deferredDeepLink.deepLink,
           let url = URL(string: deepLink) {
            handleDeepLink(url)
        }
    }
}
```

**[ Objective-C ]**

```objective-c
@interface AppDelegate () <AdbrixDeferredDeepLinkDelegate>

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    ...
    [[Adbrix shared] setDeferredDeepLinkDelegate:self];
    return YES;
}

- (void)didReceiveDeferredDeepLink:(AdbrixDeepLink *)deferredDeepLink {
    if (deferredDeepLink.deepLink) {
        [self handleDeepLink:deferredDeepLink.deepLink];
    }
}

@end
```


> ⚠️ **WARNING**
> 如果未设置上述 Delegate，SDK 将使用 `UIApplication.shared.open(deepLinkUrl)` 方法自动调用从服务器接收到的延迟深度链接。
>

# App Tracking Transparency（ATT）支持

如果希望从 IDFA 可采集的时间点开始收集 SDK 事件，请在 SDK 初始化代码中添加以下配置代码。

## ATT 集成

**[ Swift ]**

```
ATTrackingManager.requestTrackingAuthorization { status in
    switch status {
    case .notDetermined:
        Adbrix.shared().attAuthorized(false)
    case .restricted:
        Adbrix.shared().attAuthorized(false)
    case .denied:
        Adbrix.shared().attAuthorized(false)
    case .authorized:
        Adbrix.shared().attAuthorized(true)
    @unknown default:
        Adbrix.shared().attAuthorized(false)
    }
}
```

**[ Objective-C ]**

```
[ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
    switch (status) {
        case ATTrackingManagerAuthorizationStatusAuthorized:
            [[Adbrix shared] attAuthorized:YES];
            break;
        case ATTrackingManagerAuthorizationStatusDenied:
            [[Adbrix shared] attAuthorized:NO];
            break;
        case ATTrackingManagerAuthorizationStatusRestricted:
            [[Adbrix shared] attAuthorized:NO];
            break;
        case ATTrackingManagerAuthorizationStatusNotDetermined:
            [[Adbrix shared] attAuthorized:NO];
            break;
        default:
            [[Adbrix shared] attAuthorized:NO];
            break;
    }
}];
```


## 初始化代码

在 SDK 初始化时，通过 `extraConfig` 参数添加 `ABConfig.TRACKING_TIMEOUT` 设置，SDK 将在指定时间（ABTimeOut）内延迟事件收集，以确保从首个事件开始即包含 IDFA 信息。

### ABTimeOut 设置

`ABTimeOut` 是用于设置等待 ATT 弹窗响应最大时间的枚举类型。SDK 将在此时间内等待用户对 ATT 弹窗的响应，然后开始事件收集。

提供以下选项：

| 选项 | 说明 |
|---|---|
| `ABTimeOut._30` | 等待最长 30 秒 |
| `ABTimeOut._60` | 等待最长 60 秒 |
| `ABTimeOut._120` | 等待最长 120 秒 |

> ℹ️ **INFO**
> 即使用户在设定时间内未响应 ATT 弹窗，在以下情况下也会立即开始事件收集：
>
> - 用户对 ATT 弹窗做出响应（允许/拒绝）
> - 应用切换到后台
> - 等待时间已过
>

通过此设置，可以从确认 IDFA 采集可用性的时间点开始收集准确的用户数据。

> ⚠️ **WARNING**
> 请务必先完成 ATT 集成代码
>

**[ Swift ]**

```swift
    Adbrix.shared().sdkInit(
        appkey: "APP_KEY",
        secretKey: "SECRET_KEY",
        extraConfig: [
            ABConfig.TRACKING_TIMEOUT: ABTimeOut._60
        ]
    )
```

**[ Objective-C ]**

```objective-c
    [[Adbrix shared] sdkInitWithAppkey:@"APP_KEY"
                             secretKey:@"SECRET_KEY"
                           extraConfig:@{
        ABConfig.TRACKING_TIMEOUT: @(ABTimeOut_60)
    }];

```


# SKAdNetwork（SKAN）配置

如果运营 SKAdNetwork 广告活动，请按如下方式配置 info.plist（Adbrix2.0 SDK v3.1.0 及以上版本）

- key 值为 `Advertising attribution report endpoint URL (NSAdvertisingAttributionReportEndpoint)`。
- value 值如下：`https://dfinery-skadnetwork.com/`

# 完成

SDK 安装和初始化已完成。
