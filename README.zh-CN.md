# TumorLens

> 脑肿瘤 MRI 检测与分割：YOLO12-seg 实例分割 + Flask 后端 + PyQt5 桌面客户端，支持 DICOM 直接读取、病灶风险分级与结果导出。

中文 | [English](README.md)

面向脑部 MRI 的辅助诊断原型：医生在桌面客户端里选一张影像（DICOM 或 PNG/JPG），后端调用分割模型返回病灶的 bbox、mask 与分级建议，前端叠加显示并支持导出。

## 功能一览

- **三类脑肿瘤检测与实例分割**：胶质瘤（Glioma）、脑膜瘤（Meningioma）、垂体瘤（Pituitary tumor）
- **直接读取 DICOM**：pydicom 解析后按 `RescaleIntercept` / `RescaleSlope` 转为标准 CT 值，再按 `WindowCenter` / `WindowWidth` 做窗宽窗位归一化；同时兼容 PNG / JPG
- **可调推理参数**：置信度阈值、IoU 阈值（前端 0–100 调节）
- **病灶风险分级**：按分割掩码面积分级（高风险 > 5000 px、中风险 > 2000 px，阈值按肿瘤类型分别设定）
- **结果展示与导出**：原图 / Mask 切换、检测结果表格、导出分割掩码图与检测结果
- **前后端分离**：PyQt5 客户端 ⇄ HTTP/JSON ⇄ Flask REST API

## 系统结构

![系统交互流程](docs/design/system-sequence.png)

![系统架构与数据流](docs/design/system-architecture.png)

医生在左侧客户端选择影像与参数，`POST /predict` 发往后端；后端完成推理后返回 JSON（bbox、mask_id、置信度、中文标签、分级建议），前端按 `mask_id` 取回分割掩码叠加显示。

## 用例

![筛查用例](docs/design/usecase-screening.png)

![角色与功能](docs/design/usecase-roles.png)

## DICOM 处理流程

1. `pydicom.dcmread()` 读取文件
2. `pixel_array * RescaleSlope + RescaleIntercept` → 标准 CT 值（HU）
3. 用 `WindowCenter` / `WindowWidth` 窗宽窗位归一化到 8 位灰度
4. 送入 YOLO12-seg 做实例分割

## 风险分级规则

以分割掩码的像素面积分级，阈值按肿瘤类型分别定义（见 `backend/App.py` 中的 `TUMOR_TYPE_THRESHOLDS`）：

| 分级 | 判定 |
| --- | --- |
| 高风险 | 掩码面积 > 5000 px |
| 中风险 | 掩码面积 > 2000 px |
| 低风险 | 其余 |

## 目录结构

```text
backend/App.py     Flask 服务：推理接口、DICOM 处理、mask 缓存
frontend/App.py    PyQt5 客户端：影像加载、参数调节、结果渲染
model.pt           YOLO12-seg 训练权重（三类肿瘤）
docs/design/       系统设计图（架构、时序、用例）
```

## 环境与运行

```bash
pip install -r backend/requirements.txt   # flask / flask-cors / pydicom / torch / ultralytics
python backend/App.py     # 启动 Flask 推理服务
python frontend/App.py    # 启动 PyQt5 客户端
```

训练权重 `model.pt` 已随仓库提供，克隆后即可推理。

## 数据集

训练数据来自 Roboflow Universe：
[My First Project (yen-rw9vz)](https://universe.roboflow.com/yen-rw9vz/my-first-project-htiok/dataset/1)，三类（Glioma / Meningioma / Pituitary tumor）实例分割标注。

## 已知局限

- 仓库只包含推理链路与客户端，**未包含训练脚本与训练日志**
- 未在独立测试集上做系统化评测，暂无可报告的 mAP / Dice 指标
- 分类阈值（5000 / 2000 px）为经验值，未经临床验证
- 本项目为课程 / 竞赛原型，**不构成医学诊断依据**

## 许可

MIT，详见 [LICENSE](LICENSE)。
