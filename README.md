# 官网

`index.html` 是 JustLearn 的官网，静态页面，浏览器直接打开即可。

线上地址：https://justdoswift.github.io/justlearn-site/

## 文件

- `index.html`：整页结构、样式与交互（示例通话、滚动动效）。
- `teacher.webp`：软陶老师，来自 app 的 `TeacherClay` 素材。
- `vendor/gsap.min.js`、`vendor/ScrollTrigger.min.js`：GSAP 3.13.0（滚动动效，本地加载，不依赖外网）。

## 为什么在单独的仓库

主仓库是私有的。GitHub Pages 在免费账户上只对公开仓库开放，所以官网放在
`justdoswift/justlearn-site`，只含这个页面和它的两个静态资源；产品代码仍然私有。

## 更新

改这里的文件，然后推到官网仓库：

```sh
git subtree push --prefix=site https://github.com/justdoswift/justlearn-site.git main
```

## 内容约定

- 首屏就是产品界面：软陶老师、一句话、一颗拨号键。按住「开始通话」可以走一遍示例通话（老师说、孩子插话、挂断出小结），并标注「示例对话，不是实时 AI」。
- 示例对话是本地脚本，不是实时 AI；真实产品里没有「没听懂 / 然后呢 / 我懂了」这三个按钮，它们只是演示插话。
- 不写没有的背书、指标和日期。
- 页面文案与当前产品（拨通电话、老师一直说、孩子随时插话、挂断结束）保持一致。
