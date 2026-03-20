# 事件

本文档介绍了使用 Adbrix SDK 记录和分析用户应用内行为事件（Event，即用户在应用中的操作，如登录、购买、浏览商品等）所需执行的操作。使用前必须先完成 [SDK 集成](https://adbrix.gitbook.io/developer-guide/platform/ios/integration)。

# 注意事项

## 自定义事件名称设置注意事项

- 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
- **仅允许使用英文小写字母、数字、**`**-**`** 和 **`**_**`。

## 事件属性设置注意事项

1. **最多只能处理100个属性**
    - 一次设置超过100个属性时将不会生效。
2. **Key 值限制**
    - 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
    - **仅允许使用英文小写字母、数字和 **`**_**`。
3. **Value 值限制**
    - 最多可输入 **1024字节**。
    - 值不能使用 `nil`。
    - 支持的类型：**Int、Double、Boolean、String**。
4. **标准事件属性类型限制**
    - 只能使用预定义的类型，不可随意更改。
5. **验证失败时不予应用**
    - 不满足条件的属性将被**自动排除**。

# 记录事件

使用 `logEvent` 方法记录用户事件。[标准事件](#标准事件及属性)提供了常量。

```swift
logEvent(_ name: String)
logEvent(name: String, properties: [String: Any])
```

各参数含义如下：

- `eventName`：事件名称
- `properties`：事件属性

## 事件记录示例

**[ Objective-C ]**

```objectivec
// 无属性的情况
[[Adbrix shared] logEvent:ABEvent.SIGN_UP];

// 有属性的情况
NSDictionary *properties = @{
    ABEventProperty.SHARING_CHANNEL: ABSharingChannel.KAKAOTALK
};
[[Adbrix shared] logEvent:ABEvent.SIGN_UP withProperties:properties];
```

**[ Swift ]**

```swift
// 无属性的情况
Adbrix.shared().logEvent(ABEvent.SIGN_UP)

// 有属性的情况
let properties: [String: Any] = [
    ABEventProperty.SHARING_CHANNEL: ABSharingChannel.KAKAOTALK
]
Adbrix.shared().logEvent(name: ABEvent.SIGN_UP, properties: properties)
```


# 标准事件及属性

标准事件、标准事件属性和商品属性如下所示。

## 标准事件

标准事件名称以预定义的静态常量形式提供。

[Table]

## 标准事件属性

标准事件的属性名以预定义的静态常量形式提供。

[Table]

## 商品属性

以下是关于在 ABEventProperty.ITEMS 中以数组形式存储的商品标准事件属性信息。ITEM_PRODUCT_ID、ITEM_PRODUCT_NAME、ITEM_PRICE、ITEM_QUANTITY、ITEM_DISCOUNT 为必填值，必须包含在内。

[Table]

## 事件属性类型注意事项

输入事件属性和商品属性时，如果传入的值类型与定义的类型不一致，该属性将不会被存储。例如，`ABEventProperty.LEVEL` 被定义为 Int 类型，如果传入 String 类型的值，该属性将被忽略。

# 标准用户分析事件使用示例

## 登录

表示用户登录服务的事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.LOGIN];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.LOGIN)
```


## 登出

表示用户从应用登出的事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.LOGOUT];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.LOGOUT)
```


# 标准通用事件使用示例

## 注册

表示用户注册会员的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.SIGN_CHANNEL: ABSignUpChannel.KAKAO
};
[[Adbrix shared] logEvent:ABEvent.SIGN_UP withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.SIGN_CHANNEL: ABSignUpChannel.KAKAO
]
Adbrix.shared().logEvent(name: ABEvent.SIGN_UP, properties: properties)
```


### 标准事件属性

[Table]

## 应用更新

应用中发生的应用更新事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.PREV_VER: @"1.0.0",
    ABEventProperty.CURR_VER: @"1.0.1"
};
[[Adbrix shared] logEvent:ABEvent.APP_UPDATE withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.PREV_VER: "1.0.0",
    ABEventProperty.CURR_VER: "1.0.1"
]
Adbrix.shared().logEvent(name: ABEvent.APP_UPDATE, properties: properties)
```


### 标准事件属性

[Table]

## 用户邀请

应用中发生的用户邀请事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.INVITE_CHANNEL: ABInviteChannel.KAKAO
};
[[Adbrix shared] logEvent:ABEvent.INVITE withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.INVITE_CHANNEL: ABInviteChannel.KAKAO
]
Adbrix.shared().logEvent(name: ABEvent.INVITE, properties: properties)
```


### 标准事件属性

[Table]

## 使用积分

应用中发生的现金等价货币使用事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.USE_CREDIT];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.USE_CREDIT)
```


## 购买

表示用户购买商品或服务的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: @"商品编号",
    ABEventProperty.ORDER_SALES: @5000.0,
    ABEventProperty.PAYMENT_METHOD: ABPaymentMethod.CREDIT_CARD,
    ABEventProperty.DELIVERY_CHARGE: @3000.0,
    ABEventProperty.DISCOUNT: @0.0
};
[[Adbrix shared] logEvent:ABEvent.PURCHASE withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: "商品编号",
    ABEventProperty.ORDER_SALES: 5000.0,
    ABEventProperty.PAYMENT_METHOD: ABPaymentMethod.CREDIT_CARD,
    ABEventProperty.DELIVERY_CHARGE: 3000.0,
    ABEventProperty.DISCOUNT: 0.0
]
Adbrix.shared().logEvent(name: ABEvent.PURCHASE, properties: properties)
```


### 标准事件属性

[Table]

# 标准电商事件使用示例

## 进入首页

表示用户进入应用首页的事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.VIEW_HOME];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.VIEW_HOME)
```


## 进入分类页

表示用户进入分类（专题活动）页面的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.CATEGORY1: @"食品"
};
[[Adbrix shared] logEvent:ABEvent.CATEGORY_VIEW withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.CATEGORY1: "食品"
]
Adbrix.shared().logEvent(name: ABEvent.CATEGORY_VIEW, properties: properties)
```


### 标准事件属性

[Table]

## 查看商品详情

表示用户查看特定商品详细信息的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items
};
[[Adbrix shared] logEvent:ABEvent.PRODUCT_VIEW withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items
]
Adbrix.shared().logEvent(name: ABEvent.PRODUCT_VIEW, properties: properties)
```


### 标准事件属性

[Table]

## 加入购物车

表示用户将商品加入购物车的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items
};
[[Adbrix shared] logEvent:ABEvent.ADD_TO_CART withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items
]
Adbrix.shared().logEvent(name: ABEvent.ADD_TO_CART, properties: properties)
```


### 标准事件属性

[Table]

## 添加收藏商品

表示用户将商品添加到收藏列表的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items
};
[[Adbrix shared] logEvent:ABEvent.ADD_TO_WISHLIST withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items
]
Adbrix.shared().logEvent(name: ABEvent.ADD_TO_WISHLIST, properties: properties)
```


### 标准事件属性

[Table]

## 确认订单

表示用户在支付前进行最终确认的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: @"订单编号",
    ABEventProperty.DELIVERY_CHARGE: @0.0,
    ABEventProperty.DISCOUNT: @0.0
};

[[Adbrix shared] logEvent:ABEvent.REVIEW_ORDER withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: "订单编号",
    ABEventProperty.DELIVERY_CHARGE: 0.0,
    ABEventProperty.DISCOUNT: 0.0
]
Adbrix.shared().logEvent(name: ABEvent.REVIEW_ORDER, properties: properties)
```


### 标准事件属性

[Table]

## 取消订单

表示用户取消已购买的订单并申请退款的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};
NSArray *items = @[item];
NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: @"订单编号",
    ABEventProperty.PENALTY_CHARGE: @0.0
};
[[Adbrix shared] logEvent:ABEvent.REFUND withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]
let items = [item]
let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.ORDER_ID: "订单编号",
    ABEventProperty.PENALTY_CHARGE: 0.0
]
Adbrix.shared().logEvent(name: ABEvent.REFUND, properties: properties)
```


### 标准事件属性

[Table]

## 搜索商品

表示用户搜索商品并查看结果的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @(5000.0),
    ABEventProperty.ITEM_DISCOUNT: @(500.0),
    ABEventProperty.ITEM_QUANTITY: @(5)
};

NSArray *items = @[item];

NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.KEYWORD: @"零食"
};

[[Adbrix shared] logEvent:ABEvent.SEARCH withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]

let items = [item]

let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.KEYWORD: "零食"
]

Adbrix.shared().logEvent(name: ABEvent.SEARCH, properties: properties)
```


### 标准事件属性

[Table]

## 分享商品

表示用户分享商品的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @(5000.0),
    ABEventProperty.ITEM_DISCOUNT: @(500.0),
    ABEventProperty.ITEM_QUANTITY: @(5)
};

NSArray *items = @[item];

NSDictionary *properties = @{
    ABEventProperty.ITEMS: items,
    ABEventProperty.SHARING_CHANNEL: ABSharingChannel.FACEBOOK
};

[[Adbrix shared] logEvent:ABEvent.SHARE withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]

let items = [item]

let properties: [String: Any] = [
    ABEventProperty.ITEMS: items,
    ABEventProperty.SHARING_CHANNEL: ABSharingChannel.FACEBOOK
]

Adbrix.shared().logEvent(name: ABEvent.SHARE, properties: properties)
```


[Table]

## 查看商品列表

表示用户查看商品列表的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};

NSArray *items = @[item];

NSDictionary *properties = @{
    ABEventProperty.ITEMS: items
};

[[Adbrix shared] logEvent:ABEvent.LIST_VIEW withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]

let items = [item]

let properties: [String: Any] = [
    ABEventProperty.ITEMS: items
]

Adbrix.shared().logEvent(name: ABEvent.LIST_VIEW, properties: properties)
```


### 标准事件属性

[Table]

## 查看购物车

表示用户查看购物车的事件。

**[ Objective-C ]**

```objectivec
NSDictionary *item = @{
    ABEventProperty.ITEM_PRODUCT_ID: @"商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: @"商品名称",
    ABEventProperty.ITEM_CATEGORY1: @"食品",
    ABEventProperty.ITEM_CATEGORY2: @"零食",
    ABEventProperty.ITEM_PRICE: @1500.0,
    ABEventProperty.ITEM_DISCOUNT: @500.0,
    ABEventProperty.ITEM_QUANTITY: @5
};

NSArray *items = @[item];

NSDictionary *properties = @{
    ABEventProperty.ITEMS: items
};

[[Adbrix shared] logEvent:ABEvent.CART_VIEW withProperties:properties];
```

**[ Swift ]**

```swift
let item: [String: Any] = [
    ABEventProperty.ITEM_PRODUCT_ID: "商品编号",
    ABEventProperty.ITEM_PRODUCT_NAME: "商品名称",
    ABEventProperty.ITEM_CATEGORY1: "食品",
    ABEventProperty.ITEM_CATEGORY2: "零食",
    ABEventProperty.ITEM_PRICE: 1500.0,
    ABEventProperty.ITEM_DISCOUNT: 500.0,
    ABEventProperty.ITEM_QUANTITY: 5
]

let items = [item]

let properties: [String: Any] = [
    ABEventProperty.ITEMS: items
]

Adbrix.shared().logEvent(name: ABEvent.CART_VIEW, properties: properties)
```


### 标准事件属性

[Table]

## 输入支付信息

表示用户输入支付信息的事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.PAYMENT_INFO_ADDED];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.PAYMENT_INFO_ADDED)
```


# 标准游戏事件使用示例

## 完成新手教程

应用中发生的新手教程完成事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.IS_SKIP: @(NO)
};

[[Adbrix shared] logEvent:ABEvent.TUTORIAL_COMPLETED withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.IS_SKIP: false
]

Adbrix.shared().logEvent(name: ABEvent.TUTORIAL_COMPLETED, properties: properties)
```


### 标准事件属性

[Table]

## 创建角色

应用中发生的角色创建事件。

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:ABEvent.CHARACTER_CREATED];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent(ABEvent.CHARACTER_CREATED)
```


## 通关关卡

应用中发生的关卡通关事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.STAGE: @"STAGE_NAME"
};

[[Adbrix shared] logEvent:ABEvent.STAGE_CLEARED withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.STAGE: "STAGE_NAME"
]

Adbrix.shared().logEvent(name: ABEvent.STAGE_CLEARED, properties: properties)
```


### 标准事件属性

[Table]

## 达到等级

应用中发生的等级达成事件。

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    ABEventProperty.LEVEL: @(50)
};

[[Adbrix shared] logEvent:ABEvent.LEVEL_ACHIEVED withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    ABEventProperty.LEVEL: 50
]

Adbrix.shared().logEvent(name: ABEvent.LEVEL_ACHIEVED, properties: properties)
```


### 标准事件属性

[Table]

# 自定义事件

自定义事件允许您自行定义事件名称和属性，用于记录业务特有的用户行为。标准事件也可以在 DFINERY 控制台中添加自定义属性来使用。

**无属性的情况**

**[ Objective-C ]**

```objectivec
[[Adbrix shared] logEvent:@"CUSTOM_EVENT_NAME"];
```

**[ Swift ]**

```swift
Adbrix.shared().logEvent("CUSTOM_EVENT_NAME")
```


**有属性的情况**

**[ Objective-C ]**

```objectivec
NSDictionary *properties = @{
    @"CUSTOM_PROPERTY_KEY": @"CUSTOM_PROPERTY_VALUE"
};

[[Adbrix shared] logEvent:@"CUSTOM_EVENT_NAME" withProperties:properties];
```

**[ Swift ]**

```swift
let properties: [String: Any] = [
    "CUSTOM_PROPERTY_KEY": "CUSTOM_PROPERTY_VALUE"
]

Adbrix.shared().logEvent(name: "CUSTOM_EVENT_NAME", properties: properties)
```
