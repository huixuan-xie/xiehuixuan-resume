# 解慧萱 · 交互式网页简历

一个纯前端实现的交互式个人简历网页，视觉设计语言参考 [SM Entertainment 官网](https://www.smentertainment.com/en/)，由其主题 CSS 中的官方设计令牌驱动。

**在线预览**：直接用浏览器打开 `index.html` 即可，无需构建、无后端依赖。

## 设计令牌（提取自 SM 官网 style.css）

| 令牌 | 色值 | 用途 |
|---|---|---|
| `--sm-blue` | `#223055` | Hero 深蓝背景 |
| `--sm-dark-pink` | `#FFB7CA` | 主强调色 |
| `--sm-pink` | `#FFE1E9` | 柔和底衬 / 悬停高亮 |
| `--sm-dark-gray` | `#899094` | 次级文字 |
| 动效曲线 | `cubic-bezier(0.25, 1, 0.5, 1)` | 全站统一过渡 |

## 特性

- **页面加载动画**：姓名逐字入场、通行证卡片滑入、打字机效果
- **滚动动效**：`IntersectionObserver` 驱动的模块显现、数字递增计数、进度条填充
- **视差**：Hero 抽象形状跟随鼠标位移
- **背景**：渐变流动 + 漂浮粒子（桌面 28 / 移动端 14）
- **交互**：平滑滚动导航、顶栏收缩、时间轴展开折叠、明暗主题切换（localStorage 持久化）、中英文一键切换
- **响应式**：1440 / 1200 / 781 / 360 四断点，移动端底部胶囊导航

## 内容模块

个人简介 · 教育背景 · 学术发表与课题 · 实习经历 · 技能专长 · 荣誉与证书 · 联系方式

## 技术栈

纯 HTML + CSS + JavaScript，零框架依赖。字体走 Google Fonts CDN（Inter / Noto Serif SC / JetBrains Mono）。

---

© 2026 Xie Huixuan · xiehuixuan2003@163.com
