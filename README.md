# 学习中心 · 四科闯关（study.bingxue2026.com）

单文件静态网页，无后端、无外部依赖。题库：语文 3356 · 英语 4572（Power Up 2 620 + 通用分级 3952）· 天文 445 · 地理 447，合计 **8820 题**。

## 仓库里放什么

```
index.html     ← 唯一必需文件（就是本地的 学习中心.html）
_headers       ← 可选，控制缓存，防止更新后浏览器还开旧版
README.md      ← 本文件
```

## 怎么更新

1. 在 `E:\古诗词学习` 里改题库（`_data\*.json`）→ `node _build\build.js` 重建 `学习中心.html`
2. 把新的 `学习中心.html` 复制到本目录时改名 `index.html`
3. commit + push 到 GitHub → Cloudflare Pages 自动重建（约 1 分钟）
4. 手机上 Ctrl+F5 / 重开标签页验证

## 部署参数（Cloudflare Pages）

- Framework preset：**None**
- Build command：**留空**
- Build output directory：**`/`**
- Custom domain：**study.bingxue2026.com**

## 注意

- 错题本/成绩存在浏览器 `localStorage`，换浏览器或清缓存会丢，这是设计如此（不需要账号）。
- 必须用 http(s) 打开；`file://` 双击打开时部分浏览器不给存 localStorage。
- 页面无任何外链，断网也能玩（除"读题"语音依赖系统 TTS）。
