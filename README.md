# HIW3DPCT 双手交互3D粒子圣诞树 表白祝福
双手交互3D粒子圣诞树 3D Particle Christmas Tree with Two-Hand Interaction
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

## 💛 最后

这颗树是银白的，照片是你自己的。

代码拿去随便改，改成粉色、改成生日、改成纪念日，都行。

如果它帮你把话说出口了 —— 记得回来告诉我一声。

<p align="center"><b>Merry Christmas ✦</b></p>
