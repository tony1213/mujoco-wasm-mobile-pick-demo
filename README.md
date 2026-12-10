# mujoco-wasm-mobile-pick 在线演示

浏览器里的移动抓取仿真：MuJoCo WASM 做物理，Three.js 做渲染。一台原创的演示机器人（差速底盘 + 升降 + 5 自由度手臂 + 平行夹爪，只用基本形状）开到随机散落的方块旁，抓起放进收纳框。

**在线体验：** https://tony1213.github.io/mujoco-wasm-mobile-pick-demo/

- 开始自动抓取 / 暂停 / 重新随机方块（尺寸 3~6.5 cm、7 种材料、5 g ~ 2 kg）
- 关节受力分析：驱动负载、弯矩、剪力、峰值
- 鼠标拖动方块，W/A/S/D 手动开车，`?seed=123` 复现布局

这个仓库只放构建好的静态网页。
