# xgoduck-tricks

[中文](#中文) | [English](#english)

## 中文

我自己给 **XGO-Duck** 训的一些动作 ONNX。每个动作一个目录，里面放权重、实拍 GIF 和跑起来需要改的 Runtime 参数。

| 目录 | 动作 | 模型 | 演示 |
| --- | --- | --- | --- |
| [`crane_stance/`](./crane_stance/) | 金鸡独立（Crane Stance） | `crane_stance_v5_4000.onnx` | <img src="./crane_stance/crane_stance.gif" width="220" alt="Crane Stance"> |

实机测试前确认舵机和 IMU 标定正常，新动作记得在平地上先扶着试。

---

## English

Custom ONNX tricks I trained for **XGO-Duck**. One folder per trick, with model weights, demo GIFs, and the runtime tweaks needed to run them on hardware.

| Folder | Trick | Model | Demo |
| --- | --- | --- | --- |
| [`crane_stance/`](./crane_stance/) | Crane Stance | `crane_stance_v5_4000.onnx` | <img src="./crane_stance/crane_stance.gif" width="220" alt="Crane Stance"> |

Make sure your servos and IMU are calibrated before running these on a real robot, and keep a hand nearby on a flat surface when trying a new policy.
