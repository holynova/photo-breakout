<p align="right"><a href="README.en.md">English</a></p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="破框 Photo Breakout — 照片本地抠像与破框网格编辑器：人物跃出白色分隔线">
</p>

<p align="center">
  <a href="https://xiaosang.cc/photo-breakout/">▶ 在线体验</a>
  ·
  <a href="https://github.com/holynova/photo-breakout">GitHub 仓库</a>
</p>

## 21 秒看破框效果

https://github.com/user-attachments/assets/625d4555-59c4-48a1-aeb9-3b53535531ed

## 三步做一张破框图

<p align="center">
  <img src="./assets/readme/guide-steps.webp" width="100%" alt="三步：原图、绿色蒙版选中人物、人物挡在白色网格前的成品">
</p>

**1. 导入照片**：选一张或多张人像照片。　**2. 调整效果**：识别人物后会直接显示网格，可调格数，也可在「抠图」中修整。　**3. 保存成品**：确认网格效果后，点「导出」。

破框是一款照片本地抠像与破框网格编辑器：打开网页试用示例照片，或跟着三步教程导入自己的照片；浏览器自动识别人像，让人物遮住白色分隔线，做出人物"跃出"网格的效果。横纵格数、线宽、外框都可调，调好导出 PNG。照片全程在本机处理。

## 截图

<table>
  <tr>
    <th align="center">桌面工作台</th>
    <th align="center">手机工作台</th>
  </tr>
  <tr>
    <td align="center" width="76%"><img src="./assets/readme/screenshot-desktop.png" width="100%" alt="桌面工作台：雪山示例照片，红衣人物跃出 3×3 白色网格，右侧是网格调整面板"></td>
    <td align="center" width="24%"><img src="./assets/readme/screenshot-mobile.png" width="100%" alt="手机工作台：同一张示例照片，底部是横格、竖格、线宽、外框内缩控件"></td>
  </tr>
</table>


## 示例

同一张示例照片，不同格数与线宽：

<table>
  <tr>
    <td align="center" width="25%"><img src="./assets/readme/examples/example-4x1.webp" width="100%" alt="3 条竖线（竖 4 × 横 1）示例：人物跃出白色竖线"></td>
    <td align="center" width="25%"><img src="./assets/readme/examples/example-2x2.webp" width="100%" alt="2×2 格示例：人物跃出白色网格"></td>
    <td align="center" width="25%"><img src="./assets/readme/examples/example-4x3.webp" width="100%" alt="竖 4 横 3 格示例：人物跃出白色网格"></td>
    <td align="center" width="25%"><img src="./assets/readme/examples/example-6x4.webp" width="100%" alt="竖 6 横 4 格示例：人物跃出白色网格"></td>
  </tr>
  <tr>
    <td align="center">3 条竖线（竖 4 × 横 1）<br>线宽 3.0 · 外框内缩 6</td>
    <td align="center">2 × 2 格<br>线宽 3.2 · 外框内缩 8</td>
    <td align="center">竖 4 × 横 3 格<br>线宽 2.2 · 外框内缩 5</td>
    <td align="center">竖 6 × 横 4 格<br>线宽 1.8 · 外框内缩 4</td>
  </tr>
</table>

## 功能

- **本地自动抠像**：Google MediaPipe SelfieMulticlass 在浏览器内识别人像（头发、皮肤、衣物、配饰均为前景），人物自动置于白线前面。
- **网格可调**：横格、竖格各自增减（默认 3 × 3）；线宽 0.3–4（默认 1.4）；外框内缩 1–18（默认 6）。
- **画笔修整**：涂抹照片，标记挡住白线的位置；也支持键盘修整。
- **多张导入**：一次导入多张照片，在本机历史中切换；历史保存在当前浏览器。
- **导出 PNG**：长边最高 1800 像素。
- **三步教程**：内置示例照片与三步引导，第一次打开就能上手。

## 隐私与性能

- 照片和蒙版都在本机处理，历史保存在当前浏览器；清除网站数据会移除历史。
- 首次打开自选照片时加载 MediaPipe 模型及运行库（模型约 16 MB，之后走浏览器缓存）；只在需要抠像时加载，不随页面加载。
- Umami 记录页面访问和分享工具操作。

## 本地运行

```bash
npm ci
npm run dev
```

检查：`npm run check`（语法检查 + 构建）。

## 技术

- 零框架：原生 HTML/CSS/JavaScript；MediaPipe Tasks Vision（`@mediapipe/tasks-vision` 0.10.32）CPU 推理，工作图最长边 512 像素。
- 模型：Google MediaPipe SelfieMulticlass 256×256 float32，Apache 2.0，见 `public/model/SOURCE.txt`；运行库同样 Apache 2.0。
- 截图中的测试照片由 ImageGen 生成。

```
public/index.html   入口
src/app.js          编辑器：网格、画笔、历史、导出
src/segment.js      MediaPipe 人像分割
src/history.js      本机历史
src/share.js        分享
src/download.js     PNG 导出
public/model/       SelfieMulticlass 模型（约 16 MB）+ 授权说明
public/sample/      示例照片与引导图
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=holynova/photo-breakout&type=Date)](https://www.star-history.com/#holynova/photo-breakout&Date)
