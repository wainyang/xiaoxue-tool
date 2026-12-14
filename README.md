# 实用网页工具合集 (Web Tools)

纯静态 HTML/JS 网页工具合集，无需后端服务器，可直接部署到 **GitHub Pages**、Cloudflare Pages 或本地打开使用。

## 目录结构

```text
web-tools/
├── index.html                  # 工具合集导航首页
├── README.md                   # 项目说明
├── .gitignore                  # Git 忽略文件
└── tools/
    └── hanzi-dictation.html    # 汉字拼音田字格默写生成器
```

## 已收录工具

1. **汉字拼音田字格默写生成器**（`tools/hanzi-dictation.html`）
   - 输入汉字自动标注拼音与四线三格（支持点击手动修改多音字读音）
   - 第一个田字格为红色示例字，后面可自定义 1–11 个空白田字格
   - 支持紧凑省纸排版、多档方格尺寸、多种标准楷体/手写字体
   - 支持导出 2480×3508 高清 A4 图片（PNG）与 A4 排版 PDF

## 如何上传到 GitHub 并开启在线访问

1. 在 GitHub 新建一个仓库（例如 `web-tools`）。
2. 将本目录下的所有文件上传（或 `git push`）到仓库根目录。
3. 进入仓库 **Settings → Pages**，将 Source 设为 **Deploy from a branch**，Branch 选择 `main` / `/ (root)` 并保存。
4. 等待约 1 分钟，即可通过 `https://<你的用户名>.github.io/web-tools/` 在手机或电脑上直接使用。

## 如何添加新工具

1. 将新的单文件网页工具放入 `tools/` 目录（例如 `tools/my-tool.html`）。
2. 打开 `index.html`，在 `TOOLS` 数组中按格式追加一条工具配置即可自动显示在首页。
