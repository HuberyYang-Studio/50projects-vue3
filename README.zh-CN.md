<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="50 Projects with Vue · HuberyYang Studio">
</picture>
</h1>

<p align="center">用 Vue 3 和 TypeScript 练习前端交互，从展开一张卡片开始。</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong>&#x3000;&#x3000;<strong><a href="https://projects.huberyyang.site/day01">第一天</a></strong> · <a href="#练习进度">进度</a> · <a href="https://github.com/bradtraversy/50projects50days">原作</a></p>

<p align="center"><a href="./package.json"><img alt="Vue · 3" src="https://img.shields.io/badge/Vue-3-485366?style=flat"></a> <a href="#练习进度"><img alt="Checklist · 47 of 50" src="https://img.shields.io/badge/Checklist-47%20of%2050-485366?style=flat"></a> <a href="./package.json"><img alt="Build · Vite" src="https://img.shields.io/badge/Build-Vite-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## 第一天 · 展开卡片

打开[第一天的演示](https://projects.huberyyang.site/day01)，点击另一张卡片。新卡片展开，上一张同时收起。哪一段代码决定展开谁？

1. 在 [Vue 组件](src/views/Day01_ExpandingCards/index.vue)里找到 `toggleActive`，看它如何把点击位置对应的卡片标为选中。
2. 在[样式表](src/views/Day01_ExpandingCards/index.scss)中找到对应的类。在本地改一下过渡时长，观察卡片展开的节奏。
3. 从[路由表](src/router.ts)找到下一项练习。

## 练习进度

原清单已勾选 47 项，第 17、37、39 天尚未勾选。勾选状态沿用项目记录，线上演示需逐项另验。

| 日期 | 练习                    | 清单   |
| ---- | ----------------------- | ------ |
| 01   | 展开卡片                | 已勾选 |
| 02   | 进度条                  | 已勾选 |
| 03   | 旋转的导航栏动画        | 已勾选 |
| 04   | 隐藏搜索框工具          | 已勾选 |
| 05   | 模糊加载                | 已勾选 |
| 06   | 滚动动画                | 已勾选 |
| 07   | 分离切换效果            | 已勾选 |
| 08   | 表单输入及动画          | 已勾选 |
| 09   | 音板                    | 已勾选 |
| 10   | 冷笑话                  | 已勾选 |
| 11   | 事件对象按键相关属性    | 已勾选 |
| 12   | 问题折叠卡片            | 已勾选 |
| 13   | 随机选项标签创建        | 已勾选 |
| 14   | 动画导航                | 已勾选 |
| 15   | 自增数字效果            | 已勾选 |
| 16   | 记录喝水效果            | 已勾选 |
| 17   | —                       | 未勾选 |
| 18   | 背景轮播                | 已勾选 |
| 19   | 主题时钟                | 已勾选 |
| 20   | 涟漪按钮                | 已勾选 |
| 21   | 拖拽卡片                | 已勾选 |
| 22   | canvas 画板             | 已勾选 |
| 23   | 加载动画                | 已勾选 |
| 24   | 内容占位符（骨架屏）    | 已勾选 |
| 25   | 响应式导航栏            | 已勾选 |
| 26   | 双向垂直滑块            | 已勾选 |
| 27   | 面包屑消息通知          | 已勾选 |
| 28   | github 搜索（用户简介） | 已勾选 |
| 29   | 双击点赞                | 已勾选 |
| 30   | 自增文字效果            | 已勾选 |
| 31   | 密码生成器              | 已勾选 |
| 32   | 自定义 checkbox         | 已勾选 |
| 33   | 网页便笺                | 已勾选 |
| 34   | 动画倒计时效果          | 已勾选 |
| 35   | 轮播图                  | 已勾选 |
| 36   | 鼠标滑动涟漪            | 已勾选 |
| 37   | —                       | 未勾选 |
| 38   | 移动端导航栏            | 已勾选 |
| 39   | —                       | 未勾选 |
| 40   | 3d 背景图片             | 已勾选 |
| 41   | 验证码输入框 UI         | 已勾选 |
| 42   | 列表筛选                | 已勾选 |
| 43   | 意见反馈 UI             | 已勾选 |
| 44   | 自定义滑块              | 已勾选 |
| 45   | 侧边导航栏              | 已勾选 |
| 46   | 问答框                  | 已勾选 |
| 47   | 简介卡片                | 已勾选 |
| 48   | 随机图片+懒加载         | 已勾选 |
| 49   | 待办清单                | 已勾选 |
| 50   | 捉虫游戏                | 已勾选 |

## 本地运行

在仓库根目录使用 pnpm 11.22.0。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

用 `pnpm lint` 检查代码规范，`pnpm build` 构建，再用 `pnpm preview` 查看产物。

## 原作与参考

本项目用 Vue 改写了 [Brad Traversy 的 50 Projects in 50 Days](https://github.com/bradtraversy/50projects50days)。可对照[原作演示](https://50projects50days.com/)，图标用法另见 [Font Awesome 参考手册](https://www.runoob.com/font-awesome/fontawesome-reference.html)。

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
