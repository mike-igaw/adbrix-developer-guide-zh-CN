# 事件

事件（Event）是指用户在应用内的行为操作，如登录、购买、加入购物车等。通过 Adbrix SDK 记录事件，可在 DFINERY 控制台中分析用户行为数据。

本文档介绍如何使用 Adbrix SDK 记录和分析用户事件。开始前请先完成 [SDK 集成](https://adbrix.gitbook.io/developer-guide/platform/android/integration)。

# 注意事项

## 自定义事件名称设置注意事项

- 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
- **仅可使用英文小写字母、数字、**`**-**`** 和 **`**_**`。

## 事件属性设置注意事项

1. **单次最多支持 100 个属性**
    - 超过 100 个属性时，整个事件属性将不会生效。
2. **Key 值限制**
    - 必须为**字符串类型（String）**，最少 **2个字符**，最多 **32个字符**。
    - **仅可使用英文小写字母、数字和 **`**_**`。
3. **Value 值限制**
    - 最多可输入 **1024 字节**。
    - 不支持 `null` 值。
    - 支持的类型：**Long, Double, Boolean, String**。
4. **标准事件属性类型限制**
    - 只能使用规定的类型，不可随意更改。
5. **校验失败时不生效**
    - 不满足上述条件的属性将被**自动忽略**。

# 记录事件

调用 `logEvent` 方法记录用户事件。[标准事件](#标准事件)已提供预定义常量，可直接使用。

```java
void logEvent(String eventName)
void logEvent(String eventName, JSONObject properties)
```

参数说明：

- `eventName`：事件名称（String）
- `properties`：事件属性（JSONObject，可选）

## 记录事件示例

**[ Java ]**

```java
// 不带属性
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP);

// 带属性
JSONObject properties = new JSONObject();
properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.KAKAOTALK);
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties);

```

**[ Kotlin ]**

```kotlin
// 不带属性
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP)

// 带属性
val properties = JSONObject()
properties.put(ABEventProperty.SHARING_CHANNEL, ABSharingChannel.KAKAOTALK)
Adbrix.getInstance().logEvent(ABEvent.SIGN_UP, properties)
```


# 标准事件及属性

以下列出了 SDK 预定义的标准事件、标准事件属性及商品属性。

## 标准事件

标准事件名称以预定义的静态常量提供，可直接在代码中引用。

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

标准事件的属性名称以预定义的静态常量提供，可直接在代码中引用。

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

以下是 `ABEventProperty.ITEMS` 数组中每个商品对象支持的属性。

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

# 用户行为标准事件示例

## 登录

用户登录应用时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.LOGIN);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.LOGIN)
```


## 退出登录

用户退出登录时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.LOGOUT);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.LOGOUT)
```


# 通用标准事件示例

## 注册

用户完成注册时触发的事件。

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

用户完成应用版本更新时触发的事件。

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

用户邀请其他人使用应用时触发的事件。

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

用户使用应用内积分或虚拟货币时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.USE_CREDIT);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.USE_CREDIT)
```


## 购买

用户完成商品或服务购买时触发的事件。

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

# 电商标准事件示例

## 进入首页

用户进入应用首页时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.VIEW_HOME);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.VIEW_HOME)
```


## 进入分类

用户浏览商品分类页面时触发的事件。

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

用户查看商品详情页时触发的事件。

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

用户将商品加入购物车时触发的事件。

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

用户将商品添加到收藏夹时触发的事件。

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

用户在支付前确认订单信息时触发的事件。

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

用户取消订单并申请退款时触发的事件。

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

用户搜索商品时触发的事件。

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

用户分享商品时触发的事件。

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

用户浏览商品列表页时触发的事件。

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

用户查看购物车页面时触发的事件。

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

用户录入支付信息时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.PAYMENT_INFO_ADDED);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.PAYMENT_INFO_ADDED)
```


# 游戏标准事件示例

## 完成教程

用户完成新手教程时触发的事件。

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

用户创建游戏角色时触发的事件。

**[ Java ]**

```java
Adbrix.getInstance().logEvent(ABEvent.CHARACTER_CREATED);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent(ABEvent.CHARACTER_CREATED)
```


## 通关关卡

用户通关游戏关卡时触发的事件。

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

用户达到新等级时触发的事件。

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

除标准事件外，您还可以自定义事件名称和属性来记录业务特有的用户行为。标准事件同样支持在 DFINERY 控制台中添加自定义属性。

**不带属性**

**[ Java ]**

```java
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", null);
```

**[ Kotlin ]**

```kotlin
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", null)
```


**带属性**

**[ Java ]**

```java
JSONObject properties = new JSONObject();
properties.put("CUSTOM_PROPERTY_KEY", "CUSTOM_PROPERTY_VALUE");// 自定义属性键值对
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", properties);
```

**[ Kotlin ]**

```kotlin
val properties = JSONObject()
properties.put("CUSTOM_PROPERTY_KEY", "CUSTOM_PROPERTY_VALUE")// 自定义属性键值对
Adbrix.getInstance().logEvent("CUSTOM_EVENT_NAME", properties)
```
