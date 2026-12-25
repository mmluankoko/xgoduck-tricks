# xgoduck-tricks

[中文](#中文) | [English](#english)

## 中文

我给 **XGO-Duck** 做的动作合集。每个动作一个目录，附演示和 Runtime 接入说明。

| 动作 | 实现方式 | 导入说明 | 演示 |
| --- | --- | --- | --- |
| [金鸡独立](./crane_stance/) | 自训练 ONNX | [模型与关节参数](./crane_stance/README.md) | <img src="./crane_stance/crane_stance.gif" width="220" alt="金鸡独立实拍"> |
| [奶龙大笑](./nailong_laugh/) | 50 Hz 全身关键帧与同步笑声 | [v0.3.10 Agent 导入指南](./nailong_laugh/GUIDE.md) | <img src="./nailong_laugh/nailong_laugh.gif" width="220" alt="奶龙大笑模型预览"> |

实机测试前确认舵机和 IMU 标定正常，新动作记得在平地上先扶着试。

---

## English

My collection of **XGO-Duck** tricks. Each folder includes a preview and Runtime integration notes.

| Trick | Implementation | Integration | Demo |
| --- | --- | --- | --- |
| [Crane Stance](./crane_stance/) | Custom ONNX policy | [Model and joint settings](./crane_stance/README.md) | <img src="./crane_stance/crane_stance.gif" width="220" alt="Crane Stance on hardware"> |
| [Nailong Laugh](./nailong_laugh/) | 50 Hz full-body keyframes and synchronized audio | [v0.3.10 agent guide](./nailong_laugh/GUIDE.md) | <img src="./nailong_laugh/nailong_laugh.gif" width="220" alt="Nailong Laugh model preview"> |

Check servo and IMU calibration before testing. Support the duck on a level surface for the first run.
