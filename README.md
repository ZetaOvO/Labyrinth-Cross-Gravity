# Labyrinth-Cross Gravity

简体中文 · [English](README.en.md)

在双螺旋迷宫里，对面的树篱也是你的下一段路。按住 **Shift** 双击 **空格**，从一条迷宫喷气跃向另一条。穿过重力中点时视角翻转，开启 **Auto Style** 后，场景也会在 Natural 和 Tron 之间切换。

![Twin Helix 第一人称喷气穿越](demo/jet-crossing.gif)

| 穿越前 · Natural | 重力反向后 · Tron |
| --- | --- |
| ![第一人称望向交错的双螺旋](demo/jet-natural.jpg) | ![喷气穿越时两条迷宫切换为 Tron](demo/jet-tron.jpg) |

## 玩法

- 在 **Controls → World** 选择 **Twin Helix** 或 **Twin Rings**。原版单层 **Twist** 仍可选。
- **Walk** 模式点击画面后移动鼠标转向，按 **Esc** 释放鼠标，使用 **WASD** 或方向键移动。
- 单按 **空格** 普通跳，双击 **空格** 跨到对侧。按住 **Shift** 可喷气跳或喷气跨越。
- **Auto Style** 每 5 秒切换风格，跨过重力中点时立即切换并重新计时。按 **F** 隐藏或恢复界面。

## 本地运行

本仓库提供基于 Adam Chernick 的 [Codevember 2026 Day 13](https://github.com/acher249/codevember-2026/tree/3607d4d82bc9835a6d5fd9616033255b2b324c56/13-labyrinth) 的源码增量。用 Node.js 24，在干净的上游工作区检出指定提交。将本仓库的 [补丁](cross-gravity.patch) 下载到本地后运行以下命令，并替换补丁路径。

```sh
git checkout 3607d4d82bc9835a6d5fd9616033255b2b324c56
git apply --check /path/to/cross-gravity.patch
git apply /path/to/cross-gravity.patch
npm ci
node --test scripts/test-twin.mjs
npm run dev
```

打开 `http://localhost:3000/13-labyrinth/`。

## 许可和署名

原始代码 © 2026 Adam Chernick，采用 [MIT 许可](LICENSE)。分发补丁或应用后的源码时，请保留原版权和许可全文。[上游署名](https://github.com/acher249/codevember-2026/blob/3607d4d82bc9835a6d5fd9616033255b2b324c56/CREDITS.md) 记录了另行署名的素材和技术。本仓库包含源码补丁、实机截图与静音 GIF。单独分发原作素材前，请核对对应素材的许可。
