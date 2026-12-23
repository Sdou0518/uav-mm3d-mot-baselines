# UAV-MM3D 多目标跟踪对比实验

目标是在 **UAV-MM3D** 上分别用 RGB 和红外图像跟踪无人机，完成 ByteTrack、BoT-SORT、OC-SORT、BoostTrack++ 和 MOTIP 五行对比。两路各自运行，分别报告 MOTA、HOTA、IDF1 和 IDs。

**先下载数据，再按 [split.json](split.json) 划分。** 这份仓库保留作者原始代码和使用文档。上游示例主要面向 MOT17、MOT20 或 DanceTrack，直接运行示例得到的是示例数据集的结果。使用 UAV-MM3D 时，需要另行把数据整理成各项目所需格式，并指定相应的路径、配置和权重。

## 1. 下载 UAV-MM3D

[百度网盘下载](https://pan.baidu.com/s/1TzAlk8yeTbmHqnpS5JGAKg)　提取码 **`uavm`**　·　[数据集作者主页](https://github.com/zou-longkun/UAVMM3D#2-dataset-download)　·　[论文](https://arxiv.org/abs/2511.22404)

完整划分需要四个包。磁盘空间有限时可逐包下载和解压。只使用两路图像、对应标注及相机内参，Event、LiDAR 和 Radar 可跳过。

| 压缩包 | 下载量约 GiB | 配对帧 |
|---|---:|---:|
| Town01_Opt.zip | 133.2 | 71,636 |
| Town03HD_Opt.zip | 161.2 | 94,341 |
| Town07HD_Opt.zip | 240.2 | 102,841 |
| Town10HD_Opt.zip | 246.9 | 66,011 |
| 合计 | 781.6 | 334,829 |

两路图像和所需标注解压后约 **489 GiB**，训练缓存及权重另留空间。每段需保留以下结构。

```text
data_collect/
└── Town01_Opt/carla_data/00001/clear_day/DJI-avata2/
    ├── images_rgb/      # 时间戳.png
    ├── images_ir/       # 时间戳.png
    ├── boxes_rgb/       # 时间戳.pkl
    ├── boxes_ir/        # 时间戳.pkl
    └── im_info.pkl      # 各自相机的内参
```

## 2. 按同一份划分准备数据

使用本项目的二维多目标跟踪划分。它与数据集论文的单目标跟踪实验不同。不要重新随机拆帧，也不要将原论文分数直接填进本表。

| split | 序列数 | 每路帧数 | RGB 真值框 | IR 真值框 |
|---|---:|---:|---:|---:|
| train | 882 | 233,809 | 658,555 | 657,216 |
| val | 127 | 33,740 | 92,262 | 91,982 |
| test | 253 | 67,280 | 188,892 | 187,767 |

1. 读取 `split.json` 的 `recordings`。每条的 `path` 相对于 `data_collect/`，`sequence_id` 为统一序列名，`split` 指定用途。采集位置分组隔离，整段视频只属于一个集合。
2. 对两路 PNG 文件名的时间戳取交集，按数值升序从 1 编帧。Town07HD 的一段训练视频缺 32 帧 IR，按交集排除即可。保留无目标帧，每条记录的长度应等于 `paired_frames`。
3. 各相机分别用 `im_info.pkl` 中的 `intrinsic` 投影同名 `boxes_*` 中目标的 8 个相机坐标系角点。只保留所有深度大于 `1e-6` 的目标。投影后取外接矩形，裁到 1280 × 720，去掉非正面积框。
4. 每段内按完整目标名排序，从 1 分配 ID。跨帧、跨相机保持同名同 ID。切换序列时重置跟踪器。只用训练集训练，用验证集选权重和参数，冻结设置后跑完整测试集。

## 3. 选择模型

点击下表中的压缩包可下载对应源码。作者、版本与原说明可通过右侧链接查看。每个项目建议单独建环境，避免不同版本 YOLOX、PyTorch 和 CUDA 扩展相互覆盖。

| 方法 | 源码包 | 入口与使用要点 | 原项目版本 |
|---|---|---|---|
| ByteTrack | [ByteTrack.zip](ByteTrack.zip) | 用 `tools/train.py` 训练检测器，`tools/track.py` 跟踪。保留低分候选供二次关联。 | [ifzhang · d1bf019](https://github.com/ifzhang/ByteTrack/tree/d1bf0191adff59bc8fcfeaa0b33d3d1642552a99) |
| BoT-SORT* | [BoT-SORT.zip](BoT-SORT.zip) | 按 README 准备 FastReID，训练入口 `fast_reid/tools/train_net.py`。运行 `tools/track.py` 时开启 `--with-reid`。 | [NirAharon · 2519854](https://github.com/NirAharon/BoT-SORT/tree/251985436d6712aaf682aaaf5f71edb4987224bd) |
| OC-SORT | [OC-SORT.zip](OC-SORT.zip) | 先读 `docs/INSTALL.md` 和 `docs/GET_STARTED.md`，用 `tools/run_ocsort.py` 执行在线跟踪。 | [noahcao · 8462e7e](https://github.com/noahcao/OC_SORT/tree/8462e7e729a93ccd3bd995c0a79a890336cb3a0b) |
| BoostTrack++* | [BoostTrackPlusPlus.zip](BoostTrackPlusPlus.zip) | 解压后进入 `BoostTrack/`。按 README 的 BTPP 配置运行 `main.py`，保留 ReID，勿使用 `--no_reid` 或基础版的消融开关。 | [vukasin-stanojevic · fb5bfc3](https://github.com/vukasin-stanojevic/BoostTrack/tree/fb5bfc3a8f067476565e753b3a73df4d757c9d03) |
| MOTIP | [MOTIP.zip](MOTIP.zip) | 读 `docs/INSTALL.md`、`DATASET.md` 和 `GET_STARTED.md`。先编译 `models/ops`，用 `train.py` 分两阶段训练，再用 `submit_and_evaluate.py` 推理。 | [MCG-NJU · ffc0e90](https://github.com/MCG-NJU/MOTIP/tree/ffc0e905ac196a603027eca8d18fb0dff48c8bcc) |

下载整个仓库并解压后，在顶层目录可一次展开五个项目。

```bash
for file in ByteTrack.zip BoT-SORT.zip OC-SORT.zip BoostTrackPlusPlus.zip MOTIP.zip
do
  unzip -q -n "$file"
done
```

- **前四项**均为检测后关联。按相应项目要求准备 UAV-MM3D 训练集的单路检测器，RGB 与 IR 各自训练和推理。可参考 [YOLOX-X 的 COCO 初始权重](https://github.com/Megvii-BaseDetection/YOLOX/releases/download/0.1.1rc0/yolox_x.pth)。请记录实际检测器及权重来源，若共用检测框须注明。无需本项目自研模型的权重。
- **星号**表示启用外观重识别（ReID）。仅用训练集身份裁剪训练样本，身份键应包含序列名，避免把不同录像的同号目标当成同一架无人机。交付时注明 ReID 配置和训练来源。
- **MOTIP** 独立训练两路，不用前四项的检测框。项目现有实验已在运行，若分工请优先做前四项。复跑时从[作者 COCO 权重](https://github.com/MCG-NJU/MOTIP/releases/download/v0.1/r50_deformable_detr_coco.pth)开始。项目约定每路检测预训练最多 20 轮，逐轮验证 AP50，连续 3 轮不升转入跟踪。跟踪最多 10 轮，逐轮验证 HOTA，连续 2 轮不升停止。每阶段取验证最高，平分取较早轮。这是本项目选轮规则，需在原训练流程之外执行。

## 4. 交回哪些结果

每个方法分别交回 RGB 和 IR 的 **253 个序列文件**、训练及推理配置、权重来源和验证选轮记录。用原图像素坐标输出 MOTChallenge 文本，每行一个跟踪框。例子中的第 1 帧、ID 7 是格式示范。

```text
ByteTrack/rgb/MM3D_0005.txt
ByteTrack/ir/MM3D_0005.txt

1,7,120.0,80.0,32.0,21.0,0.93,-1,-1,-1
```

字段依次为帧号、ID、左上角 x、y、宽、高、置信度和三个占位值。无输出的序列也保留空文件。使用 [TrackEval](https://github.com/JonathonLuiten/TrackEval) 分相机按序列汇总，CLEAR 和 Identity 用 IoU 0.50，HOTA 取 0.05 至 0.95 共 19 档。IDs 为换号总次数。只报在线结果，不插值或使用未来帧修正。

| 方法 | RGB MOTA↑ | HOTA↑ | IDF1↑ | IDs↓ | IR MOTA↑ | HOTA↑ | IDF1↑ | IDs↓ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ByteTrack | — | — | — | — | — | — | — | — |
| BoT-SORT* | — | — | — | — | — | — | — | — |
| OC-SORT | — | — | — | — | — | — | — | — |
| BoostTrack++* | — | — | — | — | — | — | — | — |
| MOTIP | — | — | — | — | — | — | — | — |

## 来源和范围

五份源码均来自表中固定版本，保留原始文件内容、许可证及引用说明。为缩小下载体积，省去部分演示视频、动图、编译产物、缓存以及 BoostTrack 随附的其他基准真值。完整附件请从对应作者仓库获取。数据和训练权重请从原发布方下载，使用时遵循各自协议。
