# 集成指南

本文档介绍如何将 Adbrix Android SDK 集成到 Android 应用中。安装 Adbrix SDK 后，即可使用事件（用户行为）分析和归因分析功能。

如需了解更多信息，请参阅 [资源与示例](https://adbrix.gitbook.io/developer-guide/common/resource-and-sample)。

# 开始之前

## 创建应用

请在 [Adbrix 控制台](https://console.adbrix.ai/) 的 `应用设置（앱설정）/ 应用信息（앱정보）` 页面中创建应用，获取 SDK 初始化所需的 **Application Key** 和 **Secret Key**。

![appinfo](https://3478783164-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FnJIV3KSW5duLCA7m693B%2Fuploads%2Fgit-blob-6228fd98bac706c18facda8b3b9116f69ff3f57d%2Fappinfo.png?alt=media)

## 支持信息

- 最低支持 SDK：Android 4.4+ / API 19+
- 编译 SDK：35

# SDK 安装

## 添加依赖

要在应用中添加 Adbrix SDK 依赖，请完成以下步骤。

### 1. 在 repositories 中添加 `mavenCentral` 以获取 Maven 依赖。

**[ build.gradle (Gradle 3.5 之前) ]**

```groovy
allprojects {
    repositories {
        mavenCentral()
    }
}
```

**[ settings.gradle (Gradle 3.5 之后) ]**

```groovy
pluginManagement {
    repositories {
        mavenCentral()
    }
}
dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}
```


### 2. 打开应用模块目录中的 `build.gradle` 文件。

### 3. 在 dependencies 中添加 [最新版本的 Adbrix SDK](https://github.com/IGAWorksDev/adbrix-android-sdk/releases) 及所需组件的 SDK 依赖。

**[ build.gradle ]**

```groovy
 dependencies {
  //Get the latest version from https://mvnrepository.com/artifact/com.igaworks.adbrix/android-sdk
  implementation 'com.igaworks.adbrix:android-sdk:HERE_LATEST_VERSION'
  implementation 'com.android.installreferrer:installreferrer:2.2'
  implementation 'com.google.android.gms:play-services-ads-identifier:18.0.1'
}
```

**[ build.gradle.kts ]**

```groovy
 dependencies {
  //Get the latest version from https://mvnrepository.com/artifact/com.igaworks.adbrix/android-sdk
  implementation("com.igaworks.adbrix:android-sdk:HERE_LATEST_VERSION")
  implementation("com.android.installreferrer:installreferrer:2.2")
  implementation("com.google.android.gms:play-services-ads-identifier:18.0.1")
}
```


# SDK 初始化

## 执行初始化

要在应用中初始化 Adbrix SDK，请完成以下步骤。

### 1. 创建一个继承 Application 的类。如果已有继承 Application 的类，请直接使用。

**[ Java ]**

```java
public class BaseApplication extends Application
```

**[ Kotlin ]**

```kotlin
class BaseApplication: Application()
```


### 2. 在继承 Application 的类中重写 [onCreate()](https://developer.android.com/reference/android/app/Application#onCreate()) 方法。

**[ Java ]**

```java
@Override
public void onCreate() {
    super.onCreate();
}
```

**[ Kotlin ]**

```kotlin
override fun onCreate() {
    super.onCreate()
}
```


### 3. 在 onCreate() 方法中编写以下代码。

> ℹ️ **INFO**
> Application KEY 和 SECRET KEY 可在 [Adbrix Console](https://console.adbrix.ai/) 的 `应用设置（앱설정）> 应用信息（앱정보）` 中查看。

**[ Java ]**

```java
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}");
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}")
```


以下代码片段展示了初始化完成后的示例。

**[ Java ]**

```java
public class BaseApplication extends Application{
    @Override
    public void onCreate() {
        super.onCreate();
        Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}");
    }
}
```

**[ Kotlin ]**

```kotlin
class BaseApplication: Application(){
    override fun onCreate() {
        super.onCreate()
        Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}")
    }
}
```


### 4. 在 AndroidManifest.xml 中注册已创建的 Application。

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:name=".BaseApplication">
    </application>
</manifest>
```

### 5. 在 AndroidManifest.xml 中添加所需权限。

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 6. Proguard 配置

如果使用 Proguard 进行应用优化，需要添加规则以防止 Proguard 删除相关类。

```
-keep class com.igaworks.adbrix.** { *; }
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {
   com.google.android.gms.ads.identifier.AdvertisingIdClient$Info getAdvertisingIdInfo(android.content.Context);
}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {
   java.lang.String getId();
   boolean isLimitAdTrackingEnabled();
}
-keep public class com.android.installreferrer.** { *; }
```

### 7. 完成。

## 设置 Google 广告 ID

要收集 Google 广告 ID，需要在 init 时通过 `setCollectGoogleAdvertisingId(boolean isCollect)` Config 设置是否收集。如果不需要收集 Google 广告 ID，可通过 [更改 Google 广告 ID 收集设置](#) 进行关闭。

### 1. 在 AndroidManifest.xml 中添加所需权限。

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```

### 2. 通过 AdbrixConfig 的 `setCollectGoogleAdvertisingId(boolean isCollect)` 方法更改广告 ID 的收集设置。

**[ Java ]**

```java
AdbrixConfig config = new AdbrixConfig.Builder()
    .setCollectGoogleAdvertisingId(true)
    .build();
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config);
```

**[ Kotlin ]**

```kotlin
val config = AdbrixConfig.Builder()
    .setCollectGoogleAdvertisingId(true)
    .build()
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config)
```


### 5. 完成。

# 深度链接打开分析

当用户点击包含深度链接信息的归因链接（Tracking Link）时，将启动深度链接中设置的 [Activity](https://developer.android.com/reference/android/app/Activity)。如果没有深度链接信息，则会启动具有 `android.intent.action.MAIN` Action 的 Activity。

> ℹ️ **INFO**
> 有关在 Activity 中集成深度链接的方法，请参阅 Android 提供的 [创建应用内容的深度链接](https://developer.android.com/training/app-links/deep-linking?hl=zh-cn) 文档。

## 集成深度链接

### 在 Activity 中应用 Intent

为了分析深度链接打开行为，请在由深度链接启动的 Activity 中添加 `setIntent()`。

> ⚠️ **WARNING**
> 当 Activity 已在运行时（launchMode 为 singleTop/singleTask 的情况），要接收新的深度链接，必须在 onNewIntent 中更新 Intent。

**[ Java ]**

```java
@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
    // 必须替换为新接收到的 Intent，SDK 才能正常提取数据。
    setIntent(intent);
}
```

**[ Kotlin ]**

```kotlin
override fun onNewIntent(intent: Intent?) {
    super.onNewIntent(intent)
    // 必须替换为新接收到的 Intent，SDK 才能正常提取数据。
    setIntent(intent)
}
```


### AndroidManifest 配置

开发者需要确定应用中使用的 **Scheme** 和 **Host**，并在 `AndroidManifest.xml` 中注册。

在由深度链接启动的 Activity 中添加以下 `<intent-filter/>`。

**android:scheme**

> 必须与控制台中 `归因分析（성과측정）> 归因设置（효과측정설정）> 广告落地页设置（광고랜딩설정）` 中设置的 **深度链接 Scheme** 一致。

这是用于识别应用的唯一地址，通常使用服务名称。

- 示例：`adbrix`

**android:host**

> 必须与控制台中 `归因分析（성과측정）> 归因链接（트래킹링크）> 深度链接 Path 方式` 创建归因链接时在 **深度链接 Path** 字段中输入的值一致。

这是用于区分应用内特定页面的值。

**AndroidManifest.xml 配置示例**

在此情况下，深度链接地址为 `adbrix://main`

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />

    <data
        android:scheme="adbrix"
        android:host="main" />
</intent-filter>
```

## 集成 App Links（可选）

应用 Android App Links 后，点击深度链接时无需显示"选择打开方式"对话框，应用将直接启动。为此，需要在归因服务器与应用之间完成所有权验证（Verification）流程。

**自定义域名设置**

在 `归因分析（성과측정）> 归因设置（효과측정설정）> 域名设置（도메인설정）` 中，使用自定义（品牌、ABX）域名设置为主域名。

> ⚠️ **WARNING**
> 归因链接原始域名无法用作 App Links。如果没有自定义域名，请创建新域名。

### 注册 SHA256 Cert Fingerprints

在 `归因分析（성과측정）> 归因设置（효과측정설정）> 广告落地页设置（광고랜딩설정）` 中注册 SHA256 Cert Fingerprints。

**SHA256 指纹提取方法**

为了 App Links 的安全验证，需要提供用于签名应用的证书的唯一指纹（SHA256）。请根据实际情况选择合适的方法进行提取。

**方法 1：在 Google Play Console 中查看（最推荐）** 如果应用已在 Google Play 商店上架并使用 "Google Play 应用签名"，此值即为实际发布版本的最终指纹。

1. 登录 [Google Play Console](https://play.google.com/console/)。
2. 选择要发布的应用，然后进入 **设置 > 应用签名** 菜单。
3. 复制 **应用签名证书** 项中的 **SHA-256 证书指纹**。

**方法 2：使用 Android Studio 的 Gradle Task** 在开发环境中需要快速确认时非常实用。

1. 点击 Android Studio 右上角的 **Gradle** 选项卡。
2. 找到并双击 `[项目名] > Tasks > android > signingReport`。
3. 在底部 **Run** 窗口的输出结果中，查看当前使用的构建变体（Variant）的 **SHA256** 值。

**方法 3：在终端中使用 keytool 命令** 从本地存储的密钥库（`.jks` 或 `.keystore`）文件中直接提取。

1. 打开终端（或 CMD）并输入以下命令。

```bash
keytool -list -v -keystore [键库文件路径] -alias [别名]

```

1. 输入密钥库密码后，复制输出信息中 `SHA256:` 后面的字符串。

> ⚠️ **WARNING**
> - **区分 Debug 和 Release：** 开发时使用的 `debug.keystore` 与市场发布用的 Release 密钥指纹不同。实际广告上线时，必须注册 **发布版（Release）** 指纹。
> - **格式确认：** 指纹由 `AA:BB:CC...` 形式的十六进制对组成。在控制台注册时，请根据指南确认大小写和冒号（`:`）的包含与否。

### AndroidManifest 配置

在由 App Links 启动的 Activity 中添加 `<intent-filter/>`。

- `android:scheme`：为使用 App Links，需设置为 **https**。
- `android:autoVerify`：在应用安装时，为使 Google 系统能够验证服务器上的 `assetlinks.json`，必须设置为 **true**。
- `android:host`：输入已获取的归因链接的域名（Host）。
- `android:pathPrefix`：仅需精确输入从域名之后到包含 Application Key 的路径。不要包含之后的归因链接 ID 或参数。

**归因链接示例**

```http
https://click2.igaworks.com/api/v1/click/mHZYsiYiSUmjIWN1Llt46A/HLJENPSt0kSSdXpj78RErg?abx_tracker_id=HLJENPSt0kSSdXpj78RErg
```

- Host：`click2.igaworks.com`
- Application Key：`mHZYsiYiSUmjIWN1Llt46A`
- 所需 pathPrefix：`/api/v1/click/mHZYsiYiSUmjIWN1Llt46A`

**AndroidManifest.xml 配置示例**

```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.BROWSABLE" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:scheme="https"
        android:host="click2.igaworks.com"
        android:pathPrefix="/api/v1/click/mHZYsiYiSUmjIWN1Llt46A" />
</intent-filter>
```

## 创建归因链接

根据已设置的 Scheme 和 Host 信息，在 `归因分析（성과측정）> 归因链接（트래킹링크）> 创建归因链接` 中创建归因链接。

> ℹ️ **INFO**
> 有关归因链接的创建方法，请参阅用户指南中的 [归因链接](https://adbrix.gitbook.io/user-guide/undefined-2/publish-your-docs) 文档。

[Table]

> ✅ **SUCCESS**
> **集成验证流程**
>
> 1. 开发者在应用中注册 `adbrix://main` 并发布。
> 2. 营销人员在控制台中将 Path 指定为 `main`，创建归因链接。
> 3. 点击该归因链接后，将启动应用中具有 `main` Host 的 Activity。

## 处理延迟深度链接（可选）

SDK 会在未安装应用的用户点击归因链接并安装应用后，自动执行深度链接。如需手动处理延迟深度链接，可调用以下方法阻止自动执行深度链接。

```java
blockDeferredDeepLinkLaunch(AdbrixDeferredDeepLinkListener listener): void
```

> ⚠️ **WARNING**
> 调用该方法后，SDK 将不会通过延迟深度链接的路径启动 Activity，如有需要请自行处理页面跳转。

**[ Java ]**

```java
Adbrix.getInstance().blockDeferredDeepLinkLaunch(new AdbrixDeferredDeepLinkListener() {
    @Override
    public void onDeferredDeepLinkReceived(Context context, AdbrixDeepLink adbrixDeepLink){
        String deepLink = adbrixDeepLink.getDeepLink();
    }
});
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().blockDeferredDeepLinkLaunch { context, adbrixDeepLink ->
    val deepLink: String = adbrixDeepLink.deepLink
}
```


### AdbrixDeepLink

**result: ABDeepLinkResult**

延迟深度链接的处理结果。可通过 ABDeepLinkResult 类了解该结果值的含义。

```java
adbrixDeepLink.getResult()
```

- 结果值含义
    - 0：`PROCESSED`
    - 1：`ORGANIC`
    - 2：`TRACKING_LINK_SETTINGS_INCORRECTLY`
    - 3：`ORGANIC_NCPI_IN_PROCESS`
    - -1：`NO_CONVERSION`

**deepLink : String**

延迟深度链接的值。

```java
adbrixDeepLink.getDeepLink()
```

# SDK 配置

SDK 初始化时可以设置日志启用等选项。

## 启用日志

日志启用可通过用于配置 Adbrix 设置的 AdbrixConfig 进行设置。AdbrixConfig 可在调用 `init()` 方法时作为参数传入。

```java
setLogEnable(boolean enable)
```

- 第一个参数 `enable` 用于设置是否显示日志。默认值为 `false`。

> ✅ **SUCCESS**
> 可以传入 `BuildConfig.DEBUG` 值，使日志仅在调试模式下输出，发布时不输出。

**[ Java ]**

```java
AdbrixConfig config = new AdbrixConfig.Builder()
    .setLogEnable(true)
    .build();
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config);
```

**[ Kotlin ]**

```kotlin
val config = AdbrixConfig.Builder()
    .setLogEnable(true)
    .build()
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config)
```


## 更改日志级别

日志级别可通过用于配置 Adbrix 设置的 AdbrixConfig 进行设置。AdbrixConfig 可在调用 `init()` 方法时作为参数传入。

> ℹ️ **INFO**
> 日志级别值遵循 [`android.util.Log`](https://developer.android.com/reference/android/util/Log#constants_1) 的常量值定义。

```java
setLogLevel(int logLevel)
```

- 第一个参数 `logLevel` 用于设置日志显示级别。默认值为 `Log.ERROR(6)`。

**[ Java ]**

```java
AdbrixConfig config = new AdbrixConfig.Builder()
    .setLogLevel(Log.DEBUG)
    .build();
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config);
```

**[ Kotlin ]**

```kotlin
val config = AdbrixConfig.Builder()
    .setLogLevel(Log.DEBUG)
    .build()
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config)
```


## 更改 Google 广告 ID 收集设置

可通过用于配置 Adbrix 设置的 AdbrixConfig 更改 Google 广告 ID 的收集设置。AdbrixConfig 可在调用 `init()` 方法时作为参数传入。

```java
setCollectGoogleAdvertisingId(boolean isCollect)
```

- 默认值为 `false`。

**[ Java ]**

```java
AdbrixConfig config = new AdbrixConfig.Builder()
    .setCollectGoogleAdvertisingId(true)
    .build();
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config);
```

**[ Kotlin ]**

```kotlin
val config = AdbrixConfig.Builder()
    .setCollectGoogleAdvertisingId(true)
    .build()
Adbrix.getInstance().init(this, "{YOUR_APPLICATION_KEY}", "{YOUR_SECRET_KEY}", config)
```


# 完成

SDK 安装和初始化已完成。
