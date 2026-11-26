# 剪纸风 · 收益证据墙（视觉精修版） / PaperEvidenceWallPro

基于 Remotion 实现的毛毡与剪纸拼贴风开场动效，包含多国仿真纸币、撕纸毛边、「待查」红章、垂直滚轮数字计数、手绘趋势线、3D 案例拍立得与前景虚化景深效果。

## 规格

- 分辨率：`1920 × 1080`
- 帧率：`30 fps`
- 时长：`180 帧`（6 秒）

## 快速开始

```bash
npm install
npm run studio
```

## 渲染输出

```bash
npm run render
```

## 可配置参数（`PaperEvidenceWallProProps`）

- `shot?: 'amount' | 'responses' | 'photo-board'`：单独渲染某一段镜头，不传则渲染完整 6 秒合集
- `badge?: string`：顶部标签文字
- `title?: string`：主标题文案
- `highlightWord?: string`：标题高亮关键词
- `finalAmount?: number`：滚动目标金额
- `photos?: readonly string[]`：拍立得展示图路径列表（默认读取 `public/paper-evidence-pro/photo-1.jpg` ~ `photo-6.jpg`）
