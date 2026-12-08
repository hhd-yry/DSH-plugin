---
name: godot-visual-test
description: Use when building or debugging a Godot game and you need to actually SEE the rendered result or verify that clicks/keypresses reach the right object — instead of guessing from source code. Runs a scripted interaction sequence and saves screenshots for inspection.
---

# Godot 视觉验证

## 为什么需要

写 Godot 游戏时，只读代码无法判断：

- 布局是否合理（工作台是否占满屏幕、UI 是否遮挡内容）
- 控件尺寸是否合适（元素太大/太小）
- 光照是否过曝或过暗
- 点击是否命中预期物体（UI 控件可能吞掉鼠标事件）
- 交互状态机是否真的按预期切换

这些必须看画面。本 skill 提供"截图 + 脚本驱动交互"的能力。

## 何时使用

- 做完界面或场景布局改动后
- 怀疑"点击没反应"这类问题时
- 需要向用户展示当前效果时
- 改动交互逻辑后做回归验证

## 做法

### 1. 确认夹具已就位

项目中应有 `addons/dsh_vision/capture_runner.tscn`。
如果没有，从 DSH-plugin 仓库复制 `addons/dsh_vision/` 进来。

### 2. 写场景脚本

在 `addons/dsh_vision/scenarios/` 下写 JSON（格式见 `docs/scenario-format.md`），
覆盖你要验证的交互路径。每个关键状态一个 `shot`。

### 3. 运行

```bash
godot --path <项目> res://addons/dsh_vision/capture_runner.tscn \
      -- --scenario=res://addons/dsh_vision/scenarios/<名字>.json \
         --out=res://shots
```

**不能用 `--headless`**——无头模式没有渲染，截图是空的。

### 4. 读图

用图片读取工具打开 `shots/*.png`，逐张检查：

- 主体是否在画面内、比例是否合理
- UI 是否遮挡关键内容
- 高亮/选中状态是否出现在预期位置
- 数值面板是否反映了正确的状态变化

### 5. 修完再跑

改动 → 重跑 → 再读图，形成闭环。**不要只靠"脚本没报错"就认为改对了。**

## 精确拾取测试

很多游戏读 `get_viewport().get_mouse_position()`，而合成输入事件不会移动系统光标。
若需要确定性的鼠标位置，在游戏脚本里加覆盖点：

```gdscript
var _debug_mouse = null

func _mouse_position() -> Vector2:
	if _debug_mouse != null:
		return _debug_mouse
	return get_viewport().get_mouse_position()
```

夹具检测到 `_debug_mouse` 属性后会自动写入。

可以在同一位置再放一个可见标记（小球），直接看出射线的实际命中点：

```gdscript
material.no_depth_test = true   # 穿透渲染，不被物体挡住
```

## 常见陷阱

| 现象 | 原因 |
|---|---|
| 截图全黑或空白 | 用了 `--headless`，或截图时机太早（要等 `RenderingServer.frame_post_draw`） |
| 点击无效 | UI 的 `Control` 默认 `MOUSE_FILTER_STOP`，会吞掉事件；设成 `MOUSE_FILTER_IGNORE` |
| 悬停不触发 | 游戏读系统光标；需要用 `_debug_mouse` 覆盖点，或 `Input.warp_mouse_position` |
| 截图尺寸不对 | 项目开了像素风低分辨率拉伸；截的是视口纹理，尺寸等于内部分辨率 |
