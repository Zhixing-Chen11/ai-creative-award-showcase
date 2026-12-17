# AI创意应用科普挑战赛 · 获奖作品展

公开访问地址：<https://zhixing-chen11.github.io/ai-creative-award-showcase/>

这是「AI创意应用科普挑战赛」获奖名单与作品展示页，采用纯静态页面实现，不依赖后端或第三方框架。

## 展示内容

- 一等奖 2 件、二等奖 3 件、三等奖 4 件、优秀奖 3 件，共 12 件获奖作品；
- 每张作品卡片可点击，在新窗口打开参赛者提交的作品链接；
- 页面仅展示姓名、作品名称与作品链接，不包含学号、班级、联系电话等个人信息。

## 维护方式

直接修改 `index.html` 中对应的获奖者卡片即可。卡片结构如下：

```html
<a class="work-card" href="作品链接" target="_blank" rel="noopener noreferrer">
  ...
  <h4 class="winner-name">姓名</h4>
  <p class="work-title">作品名称</p>
  ...
</a>
```

`og-cover.png` 为社交平台分享封面。作品链接由参赛者提供，版权归各创作者所有。

## 给 WorkBuddy 部署

- 部署包直链：<https://zhixing-chen11.github.io/ai-creative-award-showcase/ai-creative-award-showcase-workbuddy.zip>
- 部署说明：<https://zhixing-chen11.github.io/ai-creative-award-showcase/WORKBUDDY_DEPLOY.md>
- 页面源码：<https://zhixing-chen11.github.io/ai-creative-award-showcase/index.html>
