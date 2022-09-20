![logo](https://www.qblog.cc/images/common/logo.png)

## 使用

新建一个空白文件夹，名称自定义进入空白文件夹，新建 `package.json`输入以下脚本配置
```
{
  "scripts": {
    "blog:dev": "vuepress dev",
    "blog:build": "vuepress build",
    "deploy": "sh deploy.sh"
  }
}
```

运行
```
npm i vuepress-theme-qblog -D
```

OR
```
yarn add vuepress-theme-qblog -D
```

在项目根目录创建一个 `.vuepress` 文件夹，新建一个 `config.js` 文件，输入以下示例
```js
module.exports = {
    title: 'San‘qi Blog',
    description: '坚持是对平庸最好的打击！',
    head: [
        ['link', {rel: 'icon', href: '/logo.png'}],
    ],
    theme: 'vuepress-theme-qblog',
    dest: 'dist',
    themeConfig: {
        blogTitle: "San' qi",
        nav: [
            {
                text: '圈儿',
                icon: 'ri-edit-circle-line',
                link: '/circle'
            },
            {
                text: '友链',
                icon: 'ri-link',
                link: '/link'
            },
            {
                text: '关于',
                icon: 'ri-at-line',
                link: '/about'
            },
        ],
        category: [
            {
                text: "经验分享",
                link: "experience"
            },
            {
                text: "闲聊杂谈",
                link: "gossip"
            }
        ]
    }
}
```

在项目根目录创建 `_post` 文件夹，在文件夹内创建 `test.md` 文件，输入以下示例（注意删除注释）
```
---
// 文章发布日期
date: 2022-09-06
// 文章标题
title: VuePress 魔改 Nprogress 进度条为胶囊状
// 文章分类
category: experience
// 文章略缩图（显示在首页及文章页头部，完整图片地址为 `你创建的文件夹\.vuepress\public\images\631f1ecef211d.webp`）
cover: /images/631f1ecef211d.webp
// 文章标签
tags: 

- VuePress
- Nprogress

---

### 这是一个测试三级标题

这是测试内容
```

运行 `yarn` OR `npm i` 安装依赖

运行 `yarn dev` OR `npm run dev` 预览