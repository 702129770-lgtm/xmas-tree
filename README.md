# 🎄 给她的圣诞树 · 一条链接就能看

一个打开即看的 3D 粒子圣诞树贺卡。没有启动页、没有摄像头授权、没有按钮墙，打开就是树、星空、飘雪，加上她的名字和一行一行打出来的话。

灵感与渲染底座来自开源项目 [electronicminer/grand-luxury-tree](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（MIT 风格个人使用授权），本次做了这些改造：

| 改动 | 说明 |
| --- | --- |
| 依赖本地化 | three.js 从 jsdelivr CDN 搬到 `vendor/`，国内弱网也能打开 |
| 移除手势 AI | 不再加载 MediaPipe 的 ~5MB 模型，首屏更快 |
| 移除第三方统计 | 去掉 mapmyvisitors / 不蒜子，不往外发请求 |
| 竖屏自适应 | 手机一屏装下整棵树，不再是桌面版硬裁 |
| 专属化 | 标题、情话打字机、署名、八音盒版 Jingle Bells |

---

## 一、改名字和情话

打开 `index.html`，搜 `var LINES` 和 `var HER`，就在文件末尾那段 `<script>` 里：

```js
var HER = (qs.get('to') || '').trim().slice(0, 16) || '宝贝';   // 默认称呼
var LINES = [
  '这棵树上的每一盏灯，都是我没说出口的喜欢。',
  '去年的圣诞愿望是你，今年它站在我面前了。',
  '雪会停，灯会灭，我在。',
  'Merry Christmas，' + HER + '。'
];
var SIGN = '—— 想陪你过每一个圣诞的人';
```

更省事的办法：不用改文件，链接后面加 `?to=小名` 就行，例如
`https://你的域名/?to=小美`，页面标题会自动变成「给 小美 的圣诞树」。

---

## 二、变成一条链接（三选一，都是免费）

### 方案 A：Netlify Drop（最快，30 秒，推荐）

1. 把整个 `xmas-tree` 文件夹拖进 <https://app.netlify.com/drop>
2. 等它转完，会给你一个 `https://xxx.netlify.app` 的地址
3. 在网址后面加 `?to=小名`，把这条发给她

想改网址前缀：站点设置里 `Site configuration → Change site name`。

### 方案 B：Vercel

```bash
npx vercel --prod
```

首次会让你在浏览器登录一次（GitHub / 邮箱都行），之后每次 `npx vercel --prod` 都是同一条地址。

### 方案 C：GitHub Pages

```bash
git init && git add . && git commit -m "gift"
gh repo create xmas-tree --public --source=. --push
```

仓库 `Settings → Pages → Source: GitHub Actions / main 分支`，
地址形如 `https://你的用户名.github.io/xmas-tree/`。

> 国内访问速度：Netlify ≈ Vercel > GitHub Pages，三者都需要一点点网络运气；如果她有稳定的梯子就无所谓，否则建议放到自己的服务器或对象存储（OSS / COS 静态网站）。

---

## 三、本地预览

因为用了 ES Module，必须走 HTTP，不能双击打开：

```bash
python -m http.server 8766
# 浏览器打开 http://127.0.0.1:8766
```

---

## 四、她打开之后能做什么

- **拖拽 / 划动**：转树
- **点一下**：镜头聚焦到某个装饰
- **双击**：树炸开成星云，再双击聚合回来
- **右下角 ♪**：八音盒版 Jingle Bells（浏览器要求先点一下才出声，这是正常的）

---

## 目录

```
index.html          成品页面（单文件逻辑）
vendor/three/       本地化的 three.js（10 个文件，1.2MB）
README.md
```

License: 个人使用 / 二创请保留原作者署名（electronicminer / wp）。
