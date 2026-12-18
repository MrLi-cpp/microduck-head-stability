# 数据怎么读

[返回训练历程](README.md)

## 从日志到表格

- [runs.csv](runs.csv) 按启动时间给 16 次运行编号。R12 的目录后来改名为 `MD_001`，启动时间取自原始导出文件名。时间均为北京时间。
- 每次运行的 `params/agent.yaml` 给出计划轮数、是否续训和加载的模型。`params/env.yaml` 给出训练时生效的环境数、扰动和动作限幅。代码版本与采样方向再用当次保存的 `git/microduck_rl.diff` 核对。磁盘上的 `model_*.pt` 按数字排序，取最大编号并统计数量。
- `init_run` 为 `scratch` 表示从零开始，其他值指向来源运行。`init_model` 是来源检查点编号。R11 和 R12 都从 R06 开始，R13 接的是 R12。R14 和 R15 都从 R13 开始，R16 接的是 R15。
- `logged_first`、`logged_last` 是 TensorBoard 标量 `Train/mean_episode_length` 的首末迭代编号。已检查这 16 组序列内部连续，`logged_iterations = logged_last - logged_first + 1`。保存间隔为 250 轮，正常结束也会保存末轮。多次运行有编号重叠或未保存的尾段，不能简单相加来标记最终模型。
- `world_xy_per_axis` 的速度上限作用于世界坐标的两个分量，`body_fore_aft_60deg` 的上限作用于水平速度增量的模长，方向相对躯干正前或正后各偏转至多 60°。两种上限口径不同。`interval_s` 表示训练扰动间隔，单位为仿真秒。

## 曲线和手测为什么分开

[episode-length.csv](episode-length.csv) 来自训练日志。rsl-rl 用最多 100 个最近结束的回合计算一次平均回合长度。对每次运行，按迭代顺序每 2,000 条记录分一组，再对这些均值取算术平均，保留三位小数。尾部不足 2,000 条也单独列出。每次运行重新分组。图中只画 R13、R15 和 R16，横轴从各次运行的 0 起算。这个统计量包含重叠窗口，不能当作独立回合样本。

[trials.csv](trials.csv) 来自当时手记的 40 次回放。R01–R03 用起止步数之差乘以 0.02 秒（物理步长 0.005 秒，策略每 4 步更新一次）。R03 两批各 5 回合，汇总时合并这 10 个数再取中位数。R04、R09 只有秒数，步数留空。R09 按当时反馈归入 2,000 轮测试，未保留能独立确认所加载文件的回放日志。R06 站满 20 秒的次数未记录，因此只作文字说明。

## 头姿测试的坐标系

12 月 12 日的两段结果取自当时动态测试的终端输出。测试加载 R13 的策略和增加限位后的平地环境，种子 42，按物理子步读取四个关节角。减去默认角后，根据关节轴依次组合旋转：

```text
Ry(head_pitch − neck_pitch) × Rz(head_yaw) × Rx(−head_roll)
```

按 ZYX 欧拉角分解，分别取偏航、俯仰、侧倾的绝对值峰值，参考系为躯干。第二段给 16 个环境分别覆盖四维动作的 16 个极端组合，±4 是策略动作值，单位不是度。一次扰动作用到几个环境就计几次。两段都在同一套限位下运行。未保存每帧角度序列，无法从峰值反推振幅分布。

## 在代码里找哪些位置

基线为 [29fe1f1](https://github.com/pollen-robotics/microduck_rl/tree/29fe1f1a50ba2f05f196c3979da8b42622413d21)。以下列出本地训练副本相对该版本的主要变化，链接指向上游原文件。

| 文件 | 本地改动 |
|---|---|
| [tasks/__init__.py](https://github.com/pollen-robotics/microduck_rl/blob/29fe1f1a50ba2f05f196c3979da8b42622413d21/src/mjlab_microduck/tasks/__init__.py#L84-L93) | 平地任务的训练与回放改用 `make_microduck_robust_flat_velocity_env_cfg`。 |
| [tasks/microduck_velocity_env_cfg.py](https://github.com/pollen-robotics/microduck_rl/blob/29fe1f1a50ba2f05f196c3979da8b42622413d21/src/mjlab_microduck/tasks/microduck_velocity_env_cfg.py#L399-L416) | `push_in_fore_aft_sectors` 按躯干朝向采样。`_bounded_head_walk_spec` 约束关节，`joint_pos.clip` 限制动作目标，`_clip_head_command_ranges` 同步限制头姿指令与课程。 |

R16 的训练快照中，训练扰动为 0.80 m/s、2–4 秒、前后各 ±60°。同一快照的回放设置为 0.35 m/s、2–4 秒。12 月 14 日后本地回放改为 0.50 m/s、1–2 秒、前后各 ±75°，不把这套回放参数计入训练。

本仓库保留脱敏后的实验记录和汇总数据。模型、完整训练日志、聊天原文与本地环境均未上传。可以复算这里的统计值，单靠这些文件无法重放策略。
