# HIW3DPCT 双手交互3D粒子圣诞树 表白祝福
双手交互3D粒子圣诞树 3D Particle Christmas Tree with Two-Hand Interaction
非常感谢你使用我的代码😃😃😃 如果拿去表白兄弟加油 
如果本地不方便我也给大家提供了线上版本：http://2026sdj.xingkf.cn  上传的图片只保留3天时间
# 如果表白成功 恭喜你 接下来要好好的对待自己 和对待他（她）
# 如果表白失败 也没有关系 人生的路还很长 说不定是你的正缘太强了呢？ 请继续向前走
# 手势	图示	效果	稳定判定
握拳	✊	粒子聚合成圣诞树	需连续 5 帧稳定（约 0.15–0.2 秒）
张开五指	🖐	粒子散开成星云	同上
拇指食指捏合	🤏	聚焦画面中央最近的一张照片；再捏一次退出

# HIW3DPCT · 双手交互 3D 粒子圣诞树

> **双手交互 3D 粒子圣诞树** · 3D Particle Christmas Tree with Two-Hand Interaction
> 手势控制 · 照片挂树 · 用来表白的银河级浪漫

<p align="center">
  <img src="docs/hero.png" alt="金雪圣诞 · 粒子圣诞树" width="100%">
</p>

<p align="center">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-r160-000000?logo=three.js&logoColor=white">
  <img alt="MediaPipe" src="https://img.shields.io/badge/MediaPipe-HandLandmarker-0097A7">
  <img alt="WebGL" src="https://img.shields.io/badge/WebGL-2.0-990000">
  <img alt="No Build" src="https://img.shields.io/badge/build-none-brightgreen">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

<p align="center">
  <b>在线体验</b> → <a href="http://2026sdj.xingkf.cn">http://2026sdj.xingkf.cn</a>
  <br>
  <sub>⚠️ 线上版上传的图片只保留 3 天，重要照片请本地跑</sub>
</p>

---

非常感谢你使用我的代码 😃😃😃 如果拿去表白，兄弟加油。

**如果表白成功**，恭喜你 —— 接下来要好好的对待自己，和对待他（她）。

**如果表白失败**，也没有关系。人生的路还很长，说不定是你的正缘太强了呢？请继续向前走。

---

## ✨ 这是什么

一颗由 **8500 个银白光点** 组成的圣诞树，全部由代码程序化生成，没有一张贴图资源。

摄像头一开，你的手就是控制器：

- ✊ 握拳 → 光点聚拢成一棵树
- 🖐 张手 → 整棵树炸开成星云
- 🤏 捏合 → 树上某张照片飞到你面前
- ⭕ **右手比 OK + 左手横划 → 一张一张翻照片**

把自己的照片传上去，挂在树上。圣诞夜把它推到她/他面前，比任何礼物都好使。

<p align="center">
  <img src="docs/focus.png" alt="照片聚焦" width="49%">
  <img src="docs/hand.png" alt="手势识别" width="49%">
</p>

---

## 🎬 开场

一进页面是纯黑幕，点 **点击开始**：

1. 树顶一颗星先亮起
2. 三道银白螺旋光带盘旋上升
3. 光点自下而上，一层层堆成整棵树
4. 画面定格在 **Merry Christmas**
5. 轻点屏幕解除定格，进入可交互状态

<p align="center">
  <img src="docs/intro.png" alt="Merry Christmas 定格" width="100%">
</p>

---

## 🖐 手势操作

### 单手

| 手势 | 图示 | 效果 | 稳定判定 |
|---|---|---|---|
| 握拳 | ✊ | 粒子聚合成圣诞树 | 需连续 5 帧稳定（约 0.15–0.2 秒） |
| 张开五指 | 🖐 | 粒子散开成星云 | 同上 |
| 拇指食指捏合 | 🤏 | 聚焦画面中央最近的一张照片；再捏一次退出 | 按住 350ms 触发 |

### 双手：OK 解锁 + 左手翻照片

| 步骤 | 动作 | 反馈 |
|---|---|---|
| ① 解锁 | **右手**比 OK（拇指食指成圈，其余三指伸直） | 预览框里那只手线条转绿，状态灯显示 `⭕ OK · 翻页已解锁` |
| ② 翻页 | 保持右手 OK，**左手**张开五指横向划过 | `第 2 / 4 张照片` |
| ③ 续期 | OK 手势举着不断刷新，**单次解锁有效期 6 秒** | 状态灯显示 `↔ 左手滑动切换照片` |

- 左手向 **右** 划 → 上一张
- 左手向 **左** 划 → 下一张
- 四张循环，第 4 张再左滑回到第 1 张
- 未聚焦时滑动直接聚焦该照片；已聚焦时镜头保持距离平移换卡，**不会退回全景**
- 比 OK 的那只手不参与滑动，必须**另一只手**，双手同时入镜才触发
- 划动幅度需超过 0.16 倍画面宽度，两次间隔大于 0.62 秒，防连翻

### 键鼠（没摄像头也能玩）

| 操作 | 效果 |
|---|---|
| 拖动 | 旋转视角 |
| 滚轮 / 双指捏 | 缩放 |
| 单击照片 | 聚焦放大；已聚焦时单击空白退出 |
| `W` / `S` | 聚合成树 / 散开星云 |
| `H` | 隐藏 / 显示界面 |
| `Esc` | 退出聚焦 |

---

## 🚀 本地运行

**必须用 HTTP 打开。** 直接双击 `index.html`（`file://`）摄像头调不起来，浏览器只在 `localhost` 或 HTTPS 下允许 `getUserMedia`。

```bash
# 在 index.html 所在目录
python -m http.server 8787
```

然后浏览器打开：

```
http://127.0.0.1:8787/index.html
```

推荐 Chrome / Edge 最新版。首次点“开启手势”会下载约 8MB 的 MediaPipe 手势模型（之后走缓存），网络受限时可以只玩键鼠 + 按钮。

**手怎么放：** 离摄像头 30–60cm，正对镜头，光线充足，手完整入镜，背景别太花。

---

## 🖼 上传照片

点左下 **上传照片**，可选 1–4 张，单张 ≤ 20MB，自动居中裁成正方形并加暖调。

| 情况 | 行为 |
|---|---|
| 选 1–4 张，有空位 | 依次占位，按钮显示 `上传照片 · 2/4` |
| 已有 4 张再上传 | 只取第 1 张，替换最早的那张，提示 `已满 4 张 · 替换第 2 张` |
| 一次选超过剩余空位 | 只加入空位数量，提示 `最多上传 4 张，本次只加入前 N 张` |
| 单张 > 20MB | 自动跳过 |

四张照片在树锥面上按高度均匀环绕分布，聚焦和左手滑动都按 1 → 2 → 3 → 4 的顺序走。

<p align="center">
  <img src="docs/gallery.png" alt="多图效果" width="100%">
</p>

---

## ⚙️ 参数调整

打开 `index.html`，`<script type="module">` 顶部的 `CFG` 就是全部可调项：

```js
const CFG = {
  glow: 8500,          // 粒子数量 ← 想更密就调大，注意低端机性能
  cubes: 440,          // 微正方体（彩球/冰块）
  canes: 200,          // 糖果棍
  photos: 4,           // 照片上限 ← 想多挂几张就改这里
  snow: 1100,          // 飘雪
  dust: 760,
  sparks: 150,
  H: 9.4,              // 树高
  R: 3.75,             // 底部半径
  BLOOM: { strength: 0.6, radius: 0.5, threshold: 0.45 },
  MAX_DPR: 1.8,
};
```

- **`glow`** → 粒子数量。默认 `8500`，4600 更省电，12000 更梦幻但老显卡会掉帧。
- **`photos`** → 图片上限。默认 `4`。改成 6/8 时图集会按 `2×2` 的 `ATLAS` 同步扩容，需同时改 `ATLAS = { cols, rows }` 且保证 `cols * rows >= photos`。
- 改完 `photos` 记得顺手改 `ATLAS`（当前 `{ cols: 2, rows: 2 }`，正好 4 格）。

手势灵敏度在同文件 `detect()` 里：

| 想调整 | 关键字 | 默认 |
|---|---|---|
| OK 解锁时长 | `hand.okUntil = now + 6000` | 6000ms |
| 滑动灵敏度 | `Math.abs(dx) > .16` | 0.16 屏宽 |
| 滑动冷却 | `now - hand.lastSwipe > 620` | 620ms |
| 捏合触发时长 | `now - hand.pinchStart > 350` | 350ms |
| 握拳/张手稳定帧 | `hand.stable === 5` | 5 帧 |

手不灵活就调低 `0.16` 和 `620`，误触发多就调高。

---

## 🌐 部署上线

- 挂 GitHub Pages / Vercel / Netlify / 自己的服务器都行，**纯静态，零构建**，扔上去就能跑。
- **线上必须 HTTPS**，否则摄像头不可用（`http://` + IP 访问的手势功能会直接失败）。
- Three.js、GSAP、MediaPipe 都走 CDN，国内访问不畅时，改 `CFG` 下方的 `HAND_IMPORT_URLS` / `WASM_URLS` / `MODEL_URLS` 换成可用源即可，代码里已内置多源兜底和超时重试。
- 线上版链接：<http://2026sdj.xingkf.cn>（上传图片保留 3 天）

---

## 🧩 技术栈

| 部分 | 用什么 |
|---|---|
| 渲染 | [Three.js](https://threejs.org/) r160 + 自定义 GLSL Shader |
| 后期 | UnrealBloomPass 辉光 + ACES 色调映射 |
| 粒子 | `BufferGeometry` / `InstancedBufferGeometry`，8500 光点 + 440 立方体 + 200 糖棍 |
| 形态过渡 | 顶点着色器内 `mix(position, aNebula, uMorph)`，纯 GPU 插值，零 CPU 拷贝 |
| 手势 | [MediaPipe HandLandmarker](https://developers.google.com/mediapipe)（双手，21 关键点） |
| 动画 | [GSAP](https://gsap.com/) 曲线编排 |
| 纹理 | 全程序化 Canvas 生成（雪花、相纸、星芒、柔光） |

**为什么流畅：** 树形和星云两套坐标都预先写进顶点属性，切换形态只是改一个 uniform，8500 个点不重算；照片用图集 + 实例化平面，4 张图只占 1 个 texture。

---

## 📁 文件结构

```
.
├── index.html          # 全部代码：HTML + CSS + GLSL + JS（单文件，无构建）
├── 操作方式.md          # 详细操作手册
├── README.md
└── docs/               # 截图
    ├── hero.png
    ├── focus.png
    ├── hand.png
    ├── intro.png
    └── gallery.png
```

---

## 🔧 控制台调试 API

不想开摄像头也能验证翻页链路，手势和这套 API 走的是同一个 `cyclePhoto()`：

```js
ChristmasTree.focus(0)      // 聚焦第 1 张
ChristmasTree.next()        // 下一张
ChristmasTree.prev()        // 上一张
ChristmasTree.focusIndex    // 当前第几张（-1 = 未聚焦）
ChristmasTree.exitFocus()   // 退出聚焦
ChristmasTree.setState('nebula')   // 散开星云
ChristmasTree.setState('tree')     // 聚合成树
ChristmasTree.startHand()   // 开启手势
```

---

## ❓ 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| `手势需要 HTTPS 或 localhost 打开` | 用了 `file://` | 起本地 HTTP 服务，或部署到 HTTPS |
| `摄像头权限被拒绝` | 浏览器拒绝 | 地址栏左侧图标 → 允许摄像头 → 刷新 |
| `摄像头被其它程序占用` | 会议软件 / 相机占着 | 关掉后重新点“开启手势” |
| `手势脚本加载失败（网络受限）` | CDN / 模型拉不下来 | 挂代理、换网络，或只用键鼠 |
| OK 手势翻不了页 | 只有一只手入镜 | 双手都要进画面，OK 那只手不参与划动 |
| 手势老是误触发 | 灵敏度太高 | 把 `Math.abs(dx) > .16` 调大 |

---

## 💛 最后

这颗树是银白的，照片是你自己的。

代码拿去随便改，改成粉色、改成生日、改成纪念日，都行。

如果它帮你把话说出口了 —— 记得回来告诉我一声。

<p align="center"><b>Merry Christmas ✦</b></p>
