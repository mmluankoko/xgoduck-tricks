# 奶龙大笑 / Nailong Laugh

[中文](#中文) · [English](#english) · [Agent 导入指南 / Integration guide](GUIDE.md)

<img src="nailong_laugh.gif" width="340" alt="XGO-Duck 弯腰连笑后抬头回正的关节模型预览">

## 中文

小鸭先向一侧弯腰，换边捧腹连笑四下，双膝弹起，最后伸长脖子仰天大笑。上方是关节模型预览，实机姿态还会受到站立策略和机身倾角影响。

动作采用 **50 Hz 关键帧 + 原厂行走策略**。一轮 4.60 秒，含约 4.03 秒原声和结尾回正。手动播放 1–10 轮。显示名「奶龙大笑」，内部键 `nailong_laugh_v6`，无需新 ONNX。

### 交给 Agent

将整个 `nailong_laugh/` 目录和下面这句话交给 Agent。

> 请阅读 `GUIDE.md`，以官方 XGO-Duck Runtime v0.3.10 为基线，在独立工作副本中接入「奶龙大笑」。只添加这个动作，保留原控制和保护。先交付本地改动与离线测试结果，不连接或操作小鸭。

- [单动作清单](custom_emotions/manifest.json) · [231 帧动作数据](custom_emotions/keyframes/nailong_laugh_v6.json) · [同步笑声 WAV](custom_emotions/sounds/nailong_laugh.wav)
- 原版需要接入表情播放器。这里提供导入指南和素材，不含整机固件或一键安装程序。
- 动作涉及双腿和大幅前倾。首次试用请在平地扶稳小鸭，选一轮。模型预览无法验证实机平衡。

## English

The duck leans to each side, bobs its head through four short laughs, then springs up and throws its head back. The GIF shows a joint-model preview. Actual motion depends on the standing policy and body tilt.

The clip uses 50 Hz keyframes over the stock walk policy. Each cycle lasts 4.60 seconds, including a 4.03-second laugh and a return to neutral. The control panel supports 1–10 cycles. No extra ONNX model is needed.

Give the whole folder to a coding agent and ask it to follow [GUIDE.md](GUIDE.md) against stock Runtime **v0.3.10** in a separate working copy. The stock runtime needs a player for these keyframes and WAV. Request offline tests only. For a first hardware trial, support the duck on a level surface and select one cycle.

## 素材说明 / Credits

- GIF 使用 [LuwuDynamics 的简化 XGO-Duck 模型](https://github.com/LuwuDynamics/xgoduck_runtime_arduino/blob/6186a14d53d3c4631651c33c76942721df454c82/assets/servo-model.json)重新着色并按关键帧渲染。头部使用固定站姿估算，嘴部铰点近似。Model source: LuwuDynamics/xgoduck_rl, XGODUCK.urdf, simplified zero pose. Recolored and animated for this preview. [Apache-2.0](LICENSE-APACHE-2.0.txt).
- 笑声摘自提供的参考录音，仓库的 MIT 许可不涵盖该录音。The reference audio is excluded from the repository’s MIT license.
