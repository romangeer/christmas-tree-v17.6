# Grand Luxury Tree v17.6.5 🎄

单文件 HTML 圣诞树：Three.js 粒子树 + MediaPipe 手势控制 + 照片相册，桌面/手机自适应。

原项目来源：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（从飞书文档代码抓取并修复）。

## 访问

部署在 GitHub Pages 后打开：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

需要：允许摄像头权限（手势控制用）、能访问 jsdelivr CDN（three / mediapipe / Google Fonts）。

## 本地运行

不能直接双击 `file://` 打开（摄像头需要安全上下文），起个静态服务器：

```bash
python -m http.server 8123 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8123/index.html
```

## 操作

- 手势：张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片（需摄像头，距离 20–30cm、光线充足）
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转
- 鼠标：拖动标题栏、滑块调节密度与雪花
- 手机：底部 5 键工具条（聚合 / 散开 / 抓图 / 镜头 / 设置），单指拖动旋转，双指捏合缩放

## 文件

- `index.html` —— 完整单文件应用（HTML + CSS + JS 全在内）
