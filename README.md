# 冬夜星树 · Winter Star Tree

基于 WebGL2 与 Three.js 构建的纯前端 3D 冬夜圣诞树交互舞台。包含五幕式电影级开场运镜、4x MSAA 抗锯齿与 HDR 泛光渲染、冰湖实时镜面与微晶高光倒影、双向流光螺旋轨道，以及多项可互动的隐藏星愿彩蛋。

## ✨ 核心特性

- **电影级开场与丝滑惯性**：4.8 秒五幕式运镜（夜幕苏醒 → 自下而上点亮树灯 → 双向流光攀升与星盘展开 → 树顶伯利恒星冠绽放 → 星尘升起与 HUD 渐现），支持空格键/按钮无级阻尼暂停与恢复。
- **高精抗锯齿与真实光影**：WebGL2 `alphaToCoverage` 松针边缘抗锯齿、4x MSAA `HalfFloatType` 后处理管线、`UnrealBloomPass` 泛光、冰湖实时 `Reflector` 镜面反射与粗糙冰面高光拖尾。
- **零外部依赖运行**：内置打包好的 `vendor/winter3d.min.js`，同时提供开箱即用的离线单文件版本 `standalone/winter-tree.html`。

## 🚀 快速运行

### 方式一：本地静态服务 / 源码版
直接在项目根目录启动任意静态服务器后访问 `index.html`（或直接用现代浏览器打开）：

```bash
python -m http.server 8765
# 浏览器访问 http://localhost:8765/index.html
```

### 方式二：离线单文件版
直接用现代浏览器双击打开 `standalone/winter-tree.html`，无需网络或本地服务器即可运行。

## 🎮 交互与隐藏彩蛋

- **基础操作**：
  - 鼠标左键拖拽旋转视角，滚轮缩放（开场期间拖拽/缩放会立即接管镜头）。
  - 点击右下角「暂停旋转」或按 `Space` 键平滑减速暂停 / 恢复。
  - 点击右下角「重播开场」或按 `R` 键重播开场动画。
- **隐藏互动彩蛋**：
  - **星冠祈愿签**：轻触树顶金色星冠（或双击圣诞树），触发星尘礼花、流星与冬夜星愿祝福签；在签内写下专属心愿并放飞星灯抵达树顶后，心愿会化作 3D 发光祝语环绕星树并映入冰湖。
  - **极光盛典 & 远方流光祝语**：连续轻触树顶星冠 **3 次**（或键盘直接输入 `wish` / `xmas` / `star` / `aurora`），唤醒北极光、流星雨与 6 道从远山夜空漂浮而来的 3D 发光书法祝语，真实照亮沿途松枝并在冰面投下倒影。
  - **树身风铃光澜**：轻触圣诞树任意位置，彩灯会沿触点向四周荡开暖金涟漪。
  - **夜空许愿流星**：轻触夜空任意处，召唤划过天际的弧线流星。

## 📁 目录结构

```text
winter-star-tree/
├── index.html                  # 主舞台页面与完整 3D 场景逻辑
├── styles.css                  # HUD、祝福签与视觉样式
├── README.md                   # 项目说明（GitHub 开源主页）
├── README.txt                  # 中文简明使用说明
├── LICENSE                     # GPL-3.0 开源协议
├── standalone/
│   └── winter-tree.html        # 单文件离线完整版
└── vendor/
    ├── winter3d.min.js         # Three.js 及后处理精简打包版
    └── THREE-LICENSE.txt       # Three.js MIT 许可证
```

## 📄 开源协议

本项目基于 [GNU General Public License v3.0 (GPL-3.0)](./LICENSE) 开源。渲染引擎基于 [Three.js](https://threejs.org/)（[MIT License](./vendor/THREE-LICENSE.txt)）。
