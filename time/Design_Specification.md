# Time 小程序前端设计方案

## 一、项目概述

### 1.1 产品定位
Time是一款基于微信小程序的女性灵活兼职与男性付费陪伴服务平台。平台连接有闲置时间的女性服务者和需要陪伴服务的男性用户，提供安全、便捷、透明的预约服务。

### 1.2 核心特性
- **双角色系统**：服务者（女性）和需求方（男性）两种角色
- **先服务后支付**：通过二维码扫码确认机制保障双方权益
- **二维码验证**：男用户生成二维码供女服务者扫码开始服务，女服务者生成二维码供男用户扫码结束服务
- **实时通讯**：支持文字、图片消息，限制消息类型（仅允许地理位置和到达时间）

---

## 二、技术选型

### 2.1 核心技术栈

| 技术/框架 | 版本 | 用途 |
|-----------|------|------|
| 微信小程序原生框架 | 最新版 | 基础框架 |
| TypeScript | 5.x | 类型安全 |
| SCSS/Less | - | 样式预处理器 |
| MobX / 全局状态管理 | 6.x | 状态管理 |
| miniprogram-api-promise | - | Promise化API |

### 2.2 技术选型理由

#### 为什么选择原生小程序框架？
1. **性能优势**：原生框架性能最优，包体积小
2. **官方支持**：微信官方持续更新，API支持最完整
3. **稳定性**：避免第三方框架的兼容性问题
4. **学习成本**：团队熟悉小程序开发规范

#### 为什么选择TypeScript？
1. **类型安全**：减少运行时错误
2. **IDE支持**：更好的代码提示和重构支持
3. **可维护性**：大型项目更易维护
4. **团队协作**：明确的接口定义

#### 为什么选择MobX？
1. **响应式**：自动追踪依赖，简化状态管理
2. **简洁**：相比Redux，代码量更少
3. **灵活性**：支持多种使用方式
4. **小程序适配**：有成熟的小程序适配方案

### 2.3 项目结构

```
time-miniapp/
├── src/
│   ├── app.ts                    # 应用入口
│   ├── app.json                  # 全局配置
│   ├── app.scss                  # 全局样式
│   ├── sitemap.json              # 站点地图
│   │
│   ├── components/               # 公共组件
│   │   ├── common/               # 通用组件
│   │   │   ├── button/
│   │   │   ├── input/
│   │   │   ├── modal/
│   │   │   ├── loading/
│   │   │   ├── empty/
│   │   │   └── toast/
│   │   ├── business/             # 业务组件
│   │   │   ├── provider-card/    # 服务者卡片
│   │   │   ├── order-card/       # 订单卡片
│   │   │   ├── service-item/     # 服务项目
│   │   │   ├── time-picker/      # 时间选择器
│   │   │   ├── price-slider/     # 价格滑块
│   │   │   ├── star-rating/      # 星级评分
│   │   │   ├── tag-selector/     # 标签选择器
│   │   │   ├── qrcode-display/   # 二维码展示
│   │   │   └── chat-message/     # 聊天消息
│   │   └── layout/               # 布局组件
│   │       ├── tab-bar/
│   │       ├── nav-bar/
│   │       └── page-container/
│   │
│   ├── pages/                    # 页面
│   │   ├── index/                # 首页
│   │   ├── order/                # 订单页
│   │   ├── publish/              # 发起页
│   │   ├── favorite/             # 收藏页
│   │   ├── profile/              # 我的页
│   │   ├── login/                # 登录页
│   │   ├── provider-detail/      # 服务者详情
│   │   ├── provider-list/        # 服务者列表
│   │   ├── order-detail/         # 订单详情
│   │   ├── qrcode/               # 二维码页面
│   │   ├── chat/                 # 在线聊天
│   │   ├── review/               # 评价页
│   │   ├── profile-edit/         # 个人资料编辑
│   │   ├── settings/             # 设置页
│   │   ├── wallet/               # 钱包页
│   │   ├── search/               # 搜索页
│   │   └── coupon/               # 优惠券页
│   │
│   ├── stores/                   # 状态管理
│   │   ├── index.ts              # Store入口
│   │   ├── user.store.ts         # 用户状态
│   │   ├── order.store.ts        # 订单状态
│   │   ├── provider.store.ts     # 服务者状态
│   │   ├── chat.store.ts         # 聊天状态
│   │   └── global.store.ts       # 全局状态
│   │
│   ├── services/                 # 服务层
│   │   ├── api/                  # API接口
│   │   │   ├── auth.api.ts
│   │   │   ├── user.api.ts
│   │   │   ├── order.api.ts
│   │   │   ├── provider.api.ts
│   │   │   ├── chat.api.ts
│   │   │   ├── payment.api.ts
│   │   │   └── common.api.ts
│   │   ├── request.ts            # 请求封装
│   │   └── websocket.ts          # WebSocket服务
│   │
│   ├── utils/                    # 工具函数
│   │   ├── constants.ts          # 常量定义
│   │   ├── enums.ts              # 枚举定义
│   │   ├── helpers.ts            # 辅助函数
│   │   ├── validators.ts         # 验证函数
│   │   ├── formatters.ts         # 格式化函数
│   │   ├── storage.ts            # 本地存储
│   │   └── permissions.ts        # 权限管理
│   │
│   ├── styles/                   # 样式资源
│   │   ├── variables.scss        # SCSS变量
│   │   ├── mixins.scss           # SCSS混入
│   │   ├── animations.scss       # 动画样式
│   │   └── icons/                # 图标资源
│   │
│   └── types/                    # 类型定义
│       ├── user.types.ts
│       ├── order.types.ts
│       ├── provider.types.ts
│       ├── chat.types.ts
│       └── api.types.ts
│
├── config/                       # 配置文件
│   ├── dev.config.ts
│   ├── prod.config.ts
│   └── test.config.ts
│
└── scripts/                      # 构建脚本
    └── build.js
```

---

## 三、设计系统

### 3.1 设计原则（美团风格）

1. **清爽简洁**：界面干净利落，信息层级分明，大量留白
2. **卡片化布局**：内容以卡片形式呈现，层次清晰
3. **一致性**：保持视觉和交互的一致性，降低学习成本
4. **高效便捷**：优化操作路径，减少用户思考时间
5. **星光蓝主题**：以星光蓝为主色调，传递专业、可信赖的品牌形象

### 3.2 色彩系统

#### 主色调（星光蓝）
```scss
// 品牌色 - 星光蓝
$primary: #2D7CF6;              // 主品牌色（星光蓝）
$primary-light: #5A9BF8;        // 浅星光蓝
$primary-dark: #1E5FD4;         // 深星光蓝
$primary-gradient: linear-gradient(135deg, #2D7CF6 0%, #5A9BF8 100%);
$primary-bg: #EBF3FF;           // 星光蓝背景色（浅蓝背景）

// 辅助色
$secondary: #FF6B00;            // 辅助色（橙色，用于强调和促销）
$secondary-light: #FF8C33;
$secondary-dark: #E55C00;

// 功能色
$success: #00C853;              // 成功（美团绿）
$warning: #FF9500;              // 警告
$error: #FF3B30;                // 错误
$info: #2D7CF6;                 // 信息
```

#### 中性色
```scss
// 文字色
$text-primary: #222222;         // 主要文字（美团标准）
$text-secondary: #666666;       // 次要文字
$text-tertiary: #999999;        // 辅助文字
$text-placeholder: #CCCCCC;     // 占位文字
$text-inverse: #FFFFFF;         // 反色文字

// 背景色（星光蓝底色）
$bg-primary: #F5F7FA;           // 主背景（星光蓝浅色背景）
$bg-secondary: #FFFFFF;         // 次要背景（白色卡片）
$bg-tertiary: #F0F2F5;          // 第三背景
$bg-hover: #F8F9FB;             // 悬停背景
$bg-card: #FFFFFF;              // 卡片背景

// 边框色
$border-primary: #E5E5E5;       // 主边框
$border-secondary: #EEEEEE;     // 次边框
$border-light: #F5F5F5;         // 浅边框
$border-blue: #D4E4FF;          // 星光蓝边框
```

#### 状态色
```scss
// 在线状态
$online: #00C853;
$offline: #999999;
$busy: #FF9500;

// 订单状态
$status-published: #2D7CF6;     // 发布（星光蓝）
$status-confirmed: #7B61FF;     // 确认（紫色）
$status-serving: #FF9500;       // 服务中（橙色）
$status-pending-pay: #FF6B00;   // 待支付（橙红）
$status-pending-review: #00C853; // 待评价（绿色）
$status-completed: #00C853;     // 已办结（绿色）
$status-cancelled: #999999;     // 已取消（灰色）
```

#### 渐变色
```scss
// 品牌渐变
$gradient-primary: linear-gradient(135deg, #2D7CF6 0%, #5A9BF8 100%);
$gradient-orange: linear-gradient(135deg, #FF6B00 0%, #FF8C33 100%);
$gradient-card: linear-gradient(180deg, #FFFFFF 0%, #F8F9FB 100%);

// 头部渐变
$gradient-header: linear-gradient(135deg, #2D7CF6 0%, #4A8EF7 50%, #5A9BF8 100%);
```

### 3.3 字体系统

#### 字体族
```scss
$font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
```

#### 字体规格（美团标准）
```scss
// 标题
$font-h1: 22px;      // 页面大标题
$font-h2: 18px;      // 页面标题
$font-h3: 16px;      // 卡片标题
$font-h4: 15px;      // 小标题

// 正文
$font-body: 14px;    // 正文
$font-small: 12px;   // 辅助文字
$font-xs: 10px;      // 极小文字

// 字重
$font-weight-regular: 400;
$font-weight-medium: 500;
$font-weight-semibold: 600;
$font-weight-bold: 700;
```

#### 行高
```scss
$line-height-tight: 1.2;    // 紧凑
$line-height-normal: 1.4;   // 正常
$line-height-relaxed: 1.6;  // 宽松
```

### 3.4 间距系统（美团标准）

```scss
// 基础间距（4px为基准）
$spacing-1: 4px;
$spacing-2: 8px;
$spacing-3: 12px;
$spacing-4: 16px;
$spacing-5: 20px;
$spacing-6: 24px;
$spacing-8: 32px;
$spacing-10: 40px;
$spacing-12: 48px;

// 页面边距
$page-padding: 12px;        // 美团标准页面边距

// 卡片间距
$card-padding: 12px;
$card-gap: 10px;
$card-radius: 8px;          // 美团标准卡片圆角

// 列表间距
$list-item-gap: 10px;
$list-item-padding: 12px;
```

### 3.5 圆角系统

```scss
$radius-none: 0;
$radius-xs: 2px;       // 极小圆角
$radius-sm: 4px;       // 小圆角（标签、按钮）
$radius-md: 8px;       // 中圆角（卡片、输入框）
$radius-lg: 12px;      // 大圆角（弹窗、大卡片）
$radius-xl: 16px;      // 超大圆角（特殊场景）
$radius-full: 9999px;  // 全圆角（头像、标签）
```

### 3.6 阴影系统（美团风格）

```scss
// 卡片阴影
$shadow-card: 0 1px 3px rgba(0, 0, 0, 0.05);
$shadow-card-hover: 0 2px 8px rgba(0, 0, 0, 0.08);

// 弹窗阴影
$shadow-modal: 0 4px 12px rgba(0, 0, 0, 0.15);

// 按钮阴影
$shadow-button: 0 2px 4px rgba(45, 124, 246, 0.2);
$shadow-button-hover: 0 4px 8px rgba(45, 124, 246, 0.3);

// 轻量阴影
$shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04);
$shadow-md: 0 2px 4px rgba(0, 0, 0, 0.06);
$shadow-lg: 0 4px 8px rgba(0, 0, 0, 0.08);
```

### 3.7 动画系统

```scss
// 过渡时间
$duration-fast: 150ms;
$duration-normal: 200ms;
$duration-slow: 300ms;

// 缓动函数
$ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
$ease-out: cubic-bezier(0, 0, 0.2, 1);
$ease-in: cubic-bezier(0.4, 0, 1, 1);
$ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### 3.8 美团风格特色设计

#### 卡片设计规范
```scss
// 标准卡片
.card {
  background: $bg-card;
  border-radius: $radius-md;
  padding: $card-padding;
  box-shadow: $shadow-card;
  margin-bottom: $card-gap;
}

// 带边框卡片
.card-bordered {
  background: $bg-card;
  border-radius: $radius-md;
  border: 1px solid $border-primary;
  padding: $card-padding;
}

// 星光蓝主题卡片
.card-primary {
  background: $primary-bg;
  border-radius: $radius-md;
  border: 1px solid $border-blue;
  padding: $card-padding;
}
```

#### 列表项设计规范
```scss
// 标准列表项
.list-item {
  background: $bg-card;
  padding: $list-item-padding;
  border-bottom: 1px solid $border-light;
  
  &:last-child {
    border-bottom: none;
  }
  
  &:active {
    background: $bg-hover;
  }
}
```

#### 按钮设计规范
```scss
// 主按钮（星光蓝）
.btn-primary {
  background: $primary;
  color: $text-inverse;
  border-radius: $radius-full;
  padding: 10px 24px;
  font-size: $font-body;
  font-weight: $font-weight-medium;
  box-shadow: $shadow-button;
  
  &:active {
    background: $primary-dark;
  }
}

// 次按钮
.btn-secondary {
  background: $bg-card;
  color: $primary;
  border: 1px solid $primary;
  border-radius: $radius-full;
  padding: 9px 23px;
  
  &:active {
    background: $primary-bg;
  }
}

// 文字按钮
.btn-text {
  background: transparent;
  color: $primary;
  padding: 0;
  
  &:active {
    opacity: 0.7;
  }
}
```

#### 标签设计规范
```scss
// 标准标签
.tag {
  display: inline-block;
  padding: 2px 8px;
  font-size: $font-small;
  border-radius: $radius-xs;
  
  &.tag-primary {
    background: $primary-bg;
    color: $primary;
  }
  
  &.tag-orange {
    background: rgba(255, 107, 0, 0.1);
    color: $secondary;
  }
  
  &.tag-success {
    background: rgba(0, 200, 83, 0.1);
    color: $success;
  }
}
```

---

## 四、组件设计

### 4.1 组件分类

#### 基础组件（Common）
| 组件名 | 用途 | 复杂度 |
|--------|------|--------|
| Button | 按钮 | 中 |
| Input | 输入框 | 中 |
| Modal | 弹窗 | 高 |
| Loading | 加载 | 低 |
| Empty | 空状态 | 低 |
| Toast | 轻提示 | 中 |

#### 业务组件（Business）
| 组件名 | 用途 | 复杂度 |
|--------|------|--------|
| ProviderCard | 服务者卡片 | 高 |
| OrderCard | 订单卡片 | 高 |
| ServiceItem | 服务项目 | 中 |
| TimePicker | 时间选择器 | 高 |
| PriceSlider | 价格滑块 | 中 |
| StarRating | 星级评分 | 中 |
| TagSelector | 标签选择器 | 中 |
| QRCodeDisplay | 二维码展示 | 中 |
| ChatMessage | 聊天消息 | 高 |

#### 布局组件（Layout）
| 组件名 | 用途 | 复杂度 |
|--------|------|--------|
| TabBar | 底部导航 | 中 |
| NavBar | 顶部导航 | 中 |
| PageContainer | 页面容器 | 低 |

### 4.2 核心组件详细设计

#### 4.2.1 ProviderCard（服务者卡片）

**Props 接口**
```typescript
interface ProviderCardProps {
  provider: Provider;           // 服务者数据
  showOnline?: boolean;         // 是否显示在线状态
  showPrice?: boolean;          // 是否显示价格
  showFavorite?: boolean;       // 是否显示收藏按钮
  onTap?: (provider: Provider) => void;  // 点击事件
  onFavorite?: (provider: Provider) => void; // 收藏事件
}
```

**数据结构**
```typescript
interface Provider {
  id: string;
  nickname: string;
  avatar: string;
  age: number;
  gender: 'female';
  isOnline: boolean;
  rating: number;
  serviceCount: number;
  priceRange: {
    min: number;
    max: number;
  };
  services: string[];
  tags: string[];
}
```

**美团风格样式规范**
- 卡片尺寸：宽度100%，高度自适应
- 内边距：12px
- 圆角：8px
- 背景：白色（$bg-card）
- 阴影：$shadow-card（轻量阴影）
- 头像尺寸：88px × 88px，圆角8px
- 卡片间距：10px
- 底部边框分隔线：1px solid $border-light
- 价格颜色：$secondary（橙色#FF6B00）突出显示
- 标签样式：小圆角标签，背景色$primary-bg

#### 4.2.2 OrderCard（订单卡片）

**Props 接口**
```typescript
interface OrderCardProps {
  order: Order;
  userRole: 'provider' | 'customer';
  onTap?: (order: Order) => void;
  onAction?: (action: OrderAction, order: Order) => void;
}

type OrderAction = 
  | 'generateQR' 
  | 'cancel' 
  | 'accept' 
  | 'confirm' 
  | 'complete' 
  | 'pay' 
  | 'review' 
  | 'contact';
```

**数据结构**
```typescript
interface Order {
  id: string;
  status: OrderStatus;
  customerId: string;
  providerId: string;
  serviceType: string;
  serviceItems: string[];
  date: string;
  timeRange: {
    start: string;
    end: string;
  };
  duration: number;
  price: number;
  requirements?: string;
  createdAt: string;
  updatedAt: string;
}

type OrderStatus = 
  | 'published' 
  | 'confirmed' 
  | 'serving' 
  | 'pending_payment' 
  | 'pending_review' 
  | 'completed' 
  | 'cancelled';
```

#### 4.2.3 TimePicker（时间选择器）

**Props 接口**
```typescript
interface TimePickerProps {
  mode: 'single' | 'range';
  dateRange: number;            // 可选日期范围（天）
  timeSlots: string[];          // 时间段选项
  durations: number[];          // 时长选项（分钟）
  value?: TimePickerValue;
  onChange?: (value: TimePickerValue) => void;
}

interface TimePickerValue {
  date: string;
  timeSlot: string;
  duration: number;
}
```

**功能说明**
- 日期选择：未来7天
- 时间段：08:00-24:00，30分钟为一个时段
- 时长选项：30分钟、1小时、2小时、3小时

#### 4.2.4 ChatMessage（聊天消息）

**Props 接口**
```typescript
interface ChatMessageProps {
  message: Message;
  isSelf: boolean;
  onImageTap?: (url: string) => void;
  onLocationTap?: (location: Location) => void;
}

interface Message {
  id: string;
  type: 'text' | 'image' | 'location' | 'time';
  content: string;
  senderId: string;
  receiverId: string;
  timestamp: number;
  location?: Location;
}

interface Location {
  latitude: number;
  longitude: number;
  name: string;
  address: string;
}
```

**特殊限制**
- 只允许发送：地理位置、到达时间（10/20/30分钟后到）
- 不允许发送：自定义文字、图片（除地理位置截图外）

---

## 五、页面设计

### 5.1 页面清单

| 页面 | 路径 | 说明 | 优先级 |
|------|------|------|--------|
| 首页 | /pages/index/index | 服务者推荐列表 | P0 |
| 订单页 | /pages/order/order | 订单列表管理 | P0 |
| 发起页 | /pages/publish/publish | 发布需求/空闲 | P0 |
| 收藏页 | /pages/favorite/favorite | 收藏服务者 | P1 |
| 我的页 | /pages/profile/profile | 个人中心 | P0 |
| 登录页 | /pages/login/login | 微信/手机登录 | P0 |
| 服务者详情 | /pages/provider-detail/provider-detail | 服务者信息展示 | P0 |
| 服务者列表 | /pages/provider-list/provider-list | 服务者筛选列表 | P1 |
| 订单详情 | /pages/order-detail/order-detail | 订单详情展示 | P0 |
| 二维码页 | /pages/qrcode/qrcode | 二维码生成展示 | P0 |
| 聊天页 | /pages/chat/chat | 即时通讯 | P0 |
| 评价页 | /pages/review/review | 订单评价 | P0 |
| 个人资料编辑 | /pages/profile-edit/profile-edit | 资料编辑 | P0 |
| 设置页 | /pages/settings/settings | 系统设置 | P1 |
| 钱包页 | /pages/wallet/wallet | 钱包管理 | P1 |
| 搜索页 | /pages/search/search | 服务者搜索 | P1 |
| 优惠券页 | /pages/coupon/coupon | 优惠券管理 | P2 |

### 5.2 核心页面设计

#### 5.2.1 首页（Index）- 美团风格

**页面结构**
```
首页（星光蓝底色背景）
├── 顶部导航栏（星光蓝渐变背景）
│   ├── 定位城市（白色文字）
│   ├── 搜索框（白色背景，圆角）
│   └── 扫码/分享按钮
├── Banner轮播图（圆角卡片，8px）
├── 服务分类入口（白色卡片背景）
│   ├── 娱乐类（图标+文字）
│   ├── 运动类
│   ├── 餐饮类
│   └── 休闲类
├── 推荐服务者标题栏
│   ├── 标题（左侧，加粗）
│   └── 更多按钮（右侧，星光蓝色）
├── 推荐服务者列表（白色卡片）
│   └── ProviderCard × N
└── TabBar（白色背景，星光蓝选中态）
```

**美团风格设计要点**
1. **背景色**：页面主背景使用星光蓝浅色（#F5F7FA）
2. **顶部导航**：星光蓝渐变背景，白色文字和图标
3. **卡片设计**：白色背景，8px圆角，轻量阴影
4. **分类入口**：2×2网格布局，图标在上文字在下
5. **列表卡片**：白色卡片，底部1px分隔线
6. **价格显示**：橙色（#FF6B00）突出，字号较大
7. **标签样式**：星光蓝背景标签，小圆角
8. **间距规范**：页面边距12px，卡片间距10px

**数据流**
1. 页面加载时获取定位城市
2. 请求推荐服务者列表（分页）
3. 监听下拉刷新和上拉加载
4. 点击服务者卡片跳转详情页

**状态管理**
```typescript
interface IndexStore {
  city: string;
  banners: Banner[];
  categories: Category[];
  providers: Provider[];
  loading: boolean;
  hasMore: boolean;
  page: number;
}
```

**样式示例**
```scss
// 首页容器
.page-index {
  background: $bg-primary;  // 星光蓝浅色背景
  min-height: 100vh;
}

// 顶部导航栏
.nav-header {
  background: $gradient-header;
  padding: 12px;
  color: $text-inverse;
}

// 搜索框
.search-box {
  background: rgba(255, 255, 255, 0.95);
  border-radius: $radius-full;
  padding: 8px 16px;
}

// 分类入口
.category-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  background: $bg-card;
  border-radius: $radius-md;
  padding: 16px 12px;
  margin: 0 12px 12px;
}

// 服务者列表
.provider-list {
  background: $bg-card;
  border-radius: $radius-md;
  margin: 0 12px;
}
```

#### 5.2.2 发起页（Publish）

**页面结构**
```
发起页（上浮式设计）
├── 背景层（首页内容预览）
└── 上浮表单层
    ├── 发布方式切换
    │   ├── 发布需求（需求方）
    │   └── 发布空闲（服务方）
    ├── 服务类别选择
    ├── 服务项目选择
    ├── 时间设置
    │   ├── 日期选择
    │   ├── 时间段选择
    │   └── 时长选择
    ├── 主要项目说明
    ├── 价格设置
    ├── 服务要求（可选）
    └── 提交按钮
```

**交互设计**
- 页面以浮层形式从底部滑出
- 可拖动或点击收起查看背景内容
- 根据用户角色默认选中对应发布方式
- 服务类别联动服务项目

**表单验证规则**
```typescript
const publishRules = {
  serviceCategory: { required: true, message: '请选择服务类别' },
  serviceItems: { required: true, min: 1, max: 3, message: '请选择1-3个服务项目' },
  date: { required: true, message: '请选择日期' },
  timeSlot: { required: true, message: '请选择时间段' },
  duration: { required: true, message: '请选择时长' },
  price: { 
    required: true, 
    min: 50, 
    max: 5000, 
    message: '价格范围50-5000元' 
  }
};
```

#### 5.2.3 订单详情页（OrderDetail）- 美团风格

**页面结构**
```
订单详情页（星光蓝底色背景）
├── 订单状态卡片（星光蓝渐变背景）
│   ├── 状态图标（白色）
│   ├── 状态文字（白色，大字号）
│   └── 状态说明（白色，小字号）
├── 服务者/需求方信息卡片（白色卡片）
│   ├── 头像（圆角）
│   ├── 昵称、年龄
│   ├── 评分（星级+数字）
│   └── 联系按钮（星光蓝边框按钮）
├── 订单信息卡片（白色卡片）
│   ├── 卡片标题（加粗）
│   ├── 服务项目（标签形式）
│   ├── 服务时间（图标+文字）
│   ├── 服务时长
│   └── 服务要求
├── 订单状态流程（白色卡片）
│   ├── 时间轴样式
│   └── 状态节点可视化
├── 价格信息卡片（白色卡片）
│   ├── 服务价格（橙色，大字号）
│   ├── 平台佣金（灰色）
│   └── 实付金额（加粗）
├── 底部操作栏（固定底部，白色背景）
│   ├── 操作按钮（根据状态动态显示）
│   └── 主按钮（星光蓝，圆角）
└── 二维码弹窗（模态框）
```

**美团风格设计要点**
1. **状态卡片**：星光蓝渐变背景，白色文字，圆角底部
2. **信息卡片**：白色背景，分组展示，清晰分隔
3. **价格显示**：橙色突出，字号18px加粗
4. **按钮设计**：主按钮星光蓝圆角，次按钮边框样式
5. **时间轴**：竖向时间轴，节点用星光蓝色
6. **底部操作栏**：固定定位，白色背景，顶部阴影

**状态与操作映射**
```typescript
const orderActions: Record<OrderStatus, Record<UserRole, OrderAction[]>> = {
  published: {
    customer: ['generateQR', 'cancel', 'contact'],
    provider: ['accept', 'contact']
  },
  confirmed: {
    customer: ['confirm', 'contact'],
    provider: ['confirm', 'contact']
  },
  serving: {
    customer: ['contact'],
    provider: ['generateQR', 'complete', 'contact']
  },
  pending_payment: {
    customer: ['pay', 'contact'],
    provider: ['contact']
  },
  pending_review: {
    customer: ['review', 'contact'],
    provider: ['contact']
  },
  completed: {
    customer: ['reorder'],
    provider: ['reorder']
  },
  cancelled: {
    customer: [],
    provider: []
  }
};
```

**样式示例**
```scss
// 状态卡片
.status-card {
  background: $gradient-header;
  border-radius: 0 0 $radius-lg $radius-lg;
  padding: 24px 16px;
  color: $text-inverse;
}

// 信息卡片
.info-card {
  background: $bg-card;
  border-radius: $radius-md;
  margin: 10px 12px;
  padding: 12px;
}

// 价格显示
.price-text {
  color: $secondary;  // 橙色
  font-size: 18px;
  font-weight: $font-weight-bold;
}

// 底部操作栏
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: $bg-card;
  box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.08);
  padding: 10px 12px;
  padding-bottom: calc(10px + env(safe-area-inset-bottom));
}
```

#### 5.2.4 二维码页面（QRCode）- 美团风格

**页面结构**
```
二维码页面（星光蓝底色背景）
├── 顶部导航栏（白色背景）
│   ├── 返回按钮
│   └── 页面标题
├── 二维码展示卡片（白色卡片，居中）
│   ├── 二维码图片（白色背景）
│   ├── 倒计时显示（星光蓝色）
│   └── 说明文字（灰色）
├── 操作按钮区
│   ├── 重新生成按钮（星光蓝边框）
│   └── 保存图片按钮（星光蓝填充）
└── 使用说明卡片（白色卡片）
    ├── 步骤说明
    └── 注意事项
```

**美团风格设计要点**
1. **卡片居中**：二维码卡片水平垂直居中
2. **二维码背景**：白色背景，内边距16px
3. **倒计时**：星光蓝色数字，醒目显示
4. **按钮设计**：圆角按钮，主次分明
5. **说明文字**：灰色小字，清晰易读

**二维码逻辑**
```typescript
interface QRCodeData {
  orderId: string;
  type: 'customer' | 'provider';
  timestamp: number;
  expireTime: number;
  signature: string;
}

// 男用户二维码：服务者扫码接单
// 女服务者二维码：用户扫码确认服务完成
// 有效期：2小时
```

**样式示例**
```scss
// 二维码卡片
.qrcode-card {
  background: $bg-card;
  border-radius: $radius-lg;
  margin: 20px auto;
  padding: 24px;
  width: 280px;
  box-shadow: $shadow-card;
}

// 二维码图片容器
.qrcode-wrapper {
  background: $bg-card;
  padding: 16px;
  border-radius: $radius-md;
}

// 倒计时
.countdown {
  color: $primary;
  font-size: 16px;
  font-weight: $font-weight-medium;
  text-align: center;
  margin-top: 16px;
}
```

#### 5.2.5 聊天页（Chat）- 美团风格

**页面结构**
```
聊天页（星光蓝底色背景）
├── 顶部导航栏（星光蓝渐变背景）
│   ├── 返回按钮
│   ├── 对方昵称（白色）
│   └── 订单详情入口（白色图标）
├── 消息列表区域
│   └── ChatMessage × N
│       ├── 对方消息（白色卡片，左对齐）
│       └── 自己消息（星光蓝卡片，右对齐）
├── 快捷消息栏（白色背景）
│   ├── 发送位置按钮（图标+文字）
│   ├── 10分钟后到
│   ├── 20分钟后到
│   └── 30分钟后到
└── 底部提示栏（灰色背景）
    └── 功能受限提示文字
```

**美团风格设计要点**
1. **顶部导航**：星光蓝渐变背景，白色文字
2. **消息气泡**：圆角矩形，对方白色自己星光蓝
3. **时间戳**：灰色小字，居中显示
4. **快捷消息**：横向滚动，圆角按钮
5. **位置消息**：地图缩略图+地址文字

**消息限制**
- 只允许发送预设消息类型
- 禁止自定义文字输入
- 禁止发送图片（除地理位置）

**WebSocket消息格式**
```typescript
interface ChatMessage {
  id: string;
  type: 'location' | 'eta' | 'system';
  content: string;
  orderId: string;
  senderId: string;
  receiverId: string;
  timestamp: number;
  location?: {
    latitude: number;
    longitude: number;
    name: string;
    address: string;
  };
  eta?: number; // 预计到达时间（分钟）
}
```

**样式示例**
```scss
// 消息气泡
.message-bubble {
  max-width: 70%;
  padding: 10px 12px;
  border-radius: $radius-md;
  font-size: $font-body;
  line-height: $line-height-normal;
  
  &.message-other {
    background: $bg-card;
    color: $text-primary;
    border-radius: $radius-md $radius-md $radius-md 2px;
  }
  
  &.message-self {
    background: $primary;
    color: $text-inverse;
    border-radius: $radius-md $radius-md 2px $radius-md;
  }
}

// 快捷消息栏
.quick-messages {
  display: flex;
  gap: 8px;
  padding: 12px;
  background: $bg-card;
  overflow-x: auto;
  
  &::-webkit-scrollbar {
    display: none;
  }
}

// 快捷按钮
.quick-btn {
  flex-shrink: 0;
  padding: 8px 16px;
  background: $primary-bg;
  color: $primary;
  border-radius: $radius-full;
  font-size: $font-small;
  white-space: nowrap;
}
```

---

## 六、状态管理设计

### 6.1 Store划分

```
stores/
├── index.ts              # Store组合导出
├── user.store.ts         # 用户相关状态
├── order.store.ts        # 订单相关状态
├── provider.store.ts     # 服务者相关状态
├── chat.store.ts         # 聊天相关状态
└── global.store.ts       # 全局状态
```

### 6.2 UserStore

```typescript
class UserStore {
  // State
  isLogin = false;
  userInfo: UserInfo | null = null;
  token = '';
  
  // Computed
  get isProvider() {
    return this.userInfo?.role === 'provider';
  }
  
  get isCustomer() {
    return this.userInfo?.role === 'customer';
  }
  
  // Actions
  async login(code: string) {
    const res = await authApi.login(code);
    this.token = res.token;
    this.userInfo = res.userInfo;
    this.isLogin = true;
    storage.set('token', res.token);
  }
  
  async getUserInfo() {
    const res = await userApi.getInfo();
    this.userInfo = res;
  }
  
  logout() {
    this.isLogin = false;
    this.userInfo = null;
    this.token = '';
    storage.remove('token');
  }
}
```

### 6.3 OrderStore

```typescript
class OrderStore {
  // State
  orders: Order[] = [];
  currentOrder: Order | null = null;
  orderListQuery = {
    status: 'all',
    page: 1,
    pageSize: 10
  };
  loading = false;
  hasMore = true;
  
  // Actions
  async fetchOrders(refresh = false) {
    if (refresh) {
      this.orderListQuery.page = 1;
      this.orders = [];
    }
    
    this.loading = true;
    const res = await orderApi.getList(this.orderListQuery);
    this.orders = refresh ? res.list : [...this.orders, ...res.list];
    this.hasMore = res.list.length === this.orderListQuery.pageSize;
    this.orderListQuery.page++;
    this.loading = false;
  }
  
  async fetchOrderDetail(orderId: string) {
    const res = await orderApi.getDetail(orderId);
    this.currentOrder = res;
  }
  
  async createOrder(data: CreateOrderData) {
    const res = await orderApi.create(data);
    this.orders.unshift(res);
    return res;
  }
  
  updateOrderStatus(orderId: string, status: OrderStatus) {
    const order = this.orders.find(o => o.id === orderId);
    if (order) {
      order.status = status;
    }
    if (this.currentOrder?.id === orderId) {
      this.currentOrder.status = status;
    }
  }
}
```

### 6.4 ChatStore

```typescript
class ChatStore {
  // State
  messages: Message[] = [];
  unreadCount = 0;
  socketConnected = false;
  currentChatId = '';
  
  // Actions
  connectSocket() {
    websocket.connect({
      onMessage: (msg) => this.handleMessage(msg),
      onConnect: () => this.socketConnected = true,
      onDisconnect: () => this.socketConnected = false
    });
  }
  
  async fetchMessages(orderId: string) {
    this.currentChatId = orderId;
    const res = await chatApi.getHistory(orderId);
    this.messages = res;
  }
  
  sendMessage(content: string, type: MessageType) {
    const message = {
      orderId: this.currentChatId,
      type,
      content,
      timestamp: Date.now()
    };
    websocket.send(message);
    this.messages.push({ ...message, id: Date.now().toString() });
  }
  
  handleMessage(msg: Message) {
    if (msg.orderId === this.currentChatId) {
      this.messages.push(msg);
    } else {
      this.unreadCount++;
    }
  }
}
```

---

## 七、API设计

### 7.1 接口规范

#### 基础响应格式
```typescript
interface ApiResponse<T> {
  code: number;
  message: string;
  data: T;
  timestamp: number;
}
```

#### 错误码定义
```typescript
enum ErrorCode {
  SUCCESS = 200,
  BAD_REQUEST = 400,
  UNAUTHORIZED = 401,
  FORBIDDEN = 403,
  NOT_FOUND = 404,
  SERVER_ERROR = 500,
  
  // 业务错误码
  ORDER_NOT_FOUND = 1001,
  ORDER_STATUS_ERROR = 1002,
  INSUFFICIENT_BALANCE = 2001,
  QR_CODE_EXPIRED = 3001
}
```

### 7.2 接口清单

#### 认证相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 微信登录 | POST | /auth/login | 微信code登录 |
| 手机号登录 | POST | /auth/login/phone | 手机号+验证码登录 |
| 发送验证码 | POST | /auth/sms/send | 发送短信验证码 |
| 刷新Token | POST | /auth/refresh | 刷新访问令牌 |

#### 用户相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 获取用户信息 | GET | /user/info | 获取当前用户信息 |
| 更新用户信息 | PUT | /user/info | 更新用户信息 |
| 上传头像 | POST | /user/avatar | 上传用户头像 |
| 选择角色 | POST | /user/role | 选择用户角色 |

#### 服务者相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 获取服务者列表 | GET | /providers | 分页获取服务者 |
| 获取服务者详情 | GET | /providers/:id | 获取服务者详情 |
| 收藏服务者 | POST | /providers/:id/favorite | 收藏/取消收藏 |
| 获取收藏列表 | GET | /providers/favorites | 获取收藏的服务者 |

#### 订单相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 创建订单 | POST | /orders | 创建新订单 |
| 获取订单列表 | GET | /orders | 获取订单列表 |
| 获取订单详情 | GET | /orders/:id | 获取订单详情 |
| 接单 | POST | /orders/:id/accept | 服务者接单 |
| 确认订单 | POST | /orders/:id/confirm | 确认订单 |
| 生成二维码 | POST | /orders/:id/qrcode | 生成订单二维码 |
| 扫码验证 | POST | /orders/:id/verify | 扫码验证 |
| 取消订单 | POST | /orders/:id/cancel | 取消订单 |
| 完成订单 | POST | /orders/:id/complete | 完成服务 |

#### 支付相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 创建支付 | POST | /payments | 创建支付订单 |
| 查询支付状态 | GET | /payments/:id | 查询支付状态 |
| 支付回调 | POST | /payments/callback | 微信支付回调 |

#### 评价相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 提交评价 | POST | /reviews | 提交订单评价 |
| 获取评价列表 | GET | /reviews | 获取评价列表 |

#### 聊天相关
| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 获取聊天记录 | GET | /chat/:orderId/messages | 获取历史消息 |
| WebSocket连接 | WS | /ws/chat | WebSocket连接 |

### 7.3 请求封装

```typescript
// services/request.ts
import { storage } from '../utils/storage';

const BASE_URL = process.env.API_BASE_URL;

interface RequestOptions {
  url: string;
  method?: 'GET' | 'POST' | 'PUT' | 'DELETE';
  data?: any;
  header?: Record<string, string>;
  loading?: boolean;
}

export function request<T>(options: RequestOptions): Promise<T> {
  return new Promise((resolve, reject) => {
    const token = storage.get('token');
    
    if (options.loading) {
      wx.showLoading({ title: '加载中...' });
    }
    
    wx.request({
      url: `${BASE_URL}${options.url}`,
      method: options.method || 'GET',
      data: options.data,
      header: {
        'Content-Type': 'application/json',
        'Authorization': token ? `Bearer ${token}` : '',
        ...options.header
      },
      success: (res) => {
        const { statusCode, data } = res;
        
        if (statusCode === 200) {
          const response = data as ApiResponse<T>;
          
          if (response.code === 200) {
            resolve(response.data);
          } else {
            handleBusinessError(response);
            reject(response);
          }
        } else if (statusCode === 401) {
          // Token过期，重新登录
          handleAuthError();
          reject(new Error('登录已过期'));
        } else {
          reject(new Error(`请求失败: ${statusCode}`));
        }
      },
      fail: (err) => {
        reject(err);
      },
      complete: () => {
        if (options.loading) {
          wx.hideLoading();
        }
      }
    });
  });
}

function handleBusinessError(response: ApiResponse<any>) {
  wx.showToast({
    title: response.message || '操作失败',
    icon: 'none'
  });
}

function handleAuthError() {
  storage.remove('token');
  wx.navigateTo({ url: '/pages/login/login' });
}
```

---

## 八、数据结构设计

### 8.1 用户相关

```typescript
// types/user.types.ts

interface UserInfo {
  id: string;
  openid: string;
  unionid?: string;
  nickname: string;
  avatar: string;
  phone?: string;
  gender: 'male' | 'female';
  role: 'provider' | 'customer' | null;
  status: 'active' | 'inactive' | 'banned';
  createdAt: string;
  updatedAt: string;
}

interface ProviderProfile {
  userId: string;
  realName: string;
  idCard: string;
  idCardVerified: boolean;
  age: number;
  mainPhoto: string;
  photos: string[];
  videos: string[];
  bio: string;
  tags: string[];
  serviceTypes: string[];
  serviceItems: ServiceItem[];
  priceRange: {
    min: number;
    max: number;
  };
  availableTime: AvailableTime[];
  rating: number;
  serviceCount: number;
  isOnline: boolean;
  isAcceptingOrders: boolean;
}

interface CustomerProfile {
  userId: string;
  preferences: {
    serviceTypes: string[];
    priceRange: {
      min: number;
      max: number;
    };
  };
}

interface ServiceItem {
  id: string;
  name: string;
  description: string;
  price: number;
  duration: number;
}

interface AvailableTime {
  date: string;
  slots: string[];
}
```

### 8.2 订单相关

```typescript
// types/order.types.ts

type OrderStatus = 
  | 'published'      // 发布
  | 'confirmed'      // 确认
  | 'serving'        // 服务中
  | 'pending_payment' // 待支付
  | 'pending_review'  // 待评价
  | 'completed'      // 已办结
  | 'cancelled';     // 已取消

interface Order {
  id: string;
  orderNo: string;
  status: OrderStatus;
  
  // 参与方
  customerId: string;
  customerInfo: {
    nickname: string;
    avatar: string;
    phone: string;
  };
  providerId: string;
  providerInfo: {
    nickname: string;
    avatar: string;
    age: number;
    phone: string;
  };
  
  // 服务信息
  serviceType: string;
  serviceItems: string[];
  serviceDesc?: string;
  
  // 时间信息
  date: string;
  startTime: string;
  endTime: string;
  duration: number;
  
  // 位置信息
  location?: {
    name: string;
    address: string;
    latitude: number;
    longitude: number;
  };
  
  // 价格信息
  price: number;
  platformFee: number;
  actualPrice: number;
  
  // 其他
  requirements?: string;
  qrcodeData?: QRCodeData;
  
  createdAt: string;
  updatedAt: string;
  completedAt?: string;
}

interface QRCodeData {
  code: string;
  type: 'customer' | 'provider';
  expireTime: number;
  data: string;
}

interface OrderAction {
  action: string;
  label: string;
  type: 'primary' | 'default' | 'danger';
  show: boolean;
}
```

### 8.3 评价相关

```typescript
// types/review.types.ts

interface Review {
  id: string;
  orderId: string;
  reviewerId: string;
  reviewerInfo: {
    nickname: string;
    avatar: string;
  };
  providerId: string;
  rating: number;
  tags: string[];
  content: string;
  createdAt: string;
}

type ReviewTag = 
  | '服务态度好'
  | '专业度高'
  | '守时'
  | '性价比高'
  | '沟通顺畅'
  | '形象气质佳';
```

### 8.4 聊天相关

```typescript
// types/chat.types.ts

type MessageType = 'text' | 'image' | 'location' | 'eta' | 'system';

interface Message {
  id: string;
  orderId: string;
  type: MessageType;
  content: string;
  senderId: string;
  receiverId: string;
  timestamp: number;
  isRead: boolean;
  
  // 扩展数据
  location?: {
    latitude: number;
    longitude: number;
    name: string;
    address: string;
  };
  eta?: number;
  imageUrl?: string;
}

interface ChatSession {
  orderId: string;
  customerId: string;
  providerId: string;
  lastMessage: Message;
  unreadCount: number;
  updatedAt: string;
}
```

### 8.5 钱包相关

```typescript
// types/wallet.types.ts

interface Wallet {
  userId: string;
  balance: number;
  frozenAmount: number;
  totalIncome: number;
  totalExpense: number;
}

interface Transaction {
  id: string;
  userId: string;
  type: 'income' | 'expense';
  amount: number;
  balance: number;
  category: 'order' | 'withdraw' | 'refund' | 'recharge';
  orderId?: string;
  description: string;
  createdAt: string;
}

interface Withdrawal {
  id: string;
  userId: string;
  amount: number;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  bankInfo: {
    bankName: string;
    cardNumber: string;
    accountName: string;
  };
  createdAt: string;
  completedAt?: string;
}
```

---

## 九、交互设计

### 9.1 页面转场

```scss
// 页面进入动画
.page-enter {
  opacity: 0;
  transform: translateX(100%);
}

.page-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: all 300ms $ease-out;
}

// 页面退出动画
.page-exit {
  opacity: 1;
  transform: translateX(0);
}

.page-exit-active {
  opacity: 0;
  transform: translateX(-30%);
  transition: all 300ms $ease-in;
}

// 底部弹窗动画
.slide-up-enter {
  transform: translateY(100%);
}

.slide-up-enter-active {
  transform: translateY(0);
  transition: transform 300ms $ease-out;
}

// 淡入动画
.fade-enter {
  opacity: 0;
}

.fade-enter-active {
  opacity: 1;
  transition: opacity 200ms $ease-in-out;
}
```

### 9.2 手势交互

#### 下拉刷新
```typescript
// 支持下拉刷新的页面
Page({
  onPullDownRefresh() {
    this.loadData(true).finally(() => {
      wx.stopPullDownRefresh();
    });
  }
});
```

#### 上拉加载
```typescript
Page({
  onReachBottom() {
    if (this.data.hasMore && !this.data.loading) {
      this.loadData();
    }
  }
});
```

#### 长按操作
```typescript
// 长按显示操作菜单
handleLongPress(e: any) {
  wx.showActionSheet({
    itemList: ['收藏', '分享', '举报'],
    success: (res) => {
      switch (res.tapIndex) {
        case 0: this.handleFavorite(); break;
        case 1: this.handleShare(); break;
        case 2: this.handleReport(); break;
      }
    }
  });
}
```

### 9.3 反馈设计

#### Toast提示
```typescript
// 成功提示
wx.showToast({
  title: '操作成功',
  icon: 'success',
  duration: 2000
});

// 加载提示
wx.showLoading({
  title: '加载中...',
  mask: true
});

// 错误提示
wx.showToast({
  title: '操作失败',
  icon: 'error',
  duration: 2000
});
```

#### Modal确认
```typescript
wx.showModal({
  title: '确认取消订单？',
  content: '取消后不可恢复',
  confirmText: '确认取消',
  confirmColor: '#F5222D',
  cancelText: '再想想',
  success: (res) => {
    if (res.confirm) {
      this.cancelOrder();
    }
  }
});
```

---

## 十、性能优化

### 10.1 加载优化

#### 图片优化
```typescript
// 使用懒加载
<image 
  src="{{item.avatar}}" 
  lazy-load
  mode="aspectFill"
/>

// 使用缩略图
const thumbnailUrl = getThumbnail(originalUrl, { width: 200, height: 200 });
```

#### 分包加载
```json
// app.json
{
  "subpackages": [
    {
      "root": "package-order",
      "pages": [
        "pages/order-detail/order-detail",
        "pages/qrcode/qrcode",
        "pages/review/review"
      ]
    },
    {
      "root": "package-chat",
      "pages": [
        "pages/chat/chat"
      ]
    }
  ],
  "preloadRule": {
    "pages/index/index": {
      "network": "all",
      "packages": ["package-order"]
    }
  }
}
```

#### 数据预加载
```typescript
// 使用预加载API
wx.preloadPage({
  url: '/pages/provider-detail/provider-detail?id=123'
});
```

### 10.2 渲染优化

#### 列表优化
```typescript
// 使用virtual-list组件
<virtual-list
  height="100vh"
  item-height="120"
  items="{{providers}}"
>
  <template name="item">
    <provider-card provider="{{item}}" />
  </template>
</virtual-list>
```

#### 避免频繁setData
```typescript
// 批量更新
this.setData({
  'list[0].name': 'new name',
  'list[1].name': 'new name',
  count: this.data.count + 1
});

// 使用observers监听
Component({
  observers: {
    'someField': function(val) {
      // 字段变化时执行
    }
  }
});
```

### 10.3 缓存策略

```typescript
// utils/cache.ts

class Cache {
  private cache = new Map<string, { data: any; expire: number }>();
  
  set(key: string, data: any, ttl: number = 300000) {
    this.cache.set(key, {
      data,
      expire: Date.now() + ttl
    });
  }
  
  get(key: string) {
    const item = this.cache.get(key);
    if (item && item.expire > Date.now()) {
      return item.data;
    }
    this.cache.delete(key);
    return null;
  }
  
  clear() {
    this.cache.clear();
  }
}

export const cache = new Cache();
```

### 10.4 网络优化

```typescript
// 请求合并
class RequestMerger {
  private pendingRequests = new Map<string, Promise<any>>();
  
  request(key: string, requestFn: () => Promise<any>) {
    if (this.pendingRequests.has(key)) {
      return this.pendingRequests.get(key)!;
    }
    
    const promise = requestFn().finally(() => {
      this.pendingRequests.delete(key);
    });
    
    this.pendingRequests.set(key, promise);
    return promise;
  }
}

// 失败重试
async function requestWithRetry<T>(
  fn: () => Promise<T>,
  retries = 3
): Promise<T> {
  try {
    return await fn();
  } catch (error) {
    if (retries > 0) {
      await delay(1000);
      return requestWithRetry(fn, retries - 1);
    }
    throw error;
  }
}
```

---

## 十一、安全设计

### 11.1 数据安全

```typescript
// 敏感数据加密存储
import { encrypt, decrypt } from './crypto';

const secureStorage = {
  set(key: string, value: string) {
    const encrypted = encrypt(value);
    wx.setStorageSync(key, encrypted);
  },
  
  get(key: string): string | null {
    const encrypted = wx.getStorageSync(key);
    return encrypted ? decrypt(encrypted) : null;
  }
};
```

### 11.2 接口安全

```typescript
// 请求签名
function signRequest(params: Record<string, any>): string {
  const sortedKeys = Object.keys(params).sort();
  const signStr = sortedKeys
    .map(key => `${key}=${params[key]}`)
    .join('&');
  
  return md5(signStr + SECRET_KEY);
}

// 请求拦截器
request.interceptors.request.use((config) => {
  config.header['X-Timestamp'] = Date.now();
  config.header['X-Sign'] = signRequest(config.data);
  return config;
});
```

### 11.3 权限控制

```typescript
// 页面权限检查
function checkPermission(page: string): boolean {
  const userStore = getUserStore();
  const permissions: Record<string, UserRole[]> = {
    'pages/publish/publish': ['provider', 'customer'],
    'pages/wallet/wallet': ['provider'],
    'pages/order/order': ['provider', 'customer']
  };
  
  const requiredRoles = permissions[page];
  if (!requiredRoles) return true;
  
  return requiredRoles.includes(userStore.userInfo?.role);
}

// 路由守卫
Page({
  onLoad() {
    if (!checkPermission(this.route)) {
      wx.redirectTo({ url: '/pages/login/login' });
    }
  }
});
```

---

## 十二、兼容性设计

### 12.1 基础库兼容

```typescript
// 检查基础库版本
const systemInfo = wx.getSystemInfoSync();
const SDKVersion = systemInfo.SDKVersion;

if (compareVersion(SDKVersion, '2.10.0') < 0) {
  wx.showModal({
    title: '提示',
    content: '当前微信版本过低，请升级后使用',
    showCancel: false
  });
}

function compareVersion(v1: string, v2: string): number {
  const v1Arr = v1.split('.');
  const v2Arr = v2.split('.');
  
  for (let i = 0; i < v1Arr.length; i++) {
    const num1 = parseInt(v1Arr[i]);
    const num2 = parseInt(v2Arr[i]);
    
    if (num1 > num2) return 1;
    if (num1 < num2) return -1;
  }
  
  return 0;
}
```

### 12.2 机型适配

```scss
// 安全区域适配
.safe-area-bottom {
  padding-bottom: constant(safe-area-inset-bottom);
  padding-bottom: env(safe-area-inset-bottom);
}

// 刘海屏适配
.notch-adapt {
  padding-top: constant(safe-area-inset-top);
  padding-top: env(safe-area-inset-top);
}
```

### 12.3 功能降级

```typescript
// 功能检测
const featureDetection = {
  canIUseWebSocket: wx.canIUse('connectSocket'),
  canIUseCanvas2d: wx.canIUse('canvas.type'),
  canIUseGetUserProfile: wx.canIUse('getUserProfile')
};

// 降级处理
if (!featureDetection.canIUseWebSocket) {
  // 使用轮询替代WebSocket
  startPolling();
}
```

---

## 十三、测试策略

### 13.1 单元测试

```typescript
// utils/validators.test.ts
import { validatePhone, validatePrice } from './validators';

describe('validatePhone', () => {
  it('should validate correct phone number', () => {
    expect(validatePhone('13800138000')).toBe(true);
  });
  
  it('should reject invalid phone number', () => {
    expect(validatePhone('12345678901')).toBe(false);
  });
});
```

### 13.2 组件测试

```typescript
// components/provider-card/provider-card.test.ts
import { shallowMount } from '@vue/test-utils';
import ProviderCard from './provider-card';

describe('ProviderCard', () => {
  it('should render provider info correctly', () => {
    const provider = {
      nickname: 'Test',
      age: 25,
      rating: 4.5
    };
    
    const wrapper = shallowMount(ProviderCard, {
      propsData: { provider }
    });
    
    expect(wrapper.text()).toContain('Test');
    expect(wrapper.text()).toContain('25岁');
  });
});
```

### 13.3 E2E测试

```typescript
// e2e/order.spec.ts
describe('Order Flow', () => {
  it('should complete full order flow', async () => {
    // 登录
    await page.login();
    
    // 创建订单
    await page.navigateTo('/pages/publish/publish');
    await page.selectServiceCategory('娱乐');
    await page.selectTimeSlot('2024-03-01', '14:00');
    await page.setPrice(200);
    await page.submitOrder();
    
    // 验证订单创建成功
    const orderId = await page.getOrderId();
    expect(orderId).toBeTruthy();
  });
});
```

---

## 十四、开发规范

### 14.1 代码规范

#### 命名规范
```typescript
// 文件命名
// 组件: kebab-case (provider-card.ts)
// 页面: kebab-case (order-detail.ts)
// 工具: camelCase (formatters.ts)
// 类型: PascalCase (User.types.ts)

// 变量命名
// 常量: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;

// 类名: PascalCase
class UserStore {}

// 函数: camelCase
function getUserInfo() {}

// 私有: _prefix
private _internalMethod() {}
```

#### 注释规范
```typescript
/**
 * 创建订单
 * @param data 订单数据
 * @returns 创建的订单信息
 * @throws {ValidationError} 数据验证失败时抛出
 * @example
 * const order = await createOrder({
 *   serviceType: 'entertainment',
 *   price: 200
 * });
 */
async function createOrder(data: CreateOrderData): Promise<Order> {
  // 验证输入数据
  validateOrderData(data);
  
  // 调用API创建订单
  return orderApi.create(data);
}
```

### 14.2 Git规范

#### 分支管理
```
main        # 生产分支
develop     # 开发分支
feature/*   # 功能分支
hotfix/*    # 热修复分支
release/*   # 发布分支
```

#### Commit规范
```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
test: 测试相关
chore: 构建/工具相关
```

### 14.3 文档规范

每个组件/页面应包含：
1. 功能说明
2. Props/参数文档
3. 使用示例
4. 注意事项

---

## 十五、部署方案

### 15.1 环境配置

```typescript
// config/index.ts
const env = process.env.NODE_ENV;

const config = {
  development: {
    API_BASE_URL: 'https://dev-api.time.com',
    WS_BASE_URL: 'wss://dev-ws.time.com',
    COS_BASE_URL: 'https://dev-cos.time.com'
  },
  testing: {
    API_BASE_URL: 'https://test-api.time.com',
    WS_BASE_URL: 'wss://test-ws.time.com',
    COS_BASE_URL: 'https://test-cos.time.com'
  },
  production: {
    API_BASE_URL: 'https://api.time.com',
    WS_BASE_URL: 'wss://ws.time.com',
    COS_BASE_URL: 'https://cos.time.com'
  }
};

export default config[env as keyof typeof config];
```

### 15.2 CI/CD流程

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build
        run: npm run build:prod
      
      - name: Upload to WeChat
        uses: actions/wechat-miniprogram-upload@v1
        with:
          appid: ${{ secrets.WECHAT_APPID }}
          private-key: ${{ secrets.WECHAT_PRIVATE_KEY }}
```

---

## 十六、附录

### 16.1 常用工具函数

```typescript
// utils/helpers.ts

/**
 * 格式化金额
 */
export function formatPrice(price: number): string {
  return `¥${(price / 100).toFixed(2)}`;
}

/**
 * 格式化时间
 */
export function formatTime(timestamp: number | string): string {
  const date = new Date(timestamp);
  return `${date.getMonth() + 1}月${date.getDate()}日 ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`;
}

/**
 * 防抖
 */
export function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timer: NodeJS.Timeout;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

/**
 * 节流
 */
export function throttle<T extends (...args: any[]) => any>(
  fn: T,
  limit: number
): (...args: Parameters<T>) => void {
  let inThrottle = false;
  return (...args) => {
    if (!inThrottle) {
      fn(...args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}
```

### 16.2 枚举定义

```typescript
// utils/enums.ts

export enum OrderStatus {
  PUBLISHED = 'published',
  CONFIRMED = 'confirmed',
  SERVING = 'serving',
  PENDING_PAYMENT = 'pending_payment',
  PENDING_REVIEW = 'pending_review',
  COMPLETED = 'completed',
  CANCELLED = 'cancelled'
}

export enum UserRole {
  PROVIDER = 'provider',
  CUSTOMER = 'customer'
}

export enum ServiceCategory {
  ENTERTAINMENT = 'entertainment',
  SPORTS = 'sports',
  DINING = 'dining',
  LEISURE = 'leisure'
}

export const OrderStatusMap: Record<OrderStatus, { label: string; color: string }> = {
  [OrderStatus.PUBLISHED]: { label: '待接单', color: '#1890FF' },
  [OrderStatus.CONFIRMED]: { label: '已确认', color: '#722ED1' },
  [OrderStatus.SERVING]: { label: '服务中', color: '#FAAD14' },
  [OrderStatus.PENDING_PAYMENT]: { label: '待支付', color: '#FF6B9D' },
  [OrderStatus.PENDING_REVIEW]: { label: '待评价', color: '#13C2C2' },
  [OrderStatus.COMPLETED]: { label: '已完成', color: '#52C41A' },
  [OrderStatus.CANCELLED]: { label: '已取消', color: '#999999' }
};
```

### 16.3 常量定义

```typescript
// utils/constants.ts

// 分页配置
export const PAGINATION = {
  DEFAULT_PAGE: 1,
  DEFAULT_PAGE_SIZE: 10,
  MAX_PAGE_SIZE: 50
};

// 时间配置
export const TIME_CONFIG = {
  QR_CODE_EXPIRE: 2 * 60 * 60 * 1000,  // 2小时
  ORDER_AUTO_CANCEL: 30 * 60 * 1000,    // 30分钟
  CHAT_HISTORY_LIMIT: 100
};

// 价格配置
export const PRICE_CONFIG = {
  MIN_PRICE: 50,
  MAX_PRICE: 5000,
  PLATFORM_FEE_RATE: 0.15
};

// 上传配置
export const UPLOAD_CONFIG = {
  MAX_IMAGE_SIZE: 5 * 1024 * 1024,      // 5MB
  MAX_VIDEO_SIZE: 30 * 1024 * 1024,     // 30MB
  MAX_VIDEO_DURATION: 30,               // 30秒
  MAX_PHOTOS: 6,
  MAX_VIDEOS: 3
};

// 服务类别
export const SERVICE_CATEGORIES = [
  { id: 'entertainment', name: '娱乐类', icon: 'icon-entertainment' },
  { id: 'sports', name: '运动类', icon: 'icon-sports' },
  { id: 'dining', name: '餐饮类', icon: 'icon-dining' },
  { id: 'leisure', name: '休闲类', icon: 'icon-leisure' }
];

// 时长选项
export const DURATION_OPTIONS = [
  { value: 30, label: '30分钟' },
  { value: 60, label: '1小时' },
  { value: 120, label: '2小时' },
  { value: 180, label: '3小时' }
];
```

---

## 总结

本设计方案全面覆盖了Time小程序的前端开发需求，采用**美团风格**设计语言，以**星光蓝**为主色调：

### 核心设计特色

1. **美团风格设计语言**
   - 清爽简洁的界面风格，大量留白
   - 卡片化布局，信息层次清晰
   - 轻量阴影和圆角设计
   - 高效便捷的操作路径

2. **星光蓝主题色系**
   - 主色调：星光蓝（#2D7CF6）传递专业、可信赖
   - 辅助色：橙色（#FF6B00）用于价格和强调
   - 页面底色：星光蓝浅色背景（#F5F7FA）
   - 渐变效果：头部导航使用星光蓝渐变

3. **技术选型**
   - 微信小程序原生框架 + TypeScript + MobX
   - 兼顾性能和开发效率

4. **设计系统**
   - 完整的色彩、字体、间距、圆角、阴影、动画规范
   - 美团标准的卡片、列表、按钮、标签样式

5. **组件设计**
   - 基础组件、业务组件、布局组件三个层次
   - 所有组件遵循美团风格规范

6. **页面设计**
   - 详细设计了17个页面的结构和交互
   - 每个页面都有美团风格的设计要点和样式示例

7. **状态管理**
   - 使用MobX进行状态管理，按功能模块划分Store

8. **API设计**
   - 定义了完整的接口规范和请求封装

9. **数据结构设计**
   - 定义了用户、订单、评价、聊天、钱包等核心数据结构

10. **交互设计**
    - 规范了页面转场、手势交互、反馈设计

11. **性能优化**
    - 从加载、渲染、缓存、网络四个维度进行优化

12. **安全设计**
    - 包含数据安全、接口安全、权限控制

13. **兼容性设计**
    - 基础库兼容、机型适配、功能降级

14. **开发规范**
    - 代码规范、Git规范、文档规范

### 视觉风格对比

| 设计元素 | 传统风格 | 美团风格（本方案） |
|---------|---------|------------------|
| 主色调 | 粉色系 | 星光蓝（#2D7CF6） |
| 页面底色 | 白色 | 星光蓝浅色（#F5F7FA） |
| 卡片圆角 | 12px | 8px |
| 页面边距 | 16px | 12px |
| 阴影效果 | 较重 | 轻量阴影 |
| 价格颜色 | 粉色 | 橙色（#FF6B00） |
| 按钮样式 | 圆角矩形 | 胶囊按钮（全圆角） |

该方案可直接指导后续前端开发工作，确保开发过程的规范性和一致性，同时呈现出专业、清爽、可信赖的美团风格视觉效果。
