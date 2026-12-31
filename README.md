# IceCity · 蜜雪冰城点单 App

一个 Android 课程设计项目：模仿「蜜雪冰城」的点单小程序，使用 **Java + Kotlin** 混合开发，覆盖登录注册、饮品点单、购物车结算、订单记录、个人中心等完整流程，内置一个基于和风天气 API 的天气小组件。

## ✨ 功能

- **登录 / 注册**：本地账号校验，登录后进入主界面。
- **首页**：显示会员昵称、余额 / 积分，轮播活动图，门店信息（「浙江农林大学C4店」）与实时天气。
- **点单**：左侧饮品分类导航 + 右侧饮品列表，支持选择口味 / 规格并加入购物车。
- **订单（购物车）**：
  - 增减饮品数量、自动计算总价、清空购物车
  - 支持堂食 / 外带切换、填写桌号与人数
  - 结算下单后生成订单记录
- **我的**：历史订单查看、兑换码、收货地址、关于我们、问题反馈、个人信息与余额等页面。
- **天气模块**：移植自《第一行代码》的 SunnyWeather 示例，Retrofit + 协程 + 和风天气 API，可根据定位获取实时天气与未来预报。

## 🛠 技术栈

| 类别 | 使用内容 |
| --- | --- |
| 语言 | Java（主要业务）+ Kotlin（RootActivity、Place、天气模块） |
| UI | ViewBinding、Fragment + RadioGroup 底部导航、RecyclerView、Material |
| 网络 | Retrofit 2 + Gson + 协程（天气模块） |
| 本地存储 | SQLite（`MyDatabaseHelper`，`People` 表：id / name / money / pages） |
| 数据模型 | `Drinks`、`Flavor`、`Order`、`Ordered_drinks`、`People_Data` 等 |
| 构建 | Gradle 8.7、Android Gradle Plugin 8.6.0、Kotlin 2.1.0 |

## 📁 项目结构

```
IceCity/
├── app/src/main/java/
│   ├── com/example/drink_order_system/
│   │   ├── MainActivity.java            # 启动页：登录 / 注册
│   │   ├── RootActivity.kt              # 主容器：底部导航 + 天气
│   │   ├── HomeFragment.java            # 首页
│   │   ├── ShopFragment.java            # 点单与购物车
│   │   ├── OrderFragment.java           # 订单列表
│   │   ├── BillFragment.java            # 历史账单
│   │   ├── MineFragment.java            # 我的
│   │   ├── OrderAdapter.java / LeftAdapter.java / Right_adapter.java / ...
│   │   ├── Drinks / Flavor / Order / Ordered_drinks / People_Data  # 数据模型
│   │   ├── MyDatabaseHelper.java        # SQLite 建表（People）
│   │   ├── DuihuanmaActivity.java       # 兑换码
│   │   ├── Place.kt / PlaceAdapter.kt   # 地址管理
│   │   ├── WentifankuiActivity.java     # 问题反馈
│   │   └── guanyuwomenActivity.java     # 关于我们
│   └── sunnyweather/                    # 天气模块（MVVM：ui / logic / network / model）
├── app/src/main/res/                    # layout、drawable、values 等资源
├── build.gradle / settings.gradle       # 工程与依赖配置
└── README.md
```

## 🚀 编译运行

1. 使用 Android Studio（推荐最新稳定版）打开项目根目录。
2. 等待 Gradle 同步完成（Gradle 8.7 + AGP 8.6.0，`compileSdk 35`，`minSdk 24`，JDK 17）。
3. 连接 Android 7.0 及以上设备或模拟器，点击运行。

**运行前配置**：天气模块的和风天气（QWeather）Token 写在 `app/src/main/java/sunnyweather/SunnyWeatherApplication.kt` 的 `TOKEN` 常量里，替换为自己的 Token 即可（在[和风天气控制台](https://console.qweather.com/)注册获取）。
