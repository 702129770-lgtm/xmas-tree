# 怎么变成一条能发给她的链接

> 先说结论：**Gitee Pages 已经不能用了**。Gitee 官方在 2024 年 5 月下线了 Pages 功能（帮助页 <https://gitee.com/help/articles/4228> 直接写「功能已下线」），沿用旧教程只会白等实名审核。
>
> 这台机器实测：`app.netlify.com` 打不开、`vercel.com` 响应 12 秒（CLI 登录直接 `fetch failed`），所以自动部署跑不通。
>
> 下面三个方案国内都能秒开，按省事程度排序。

---

## 方案 1：腾讯云 EdgeOne Pages（推荐，免费、免备案、国内直连）

实测这台机器打开 `edgeone.ai` 只要 **0.23 秒**。

1. 打开 <https://edgeone.ai/pages>，用微信 / QQ 扫码登录
2. 点「新建项目」→ 选择 **直接上传（Direct Upload）**
3. 把本文件夹整个拖进去（或拖 `xmas-tree-gift.zip`）
   - 切记 `index.html` 要在**根目录**，不要再套一层文件夹
4. 部署完成后会给你一个 `https://xxx.edgeone.app` 的地址

拿到地址后，直接发：

```
https://xxx.edgeone.app/?to=张倩小宝见
```

## 方案 2：腾讯云 CloudBase 静态网站托管（免费额度，需实名）

1. <https://tcb.cloud.tencent.com> 微信扫码登录，创建环境（选按量计费，个人用量基本为 0）
2. 左侧「静态网站托管」→「上传文件」→ 选 `xmas-tree-gift.zip`，勾选**自动解压**
3. 默认域名形如 `https://xxx.tcloudbaseapp.com/`，直接可访问

## 方案 3：GitHub Pages（不用备案，但国内速度看运气）

1. 新建一个 **Public** 仓库，名字随意，比如 `xmas-tree`
2. 仓库页「Add file → Upload files」，把文件夹里的所有内容拖进去（GitHub 支持整个文件夹拖拽，会保留 `vendor/three/...` 目录结构）
3. `Settings → Pages → Source: Deploy from a branch → main / (root) → Save`
4. 一两分钟后访问 `https://你的用户名.github.io/xmas-tree/`

---

## 上传包里有什么

```
index.html      成品页面（55KB）
vendor/         本地化的 three.js，10 个文件 1.2MB（不联网也能渲染）
README.md       项目说明
```

压缩包总共 **278KB**，解压后约 1.3MB。

## 换文案 / 换名字

不用重新打包，两种方式：

1. **URL 参数**（最快）：`?to=小名` 会覆盖页面上的称呼
2. **改文件**：搜 `index.html` 里的 `var HER =` 和 `var LINES =`，改完重新上传

## 上传之后自测三件事

- [ ] 手机竖屏打开，整棵树在屏幕里，不用手动缩放
- [ ] 底部那句「去年的圣诞愿望是你，今年你就在。」会一个字一个字打出来
- [ ] 右下角 ♪ 点一下有八音盒版 Jingle Bells（浏览器要求先点一次才出声）
