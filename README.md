<div align="center">

<img src="https://img.shields.io/badge/💕-HeartLink-FF6B9D?style=for-the-badge" alt="HeartLink">

# 🌹 HeartLink

### *Connecting Hearts, Bridging Distances*

**一款专为恋人打造的原生 Android 情侣应用**

---

![Platform](https://img.shields.io/badge/Platform-Android%2010%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin%202.0+-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square&logo=google&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Database](https://img.shields.io/badge/Database-MySQL%208.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Realtime](https://img.shields.io/badge/Realtime-WebSocket%20%2B%20SSE-FF6F00?style=flat-square&logo=socket.io&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production%20Ready-4CAF50?style=flat-square)

<br>

**[功能特性](#-功能特性)** · **[技术架构](#-技术架构)** · **[界面展示](#-界面展示)** · **[API 文档](#-api-文档)**

<br>

</div>

---

## 📋 项目简介

**HeartLink** 是一款采用纯原生技术栈开发的情侣社交应用，专为异地恋情侣设计。应用提供实时位置共享、私密聊天、日记记录、情侣相册、纪念日提醒等核心功能，通过液态玻璃（Glassmorphism）设计语言打造沉浸式的恋爱体验。

> 💡 *「爱不是凝视彼此，而是一起望向同一个方向。」*

### 🎯 设计理念

| 目标 | 实现方式 |
|:---:|:---|
| 🔒 **私密安全** | 单设备登录、Session 验证、隐私控制 |
| ⚡ **极致性能** | 本地优先 + 异步同步，页面无阻塞加载 |
| 🎨 **视觉美学** | Glassmorphism 液态玻璃设计，粉蓝双主题 |
| 📡 **实时通讯** | WebSocket + SSE 双通道，消息 2 秒内送达 |
| 🛡️ **稳定可靠** | 35+ API 接口，完善的错误处理和重试机制 |

---

## ✨ 功能特性

<table>
<tr>
<td width="50%" valign="top">

### 💓 心跳传递

> *一键发送心跳，让 TA 知道你在想*

- 实时心跳推送，2 秒内送达
- 10 秒冷却机制，避免误触
- 心跳统计，记录甜蜜频率
- 系统通知 + 振动反馈

</td>
<td width="50%" valign="top">

### 📍 实时位置

> *即使相隔千里，也能感受陪伴*

- 高德地图 + Leaflet 双引擎
- 三级定位：GPS → 网络 → IP
- 地球视图，自动距离缩放
- 模糊定位保护隐私

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💬 即时聊天

> *专属于两个人的私密空间*

- WebSocket 实时通讯
- 图片消息 + 表情包系统
- 好友管理（添加/删除/请求）
- 离线消息推送 + 已读状态

</td>
<td width="50%" valign="top">

### 📖 私密日记

> *记录每一个甜蜜瞬间*

- 微博式编辑器
- 多图上传 + 自动压缩
- 三级隐私（公开/好友/仅自己）
- 心情标签 + 点赞互动

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎂 纪念日

> *永远不会忘记的重要日子*

- 创建自定义纪念日
- 自动倒计时计算
- 系统通知提醒
- 历史纪念日回顾

</td>
<td width="50%" valign="top">

### 📸 情侣相册

> *属于你们的专属回忆*

- 照片上传 + 描述
- 时间线浏览
- 本地 + 云端双备份
- 仅恋人可见

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👥 社交系统

> *连接彼此的社交圈*

- 关注 / 取消关注
- 粉丝列表 + 统计
- 好友请求管理
- 绑定自动互关

</td>
<td width="50%" valign="top">

### 💔 分手保护

> *冷静期机制，珍惜每段感情*

- 72 小时冷静期
- 冷静期内可取消
- 管理员可强制执行
- 倒计时显示

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌙 黑夜模式

> *深夜也要陪你聊天*

- 跟随系统 / 手动切换
- 自适应主题色
- 护眼深色配色
- 全局一致体验

</td>
<td width="50%" valign="top">

### ⚙️ 个人设置

> *自定义你的使用体验*

- 昵称 / 签名修改
- 隐私权限控制
- 地图刷新频率
- 单设备登录管理

</td>
</tr>
</table>

---

## 🏗️ 技术架构

<div align="center">

```
┌─────────────────────────────────────────────────────────────────┐
│                        Android Client                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   UI Layer  │  │ ViewModel   │  │    Repository Layer     │ │
│  │  Compose    │←→│  LiveData   │←→│  Room + Retrofit        │ │
│  │  Material3  │  │  StateFlow  │  │  WebSocket + SSE        │ │
│  └─────────────┘  └─────────────┘  └───────────┬─────────────┘ │
└─────────────────────────────────────────────────┼───────────────┘
                                                  │
                        ┌─────────────────────────┼────────────┐
                        │                         ▼            │
                        │    ┌─────────────────────────────┐   │
                        │    │       Node.js Server        │   │
                        │    ├─────────────────────────────┤   │
                        │    │  Express.js  │  WebSocket   │   │
                        │    │     REST     │  Real-time   │   │
                        │    └──────────┬──────────────────┘   │
                        │               │                      │
                        │               ▼                      │
                        │    ┌─────────────────────────────┐   │
                        │    │        MySQL 8.0            │   │
                        │    │    12 Tables │ 35+ APIs     │   │
                        │    └─────────────────────────────┘   │
                        │                                       │
                        │          Backend Server               │
                        └───────────────────────────────────────┘
```

</div>

### 📱 客户端技术栈

<table>
<tr>
<th>层级</th>
<th>技术</th>
<th>说明</th>
</tr>
<tr>
<td><b>UI 框架</b></td>
<td>Jetpack Compose + Material3</td>
<td>声明式 UI，液态玻璃效果</td>
</tr>
<tr>
<td><b>架构模式</b></td>
<td>MVVM + Repository</td>
<td>ViewModel + LiveData/StateFlow</td>
</tr>
<tr>
<td><b>本地存储</b></td>
<td>Room + SharedPreferences</td>
<td>结构化数据 + 配置持久化</td>
</tr>
<tr>
<td><b>网络通信</b></td>
<td>Retrofit + OkHttp</td>
<td>RESTful API + 文件上传</td>
</tr>
<tr>
<td><b>实时通讯</b></td>
<td>WebSocket + SSE</td>
<td>双通道实时推送</td>
</tr>
<tr>
<td><b>地图服务</b></td>
<td>高德地图 + Leaflet</td>
<td>WebView 嵌入 + 原生交互</td>
</tr>
</table>

### 🖥️ 服务端技术栈

<table>
<tr>
<th>组件</th>
<th>技术</th>
<th>说明</th>
</tr>
<tr>
<td><b>运行环境</b></td>
<td>Node.js 18+</td>
<td>高性能异步运行时</td>
</tr>
<tr>
<td><b>Web 框架</b></td>
<td>Express.js</td>
<td>轻量级 REST API 框架</td>
</tr>
<tr>
<td><b>数据库</b></td>
<td>MySQL 8.0</td>
<td>关系型数据库，连接池优化</td>
</tr>
<tr>
<td><b>实时推送</b></td>
<td>ws + SSE</td>
<td>WebSocket + Server-Sent Events</td>
</tr>
<tr>
<td><b>会话管理</b></td>
<td>Token + Session</td>
<td>单设备登录，即时踢出</td>
</tr>
</table>

---

## 🎨 设计语言

### 液态玻璃 (Glassmorphism)

HeartLink 采用 **Glassmorphism** 设计语言，打造轻盈通透的视觉体验：

<div align="center">

| 特性 | 实现 |
|:---:|:---|
| 🪟 **毛玻璃效果** | 背景模糊 20px，营造景深层次感 |
| 🌈 **半透明渐变** | 卡片背景 70% 透明度 + 渐变色 |
| 💫 **圆角设计** | 全局 16dp 圆角，柔和视觉边界 |
| ✨ **光晕阴影** | 多层阴影 + 辉光效果 |
| 🎭 **双主题** | 🩷 粉红奶油风 / 💙 清新天蓝风 |

</div>

### 配色方案

<div align="center">

| 主题 | 主色 | 辅助色 | 背景 |
|:---:|:---:|:---:|:---:|
| 🩷 粉红奶油 | `#FF6B9D` | `#FFB6C1` | `#FFF5F7` |
| 💙 清新天蓝 | `#4A90D9` | `#87CEEB` | `#F0F8FF` |
| 🌙 深色模式 | `#BB86FC` | `#03DAC6` | `#121212` |

</div>

---

## 🚀 性能优化

<table>
<tr>
<th>优化项</th>
<th>策略</th>
<th>效果</th>
</tr>
<tr>
<td>🚀 <b>页面加载</b></td>
<td>本地优先 + 异步同步</td>
<td>无阻塞加载，即时显示</td>
</tr>
<tr>
<td>📡 <b>消息推送</b></td>
<td>WebSocket + SSE 双通道</td>
<td>2 秒内送达</td>
</tr>
<tr>
<td>📍 <b>地图刷新</b></td>
<td>30 秒间隔 + 智能缓存</td>
<td>节省流量 60%</td>
</tr>
<tr>
<td>🖼️ <b>图片处理</b></td>
<td>上传前压缩 + 渐进加载</td>
<td>加载速度提升 3x</td>
</tr>
<tr>
<td>💾 <b>数据缓存</b></td>
<td>Room 本地数据库 + 增量同步</td>
<td>离线可用，同步高效</td>
</tr>
<tr>
<td>🔋 <b>后台保活</b></td>
<td>心跳 ping 60 秒间隔</td>
<td>连接稳定，电量友好</td>
</tr>
</table>

---

## 🔌 API 文档

<details>
<summary><b>📡 认证接口 (3)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/auth/register` | 用户注册 |
| `POST` | `/api/auth/login` | 用户登录 |
| `GET` | `/api/auth/check-session` | 验证会话有效性 |

</details>

<details>
<summary><b>💕 恋人绑定 (4)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/partner/request` | 发送绑定请求 |
| `POST` | `/api/partner/accept` | 接受绑定请求 |
| `POST` | `/api/partner/reject` | 拒绝绑定请求 |
| `GET` | `/api/partner/status/:userId` | 获取绑定状态 |

</details>

<details>
<summary><b>📖 日记接口 (6)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/diary/create` | 发布日记 |
| `GET` | `/api/diary/list/:userId` | 获取日记列表 |
| `GET` | `/api/diary/:id` | 获取日记详情 |
| `POST` | `/api/diary/:id/like` | 点赞/取消点赞 |
| `POST` | `/api/diary/:id/share` | 分享日记 |
| `GET` | `/api/user/:id/diaries` | 获取用户公开日记 |

</details>

<details>
<summary><b>💬 聊天接口 (7)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `GET` | `/api/messages/:userId` | 获取聊天记录 |
| `POST` | `/api/messages/send` | 发送消息 |
| `GET` | `/api/friends/list/:userId` | 好友列表 |
| `POST` | `/api/friends/add` | 添加好友 |
| `POST` | `/api/friends/delete` | 删除好友 |
| `GET` | `/api/friends/requests/:userId` | 好友请求列表 |
| `POST` | `/api/friends/accept` | 接受/拒绝好友请求 |

</details>

<details>
<summary><b>👥 社交接口 (5)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/social/follow` | 关注用户 |
| `POST` | `/api/social/unfollow` | 取消关注 |
| `GET` | `/api/social/followers/:userId` | 粉丝列表 |
| `GET` | `/api/social/following/:userId` | 关注列表 |
| `GET` | `/api/social/stats/:userId` | 社交统计数据 |

</details>

<details>
<summary><b>📍 位置接口 (3)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/location/update` | 更新位置 |
| `GET` | `/api/location/partner/:userId` | 获取恋人位置 |
| `GET` | `/api/location/ip` | IP 定位兜底 |

</details>

<details>
<summary><b>🔔 通知接口 (2)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `GET` | `/api/notifications/check/:userId` | 检查新通知 |
| `GET` | `/api/notifications/list/:userId` | 通知列表 |

</details>

<details>
<summary><b>⚙️ 其他接口 (5)</b></summary>

| 方法 | 路径 | 说明 |
|:---:|:---|:---|
| `POST` | `/api/heartbeat/send` | 发送心跳 |
| `POST` | `/api/breakup/request` | 申请分手 |
| `POST` | `/api/breakup/cancel` | 取消分手 |
| `GET` | `/api/breakup/status/:userId` | 分手状态 |
| `GET` | `/api/user/:userId` | 获取用户信息 |
| `PUT` | `/api/user/:userId/settings` | 更新个人设置 |

</details>

---

## 🛡️ 安全特性

<div align="center">

| 特性 | 说明 |
|:---:|:---|
| 🔐 **单设备登录** | 同一账号仅允许一台设备登录，新设备即时踢出旧设备 |
| 🔑 **Session Token** | 登录生成唯一 Token，每次请求验证有效性 |
| 🔒 **隐私控制** | 日记可见性、模糊定位、隐藏关注列表 |
| 🛡️ **网络安全** | 网络安全配置，HTTPS 就绪 |
| 👔 **管理后台** | 完整 Web 管理面板，数据安全可控 |

</div>

---

## 🖥️ 管理后台

<div align="center">

> *内置 Web 管理面板，一站式管理*

</div>

| 模块 | 功能 |
|:---:|:---|
| 📊 **数据概览** | 用户总数、日记数量、活跃度统计 |
| 👥 **用户管理** | 查看/编辑/删除用户、强制解绑 |
| 📖 **日记管理** | 审核日记、删除违规内容 |
| 💓 **心跳记录** | 查看心跳历史、统计频率 |
| 📍 **位置查看** | 实时查看用户位置 |
| 🎂 **纪念日** | 管理纪念日数据 |
| 📸 **相册管理** | 审核照片、删除不当内容 |
| 💔 **分手管理** | 强制执行分手申请 |

---

## 📊 技术指标

<div align="center">

<table>
<tr>
<td align="center"><b>35+</b><br>API 接口</td>
<td align="center"><b>12</b><br>数据库表</td>
<td align="center"><b>20+</b><br>页面组件</td>
<td align="center"><b>2s</b><br>消息延迟</td>
</tr>
<tr>
<td align="center"><b>3</b><br>定位方案</td>
<td align="center"><b>2</b><br>主题模式</td>
<td align="center"><b>7</b><br>通知渠道</td>
<td align="center"><b>99.9%</b><br>可用性</td>
</tr>
</table>

</div>

---

## 🙏 致谢

<div align="center">

感谢以下开源项目和技术支持：

[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=google&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![高德地图](https://img.shields.io/badge/高德地图-0066FF?style=flat-square)](https://lbs.amap.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com/)

</div>

---

<div align="center">

### 💕 *HeartLink — Connecting Hearts, Bridging Distances*

**私有项目 · 保留所有权利**

---

![Developer](https://img.shields.io/badge/Developer-oneMisama-FF6B9D?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/Year-2026-9E9E9E?style=flat-square)

*Made with ❤️ by [oneMisama](https://github.com/oneMisama)*

</div>
