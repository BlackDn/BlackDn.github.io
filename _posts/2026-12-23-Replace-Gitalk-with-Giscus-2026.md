---
layout: post
title: Giscus 评论：Gitalk 替代方案
subtitle: 从 Gitalk 迁移至 Giscus
date: 2026-12-23
author: BlackDn
header-img: img/21mon1_06.jpg
catalog: true
tags:
  - Blog
  - Jekyll
  - Giscus
  - Tutorial
---

# Giscus 评论：Gitalk 替代方案

## 前言

还记得我们之前给博客添加了 **Gitalk** 的评论系统嘛： [博客优化：添加 Gitalk 评论](../2025-09-05-Blog-Gitalk-Comment-2025)  
但是使用 Gitalk 有几个痛点，比如要把 OAuth token 明文存放在 config 文件中；比如要手动进入文章页触发 Issue 评论（虽然这点通过 GitHub Action 自动化解决了）  
思来想去还是打算改用 Giscus，依旧开源，依旧免费  
本文就介绍一下 **Giscus** 以及从 Gitalk 迁移的注意事项。

## Giscus 简介

**Giscus** 是一个基于 **GitHub Discussions** 实现的开源评论系统（Gitalk 是基于 **Issue**，两者有点相似之处），可以让静态博客拥有评论、回复和点赞功能，而不需要自己搭建数据库或后端服务。

- 官方文档及配置手册：[giscus.app](https://giscus.app/zh-CN)  
- 代码仓库：[Giscus in GitHub](https://github.com/giscus/giscus?utm_source=chatgpt.com)

当我们启用 Giscus 时，文章对应位置会加载 **Giscus JavaScript**，即评论区的 UI 界面。然后根据文章 `URL` 或 `Pathname` （具体取决于配置设定），在 GitHub Discussions 中查找对应的 Discussion，其中的内容就是评论的内容。  
如果没有找到，则说明当前文章还没有对应的 Discussion，Giscus 会在有人首次发表评论或 Reaction 时自动创建 Discussion。这点比 Gitalk 好，至少不需要自己手动创建了。
与 Gitalk 类似，用户需要 GitHub 授权后才能发表评论和互动，减少无效评论和恶意刷评的情况。

在 Giscus 的架构中：

- 博客只需要公开的仓库 ID、Discussion Category ID 等配置。Giscus 服务负责处理 GitHub API 交互。
- 读者通过 GitHub OAuth 流程授权评论。不需要把 OAuth Client Secret 放到你的博客前端。

因此，我们不需要在 `_config.yml` 中保存 GitHub OAuth Client Secret，这也有效解决了 Gitalk 1.x 的痛点。

## 启用 Giscus

具体方法在官方文档及配置手册中都已提及：[giscus.app](https://giscus.app/zh-CN)    
这里我们简单说一下，首先需要做一些前期准备：

1. 和 Gitalk 类似，需要一个**公开（public）的仓库** 存放评论内容。当然也可以选择之前的 Gitalk 的仓库，方便之后做迁移。
2. 为上面选定的仓库安装 [giscus Github App](https://github.com/apps/giscus)
3. 在仓库中启用 giscus：`Repo Settings -> GitHub Apps -> Configure giscus`

### 获取 Giscus 配置

还是在配置手册中：[giscus.app](https://giscus.app/zh-CN)      

1. 在仓库部分输入上面给 Giscus 选定的仓库名
2. 选择文章页面和 Giscus 仓库的 Discussion 的映射关系，如 `pathname` （文章页面的 `pathname` 和 Discussion 的名称相同，如`/2026-09-20-Tool-Calling-Intro-2026`），或 `url`（文章页面的完整 url 作为 Discussion 名称），或者 文章标题（页面的 `<title>` 标签）等。
3. 选择 Discussions 所在的分类，推荐使用**公告（Announcements）** 。Discussion 有很多分类，如 **General**，**Ideas**，**Announcements**，**Q&A** 等， 其中 **Announcements** 只能由仓库 Owner 和 Giscus Bot 创建，避免普通用户随意创建 Discussion。当然也可以通过 `Discussions → Categories → New category` 创建一个基于 **Announcements** 的新类别作为区分。
4. 建议勾选 “只搜索该分类中的 discussion”
5. 选择一些特性，如启用 Reaction、输出元数据（meta data）、将评论区放在文章上方等功能，可以按需启用。初次使用建议只启用 Reaction。
6. 主题（Theme）选择，即评论区的 UI 样式。默认为**用户偏好的色彩方案（Preferred color scheme）**，即评论区跟随系统开启夜间模式。注意如果博客网站本身没有夜间模式，不建议选择这个。

最后在配置手册下方会动态生成一个 JS 配置文件内容，大致像这样：

```javascript
<script src="https://giscus.app/client.js"
        data-repo="[仓库名]"
        data-repo-id="[仓库 ID，会自动获取]"
        data-category="[分类名，如 Announcements]"
        data-category-id="[分类 ID，会自动获取]"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="zh-CN"
        crossorigin="anonymous"
        async>
</script>
```

上面配置错了也没关系，这个配置文件内容我们可以随时修改。

### 将 Giscus 添加至博客页面

添加文件：`/_includes/giscus.html`，把上面生成的配置贴进去：

```html
<script src="https://giscus.app/client.js"
        data-repo="BlackDn/Blog-Comment-Repo"
        data-repo-id="R_kgDOLeeg3Q"
        data-category="Blog Comments"
        data-category-id="DIC_kwDOLeeg3c4DOFCL"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="zh-CN"
        crossorigin="anonymous"
        async>
</script>
```

然后在需要出现评论区的位置引入，比如将 `/_layouts/post.html` 中之前 Gitalk 的内容换成 Giscus 的：

```html
        <!--Gitalk评论start  -->
        {% if site.gitalk.enable %}
        ......
        {% endif %}
        <!-- Gitalk end -->
        
        ⬇️
        
        <!-- Giscus Comment -->
        {% include giscus.html %}
```

## 将 Gitalk 内容迁移至 Giscus

如果你也和我一样是从 Gitalk 转到 Giscus，那么我们会想把之前 Gitalk 的历史评论给迁移到 Giscus。好在 GitHub 支持将仓库的 Issue 转为 Discussion，在 Issue 右下角有一个 `Convert to Discussion` 。迁移的时候注意选择之前给定的 Discussion 类别  

![Convert to Discussion](https://s41.ax1x.com/2026/12/25/pukUsKJ.png)

因为我们之前配置选的是 `path`，即通过文章页面的相对路径名来实现文章和评论的映射绑定，所以要确保 Discussion 的标题和文章路径名一致。  
比如 `https://blackdn.github.io/2026-09-16-LLM-Structured-Outputs-2026/` 文章对应的 Discussion 标题为 `2026-09-16-LLM-Structured-Outputs-2026/ `

![Discussion Title](https://s41.ax1x.com/2026/12/25/pukUDv4.png)


## Giscus 加载评论区

在页面加载的时候，通过我们的配置，Giscus 客户端会在对应位置创建一个独立的 `iframe` 容器，并加载自己的前端应用，对应  `https://giscus.app/_next/static/chunks/framework-xxxx.js` 的 `GET` 方法。  
随后会通过 API 获取对应的 **GitHub Discussion**，比如：

```
https://giscus.app/api/discussions?repo=BlackDn%2FBlog-Comment-Repo&term=2026-09-16-LLM-Structured-Outputs-2026%2F&category=Blog+Comments&number=0&strict=false&last=15
```

因为 Discussion 所在的仓库时 public 的，因此可以直接获取其内容。甚至可以在 Terminal 直接 curl 上述 url。  

也是因此，Giscus 评论区依赖外部的 Giscus 服务，因此正常加载需要满足两个条件：

1. **网络连接正常**：用户的浏览器能够访问 `giscus.app`，包括加载 `client.js`、iframe 页面和相关 API。
2. **Giscus 服务正常运行**：Giscus 的前端应用及其 API 服务能够正常响应请求。

## 参考

1.  [giscus.app](https://giscus.app/zh-CN)  
2. [Giscus in GitHub](https://github.com/giscus/giscus?utm_source=chatgpt.com)
3. [Enabling or disabling GitHub Discussions for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository)
