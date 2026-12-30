# UnitySimplePaintingBoard

一个基于 Unity `GL` 绘制接口的简易画板示例。

## 功能

- 鼠标拖拽绘制矩形、三角形和梯形
- 选择图形填充色与线框颜色，支持渐变效果
- 使用项目内的材质贴图绘制
- 调整透明度、缩放和翻转图形
- 使用橡皮擦，以及重置当前绘制状态

## 环境

- Unity：`2018.2.17f1`
- 项目入口场景：`Assets/Scenes/SampleScene.unity`

## 运行

1. 克隆或下载本仓库。
2. 使用 Unity Hub 打开项目目录；如需保持原项目兼容性，建议使用 Unity `2018.2.17f1`。
3. 在 Unity 编辑器中打开 `Assets/Scenes/SampleScene.unity`。
4. 点击 **Play**，在画布区域按住鼠标左键并拖动绘制。
5. 使用场景中的 UI 按钮选择形状、颜色或其他操作。

## 项目结构

- `Assets/Scripts/DrawRect.cs`：图形绘制与交互逻辑
- `Assets/Scenes/SampleScene.unity`：示例场景
- `Assets/Material/`：项目使用的图片和材质资源

## 说明

这是一个简易示例项目，主要用于演示 Unity 中使用 `GL` 绘制基本图形。项目采用 MIT License，详见 [`LICENSE`](LICENSE)。
