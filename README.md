# 翁一涵个人作品集｜GitHub Pages 发布包

本发布包包含网页和全部视频资源。请保持目录结构，不要只上传 `index.html`。

## 文件结构

```text
portfolio/
├── index.html
├── README.md
└── assets/
    └── videos/
        ├── 01-adobe-animate-future-smart-life.mp4
        ├── 02-adobe-animate-help-each-other.mp4
        ├── ...
        └── 16-shortfilm-chinese-commercial.mp4
```

## 第一次发布

1. 下载 ZIP 并在 Mac 上双击解压。
2. 使用 GitHub Desktop 登录 GitHub。
3. 在 GitHub Desktop 选择 `File → Clone Repository`，克隆你的作品集仓库。
4. 在 GitHub Desktop 选择 `Repository → Show in Finder`，打开电脑里的仓库文件夹。
5. 将本发布包里的 `index.html`、`README.md` 和整个 `assets` 文件夹复制到仓库根目录。
6. 回到 GitHub Desktop，在左下角 Summary 输入提交说明，例如 `Publish portfolio`。
7. 点击 `Commit to main`，再点击 `Push origin`。
8. 在 GitHub 仓库的 `Settings → Pages` 中设置 `Deploy from a branch`、`main`、`/(root)`，保存。

## 已经发布过，想更新网页

不需要创建新仓库，也不需要更换网站网址：

1. 下载并解压最新发布包。
2. 在 GitHub Desktop 选择 `Repository → Show in Finder`，打开已有的本地仓库。
3. 用最新发布包里的 `index.html` 替换仓库里的旧 `index.html`。
4. 用最新发布包里的 `assets` 文件夹替换仓库里的旧 `assets` 文件夹（建议先删除旧 `assets`，再复制新 `assets`，避免留下已删除的旧视频）。
5. 回到 GitHub Desktop，输入提交说明，例如 `Improve iPhone mobile layout`。
6. 点击 `Commit to main`，然后点击 `Push origin`。
7. GitHub Pages 会从原来的 `main` 分支根目录重新部署，原网址保持不变。手机 Safari 若仍显示缓存页面，可重新载入或开一个私人浏览标签检查。

## 注意

- `README.md` 是文字说明文件，不是网站程序；上传与否不会改变网页显示。
- 图片、海报和摄影照片直接内嵌在 `index.html` 中。
- 视频单独放在 `assets/videos/`，网页通过相对路径读取。只下载或单独上传 `index.html`，视频就无法播放。
- 请不要改动 `assets` 和 `videos` 文件夹名称，也不要移动 MP4 文件。
- 本包内的 `index.html` 与所有 MP4 文件均小于 GitHub 网页上传单文件限制 25 MiB。

## 本次 iPhone 优化

- 手机首页头像背景调整了裁切位置；
- 奖项列表手机端默认折叠并可展开；
- 视频全部视图调整为紧凑网格，各分类调整为封面在左、介绍在右；
- 视频与视觉设计预览弹窗居中显示；
- 摄影大图查看器的箭头垂直居中，最后一张提示放在屏幕中间；
- 联系方式手机端改为纵向排列，LinkedIn 独占最后一行；
- 莱斯特摄影书手机端恢复双页阅读，竖屏显示横屏阅读提示，横屏放大双页。
