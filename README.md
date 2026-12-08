# DSH 游戏开发辅助工具

> 让没有眼睛的 AI，能看见、并能驱动 Godot 游戏画面。

**问题**：AI 写游戏代码时只能读代码、跑编译。它不知道画面长什么样——工作台是不是占满屏幕、按钮会不会被挡住、点击准不准、框架看不看得见。这些只能靠人来试，反馈链路极慢。

**解法**：一个 Godot 端的截图夹具。用 JSON 脚本驱动一段固定交互（移动鼠标、点击、按键），每步截图落盘。AI 读图，就能自己发现并修掉视觉和交互问题。

---

## 组成

```
addons/dsh_vision/     Godot 端夹具（复制进你的项目即可用）
skills/                DSH Skill 定义（告诉 AI 怎么用这套工具）
docs/                  场景脚本格式与原理
```

---

## 快速开始

### 1. 复制夹具

把 `addons/dsh_vision/` 整个目录复制到你的 Godot 项目的 `addons/` 下。

### 2. 写一个场景脚本

`addons/dsh_vision/scenarios/demo.json`：

```json
{
  "scene": "res://scenes/main.tscn",
  "steps": [
    { "wait": 30 },
    { "shot": "01_idle" },

    { "mouse": [480, 300] },
    { "wait": 8 },
    { "shot": "02_hover" },

    { "key_down": "F" },
    { "wait": 2 },
    { "key_up": "F" },
    { "wait": 30 },
    { "shot": "03_focus" },

    { "quit": true }
  ]
}
```

### 3. 运行

```bash
godot --path <你的项目> \
      res://addons/dsh_vision/capture_runner.tscn \
      -- --scenario=res://addons/dsh_vision/scenarios/demo.json \
         --out=res://shots
```

**必须有窗口，不能用 `--headless`**——无头模式没有渲染，截出来是空的。

截图输出到 `<项目>/shots/`，建议加进 `.gitignore`。

### 4. 让 AI 看图

把 `shots/` 下的 PNG 交给 AI（多模态模型可以直接读图），它就能判断布局、尺寸、遮挡、交互是否正常。

---

## 为什么不是"把 LLM 接进引擎"

把模型 API 接进 Godot，得到的是一个**没有眼睛、没有上下文记忆的新实例**——它同样看不见渲染结果。

真正的瓶颈不是"AI 在引擎外"，是**AI 看不见画面**。补上这个能力，外部 agent（有文件读写、有命令行、有完整对话历史）比引擎内的实例强得多。

---

## 为什么不用现成的游戏自动化框架

| 方案 | 问题 |
|---|---|
| Godot 的 Movie Maker 模式 | 只能录视频，无法脚本化交互 |
| GUT / 单元测试 | 测纯逻辑，测不了画面 |
| 系统级 GUI 自动化（如 pyautogui） | 依赖窗口焦点、坐标脆弱、跨分辨率失效 |
| 引擎内嵌 LLM | 见上一节 |

这个夹具走的是**引擎内部渲染 + 脚本注入**的路线：画面来自真实渲染管线，交互通过 `Input.parse_input_event` 直接进引擎，不依赖窗口焦点和屏幕坐标。

---

## 可选：精确的鼠标覆盖

截图夹具可以模拟点击，但很多游戏逻辑读的是**系统鼠标位置**（`get_viewport().get_mouse_position()`），而合成事件不会移动系统光标。

如果你的游戏需要精确的拾取测试，在游戏脚本里加一个覆盖点：

```gdscript
var _debug_mouse = null

func _mouse_position() -> Vector2:
    if _debug_mouse != null:
        return _debug_mouse
    return get_viewport().get_mouse_position()
```

然后把所有 `get_viewport().get_mouse_position()` 换成 `_mouse_position()`。
夹具检测到这个属性后会自动写入，实现**确定性的**鼠标位置控制，不受焦点和窗口位置影响。

这是本项目唯一需要改动游戏代码的地方，且默认关闭、不影响正常运行。

---

## 文件结构

```
DSH-plugin/
├── addons/dsh_vision/
│   ├── capture_runner.gd       夹具主脚本
│   ├── capture_runner.tscn     夹具场景
│   └── scenarios/demo.json     示例场景脚本
├── skills/godot-visual-test/
│   └── SKILL.md                给 AI 的使用说明
├── docs/
│   └── scenario-format.md      步骤类型参考
└── LICENSE
```

---

## License

MIT
