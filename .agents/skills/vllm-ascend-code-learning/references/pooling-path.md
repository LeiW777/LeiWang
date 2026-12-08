# 池化方向学习路径

Status: current

覆盖三条典型疑问的完整链路：请求如何进入调度器、KV 池化命中如何回填 block 表、量化配置如何影响显存占用。锚点是检索起点：每次开讲前在工作区实际源码中定位符号，报告 `path:line` 与两个仓库的当前 commit，定位不到时先报告版本差异再讲（约定见 [segment-format.md](segment-format.md)）。

前提：vllm 与 vllm-ascend 已按工作区 sources.lock.json 准备，或用户指定了现成代码位置。vllm-ascend 安装树可用动态定位：

```bash
python -c "import vllm_ascend, pathlib; print(pathlib.Path(vllm_ascend.__file__).parent)"
```

## 阶段 0：全局地图与仓库分工

- **目标**：能一句话说清一条 prefill/decode 请求从进入 vLLM 到占用 KV 的顶层路径，以及 vllm 与 vllm-ascend 各管哪一段。
- **前置**：无。
- **关键符号锚点**：
  - vllm 侧：`AsyncLLM` 或 `LLMEngine`（引擎入口），`Processor`、`Scheduler`、`SchedulerOutput`（V1 引擎核心三件），`KVCacheManager`（KV 生命周期所有者）。
  - vllm-ascend 侧：`NPUPlatform`（平台接入，检索 vllm_ascend 平台目录），NPU 侧 worker 与 model runner（检索 vllm_ascend 的 v1 worker 目录），attention backend（检索 vllm_ascend 的 attention 目录）。
- **跨仓库边界**：vllm 定义平台与 attention 的抽象接口，vllm-ascend 提供实现；边界即接口注册点（在 vllm 侧检索平台注册、在 vllm-ascend 侧检索同一接口的实现类）。
- **检查点问题**：
  1. 一个请求从 API 进到开始 prefill，中间经过哪几个核心对象？
  2. vllm 与 vllm-ascend 的职责切换发生在哪一层，接口在哪边声明、实现注册在哪边？

## 阶段 1：请求进入调度器

- **目标**：讲清一条请求从进入引擎到被调度为 step 输出的路径，含 Waiting/Running 状态迁移与抢占条件。
- **前置**：阶段 0。
- **关键符号锚点**：
  - vllm 侧：`Processor`（请求预处理与调度输入组装），`Scheduler`（每 step 的调度决策），调度状态与输出结构（在 v1 调度目录检索 Waiting/Running 队列与 `SchedulerOutput` 的字段），引擎核心消息循环（检索 v1 引擎目录的 core 循环）。
- **跨仓库边界**：本阶段纯 vllm 侧；vllm-ascend 不参与调度决策，只在 worker 执行层被调用。
- **检查点问题**：
  1. `Scheduler` 每 step 的输入输出各是什么，token 预算和 KV 预算谁在判？
  2. 请求从 Waiting 迁到 Running、再被抢占回 Waiting，各是什么条件触发的？

## 阶段 2：KV Cache 管理与 block 表

- **目标**：讲清 block 的分配、前缀命中、换入换出生命周期，以及 block 表如何映射到物理块。
- **前置**：阶段 1。
- **关键符号锚点**：
  - vllm 侧：`KVCacheManager`（KV 生命周期入口），`BlockPool`、`Block`、`BlockTable`（block 层，检索 v1 的 core/block 目录），前缀哈希与缓存条目（检索 v1 的 kv cache 工具模块中 block 哈希与 cached 条目）。
- **跨仓库边界**：block 逻辑在 vllm 侧；vllm-ascend 的适配在阶段 3。
- **检查点问题**：
  1. 一个逻辑 block 从分配到释放经历哪些状态，前缀命中时哪些状态被跳过？
  2. 前缀命中的判定发生在调度流程的哪个环节，哈希的粒度是什么？

## 阶段 3：Ascend 适配与显存构成（vllm-ascend 边界）

- **目标**：讲清 vllm-ascend 如何接管 KV 分配与注意力计算，量化配置如何改变显存占用结构。
- **前置**：阶段 2。
- **关键符号锚点**：
  - vllm-ascend 侧：NPU worker 与 model runner（检索 v1 worker 目录的 runner，注意区分版本变体），attention backend 实现类（检索 attention 目录的后端基类实现），KV 分配适配（检索 allocator 或 block 相关适配类）。
  - vllm 侧：量化配置入口（检索量化配置到 weight dtype 的解析路径）。
- **跨仓库边界**：vllm 的通用 worker/attention 抽象 → vllm-ascend 的 NPU 实现；KV 池容量计算从 vllm 通用逻辑进入 vllm-ascend 的设备内存规则。
- **检查点问题**：
  1. 同一模型同一卡，权重量化档位变化时，KV 池可用容量差额由哪几项构成？
  2. vllm-ascend 的 allocator 适配替换了 vllm 的哪一层行为，为什么需要替换？
  - 显存构成的实测归因方法（权重/激活/KV 分解）不在此路径展开，走 [ascend-memory-profiling](../../ascend-memory-profiling/SKILL.md)。

## 阶段 4：KV 池化（memcache）链路

- **目标**：讲清外部池命中如何被调度器感知、如何回填 block 表、数据何时真正搬运，以及 P/D 场景的差异。
- **前置**：阶段 2（block 表）；建议已过阶段 3。
- **关键符号锚点**：
  - vllm 侧：KV connector 抽象接口（检索 distributed 下 kv connector 的 V1 接口基类与注册机制；接口方法以实际代码为准，重点关注外部命中数量上报、异步加载、加载完成同步三类语义）。
  - vllm-ascend 侧：memcache connector 实现与存储 worker 协议（检索 Memcache 相关类名），前缀注册与命中查询路径。
- **跨仓库边界**：vllm 的 connector 抽象声明命中与加载语义 → vllm-ascend 的 memcache 实现与远端存储 worker；跨进程边界（connector ↔ Meta/存储 worker）用日志中的初始化与命中输出对照核验。
- **检查点问题**：
  1. 外部池命中的块在 block 表里如何表示，调度器据此做了什么不同决策？
  2. 命中数据从外部池到 NPU 显存的搬运发生在哪个时机，谁触发、谁等待？
  3. P/D 分离时同一前缀在两端如何避免重复计算？

## 阶段 5：验证性收尾

- **目标**：把链路理解落到可观测证据：用一次真实池化服务的命中指标核对自己对回填时序的理解。
- **前置**：阶段 4。
- **衔接**：按 [vllm-ascend-kv-pooling](../../vllm-ascend-kv-pooling/SKILL.md) 拉起带池化的服务并跑前缀验证，观察 external hit/query 增量与服务日志中命中、加载输出的时间线；命中行为与阶段 4 的理解冲突时，以日志和代码现场为准修正理解。
- **检查点问题**：
  1. external hit 增量与 block 回填在日志时间线上如何对应？预热与正式测试的命中差异说明什么？
  2. 若命中率为 0，按链路给出三个最可能的断点位置及各自的日志证据。

## 学习产出

各阶段值得复用的结论（跨版本调用关系、接口语义坑、命中时序的实际行为）按 [experience-archive](../../experience-archive/SKILL.md) 先查重再沉淀，条目关联路径阶段与两仓 commit；学习进度记录约定见 [segment-format.md](segment-format.md)。
