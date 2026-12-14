# 小学生学习网页工具合集 (Web Tools)

纯静态 HTML/JS 网页工具合集，无需后端服务器，可直接部署到 **GitHub Pages** 或本地打开使用。

## 目录结构

```text
web-tools/
├── index.html                        # 工具合集导航首页（含分类筛选与搜索）
├── README.md                         # 项目说明
├── .gitignore                        # Git 忽略文件
└── tools/
    ├── hanzi-dictation.html          # 汉字拼音田字格默写生成器
    ├── math-practice.html            # 小学生口算题卡生成器
    ├── english-words.html            # 小学英语单词四线三格默写卡
    ├── multiplication-table.html     # 九九乘法口诀互动练习
    └── homework-checklist.html       # 小学生每日作业打卡与专注钟
```

## 已收录工具（5 款）

1. **汉字拼音田字格默写生成器**（`tools/hanzi-dictation.html`）：自动注音、四线三格、红色示例字、自定义空白格、标准楷体与手写体、A4 图片/PDF 导出。
2. **小学生口算题卡生成器**（`tools/math-practice.html`）：10/20/100 以内加减乘除、自动生成答案页、A4 图片/PDF 导出。
3. **小学英语单词四线三格默写卡**（`tools/english-words.html`）：四线三格描红、看中默英/看英写中、点击朗读发音、A4 图片/PDF 导出。
4. **九九乘法口诀互动练习**（`tools/multiplication-table.html`）：点读口诀表、遮罩背诵自测、10 题趣味闯关。
5. **小学生每日作业打卡与专注钟**（`tools/homework-checklist.html`）：学科任务打卡、星星进度条、专注倒计时、支持打印打卡表。

## 部署到 GitHub Pages

1. 将本目录文件推送至 GitHub 仓库（如 `web-tools`）。
2. 进入仓库 **Settings → Pages**，Source 选择 **Deploy from a branch**，Branch 选择 `main` / `/ (root)` 并保存。
3. 等待约 1 分钟，即可通过 `https://<你的用户名>.github.io/web-tools/` 在手机或电脑上使用。
