# Barry · Personal Site

个人网站(WebGL 沉浸式开场 + 玻璃画廊 + 详情粒子水波 + 联系页)。
纯静态单文件,无构建,无依赖。Three.js 经 CDN importmap 加载;字体经 Google Fonts。

## 运行(本地)

```bash
cd webgl-gallery-mvp
python3 -m http.server 8910
# 浏览器打开 http://127.0.0.1:8910
```

## 部署到 Vercel

无需 `vercel.json`,Vercel 会识别为静态站点。两种方式:

**A. CLI**
```bash
npm i -g vercel
cd webgl-gallery-mvp
vercel        # 第一次会问 setup,一路回车;之后 vercel --prod 上线
```

**B. GitHub + Vercel Dashboard**
1. `git init && git add . && git commit -m "init"`
2. push 到 GitHub 仓库
3. Vercel → New Project → Import → 选这个仓库 → Deploy(默认配置即可)

## 文件结构

```
.
├── index.html              # 主源码(就这一个文件)
├── assets/
│   ├── product-01.jpg      # 产品封面占位图
│   └── wechat-qr.png       # 末页右下角二维码(纯黑白)
├── .gitignore
└── README.md
```

## 备份

本地保留了若干 `index.backup-*.html`(已在 .gitignore 里排除,不会上传)。
回滚:`cp index.backup-XXXXXX.html index.html` 即可。
