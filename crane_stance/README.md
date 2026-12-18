# Crane Stance / 金鸡独立

[中文](#中文) | [English](#english)

## 中文

单脚高抬腿平衡，左右脚都能立，脖子会自己反摆找平衡。

- 模型：[`crane_stance_v5_4000.onnx`](./crane_stance_v5_4000.onnx)

<img src="./crane_stance.gif" width="420" alt="Crane Stance">

### Runtime 配置

#### 1. 接口与指令
基于官方 `xgoduck_runtime_arduino` 默认配置即可：

- 输入输出：`obs [1, 61]` → `actions [1, 14]`
- 频率：`50 Hz`（`20 ms/step`）
- 缩放与基准：`ACTION_SCALE = 1.0`
- `twist` 指令：
  - `[0, +1, 0]`：左脚站、抬右脚
  - `[0, -1, 0]`：右脚站、抬左脚
  - `[0,  0, 0]`：落回双脚站姿
- `head = [0, 0, 0, 0]`、`body = [0, 0, 0, 0, 0, 0]`，颈部由策略自主控制。

#### 2. 动作结束与切回原厂行走
1. 先把 `twist` 切到 `[0, 0, 0]`，延迟约 **1.5 s**，后切原厂`walk`

#### 3. 平滑系数（EMA）
- 腿部 `action_alpha`：维持默认 `0.35`
- 头部 `action_alpha_head`：维持默认 `0.45` ；或改到 `0.18 ~ 0.25` 

#### 4. 需要放宽的关节限位
需要改下面这 4 个电机的原厂限位：

| 电机 | 关节 | 原厂限位 | 需放宽至 | 实测常用范围 |
| ---: | --- | --- | --- | --- |
| 10 | `left_hip_yaw` | `[-12.6°, +25.8°]` | `[-12.6°, +95.0°]` | `0° ~ +86°` |
| 20 | `right_hip_yaw` | `[-25.8°, +12.6°]` | `[-95.0°, +12.6°]` | `-86° ~ 0°` |
| 12 | `left_hip_pitch` | `[-90.0°, +90.0°]` | `[-160.0°, +160.0°]` | `-132° ~ +35°` |
| 22 | `right_hip_pitch` | `[-90.0°, +90.0°]` | `[-160.0°, +160.0°]` | `-35° ~ +132°` |

注意两点：
- **10 / 20 别同时大角度偏转**：`10 > +26°` 时 `20` 应在 `±5°` 内，`20 < -26°` 时 `10` 应在 `±5°` 内，建议在代码或动作逻辑里加上这道保护。
- **30 / 31 头部行程**：30（`[-135°, +60°]`）和 31（`[-105°, +105°]`）都没超原厂限位，不用放宽，但策略会主动压到 `-78°~-105° / -82°~-88°` 降重心；如果你自己改过的 Runtime 对头部加了更紧的软限位，要放回原厂范围。

#### 5. 跌倒检测建议
原厂默认 `FALL_DEG = 55.0°`（持续 `0.15 s`）。这招稳态侧倾就在 `±38° ~ ±45°` 左右，在地毯上或者受扰时瞬间会贴近 `50°`，容易误触发。
建议切进该动作时把阈值放到 `60° ~ 65°`，或者只在动作期间关掉跌倒检测。

---

## English

High-clearance single-leg balance on either foot, with the 4-DoF neck actively counter-balancing.

- Model: [`crane_stance_v5_4000.onnx`](./crane_stance_v5_4000.onnx)

<img src="./crane_stance.gif" width="420" alt="Crane Stance">

### Runtime Notes

#### 1. Interface & Commands
Follows the official `xgoduck_runtime_arduino` defaults:

- I/O: `obs [1, 61]` → `actions [1, 14]`
- Rate: `50 Hz` (`20 ms/step`)
- Scale: `ACTION_SCALE = 1.0`
- `twist` commands:
  - `[0, +1, 0]`: stand on left foot, lift right foot
  - `[0, -1, 0]`: stand on right foot, lift left foot
  - `[0,  0, 0]`: return to standing on both feet
- `head = [0, 0, 0, 0]`, `body = [0, 0, 0, 0, 0, 0]`; the policy controls the neck on its own.

#### 2. Exiting Back to Stock Walk
1. Set `twist` to `[0, 0, 0]`, wait about **1.5 s**, then switch back to stock `walk`.

#### 3. EMA Smoothing
- Legs `action_alpha`: keep default `0.35`
- Head `action_alpha_head`: keep default `0.45`, or lower to `0.18 ~ 0.25`

#### 4. Joint Limits to Relax
Relax the stock limits for these 4 servos:

| Servo | Joint | Stock Limit | Required Limit | Typical Measured Range |
| ---: | --- | --- | --- | --- |
| 10 | `left_hip_yaw` | `[-12.6°, +25.8°]` | `[-12.6°, +95.0°]` | `0° ~ +86°` |
| 20 | `right_hip_yaw` | `[-25.8°, +12.6°]` | `[-95.0°, +12.6°]` | `-86° ~ 0°` |
| 12 | `left_hip_pitch` | `[-90.0°, +90.0°]` | `[-160.0°, +160.0°]` | `-132° ~ +35°` |
| 22 | `right_hip_pitch` | `[-90.0°, +90.0°]` | `[-160.0°, +160.0°]` | `-35° ~ +132°` |

Two things to watch out for:
- **Keep servo 10 and 20 from yawing wide at the same time**: when `10 > +26°`, keep `20` within `±5°`; when `20 < -26°`, keep `10` within `±5°`. Worth enforcing in software.
- **Neck range (30 / 31)**: servos 30 (`[-135°, +60°]`) and 31 (`[-105°, +105°]`) stay inside stock limits and do not need widening, though the policy regularly pulls them to around `-78°~-105° / -82°~-88°` to lower the CoM. If your custom runtime applies tighter clamps on the head, open them back up to stock range.

#### 5. Fall Detection Notes
Stock `FALL_DEG = 55.0°` (for `0.15 s`) can false-trigger here—steady single-leg roll already sits around `±38° ~ ±45°` and can briefly touch `~50°` on carpet or after a push.
Raise the threshold to `60° ~ 65°` while this trick is active, or disable fall detection for the duration of the trick.
