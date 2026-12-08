# 场景脚本格式

场景脚本是一个 JSON 文件，描述"加载哪个场景、按什么顺序做什么、在哪些点截图"。

```json
{
  "scene": "res://scenes/main.tscn",
  "width": 960,
  "height": 540,
  "steps": []
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `scene` | 是 | 要加载的场景路径 |
| `width` / `height` | 否 | 运行时的窗口尺寸，不填则用项目默认 |
| `steps` | 是 | 步骤数组 |

---

## 步骤类型

### `wait` — 等待帧数

```json
{ "wait": 30 }
```

等 30 帧。用于等待动画、缓动、物理稳定。
一般开场等 30 帧让场景完成初始化。

### `shot` — 截图

```json
{ "shot": "01_idle" }
```

保存为 `<out>/01_idle.png`。
建议命名用两三位数字前缀，保证文件按顺序排列。

### `mouse` — 移动鼠标

```json
{ "mouse": [480, 300] }
```

坐标是**视口内像素坐标**，原点在左上角。
如果游戏暴露了 `_debug_mouse`，会同时写入（确定性）；否则尝试用 `Input.warp_mouse_position` 移动真实光标。

### `press` / `release` — 按下 / 松开鼠标键

```json
{ "press": "left" }
{ "release": "left" }
```

按键名：`left` 或 `right`。

### `click` — 点击（按下 + 松开）

```json
{ "click": "left" }
```

等同于 `press` + 短暂等待 + `release`。

### `key_down` / `key_up` — 键盘

```json
{ "key_down": "F" }
{ "key_up": "F" }
```

键名用 Godot 的键名常量名去掉 `KEY_` 前缀，例如 `F`、`ESCAPE`、`F11`、`SPACE`。

### `quit` — 提前结束

```json
{ "quit": true }
```

不写也会在步骤耗尽后自动退出。

---

## 完整示例：验证"悬停高亮 + 按 F 检视"

```json
{
  "scene": "res://scenes/main.tscn",
  "steps": [
    { "wait": 30 },
    { "shot": "01_idle" },

    { "mouse": [480, 300] },
    { "wait": 10 },
    { "shot": "02_hover" },

    { "key_down": "F" },
    { "wait": 2 },
    { "key_up": "F" },
    { "wait": 30 },
    { "shot": "03_focus" },

    { "key_down": "F" },
    { "wait": 2 },
    { "key_up": "F" },
    { "wait": 20 },
    { "shot": "04_back" },

    { "quit": true }
  ]
}
```

---

## 编写建议

1. **每步截图间隔足够帧数**。缓动通常 0.15–0.3 秒，按 60fps 算要等 10–20 帧。
2. **一个 shot 对应一个可判断的状态**。不要连拍，读图的人会分不清。
3. **覆盖分支**。除了正常路径，也拍"操作失败/顺序错误"的反馈画面。
4. **命名要能看出意图**，例如 `03_drag_release` 比 `03` 好得多。
5. **脚本会覆盖同名文件**，改动前不用手动清理。
