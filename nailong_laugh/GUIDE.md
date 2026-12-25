# Agent 导入指南 · 奶龙大笑

将本目录交给负责修改 XGO-Duck Runtime 的 Agent。目标是在原厂 9527 控制页增加一个「奶龙大笑」按钮，支持 1–10 轮、轮次显示和立即停止。保持普通站立策略运行，头颈、嘴和双腿跟随同一条时间轴。

**交付边界**　这里提供动作数据和实现说明。原版没有这套表情播放器，复制 JSON 和 WAV 后还要接入控制循环、音频和页面。默认完成本地代码和离线测试即可。不要连接设备、安装、重启、上力或触发动作。本文依据原版源码编写，未在原版实机验收。

## 1. 固定原版基线

使用 [LuwuDynamics/xgoduck_runtime_arduino v0.3.10](https://github.com/LuwuDynamics/xgoduck_runtime_arduino/tree/6186a14d53d3c4631651c33c76942721df454c82)。在新的工作目录检出，保留用户现有 Runtime。

~~~sh
git clone --branch v0.3.10 --single-branch --depth 1 https://github.com/LuwuDynamics/xgoduck_runtime_arduino.git runtime-nailong
git -C runtime-nailong rev-parse HEAD
git -C runtime-nailong show HEAD:version.txt
~~~

预期提交 `6186a14d53d3c4631651c33c76942721df454c82`，版本 `0.3.10`。下面的文件名和行号均对应这次提交。以函数名定位，避免对其他版本按行号打补丁。不要替换 ONNX、改舵机标定、改固件或引入整套第三方动作库。

## 2. 仅导入一个表情

| 本目录输入 | 目标位置 |
| --- | --- |
| [manifest.json](custom_emotions/manifest.json) | `DATA/custom_emotions/manifest.json` |
| [nailong_laugh_v6.json](custom_emotions/keyframes/nailong_laugh_v6.json) | `DATA/custom_emotions/keyframes/nailong_laugh_v6.json` |
| [nailong_laugh.wav](custom_emotions/sounds/nailong_laugh.wav) | `DATA/custom_emotions/sounds/nailong_laugh.wav` |

`DATA` 取自 `python/app_paths.py`，默认是 Runtime 根目录的 `data/`，可由 `DUCK_DATA_DIR` 指定。实现和测试用隔离的数据目录。打包时显式带上这三个文件，不要把整台设备的 `data/` 提交到仓库。

- 唯一动作键 `nailong_laugh_v6`，界面中文名「奶龙大笑」，英文名 Nailong Laugh。保持 `tier=2`、`risk=high`、`standing_body=true`。只允许控制页手动触发，不注册语音、MCP、开机播放或自动上力。
- 如果目标已有相容的表情引擎，先确认它支持四条腿部轨道、嘴、逐轮对时和停止。只合并此键，保留已有默认值和其他条目，包括 `laugh`。若全局默认值不同，将本包默认值仅用于该条目。遇到同名不同内容先报告差异，不静默覆盖。
- 以清单目录为根，检查路径不能越界。只读取清单列出的 JSON 和 WAV。缺失、格式错误或越界时停用这个入口并报告原因，原有动作仍可用。HTTP 请求不能指定文件路径。

素材 SHA-256 可用于排查传输错误。关键帧保留发布文件的换行格式，避免 Git 自动转换影响逐字节校验。

~~~text
f660cca833d76cdf09a8378942aba1af6bcf11e39b0d46c0134151c7c4b3da12  custom_emotions/keyframes/nailong_laugh_v6.json
38863e88a2cbe37a5a0759a737163c6cfb8d39bd0ecb5849ff6f1780030e1377  custom_emotions/sounds/nailong_laugh.wav
~~~

## 3. 在原版找到接入点

| 原版位置 | 改动 |
| --- | --- |
| `python/main.py` 第 22、49、59、282–288 行 | 实际实例为 `motion_calibration.AppController`。沿用现有 `controller`、`access`、`voice_port` 和本地 IPC token。增加表情查询及手动控制接口。 |
| `python/motion_calibration.py` 的 `AppController` | 继续走 `super().step()`，保留标定、上力超时和前向避障。若构造器传了 `data_dir`，同步传递其表情路径给基类。 |
| `python/controller.py` 的 `Controller.__init__`、`step`、`status` | 加载单个表情，管理实例和轮次，在原 50 Hz 循环采样。以下第 4、5 节给出位置和算法。 |
| `python/motion_access.py` 的 `web_command`、`web_action`、`_manual_action_started` | 加入受同一把锁保护的手动开始、停止和输入抢占。播放期间让语音嘴型让位。 |
| `python/voice_process.py` 的 `Runtime.dispatch`、`play_connection_sound` 和 `python/duck_sound.py` 的 `DuckSoundPlayer` | 增加受实例号约束的本地 WAV 播放与取消，沿用扬声器占用管理。 |
| `assets/index.html` 第 59 行附近、`assets/app.js` 的 `post` 和 `/api/status` 轮询 | 增加按钮、次数选择、进度和停止。更新页面引用的 JS 缓存版本。 |

## 4. 时间轴和头嘴

建议新增只处理数据的 `python/custom_emotions.py`，将读取、预检和采样与设备 I/O 分开。所有素材在控制循环外读取。使用 `time.monotonic()`，按时间找相邻两帧并线性插值。帧率 50 Hz，`step_s=0.02`，0–4.60 秒含首尾共 231 帧。关键帧已经含音节重音，不再根据音量重做嘴型。

| 字段 | 单位与用途 |
| --- | --- |
| `t` | 秒，严格递增。负时间使用中性姿态，满 4.60 秒结束本轮。 |
| `neck, head_pitch, head_yaw, head_roll` | 按此顺序组成 4 维弧度指令，逐轴乘 `axis_signs` 和 `head_scale`，限于 ±1 rad。负颈值前探，负俯仰值抬头。 |
| `mouth` | 0–1 乘 `mouth_max_deg=30`，限于 0–30°，输出到 `MOUTH_INDEX` 对应的 34 号舵机。 |
| `crouch_deg, sway_deg, ankle_rock_deg, bow_deg` | 双膝屈伸、髋侧摆、踝摆、额外前倾，全部为度。范围依次为 0–18、±2、0–2、0–5。相邻帧速度上限依次为 70、10、20、18 度/秒。 |

拒绝非有限值、布尔数值、非中性首尾、超速或越界帧。踝摆和额外前倾均不得高于同帧屈膝值。不要把四维头部指令直接当成 30–33 号舵机的绝对角度。

**推理前**　在 `Controller.step` 约 2108–2192 行的普通行走分支，确认没有特殊动作并选中了 `self.walk_policy`。保存本帧实例号和 `generation`，用采样值设置局部 `head, mouth` 和状态副本，平移与转向输入归零。注意原版随后调用 `self.heading.command`，避免将手动转向或残余速度带入这一轮。继续使用原有观测、滤波和 `selected.infer`。不要持有控制锁等待 ONNX、音频或磁盘。

**推理后**　在约 2251–2277 行重新拿锁。保持原有 `self.generation != generation` 检查，再核对实例、最新反馈、姿态和动作所有权。任一条件失效则丢弃过期输出并清理实例。仅在 `inferring`、`command_mode == POLICY` 且 `selected is self.walk_policy` 时，进入非 ARM 分支，复制 `target = list(target)`，在 `target[MOUTH_INDEX] = mouth` 前叠加腿部。继续走原版 `_send_motion_locked`。`ARM` 保留实测角，`shadow` 保持 `DISARM`，`off/hold` 不启动该动作。

## 5. 每帧腿部算法

`target` 是本帧 `selected.action_to_deg(action)` 的 15 维硬件顺序，按 `rl_core.MOTOR_IDS` 查索引。不能在 14 维策略向量或上一帧结果上累加。`grav` 取最新融合重力向量，直立约为 `[0,0,-1]`。先通过第 7 节检查。`prev` 每轮初始化为四个零，保存上次**实际施加**的偏移。

~~~python
import math
from rl_core import MOTOR_IDS

IDX = {mid: i for i, mid in enumerate(MOTOR_IDS)}

def add_body(target, grav, offsets, prev):
    gx, gy, gz = grav
    tilt = math.degrees(math.atan2(math.hypot(gx, gy), -gz))
    w = min(1.0, max(0.0, (13.0 - tilt) / 6.0))
    bend, sway, rock, bow = offsets
    def slew(old, desired, step):
        return min(old + step, max(old - step, desired * w))
    room = max(0.0, min(36.0 - target[IDX[13]], 36.0 + target[IDX[23]]))
    b = min(room, 18*w, slew(prev[0], bend, 1.40))
    s = min(2*w, max(-2*w, slew(prev[1], sway, 0.20)))
    r = min(b, 2*w, slew(prev[2], rock, 0.40))
    f = min(b, 5*w, slew(prev[3], bow, 0.36))
    shift = r + 0.60*f
    for base, sign in ((10, 1), (20, -1)):
        target[IDX[base+1]] += s
        target[IDX[base+2]] += sign * (0.40*b - shift - f)
        target[IDX[base+3]] += sign * b
        target[IDX[base+4]] += sign * (0.48*b + shift)
    return b, s, r, f
~~~

11/21 同向侧摆，12/22、13/23、14/24 镜像。10/20 不加偏移。弯腰靠髋和踝配合，前倾近似增量为 `0.12*b + f`。不改变原有硬件限位、堵转保护、跌倒恢复或站立策略参数。

## 6. 原声与逐轮对时

WAV 为 48 kHz 单声道 PCM16，193600 个采样，约 4.033 秒。保持原速，剩余约 0.567 秒用于仰头和回正。每轮播一次同一文件，不能截成 2 秒、循环拼接或拉伸至 4.60 秒。

1. 每轮分配递增的 `instance_id`，记录 `round`、`repeats`、`motion_start_at=None` 和 `deadline=now+1.5`。通过后台任务沿用 `local_ipc.request` 与语音进程通信。建议内部增加 `/play-wav` 和 `/stop-wav`，只传受控资源键与实例号。等待期间保持中性。
2. **聊天音频**　原版 `python/vendor/luwu_os/apps/voice_chat/audio_codec.py` 第 1048 行的 `queue_local_pcm` 最多接收 2 秒。为本地表情单独实现有界长 PCM 入队，保持原鸭叫的限制。参照 `DuckSoundPlayer.play` 管理采集、唤醒、输出占用和恢复。按 `audio.output_rate` 重采样，确认输出流活动且空闲，在播放状态锁、PCM 锁内复查取消标志并完整入队，保留 generation ticket。不要清空别的会话。音频入队成功后立即回执 `codec`。
3. **离线音频**　没有聊天音频占用时，参照 `Runtime.play_connection_sound` 的设备选择、`AudioGate`、`bench.lock` 与音量处理。后台用可取消的 `aplay` 子进程，首块写入且设备成功打开后回执 `offline`，结束或取消时释放设备。不要让聊天进程同时打开第二条输出流。
4. 收到当前实例成功回执时，从回执时刻再延后 `codec_motion_delay_ms=500` 或 `offline_motion_delay_ms=80` 毫秒开始动作。拒绝播放就静默开始，等待满 1.5 秒仍无回执就静默继续并取消迟到播放。已经开跑的时间轴不回拨。取消按实例号生效，旧回执、旧停止请求不得影响下一轮。
5. 满 4.60 秒且仍有效才进入下一轮，重置偏移、重新请求音频并独立对时。最终自然结束回中性。手动停止或抢占立即终止整组，停止对应声音、清掉待播任务和姿态，递增 `generation`。

## 7. 控制页与互锁

- 新增 `GET /api/emotions` 返回条目、活动实例和加载错误，在 `Controller.status()` 增加 `custom_emotion` 和 `emotion_ready`。原版 `/api/status` 仍由 `app_status` 提供。`POST /api/emotion` 仅作手动界面接口，开始体为 `{"name":"nailong_laugh_v6","repeats":1}`，停止体为 `{"action":"stop"}`。次数默认 1，只接受整数 1–10，拒绝布尔、浮点和未知字段。网页的 `client_id` 和递增 `seq` 成对传入，丢弃晚到的旧请求。
- 复用 `MotionAccess` 的锁和手动动作仲裁。播放时让 `speech_mouth` 退出嘴部控制，拒绝冲突动作或先中止当前实例。非零行走、明确的头嘴控制、摇杆接管、模式切换、上力状态变化、动作准备、标定、掉线、报警或跌倒都要取消。`sendCommand()` 的全零空闲心跳不应打断笑声。
- 开始要求正常电量、反馈新鲜、IMU 融合可用、无故障或桥恢复、未标定、无动作准备、`recovery.phase == "walk"`、无滑行/坐站/翻滚/拾取/踢腿。实体运动还要求当前已在 `policy`、已使能、非 `arm_pending`，命令链路健康，15 个所需舵机可用，无舵机报警。参照 `motion_access.command_link_ready`、`wire.ALL_MASK` 和原版反馈宽限逻辑。使用 `Recovery.STAND_DEG=15`、`STAND_SECONDS=1.0`，连续站稳后才允许开始。播放中每帧重检，倾角 7°–13° 逐步撤去腿部偏移，达到 15° 中断。仅推理模式 `shadow` 必须确认卸力，禁止改为 `policy`。
- 保留原控制页硬件检查。按钮旁提供 1–10 下拉选择、当前轮次和停止键。停止不受开始按钮禁用条件阻挡。`assets/app.js` 用现有 `post` 和 250 ms 状态轮询，浏览器不负责逐帧运动或循环调度。

## 8. 离线验收与交付

用假的时钟、音频回执、Bridge 和固定策略输出测试，不导入会直接启动硬件的 `main.py`。以下是**编排偏移**，不代表实测关节角。完整时间线从零偏移连续推进，不能跳到峰值只调用一次限速函数。

| t（秒） | 屈膝 | 侧摆 | 踝摆 | 额外前倾 | 观察点 |
| ---: | ---: | ---: | ---: | ---: | --- |
| 0.96 | 18 | 2 | 2 | 4.9 | 第一次深弯 |
| 2.08 | 18 | −2 | 2 | 5 | 颈 −0.82 rad，髋、膝、踝在 12/13/14 上分别加 −2.8°、18°、13.64° |
| 2.32 | 5 | −1 | 0.1 | 5 | 膝回弹，保持弯腰 |
| 2.56 | 18 | 0.4 | 2 | 5 | 再次下压 |
| 3.90 | 0 | 0 | 0 | 0 | 仰天笑，头俯仰约 −0.96 rad |
| 4.60 | 0 | 0 | 0 | 0 | 回正或开始下一轮 |

- 校验首尾、中间插值、连续两轮和十轮的结束、各轮音频只入队一次。验证停止后不会因旧回执重启。验证 34 号嘴在音节之间仍有开合。
- 覆盖卸力预览、过期反馈、IMU 无效、舵机报警、低电量、倾角越界、推理中停止、音频失败及重复点击。原厂动作、普通鸭叫和紧急卸力路径必须保持可用。
- 提交变更文件清单、离线结果、任何偏差和回退方法。回退仅撤销本次代码、动作键和新增素材，保留用户的其他配置。设备部署属于独立任务，需要机主明确授权。不要把本说明或模型 GIF 当成原厂实机验证记录。
