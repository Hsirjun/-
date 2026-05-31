# 📸 我的作品集

欢迎来到我的在线作品集！这是一个展示视频和图片的平台。

## 🚀 快速开始

### 访问你的作品集
你的作品集已经通过 GitHub Pages 发布，可以通过以下地址访问：
```
https://hsirjun.github.io/-
```

### 上传作品

#### 方法一：通过 GitHub 网页界面上传（推荐）

1. 打开仓库主页：https://github.com/Hsirjun/-
2. 进入 `images` 或 `videos` 文件夹
3. 点击 "Add file" > "Upload files"
4. 选择你的图片或视频文件上传

#### 方法二：通过 Git 命令上传

```bash
# 克隆仓库
git clone https://github.com/Hsirjun/-.git
cd -

# 添加图片（放入 images 文件夹）
mkdir -p images videos
cp your_image.jpg images/

# 添加视频（放入 videos 文件夹）
cp your_video.mp4 videos/

# 提交并推送
git add .
git commit -m "添加新作品"
git push origin main
```

## 📁 文件夹结构

```
.
├── index.html          # 作品集主页
├── README.md          # 说明文档
├── images/            # 图片存放目录
│   └── (添加你的图片)
└── videos/            # 视频存放目录
    └── (添加你的视频)
```

## 📝 支持的文件格式

### 图片
- `*.jpg`, `*.jpeg` - JPEG 格式
- `*.png` - PNG 格式
- `*.gif` - GIF 动画
- `*.webp` - WebP 格式
- `*.svg` - SVG 矢量图

### 视频
- `*.mp4` - MPEG-4 视频
- `*.webm` - WebM 视频
- `*.mov` - QuickTime 视频

## 💡 建议

- **图片优化**：压缩图片以加快加载速度（推荐大小 < 2MB）
- **视频优化**：使用 MP4 格式，分辨率 1080p 或更低
- **命名规范**：使用清晰的文件名，例如 `project-1-screenshot.jpg`

## 🔧 GitHub Pages 配置

你的网站已启用 GitHub Pages，使用以下设置：
- **Source**: Deploy from a branch (main)
- **Branch**: main / (root)

---

**需要帮助？**
- 访问你的仓库：https://github.com/Hsirjun/-
- GitHub Pages 文档：https://pages.github.com
