# 事件

本文档介绍了使用 Adbrix SDK 分析用户行为所需执行的操作。使用前需先完成 [SDK 集成](https://adbrix.gitbook.io/developer-guide/platform/android/integration)。

# 注意事项

## 自定义事件名称设置注意事项

- 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
- **仅可使用英文小写字母、数字、**`**-**`** 和 **`**_**`。

## 事件属性设置注意事项

1. **最多只能处理 100 个属性**
    - 一次设置超过 100 个属性将不会生效。
2. **Key 值限制**
    - 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
    - **仅可使用英文小写字母、数字和 **`**_**`。
3. **Value 值限制**
    - 最多可输入 **1024 字节**。
    - 值不能使用 `null`。
    - 支持的类型：**Long, Double, Boolean, String**。
4. **标准事件属性类型限制**
    - 只能使用规定的类型，不可随意更改。
5. **验证失败时不生效**
    - 不满足条件的属性将被**自动排除**。

# 记录事件

使用 `logEvent` 方法记录用户事件。[标准事件](#)提供常量。

```java
void logEvent(String eventName)
void logEvent(String eventName, JSONObject properties)
```

各参数含义如下：

- `eventName`：事件名称
- `properties`：事件属性

## 记录事件示例

**[ Java ]**

```java
// 没有属性的情况
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP);

// 有属性的情况
JSONObject properties = new JSONObject();
properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.KAKAOTALK);
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties);

```

**[ Kotlin ]**

```kotlin
// 没有属性的情况
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP)

// 有属性的情况
val properties = JSONObject()
properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.KAKAOTALK)
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties)
```


# 标准事件及属性

标准事件、标准事件属性和商品属性如下所示。

## 标准事件

标准事件名称以预定义的静态常量提供，如下所示。

| 常量 | 事件名称 | 显示名称 |
| --- | --- | --- |
| `ABEvent.LOGIN` | `login` | 登录 |
| `ABEvent.LOGOUT` | `logout` | 退出登录 |
| `ABEvent.SIGN_UP` | `sign_up` | 注册 |
| `ABEvent.APP_UPDATE` | `app_update` | 应用更新 |
| `ABEvent.INVITE` | `invite` | 邀请用户 |
| `ABEvent.USE_CREDIT` | `use_credit` | 使用积分 |
| `ABEvent.PURCHASE` | `purchase` | 购买 |
| `ABEvent.VIEW_HOME` | `view_home` | 进入首页 |
| `ABEvent.CATEGORY_VIEW` | `category_view` | 进入分类 |
| `ABEvent.PRODUCT_VIEW` | `product_view` | 查看商品详情 |
| `ABEvent.ADD_TO_CART` | `add_to_cart` | 加入购物车 |
| `ABEvent.ADD_TO_WISHLIST` | `add_to_wishlist` | 添加收藏 |
| `ABEvent.REVIEW_ORDER` | `review_order` | 确认订单 |
| `ABEvent.REFUND` | `refund` | 取消订单 |
| `ABEvent.SEARCH` | `search` | 搜索商品 |
| `ABEvent.SHARE` | `share` | 分享商品 |
| `ABEvent.LIST_VIEW` | `list_view` | 查看商品列表 |
| `ABEvent.CART_VIEW` | `cart_view` | 查看购物车 |
| `ABEvent.PAYMENT_INFO_ADDED` | `payment_info_added` | 输入支付信息 |
| `ABEvent.TUTORIAL_COMPLETED` | `tutorial_completed` | 完成教程 |
| `ABEvent.CHARACTER_CREATED` | `character_created` | 创建角色 |
| `ABEvent.STAGE_CLEARED` | `stage_cleared` | 通关关卡 |
| `ABEvent.LEVEL_ACHIEVED` | `level_achieved` | 达到等级 |

## 标准事件属性

标准事件的属性名称以预定义的静态常量提供，如下所示。

| 常量 | 事件属性名称 | 类型 | 显示名称 |
| --- | --- | --- | --- |
| `ABEventProperty.SIGN_CHANNEL` | `sign_channel` | String | 注册渠道 |
| `ABEventProperty.SHARING_CHANNEL` | `sharing_channel` | String | 分享渠道 |
| `ABEventProperty.INVITE_CHANNEL` | `invite_channel` | String | 邀请渠道 |
| `ABEventProperty.PREV_VER` | `prev_ver` | String | 旧版本 |
| `ABEventProperty.CURR_VER` | `curr_ver` | String | 新版本 |
| `ABEventProperty.ITEMS` | `items` | JSONArray | 商品列表 |
| `ABEventProperty.ORDER_ID` | `order_id` | String | 订单号 |
| `ABEventProperty.ORDER_SALES` | `order_sales` | Double | 订单金额 |
| `ABEventProperty.PAYMENT_METHOD` | `payment_method` | String | 支付方式 |
| `ABEventProperty.DELIVERY_CHARGE` | `delivery_charge` | Double | 运费 |
| `ABEventProperty.DISCOUNT` | `discount` | Double | 折扣金额 |
| `ABEventProperty.PENALTY_CHARGE` | `penalty_charge` | Double | 违约金 |
| `ABEventProperty.KEYWORD` | `keyword` | String | 搜索关键词 |
| `ABEventProperty.CATEGORY1` | `category1` | String | 分类1 |
| `ABEventProperty.CATEGORY2` | `category2` | String | 分类2 |
| `ABEventProperty.CATEGORY3` | `category3` | String | 分类3 |
| `ABEventProperty.IS_SKIP` | `is_skip` | Boolean | 是否跳过 |
| `ABEventProperty.STAGE` | `stage` | String | 关卡 |
| `ABEventProperty.LEVEL` | `level` | Long | 等级 |
| `ABEventProperty.REVENUE` | `revenue` | Double | 收入 |
| `ABEventProperty.CURRENCY` | `currency` | String | 货币 |

## 商品属性

以下是在 ABEventProperty.ITEMS 中以数组形式存储的商品标准事件属性信息。

| 常量 | 事件属性名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- | --- |
| `ABEventProperty.ITEM_PRODUCT_ID` | `product_id` | String | 商品 ID | O |
| `ABEventProperty.ITEM_PRODUCT_NAME` | `product_name` | String | 商品名称 | O |
| `ABEventProperty.ITEM_PRICE` | `price` | Double | 商品价格 | O |
| `ABEventProperty.ITEM_QUANTITY` | `quantity` | Long | 商品数量 | O |
| `ABEventProperty.ITEM_DISCOUNT` | `discount` | Double | 商品折扣金额 | X |
| `ABEventProperty.ITEM_CURRENCY` | `currency` | String | 货币 | X |
| `ABEventProperty.ITEM_CATEGORY1` | `category1` | String | 商品分类1 | X |
| `ABEventProperty.ITEM_CATEGORY2` | `category2` | String | 商品分类2 | X |
| `ABEventProperty.ITEM_CATEGORY3` | `category3` | String | 商品分类3 | X |
| `ABEventProperty.ITEM_CATEGORY4` | `category4` | String | 商品分类4 | X |
| `ABEventProperty.ITEM_CATEGORY5` | `category5` | String | 商品分类5 | X |

# 标准用户分析事件使用示例

## 登录

表示用户登录服务的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.LOGIN);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.LOGIN)
```


## 退出登录

表示用户从应用退出登录的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.LOGOUT);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.LOGOUT)
```


# 标准通用事件使用示例

## 注册

表示用户注册为会员的事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.SIGN_CHANNEL, ABSignUpChannel.KAKAO);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.SIGN_CHANNEL, ABSignUpChannel.KAKAO)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.SIGN_CHANNEL` | String | 注册渠道 | X |

## 应用更新

应用中发生的应用更新事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.PREV_VER, "1.0.0");
    properties.put(ABEventProperty.CURR_VER, "1.0.1");
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.APP_UPDATE, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.PREV_VER, "1.0.0")
    properties.put(ABEventProperty.CURR_VER, "1.0.1")
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.APP_UPDATE, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.PREV_VER` | String | 旧版本 | X |
| `ABEventProperty.CURR_VER` | String | 新版本 | X |

## 邀请用户

应用中发生的邀请事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.INVITE_CHANNEL, ABInviteChannel.KAKAO);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.INVITE, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.INVITE_CHANNEL, ABInviteChannel.KAKAO)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.INVITE, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.INVITE_CHANNEL` | String | 邀请渠道 | X |

## 使用积分

应用中发生的现金货币使用事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.USE_CREDIT);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.USE_CREDIT)
```


## 购买

表示用户购买商品或服务的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.ORDER_ID, "订单编号");
    properties.put(ABEventProperty.ORDER_SALES, 5000.0);
    properties.put(ABEventProperty.PAYMENT_METHOD, ABPaymentMethod.CREDIT_CARD);
    properties.put(ABEventProperty.DELIVERY_CHARGE, 3000.0);
    properties.put(ABEventProperty.DISCOUNT, 0.0);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.PURCHASE, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.ORDER_ID, "订单编号")
    properties.put(ABEventProperty.ORDER_SALES, 5000.0);
    properties.put(ABEventProperty.PAYMENT_METHOD, ABPaymentMethod.CREDIT_CARD)
    properties.put(ABEventProperty.DELIVERY_CHARGE, 3000.0)
    properties.put(ABEventProperty.DISCOUNT, 0.0)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.PURCHASE, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.ORDER_ID` | String | 订单号 | X |
| `ABEventProperty.ORDER_SALES` | Double | 订单金额 | X |
| `ABEventProperty.PAYMENT_METHOD` | String | 支付方式 | X |
| `ABEventProperty.DELIVERY_CHARGE` | Double | 运费 | X |
| `ABEventProperty.DISCOUNT` | Double | 折扣金额 | X |

# 标准电商事件使用示例

## 进入首页

表示用户进入应用首页的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.VIEW_HOME);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.VIEW_HOME)
```


## 进入分类

表示用户进入分类（专题）页面的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.CATEGORY1, "食品");
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.CATEGORY_VIEW, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.CATEGORY1, "食品")
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.CATEGORY_VIEW, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.CATEGORY1` | String | 分类1 | X |
| `ABEventProperty.CATEGORY2` | String | 分类2 | X |
| `ABEventProperty.CATEGORY3` | String | 分类3 | X |
| `ABEventProperty.CATEGORY4` | String | 分类4 | X |
| `ABEventProperty.CATEGORY5` | String | 分类5 | X |

## 查看商品详情

表示用户查看特定商品详细信息的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.PRODUCT_VIEW, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.PRODUCT_VIEW, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |

## 加入购物车

表示用户将商品添加到购物车的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.ADD_TO_CART, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.ADD_TO_CART, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |

## 添加收藏

表示用户将商品添加到收藏列表的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.ADD_TO_WISHLIST, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.ADD_TO_WISHLIST, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |

## 确认订单

表示用户在支付前进行最终确认的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.ORDER_ID, "订单编号");
    properties.put(ABEventProperty.DELIVERY_CHARGE, 0.0);
    properties.put(ABEventProperty.DISCOUNT, 0.0);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.REVIEW_ORDER, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.ORDER_ID, "订单编号")
    properties.put(ABEventProperty.DELIVERY_CHARGE, 0.0)
    properties.put(ABEventProperty.DISCOUNT, 0.0)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.REVIEW_ORDER, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.ORDER_ID` | String | 订单号 | X |
| `ABEventProperty.DELIVERY_CHARGE` | Double | 运费 | X |
| `ABEventProperty.DISCOUNT` | Double | 折扣金额 | X |

## 取消订单

表示用户取消已购买的订单并退款的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.ORDER_ID, "订单编号");
    properties.put(ABEventProperty.PENALTY_CHARGE, 0.0);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.REFUND, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.ORDER_ID, "订单编号")
    properties.put(ABEventProperty.PENALTY_CHARGE, 0.0)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.REFUND, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.ORDER_ID` | String | 订单号 | X |
| `ABEventProperty.PENALTY_CHARGE` | Double | 违约金 | X |

## 搜索商品

表示用户搜索商品并查看结果的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.KEYWORD, "五花肉");
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.SEARCH, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.KEYWORD, "五花肉")
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.SEARCH, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.KEYWORD` | String | 搜索关键词 | X |

## 分享商品

表示用户分享商品的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
    properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.FACEBOOK);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.SHARE, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
    properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.FACEBOOK)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.SHARE, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |
| `ABEventProperty.SHARING_CHANNEL` | String | 分享渠道 | X |

## 查看商品列表

表示用户查看商品列表的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.LIST_VIEW, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.LIST_VIEW, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |

## 查看购物车

表示用户查看购物车的事件。

**[ Java ]**

```java
JSONObject item = new JSONObject();
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号");
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称");
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品");
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食");
    item.put(ABEventProperty.ITEM_PRICE, 1500.0);
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0);
    item.put(ABEventProperty.ITEM_QUANTITY, 5L);
} catch (JSONException e) {
    e.printStackTrace();
}
JSONArray items = new JSONArray();
items.put(item);
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.ITEMS, items);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.CART_VIEW, properties);
```

**[ Kotlin ]**

```kotlin
val item = JSONObject()
try {
    item.put(ABEventProperty.ITEM_PRODUCT_ID, "商品编号")
    item.put(ABEventProperty.ITEM_PRODUCT_NAME, "商品名称")
    item.put(ABEventProperty.ITEM_CATEGORY1, "食品")
    item.put(ABEventProperty.ITEM_CATEGORY2, "零食")
    item.put(ABEventProperty.ITEM_PRICE, 1500.0)
    item.put(ABEventProperty.ITEM_DISCOUNT, 500.0)
    item.put(ABEventProperty.ITEM_QUANTITY, 5L)
} catch (e: JSONException) {
    e.printStackTrace()
}
val items = JSONArray()
items.put(item)
val properties = JSONObject()
try {
    properties.put(ABEventProperty.ITEMS, items)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.CART_VIEW, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.ITEMS` | JSONArray | 商品列表 | X |

## 输入支付信息

表示用户输入支付信息的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.PAYMENT_INFO_ADDED);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.PAYMENT_INFO_ADDED)
```


# 标准游戏事件使用示例

## 完成教程

应用中发生的教程完成事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.IS_SKIP, false);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.TUTORIAL_COMPLETED, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.IS_SKIP, false)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.TUTORIAL_COMPLETED, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.IS_SKIP` | Boolean | 是否跳过 | X |

## 创建角色

应用中发生的角色创建事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.CHARACTER_CREATED);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.CHARACTER_CREATED)
```


## 通关关卡

应用中发生的关卡通关事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.STAGE, "STAGE_NAME");
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.STAGE_CLEARED, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.STAGE, "STAGE_NAME")
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.STAGE_CLEARED, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.STAGE` | String | 关卡名称 | X |

## 达到等级

应用中发生的等级达成事件。

**[ Java ]**

```java
JSONObject properties = new JSONObject();
try {
    properties.put(ABEventProperty.LEVEL, 50L);
} catch (JSONException e) {
    e.printStackTrace();
}
Adbrix.getInstance().logEvent(ABEvent.LEVEL_ACHIEVED, properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
try {
    properties.put(ABEventProperty.LEVEL, 50L)
} catch (e: JSONException) {
    e.printStackTrace()
}
Adbrix.getInstance().logEvent(ABEvent.LEVEL_ACHIEVED, properties)
```


### 标准事件属性

| 名称 | 类型 | 说明 | 必填 |
| --- | --- | --- | --- |
| `ABEventProperty.LEVEL` | Long | 等级 | X |

# 自定义事件

用户可以自行输入任意事件名称和属性来记录的事件。标准事件也可以在 DFINERY 控制台中添加自定义属性使用。

**没有属性的情况**

**[ Java ]**

```java
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", null);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", null)
```


**有属性的情况**

**[ Java ]**

```java
JSONObject properties = new JSONObject();
properties.put("CUSTOM_PROPERTY_KEY", "CUSTOM_PROPERTY_VALUE");//用户自定义属性值（可选）
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
properties.put("CUSTOM_PROPERTY_KEY", "CUSTOM_PROPERTY_VALUE")//用户自定义属性值（可选）
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", properties)
```
