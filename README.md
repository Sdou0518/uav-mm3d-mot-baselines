# UAV-MM3D 双路多目标跟踪实验说明

**交付目标**　用 ByteTrack、BoT-SORT\*、OC-SORT 和 BoostTrack++\* 跟踪无人机。每个方法分别处理 RGB 和 IR，交付两路逐视频轨迹和 MOTA、HOTA、IDF1、IDs。星号表示开启外观重识别（ReID）。不使用 Event、LiDAR、Radar 或跨相机信息。

[下载数据](https://pan.baidu.com/s/1TzAlk8yeTbmHqnpS5JGAKg) · 提取码 **`uavm`**　｜　[固定划分](split.json)　｜　[数据集作者说明](https://github.com/zou-longkun/UAVMM3D#2-dataset-download)

## 从这里开始

1. 下载整个仓库，进入包含 `README.md` 和 `split.json` 的目录。若已有数据，直接做第 2 节的只读检查。
2. 先用验证集的 **`MM3D_0060`** 检查转换结果。该段有两架无人机，299 对帧。第 3 节给出了可对照的首帧坐标。
3. 解压分配给你的模型，按第 4 节准备环境。接好第 4.1 节的逐轮验证与早停，并按第 5 节做一次格式和评分自检。
4. 全量训练并评测，按第 5 节交回结果。原项目的 MOT17、MOT20、DanceTrack 示例不能直接用于这张表。

**选权重与早停**　RGB、IR 独立训练和选轮。**检测器至少 10 轮，ReID 至少 51 轮**。各阶段从第 1 轮开始完整验证，达到本阶段最低轮数且连续 **5 轮**未提升才早停，达到上限也停止。ByteTrack、BoT-SORT 和 OC-SORT 检测器看 **AP50**，BoostTrack++ 检测器看 **AP50:95**。两个带星号方法的 ReID 看 **本路验证集 HOTA**。请按第 4.1 节接入验证与早停。

> **仓库范围**　四个 ZIP 均为作者源码。这里提供数据划分、格式、运行入口和核对标准。UAV-MM3D 转换程序、专用配置、权重及一键训练脚本不在包内。请在仓库外的工作目录编写转换与调用程序，保留作者代码原样。

<details>
<summary><strong>交给 AI 助手时，复制这段话</strong></summary>

> 请读完 README.md 和 split.json，先核对可用的 GPU、依赖、数据根目录、输出位置及分配给你的方法。原始数据和作者源码保持只读，在独立目录生成数据索引、适配脚本、配置与结果。不要重新划分。按第 3 节核验 MM3D_0060 的两路标注，按第 4.1 节先接好逐轮验证和早停，再按第 4.2 节分别训练和跟踪。RGB、IR 各自选轮，不相加。检测阶段，ByteTrack、BoT-SORT、OC-SORT 使用 AP50，BoostTrack++ 使用 AP50:95。外观阶段仅限 BoT-SORT 和 BoostTrack++，固定本路最佳检测器和跟踪参数，按本路验证集 HOTA 选 ReID 权重。保留原学习率日程，两个 ReID 均使用 `SOLVER.DELAY_EPOCHS = 30`、`SOLVER.WARMUP_ITERS = 2000`、`SOLVER.MAX_EPOCH = 60`。检测器至少训练 10 轮，ReID 至少训练 51 轮，最多 60 轮。各阶段分别从第 1 轮起逐轮完整验证，平分时保留较早轮。达到各自最低轮数且连续 5 轮未提升时早停。达到上限时也停止。加载该阶段全程验证最佳权重。测试集只做最终评测。按第 5 节检查完整性，交回配置、权重来源、逐段轨迹和汇总表。缺少权限或训练设置不明确时，先列出缺项，不要换成示例数据、行人权重或其他模型的检测结果。

</details>

## 1. 下载与目录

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

## 2. 固定划分和文件检查

[split.json](split.json) 是本项目的二维多目标跟踪划分，区别于[原论文表 7 的单目标跟踪任务](https://arxiv.org/html/2511.22404v1#S4.SS2)。种子 732，训练、验证、测试约 **7∶1∶2**。同城 RGB 机位距离不超过 20 米时连边，按连通分组分配整段录像。148 个机位共 102 组，三部分没有重叠机位。无需复制文件或重新随机拆分。

| split | 序列数 | 每路帧数 | RGB 真值框 | IR 真值框 |
|---|---:|---:|---:|---:|
| train | 882 | 233,809 | 658,555 | 657,216 |
| val | 127 | 33,740 | 92,262 | 91,982 |
| test | 253 | 67,280 | 188,892 | 187,767 |
| 总计 | 1,262 | 334,829 | 939,709 | 936,965 |

`recordings` 中的 `path` 相对于四个 Town 的共同父目录，`sequence_id` 用作输出文件名。`paired_frames` 为两路同名 PNG 的数量。按文件名中的数值时间戳升序，取交集后从 1 编帧。训练集 `MM3D_1006` 缺 32 个 IR 时间戳，交集已排除，不能补帧。保留没有目标的帧。

<details>
<summary><strong>复制执行只读检查，核对四个 Town、标注、时间戳和划分</strong>（Linux / Bash / Python 3，无需 GPU）</summary>

只需把第一行的路径改为实际位置，根目录下应直接看到四个 Town。此检查不加载 PKL 内容。

```bash
export MM3D_ROOT="/path/to/data_collect"
python3 - <<'PY'
import hashlib, json, os
from pathlib import Path

root = Path(os.environ["MM3D_ROOT"])
raw = Path("split.json").read_bytes().replace(b"\r\n", b"\n")
if hashlib.sha256(raw).hexdigest() != "9ceac78d6ad9ec713486efc54c780e51bb18854632b4bc22678dc5c578af6fc8":
    raise SystemExit("split.json 与固定版本不同")
spec = json.loads(raw)
for part in ("train", "val", "test"):
    rows = [r for r in spec["recordings"] if r["split"] == part]
    digest = hashlib.sha256()
    total = 0
    for r in rows:
        p = root / r["path"]
        if not (p / "im_info.pkl").is_file():
            raise SystemExit(f"缺相机参数 {p}")
        rgb, ir = ({f.stem for f in (p / ("images_" + m)).glob("*.png")} for m in ("rgb", "ir"))
        ts = sorted(rgb & ir, key=float)
        missing = spec["pairing"]["missing_ir_timestamps"].get(r["path"], [])
        if len(ts) != r["paired_frames"] or rgb-ir != set(missing) or ir-rgb:
            raise SystemExit(f"时间戳或数量有误 {p}")
        for m in ("rgb", "ir"):
            if set(ts) - {f.stem for f in (p / ("boxes_" + m)).glob("*.pkl")}:
                raise SystemExit(f"缺 {m} 标注 {p}")
        h = hashlib.sha256(("\n".join(ts)+"\n").encode()).hexdigest()
        digest.update((r["path"]+"\t"+h+"\n").encode())
        total += len(ts)
    if digest.hexdigest() != spec["summary"][part]["timestamps_sha256"]:
        raise SystemExit(f"时间轴与固定划分不一致 {part}")
    print(part, len(rows), total)
PY
```

应依次打印 `train 882 233809`、`val 127 33740`、`test 253 67280`。若报错，先查解压目录和文件完整性。

</details>

## 3. 生成两路标注并核对

两路使用同一时间轴、同一套序列内身份，各自计算二维框。所有机型合并为一个类别 `UAV`。只加载可信来源的原始标注。

1. 对相机 `m ∈ {rgb, ir}`，从该段 `im_info.pkl` 读取 `K = info[m]["intrinsic"]`。从 `boxes_<m>/<时间戳>.pkl` 逐个读取目标，`item[0]` 是完整目标名，`item[1:]` 是 8 个相机坐标系角点。无需再乘外参。
2. 取序列的完整目标名，按名称排序后从 1 分配 ID。先建立映射再过滤框，目标出画后保留原 ID。切换视频时重置。训练 ReID 时以 `(sequence_id, ID)` 区分身份。
3. 设角点数组为 `P[8,3]`。任一深度不大于 `1e-6` 就跳过该框。计算 `Q = P @ K.T` 和 `uv = Q[:, :2] / Q[:, 2:3]`，对各列取最小值和最大值。裁至 `[0,1280] × [0,720]`，去掉非正面积框，保留浮点坐标。几何投影不等同于遮挡标注。
4. 真值输出用 `frame,id,x,y,w,h,1,1,1`。从 `xyxy` 转为左上角加宽高时直接相减，不额外加 1。两路不要互相复制坐标。

**可复核样例**　`MM3D_0060` 在 `val`。首末文件名为 `10.4400.png` 和 `30.3166.png`，两路各 299 帧、598 个真值框。首帧第 1 个目标 `BP_Drone01_Matrice-600-Pro` 的框如下，数值四舍五入至 0.01 像素。

| 相机 | x1 | y1 | x2 | y2 |
|---|---:|---:|---:|---:|
| RGB | 921.55 | 296.87 | 977.32 | 318.80 |
| IR | 970.29 | 296.87 | 1028.93 | 318.80 |

若两路得到相同的横坐标，先检查是否误用了同一相机的标注或内参。若框数不符，先核对时间戳和身份映射，暂缓长时间训练。

## 4. 四个方法怎样运行

点击下表中的压缩包可下载对应源码。作者、版本与原说明可通过右侧链接查看。每个项目建议单独建环境，避免不同版本 YOLOX、PyTorch 和 CUDA 扩展相互覆盖。

| 方法 | 源码包 | 入口与使用要点 | 原项目版本 |
|---|---|---|---|
| ByteTrack | [ByteTrack.zip](ByteTrack.zip) | 用 `tools/train.py` 训练检测器，`tools/track.py` 跟踪。保留低分候选供二次关联。 | [ifzhang · d1bf019](https://github.com/ifzhang/ByteTrack/tree/d1bf0191adff59bc8fcfeaa0b33d3d1642552a99) |
| BoT-SORT\* | [BoT-SORT.zip](BoT-SORT.zip) | 按 README 准备 FastReID，训练入口 `fast_reid/tools/train_net.py`。运行 `tools/track.py` 时开启 `--with-reid`。 | [NirAharon · 2519854](https://github.com/NirAharon/BoT-SORT/tree/251985436d6712aaf682aaaf5f71edb4987224bd) |
| OC-SORT | [OC-SORT.zip](OC-SORT.zip) | 先读 `docs/INSTALL.md` 和 `docs/GET_STARTED.md`，用 `tools/run_ocsort.py` 执行在线跟踪。 | [noahcao · 8462e7e](https://github.com/noahcao/OC_SORT/tree/8462e7e729a93ccd3bd995c0a79a890336cb3a0b) |
| BoostTrack++\* | [BoostTrackPlusPlus.zip](BoostTrackPlusPlus.zip) | 解压后进入 `BoostTrack/`。按 README 的 BTPP 配置运行 `main.py`，保留 ReID，勿使用 `--no_reid` 或基础版的消融开关。 | [vukasin-stanojevic · fb5bfc3](https://github.com/vukasin-stanojevic/BoostTrack/tree/fb5bfc3a8f067476565e753b3a73df4d757c9d03) |

<details>
<summary><strong>展开源码与环境准备</strong></summary>

```bash
for file in ByteTrack.zip BoT-SORT.zip OC-SORT.zip BoostTrackPlusPlus.zip
do
  unzip -q -n "$file"
done
```

- **ByteTrack、BoT-SORT、OC-SORT** 分别进入项目目录，按各自说明安装匹配的 PyTorch、torchvision，再执行 `python -m pip install -r requirements.txt` 和 `python setup.py develop`。核对 `pycocotools`、`cython_bbox`、`lap`，BoT-SORT 还需安装相应的 FAISS。不同项目都提供 `yolox`，切换方法时检查导入的模块来自当前项目。
- **BoostTrack++** 解压目录为 `BoostTrack/`。参考 `boost-track-env.yml`，其末行 `prefix` 指向上游作者机器，建环境时用去掉该行的配置副本。
- 各模型从自己的工作副本启动，数据路径用绝对路径。训练和测试输出按方法、相机、划分分目录。避免用另一支相机的权重、特征缓存或断点续跑。

</details>

### 4.1 每轮验证与早停

**每个方法、每个相机、每个训练阶段单独选权重。** 两路可以选中不同轮次。检测器沿用各项目配套 YOLOX 的选优指标。两种 ReID 均固定本路检测器，按完整验证集的跟踪 HOTA 选轮。下表中的早停条件是本项目为 UAV-MM3D 设定的实验规则。

| 训练项 | 本路验证集选优指标 | 最少训练 | 连续未提升 | 示例配置上限 |
|---|---|---:|---:|---:|
| [ByteTrack](https://github.com/ifzhang/ByteTrack/blob/d1bf0191adff59bc8fcfeaa0b33d3d1642552a99/yolox/core/trainer.py#L312)、[BoT-SORT](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/yolox/core/trainer.py#L310)、[OC-SORT](https://github.com/noahcao/OC_SORT/blob/8462e7e729a93ccd3bd995c0a79a890336cb3a0b/yolox/core/trainer.py#L310) 的 YOLOX 检测器 | **AP50**（`ap50`） | 10 轮 | 5 轮 | 80 轮 |
| [BoostTrack++](https://github.com/vukasin-stanojevic/BoostTrack/blob/fb5bfc3a8f067476565e753b3a73df4d757c9d03/external/YOLOX/yolox/core/trainer.py#L332) 的 YOLOX 检测器 | **AP50:95**（`ap50_95`） | 10 轮 | 5 轮 | 300 轮 |
| BoT-SORT、BoostTrack++ 的 FastReID 外观模型 | **HOTA**（固定本路最佳检测器及跟踪参数） | **51 轮** | 5 轮 | 60 轮 |

1. **每轮验证。** 每轮保存权重，验证本路全部 127 段、33,740 帧，包含空帧。第 1 轮建立最佳分数。选优和早停使用表中同一指标，按未舍入的分数比较。只有严格提高才更新最佳权重并清零计数。持平或降低都加 1，平分保留早轮。
2. **先比较当轮成绩，再判断是否停止。** 检测器最早在第 10 轮结束后停，ReID 最早在第 51 轮结束后停。满足本阶段最低轮数且连续至少 5 轮未提升时早停，达到上限也停止。最低轮数只限制何时停训。各阶段从第 1 轮开始记录最佳成绩，所有已验证的轮次均可入选。
3. **从检测转到跟踪。** ByteTrack 和 OC-SORT 直接用本路最佳检测器做关联，无须再选跟踪权重。BoT-SORT 和 BoostTrack++ 的 ReID 阶段从第 1 轮重新计数。固定本路最佳检测器、候选阈值和关联参数，只更换外观权重。可复用本路验证检测框，每轮重新提取外观特征，每段重置跟踪状态。按第 5 节读取本路验证集 `COMBINED` 行的 HOTA，不能直接平均各视频的 HOTA。
4. **中断和恢复。** 记录指标名、完整精度分数、轮次、权重路径和验证范围。恢复时按同一指标重放历史。验证失败、漏帧或分数异常时先补验，不能记零或重复计数。如果原来隔几轮才验证，需先补齐逐轮验证记录。若已有 BoostTrack++ 检测日志只记了 AP50，先用各轮权重补算 AP50:95，再重算最佳轮次与未提升次数，不能混用两种分数。

**选轮示例**

- 检测器在第 4 轮取得最佳成绩，此后一直未提升。第 10 轮结束后停训，选第 4 轮。
- ReID 在第 20 轮取得最佳成绩，此后一直未提升。仍要跑完第 51 轮，最终用第 20 轮。
- ReID 在第 51 轮刷新最佳成绩，计数归零。第 52～56 轮均未提升时在第 56 轮结束后停训。
- 若另一条 ReID 训练曲线持续提升到第 58 轮，随后两轮持平，则在第 60 轮达到上限时停止，选第 58 轮。

**原版学习率日程**

- 四个 YOLOX 检测器均采用 `yoloxwarmcos`，先预热再按余弦衰减，末段保持最低学习率。第 4.2 节列出的 [ByteTrack](https://github.com/ifzhang/ByteTrack/blob/d1bf0191adff59bc8fcfeaa0b33d3d1642552a99/yolox/exp/yolox_base.py#L46)、[BoT-SORT](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/yolox/exp/yolox_base.py#L46)、[OC-SORT](https://github.com/noahcao/OC_SORT/blob/8462e7e729a93ccd3bd995c0a79a890336cb3a0b/yolox/exp/yolox_base.py#L46) 示例配置预热 1 轮，[BoostTrack++](https://github.com/vukasin-stanojevic/BoostTrack/blob/fb5bfc3a8f067476565e753b3a73df4d757c9d03/external/YOLOX/yolox/exp/yolox_base.py#L79) 预热 5 轮。保留各自的原始日程和上限，不把 `max_epoch` 设为 10。
- [BoT-SORT 的 FastReID](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/fast_reid/configs/Base-SBS.yml#L43-L55) 和 [BoostTrack++ 的 FastReID](https://github.com/vukasin-stanojevic/BoostTrack/blob/fb5bfc3a8f067476565e753b3a73df4d757c9d03/external/fast_reid/configs/Base-SBS.yml#L43-L55) 均使用 `CosineAnnealingLR`。**保留原版 30 轮衰减延迟**（`SOLVER.DELAY_EPOCHS = 30`）、2,000 步预热（`SOLVER.WARMUP_ITERS = 2000`）和 60 轮上限（`SOLVER.MAX_EPOCH = 60`）。

**为什么 ReID 最少训练 51 轮？** 按[学习率调度器](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/fast_reid/fastreid/solver/build.py#L312-L346)和[轮末更新逻辑](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/fast_reid/fastreid/engine/hooks.py#L263-L267)，在预热已于前 30 轮内完成的情况下，第 31 轮结束后第一次调整余弦学习率。第 36 轮的基础学习率仍约为峰值的 93.3%。进入衰减阶段后，第 47 轮首次低于峰值的一半。本项目让模型在该范围内完整训练 5 轮（第 47～51 轮），再判断能否早停。该下限依据学习率日程设定，实际最佳轮次由验证集决定。训练时请记录实际学习率，保持原配置的 60 轮总日程。

**接入检测验证。** 将 YOLOX 配置副本的 `eval_interval` 设为 1。评估器返回的前两个值依次是 `ap50_95`、`ap50`。AP50:95 是 IoU 从 0.50 到 0.95、步长 0.05 的十档 AP 均值。例如，BoostTrack++ 某轮的 AP50 刷新纪录但 AP50:95 持平，该轮计为未提升，保留此前最佳权重。

**接入外观验证。** 两份配套 FastReID 配置的 `TEST.EVAL_PERIOD` 默认为 1000，训练上限为 60 轮。外部入口需每轮验证并保存权重。若使用原版钩子，在配置副本中将 `TEST.EVAL_PERIOD` 和 `SOLVER.CHECKPOINT_PERIOD` 均设为 1，并按第 4.2 节接入本路验证跟踪。单独调验证频率不会自动早停。

<details>
<summary><strong>复制到外部训练入口的选轮函数（Python）</strong></summary>

按方法、相机和阶段分开保存 `rows`。每轮核对序列名和时间戳后，记录从 1 开始的 `epoch`、`split`、`sequences`、`frames`、指标名 `metric`、百分制原始分数 `score` 和权重路径。`method` 使用表中的方法名，`stage` 为 `det` 或 `reid`。下方示例将 YOLOX 和 TrackEval 返回的 0～1 原始值转为百分制，已是百分制的日志无需再乘 100。

```python
import math

def validation_score(method, stage, *, ap50=None, ap50_95=None, hota=None):
    """传入当前相机的验证结果，返回指标名和百分制分数。"""
    method = method.rstrip("*")
    if stage == "det" and method in ("ByteTrack", "BoT-SORT", "OC-SORT"):
        key, value = "AP50", ap50
    elif stage == "det" and method == "BoostTrack++":
        key, value = "AP50:95", ap50_95
    elif stage == "reid" and method in ("BoT-SORT", "BoostTrack++"):
        key, value = "HOTA", hota
    else:
        raise ValueError("方法或训练阶段不匹配")
    if value is None or not 0 <= float(value) <= 1:
        raise ValueError(f"缺少有效的 {key} 原始值")
    return key, 100 * float(value)


def select_epoch(rows, cap):
    """每次传入同一方法、相机和训练阶段从第 1 轮开始的全部验证记录。"""
    if not rows or not isinstance(cap, int) or cap < 10:
        raise ValueError("需要逐轮验证记录及有效的轮数上限")
    metric = rows[0]["metric"]
    if metric not in ("AP50", "AP50:95", "HOTA"):
        raise ValueError("未知的选优指标")
    # 本实验只有 ReID 按验证 HOTA 选轮。两个检测指标共用 10 轮下限。
    min_epochs = 51 if metric == "HOTA" else 10
    if metric == "HOTA" and cap != 60:
        raise ValueError("ReID 的原始训练上限须保留为 60 轮")
    best_epoch, best_score = 0, -math.inf
    for epoch, row in enumerate(rows, 1):
        score = float(row["score"])
        if (row["epoch"] != epoch or row["split"] != "val" or row["metric"] != metric
                or row["sequences"] != 127 or row["frames"] != 33740
                or not math.isfinite(score) or not 0 <= score <= 100):
            raise ValueError(f"第 {epoch} 轮验证记录异常，请核对并补验")
        if score > best_score:
            best_epoch, best_score = epoch, score
        stale = epoch - best_epoch
        stop = (epoch >= min_epochs and stale >= 5) or epoch >= cap
        if stop and epoch < len(rows):
            raise ValueError(f"第 {epoch} 轮已达到停止条件，请核对实验历史")
    return best_epoch, stale, stop
```

对检测器调用 `metric, score = validation_score(method, "det", ap50=ap50, ap50_95=ap50_95)`，对外观模型调用 `metric, score = validation_score(method, "reid", hota=hota)`。将返回值写入当轮记录并追加到 `rows`，再调用 `best_epoch, stale, stop = select_epoch(rows, cap)`。`cap` 传入配置上限。前三个检测器用 80，BoostTrack++ 检测器用 300，两个 ReID 均用 60。函数根据指标自动选择 10 轮或 51 轮的下限。恢复训练时传入从第 1 轮起的完整记录，进入 ReID 阶段时新建空记录。保存最佳轮、连续未提升次数及停止原因，保留最佳权重和最近恢复断点。若 `stop` 为真，退出本阶段训练循环。多卡训练由主进程汇总分数并向所有进程同步停止决定。

</details>

### 4.2 检测、外观训练与逐帧关联

这四项先检测再关联。要在 UAV-MM3D 上训练的是检测器和带星号方法的外观模型。卡尔曼滤波、匹配和轨迹管理本身没有额外训练轮次。

**训练检测器。** 每路的检测器从相应作者支持的 COCO 初始权重开始，按作者配置在 UAV-MM3D 训练集训练。例如 ByteTrack 的 [YOLOX-X 预训练模型库](https://github.com/Megvii-BaseDetection/YOLOX/tree/0.1.0)。不能将 MOT17 行人微调权重当作无人机训练结果，也不使用自研方法的检测器。记录每个方法实际使用的权重。若多种关联器读同一份检测框，结果表须标明共享检测器。

- ByteTrack 和 OC-SORT 的 `yolox/data/datasets/mot.py` 读取 MOT 风格 COCO JSON。分别生成 `annotations/train.json`、`annotations/val.json`。每张图都写入 `images`，至少含 `id, file_name, width, height, video_id, frame_id`。每个目标含 `id, image_id, category_id, track_id, bbox, area, iscrowd`。单类 `category_id=1`，`bbox=[x,y,w,h]`，`area=w*h`，`iscrowd=0`。图像 ID 在该 JSON 内唯一，帧号在每段内从 1 开始。
- 参考 `exps/example/mot/yolox_x_mix_det.py` 做独立配置副本。确认 `num_classes=1`、两处 `data_dir`、`name`、`train_ann`、`val_ann`。ByteTrack 示例写有 `val_ann="test.json"`，需在副本中明确指定验证集，检查实际读到 **127 段**。不可用测试集挑权重。
- BoT-SORT\* 与 BoostTrack++\* 还需要每路的 ReID 模型。只从训练段裁剪目标，保留身份，参考 `fast_reid/configs/MOT17/sbs_S50.yml`。BoostTrack 的 `tracker/embedding.py` 只预设了部分数据集路径，应从外部接入本路训练的权重。若特征提取未生效，不能把该次结果标星。

<details>
<summary><strong>数据能被读到吗？点开核对 JSON、ReID 裁剪图和两路缓存</strong></summary>

**先选对工作目录。** 使用各项目配套的 YOLOX-X 时，按下表在独立环境中执行。检测配置示例需要复制到工作目录后再改数据路径与类别数。

| 方法 | 命令起始目录 | 检测训练入口 | 检测配置示例 |
|---|---|---|---|
| ByteTrack | `ByteTrack/` | `tools/train.py` | `exps/example/mot/yolox_x_mix_det.py` |
| OC-SORT | `OC-SORT/` | `tools/train.py` | `exps/example/mot/yolox_x_mix_det.py` |
| BoT-SORT\* | `BoT-SORT/` | `yolox/train.py` | `yolox/exps/example/mot/yolox_x_mix_det.py` |
| BoostTrack++\* | `BoostTrack/external/YOLOX/` | `tools/train.py` | `exps/default/yolox_x.py` |

BoT-SORT 的示例会把 `train.json` 用于验证，须改为验证集。BoostTrack++ 的 YOLOX 默认使用 80 类和 COCO 的 `train2017`、`val2017` 目录，配置副本中设置单类并同步调整索引与路径。不要覆盖源码目录的文件。

**检测标注。** 每个 COCO JSON 顶层应有 `images`、`annotations`、`videos`、`categories`，可另附 `info`。单类写成 `"categories": [{"id": 1, "name": "UAV"}]`。视频表的 `id` 对应图片的 `video_id`，图片的 `id` 对应标注的 `image_id`。`mot.py` 按 `data_dir / name / file_name` 找图片。先检查一张图能否打开、框能否落在无人机上，再跑一批。训练集每路应能索引 233,809 张图。

**外观训练。** BoT-SORT 在根目录、BoostTrack++ 在 `BoostTrack/external/` 下，均有 `fast_reid/tools/train_net.py` 和 `fast_reid/fastreid/data/datasets/mot17.py`。若使用这个加载器，把 `FASTREID_DATASETS` 指到该路独立的裁剪图根目录。它只搜索小写 `.bmp`，并从文件名解析身份和相机号。示例如下。

```text
$FASTREID_DATASETS/MOT17-ReID/bounding_box_train/0000001_MOT17-01-FRCNN_0000001_acc_data.bmp
```

第一个数字是由 `(sequence_id, ID)` 映射得到的全局正整数，`01` 是相机号，末尾数字区分帧。同一身份的不同帧必须共用第一个数字。这里借用原加载器的命名格式，只放 UAV-MM3D 训练段裁剪图。配置副本需保留 `_BASE_` 引用关系，核查实际读取的身份数和裁剪图数量。

**ReID 验证只用本路视频。** [FastReID 原版检索](https://github.com/NirAharon/BoT-SORT/blob/251985436d6712aaf682aaaf5f71edb4987224bd/fast_reid/fastreid/evaluation/rank.py#L121-L131)会剔除同身份、同相机的候选图。本实验按序列定义身份，单路没有跨相机正样本，因此按本路验证跟踪 HOTA 选权重。请在外部入口继承 `DefaultTrainer`，让 `test` 在验证集跑跟踪并返回 `{"metric": 100 * hota}`，其中 `hota` 是 TrackEval 汇总的 0～1 原始值。若在训练器外逐轮加载权重验证，需跳过默认检索，并在下一轮开始前完成 HOTA 计算和早停判断。不要虚构相机号或直接清空 `DATASETS.TESTS`，原保存钩子会访问其首项。

**在线跟踪。** BoT-SORT 的 `tools/track.py` 默认从文件读相机运动。缺少对应序列的运动文件时，可在外部调用中选 `cmc_method="sparseOptFlow"`，记录实际选择。BoostTrack++ 的 `tag` 格式为 `视频名:帧号`，例如 `rgb_val_MM3D_0060:1`，构造跟踪器时的 `video_name` 取冒号前的部分。切换模态、权重或检测设置时换独立缓存目录，避免误读上一组特征和运动估计。

</details>

**逐帧关联。** 原仓库的命令行会假定特定的基准目录。外部入口可调用下表的类，避免将数据伪装成 MOT17。输入统一为每帧 `N×5` 的 `[x1,y1,x2,y2,score]`。YOLOX 分数为目标置信度乘类别置信度。先撤销缩放及填充，回到原图像素。保留低分候选，无检测也传 `(0,5)` 的空数组。每段、每路都重新创建跟踪器。

| 入口 | 使用原图坐标时的调用 | 输出 |
|---|---|---|
| `yolox/tracker/byte_tracker.py → BYTETracker` | `update(dets, (720,1280), (720,1280))` | 对象的 `track_id, tlwh, score` |
| `tracker/bot_sort.py → BoTSORT` | `update(dets, bgr)`，开启 ReID 和相机运动补偿 | 对象的 `track_id, tlwh, score` |
| `trackers/ocsort_tracker/ocsort.py → OCSort` | `update(dets, (720,1280), (720,1280))` | 前五列为 `xyxy, ID` |
| `tracker/boost_track.py → BoostTrack` | `update(dets, image_tensor, bgr, tag)`，输入张量高宽为 720、1280，避免二次缩放 | 前五列为 `xyxy, ID`，有第六列时为置信度 |

参数从对应作者的默认配置开始。相机帧率按 15 Hz，候选阈值、匹配阈值、轨迹保留时长、ReID 开关和权重需记入结果。BoostTrack++ 保留 DLO、DUO、丰富相似度、软提升、自适应阈值、ECC 和外观特征。请用在线输出，关闭演示代码的行人专用宽高比筛选与事后插值。

<details>
<summary><strong>训练入口示例</strong>（先准备好自己的数据和配置副本）</summary>

下列原版命令只展示启动参数。正式实验请从已接入第 4.1 节早停判断的外部入口启动。以下变量表示实际文件路径和训练资源。示例不包含数据转换。逐个运行，缺少配置时先停下检查。GPU 数量、总 batch 和权重路径在启动前确定。

```bash
# 在上表所列目录执行，BoT-SORT 将 tools/train.py 换为 yolox/train.py
# EXP 指向已检查过的单路实验配置
python3 tools/train.py -f "${EXP:?}" -d "${GPUS:?}" -b "${BATCH:?}" \
  -c "${COCO_INIT:?}" --fp16

# 在 BoT-SORT/ 下执行。仅在原入口已能正确加载单路数据并执行验证时使用
# 若使用自定义 Trainer，请改用对应外部入口。REID_CFG 指向单路配置副本
python3 fast_reid/tools/train_net.py --config-file "${REID_CFG:?}" MODEL.DEVICE cuda:0
```

四个项目的原始跟踪脚本各有数据集假设。若直接复用跟踪类，使用上表的逐帧接口。不要给原脚本传不存在的 `--dataset uavmm3d` 参数。

</details>

## 5. 统一评分与交付

按方法保存原始轨迹。RGB、IR 分开评分，先按视频计算，再由 TrackEval 汇总。不要对 253 段的百分数直接取平均。测试集只用于冻结配置后的最终评分。

```text
eval/test/rgb/
├── sequences.txt                    # 无表头，每行一个测试序列名
├── gt/MM3D_0005/seqinfo.ini
├── gt/MM3D_0005/gt/gt.txt
└── pred/ByteTrack/data/MM3D_0005.txt
```

IR 使用 `eval/test/ir/`，验证使用 `eval/val/<相机>/`。`sequences.txt` 从固定划分提取对应的 `sequence_id`，每个仅一次。轨迹文件名必须与序列名相同。整段无输出也保留空文件。

预测为 10 列 MOTChallenge 文本。每行依次为帧号、ID、左上角 x、y、宽、高、分数和三个占位值。下面仅示范格式。坐标为原图像素，宽和高必须为正，同一帧不能有重复 ID。空帧不写行，后续帧号照常递增。缺少分数时用 1。

```text
1,7,120.0,80.0,32.0,21.0,0.93,-1,-1,-1
```

<details>
<summary><strong>TrackEval 命令、seqinfo.ini 示例和自检方法</strong></summary>

每个视频的 `seqinfo.ini` 使用自身序列名和实际配对帧数。以下为验证样例，图像后缀按实际数据布局填写。

```ini
[Sequence]
name=MM3D_0060
imDir=img1
frameRate=15
seqLength=299
imWidth=1280
imHeight=720
imExt=.png
```

单独准备 [TrackEval](https://github.com/JonathonLuiten/TrackEval/tree/12c8791b303e0a0b50f753af204249e622d0281a)。如旧代码报 `np.float`、`np.int` 缺失，在单独的评分环境使用兼容的 NumPy 1.23.x 或更早版本。先准备上面的目录和结果，再执行以下 Bash 命令。替换路径和方法名。不要将路径中的 `test` 误用于验证选轮。

```bash
TRACKEVAL="/path/to/TrackEval"
EVAL="/path/to/eval/test/rgb"
METHOD=ByteTrack
mapfile -t SEQS < "$EVAL/sequences.txt"
python3 "$TRACKEVAL/scripts/run_mot_challenge.py" \
  --GT_FOLDER "$EVAL/gt" --TRACKERS_FOLDER "$EVAL/pred" \
  --TRACKERS_TO_EVAL "$METHOD" --SKIP_SPLIT_FOL True \
  --DO_PREPROC False --SEQ_INFO "${SEQS[@]}" \
  --METRICS HOTA CLEAR Identity --USE_PARALLEL False --PLOT_CURVES False
```

- **先自检**。新建独立临时评测目录，只写 `MM3D_0060`。将该段真值的前六列按原样转成预测格式，再补 `1,-1,-1,-1`。两路应分别得到 MOTA、HOTA、IDF1 均为 100，IDSW 为 0。自检文件不能作为实验结果。
- **再正式评测**。读取各路 `pedestrian_detailed.csv` 的 `COMBINED` 行，将 `MOTA`、`HOTA___AUC` 和 `IDF1` 乘以 100，`IDSW` 保留原始整数。简表 `pedestrian_summary.txt` 已舍入，只用于核对。单类接口中的 `pedestrian` 是工具内部类别名，实际目标为无人机。关闭行人预处理，CLEAR 和 Identity 的 IoU 阈值为 0.50，HOTA 在 0.05 至 0.95 共 19 档上汇总。
- 百分数保留两位小数。IDSW 即表中的 IDs，填实际换号次数。若需要两路均值，先取未舍入的两路百分数求平均。报告总换号数时两路相加。

</details>

### 交付检查表

- [ ] 每个方法有 RGB 和 IR 各 253 个测试轨迹文件，每路覆盖 67,280 帧，序列名与 `split.json` 完全相符。核对 RGB 真值 188,892 框、IR 真值 187,767 框。
- [ ] 提供配置副本、外部适配程序、执行命令、环境版本、随机种子、有效 batch、实际学习率日程和预热设置、权重来源或校验值、每路各阶段的选优指标和逐轮验证日志、各阶段最低轮数、连续未提升次数、实际停止原因、训练轮数和入选轮次。注明检测器是否共享、ReID 是否启用。
- [ ] 提供逐视频明细、两路 TrackEval 汇总、下表结果。无完整结果的项目留空，附缺项原因。不要用验证结果或样例结果补位。

| 方法 | RGB MOTA↑ | RGB HOTA↑ | RGB IDF1↑ | RGB IDs↓ | IR MOTA↑ | IR HOTA↑ | IR IDF1↑ | IR IDs↓ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ByteTrack | — | — | — | — | — | — | — | — |
| BoT-SORT\* | — | — | — | — | — | — | — | — |
| OC-SORT | — | — | — | — | — | — | — | — |
| BoostTrack++\* | — | — | — | — | — | — | — | — |

## 来源和范围

四份源码均来自表中固定版本，保留原始文件内容、许可证及引用说明。为缩小下载体积，省去部分演示视频、动图、编译产物、缓存以及 BoostTrack 随附的其他基准真值。完整附件请从对应作者仓库获取。数据和训练权重请从原发布方下载，使用时遵循各自协议。
