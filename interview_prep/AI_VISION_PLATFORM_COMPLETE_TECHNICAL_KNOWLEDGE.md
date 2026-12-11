# AI Vision Platform：技术知识库与证据审计

> 研究范围：本地 `ai-vision-platform`、`kb` 两仓库；`/Users/yangruimeng/Resume/base/` 中的 V12 文本、`视觉平台-3.pdf`、`跑冒滴漏.pdf`；`/Users/yangruimeng/Resume/docs/resume_system_2027_2026-10-15/applications/nvidia_dl_kernels_JR2027337/Ruimeng_Yang.pdf`；以及《智能视觉检测平台设计方案.docx》。研究日期 2026-12-10。这些来源已在本机读取，均在当前工作目录外的原件未被修改。`智能视觉检测平台完整设计方案_V7.1.docx` 文件有 OOXML 头但 ZIP 中央目录损坏，未当作已读来源。

## 0. 证据等级和最重要的结论

- **RESUME CLAIM**：NVIDIA JR2027337 版简历的 Shenhao 两条原句见第 12 节。该简历写实习为 Jul.–Aug. 2026，与本任务所述 May–Aug. 2026 冲突，须本人确认。简历文字本身不能证明仓库中的模型真的运行过。
- **ARCHITECTURE DESIGN**：《智能视觉检测平台设计方案.docx》描述 RK3588、Vue/Nginx、FastAPI、SQLite/文件、YOLO RKNN/NPU、7B INT4 VLM、任务 Worker、提示词优化、A/B 等目标。文档里的约 20 ms、500 ms～2 s、5 GB、>95% 缓存命中等均是方案中的估计或目标，非本次测量。
- **VERIFIED IMPLEMENTATION**：`ai-vision-platform` 是 Vue 3/TypeScript/Pinia/Vite 的 mock-first 前端，具备真实状态转换、规则式任务解析、静态候选路由、约束过滤及多页面联动；没有生产推理后端。`kb` 是 FastAPI + Vue + Compose 的边缘骨架，任务保存在进程内列表，`mock` 后端输出固定检测；ONNX/RKNN 为 stub。两仓库没有可见的运行时集成。
- **PARTIAL IMPLEMENTATION**：TaskSpec、ComponentProfile、RouteCandidate、RoutePlan、ReasonCode、业务 Evidence/Review/Event 结构在 TS 中有类型与 mock 数据；图拓扑执行、能力依赖解析、自动实验、真实提示词编译和 Experience Memory 尚无相应服务。
- **VERIFIED TEST RESULT**：尝试 `npm run test:unit -- --reporter=dot`，退出码 127，因 `node_modules` 不存在、`vitest` 未安装。未下载依赖或模型。已有 Vitest 用例只能证明代码库设计了哪些断言，不能称作本次通过。
- **REQUIRES PERSONAL CONFIRMATION**：个人负责范围、真实上线状态、采集量、指标变化、与团队分工及任何面试叙述中的“我做了”均待当事人确认。

## 1. 来源、阶段与矛盾

| 来源 | 可核实内容 | 不能据此声称 |
|---|---|---|
| `ai-vision-platform/README.md`、`src/`、`tests/` | 前端原型，业务与工程工作区、路由演示、证据审阅 mock 流 | 真实模型运行、线上部署、训练/优化成果 |
| `ai-vision-platform/docs/AUTOMATIC_ROUTING_RULES.md` | 更细的 TaskSpec→Capability→候选→硬约束规划原则；明确反对固定六类/词表二分路由 | 所有原则都已变成可执行服务 |
| 《智能视觉检测平台设计方案.docx》 | 较早的六类算法、YOLO/VLM 二元路由、边缘执行与告警/提示词方案 | 已完成、已测量、与较新前端规则完全一致 |
| V12 文本、`视觉平台-3.pdf` | 四平面、对象契约、Plan/Context 双编译、实证选路、运行时风险门、Experience Memory | 当前仓库已经实现这些完整服务 |
| `跑冒滴漏.pdf` | 分层感知、设备基线、时序物理线索、RGB/Thermal、主动视角、证据图方案 | 文中阈值、速度、召回率和物理启发均已测量或总是成立 |
| `kb/README.md`、`backend/app/` | RK3588 单机骨架、HTTP/WS API、推理 backend 接口与 stub | `kb` 正在运行 YOLO/VLM、两仓库已连接 |

明显的设计演化：早期文档让业务用户选六种算法类别，并用“词表内→YOLO，否则→VLM”路由。较新的 `AUTOMATIC_ROUTING_RULES.md` 要求用户只描述业务意图、模态、ROI、时序、风险与输出，平台按 capability 和硬约束选路线；理由是“未知类别”并不等于 VLM 有足够定位/时序能力。另一个冲突：早期 VLM 不可用建议降低告警阈值；新规则明确禁止，改为 `unverified`、人工复核、阻止外部动作。安全相关面试可解释为设计收敛，但**实际决策历史需本人确认**。文档声称 60 秒×5 fps×640×640×3 bytes 约 55 MB，实际原始字节约 **368.6 MB/任务**（十进制）或 351.6 MiB；55 MB 必须有压缩或显著降采样才能成立。`kb` 配置则是 `frame_buffer_seconds=10`、`max_running_tasks=4`，与文档的 60 秒、8 个任务不同。

Git：`ai-vision-platform` 有 `b057a0d Initial commit` 和 `ff6438c feat: implement visual inspection platform UI and core workflows`；后者集中加入 UI、测试、截图、设计说明，不能推断细粒度演化或作者个人贡献。`kb` 当前 `main`，现有目录未见测试文件。两个仓库都保留原状。

## 2. 平台总体架构：设计与验证分层

设计上可分四平面：**Compile Plane** 将业务句子编成可审阅的规格/执行方案；**Optimization Plane** 用冻结数据集比较路线、阈值、模型、提示词；**Runtime Plane** 执行帧流、状态机、证据采集与告警；**Knowledge/Governance Plane** 管理组件、参考图、经验、版本、权限和审计。四者共享不可变的 `task_spec_version`、`route_version`、`model_digest`、`dataset_digest`，才能复现结果。前端是业务工作区、任务创建五步、事件/证据/复核与工程工作区；后端目标应提供编译、注册、评测、发布、推理和追踪 API。设计文档的单机边缘方案为 Vue/Nginx→FastAPI→SQLite/文件→RKNN/CPU VLM；`kb` 只实现其中最小骨架。`ai-vision-platform` 的 `/api/v1/task-compiler/*` 等是 **mock trace**，不是 `kb` 的真实路由；`kb` 实际只有 `/api/health`、`/api/models/status`、`/api/models/class-vocab`、`/api/tasks` 与 `/ws/results/{task_id}`。

完整目标生命周期：业务需求与误报/漏报成本→样例及场景清单→VisualTaskSpec（目标、关系、排除、ROI、持续时间、证据、风险）→逻辑 PredicateGraph→CapabilityGraph→Registry 检索候选→类型/依赖/预算/版本检查→冻结验证集试验→Pareto 选路→签名发布 TaskArtifact→边缘按图执行→EvidenceRecord/RunTrace/FailureRecord→人工反馈→修复实验→影子评估→受控更新。**仅 `TaskInput→TaskSpec→静态候选→前端 mock 发布` 可从当前前端直接验证。**

## 3. 关键对象及关系

`src/types/task.ts` 的 `TaskSpec` 是当前最接近 `VisualTaskSpec` 的实现：`inputProfile`（模态/来源/延迟/参考图）、`target`（定位/身份追踪/关系对象）、`businessCondition`（正常/异常/例外/比较符与阈值）、`exclusionConditions`、`roi`、`temporalRule`、`outputRequirements`、`riskProfile`、`knowledgePolicy`、`alertPolicy`、`unresolvedQuestions` 和版本。TS 仅编译期类型，缺少后端强校验、JSON Schema 和迁移版本。`src/types/component.ts` 的 `ComponentProfile` 包含 capability、输入输出类型、适用模态、生命周期、发布状态、运行后端、设备、延迟/资源档、限制与可用性；`src/mocks/componentRegistry.ts` 是硬编码目录，不是动态注册中心。`src/types/routing.ts` 中 `RouteCandidate` 是组件 ID 列表、覆盖项、约束和**类别化**质量/风险/资源；`RoutePlan` 是主/验证/回退路径的**名称数组**及 reason codes，不是有边、端口、配置的可执行 DAG。`ResultState` 支持 `confirmed_normal/abnormal`、`suspected`、`unverified`、`unsupported`、`invalid_input`、`system_error`；要避免把证据不足误当正常。

其余对象建议如下，均为 **REPRESENTATIVE IMPLEMENTATION**，除标明前端已有的部分：

| 对象 | 必要字段、产生时机和用途 | 当前证据 |
|---|---|---|
| `SceneFingerprint` | camera/镜头姿态、分辨率、光照、运动、目标尺度分布、遮挡、热像是否可用；用于场景切片和路由检索 | 无同名结构 |
| `ObservabilityReport` | 每个目标/谓词的可见度、遮挡、成像分辨率、模态、校准质量、缺失证据；编译阶段拒绝不可观测任务 | 无同名结构 |
| `PredicateGraph` | `person(p)∧riding(p,v)∧head_visible(p)∧¬helmet_on(p)`、时间窗及实体绑定；防止“有一人和一帽”误判穿戴 | 仅 `BusinessCondition`/`RelationRule` 概念 |
| `CapabilityGraph` | 节点如 detection→tracking→relation→temporal；边含输入/输出类型和条件 | `Capability` enum 与 requiredCapabilities 列表；无依赖 DAG |
| `ComponentSpec`/Registry | id、版本、artifact digest、typed ports、参数 schema、设备 ABI、资源上界、健康探针、许可证/来源 | `ComponentProfile` 的静态简化版 |
| `CandidateRoutePlan` | DAG 节点、连线、参数、估算与约束报告；可枚举/编译 | `RouteCandidate` 部分对应 |
| `VisualContextPlan` | 目标绑定、ROI/crop、多尺度图、关键帧、参考图、图像 token 配额 | 前端只有 ROI/evidence 类型 |
| `PromptProgram`/`PromptArtifact` | 模板逻辑、变量/schema/示例策略；编译后冻结文本、视觉附件索引、模型与 hash | `PromptArtifactRecord` 展示 mock 数据 |
| `ExperimentSpec`/`EvaluationReport` | 数据集 hash、候选 route、单变量差异、切片、指标/置信区间/失败分类 | `DatasetRecord`/`EvaluationRunRecord` mock |
| `TaskArtifact` | 通过门禁的 spec、DAG、模型/提示词/阈值、schema 版本、digest、签名、回滚指针 | 前端 `PublishedTaskRecord` 极简模拟 |
| `RouteQualityProfile` | 按场景切片的 P/R/F1、事件延迟、校准、资源、有效样本数 | 目前仅 `quality: high/medium/low` |
| `EvidenceRecord`/`RunTrace` | 帧/clip 引用、框/轨迹、关联解释、模型版本、节点输入输出 hash、耗时/错误与决策 | `src/types/operations.ts`、mock evidence/log 部分对应 |
| `FailureRecord`/`RepairRecord`/Experience Memory | 失败签名、根因假设、修复 diff、前后评测、适用场景、负迁移禁忌 | 无完整持久闭环 |

各对象应以 `task_id, task_version, route_digest, trace_id` 关联；媒体放对象存储/本地文件，事务元数据入 SQLite/Postgres，引用 URI 必须带校验和。设计中的 Task/Route/Failure/Evidence Memory 可把经验证的失败与修复作为检索条目：先按相同模态、目标尺度、设备、版本过滤，再向量/结构化相似度排序，最后以历史评测验证适用性；负经验如“反光导致光流假阳性”须携带禁止条件。Design Voyager 的关系仅能作为**待 V12 原文核对的概念类比**：从实践结果中积累可复用设计经验，不能据此声称平台实现了其算法。

## 4. 编译、路由、执行图：代码走读与正确实现

前端 `src/services/mockTaskParser.ts:126` 的 `parseTaskInput` 先通过显式 `exampleId` 或关键词匹配八种预设任务，未命中落到“未知复杂缺陷”；再覆盖模态/参考图以及少数短语如“人工确认”“减少误报”“持续 2 秒”。这不是通用 LLM parsing。`src/services/mockRoutePlanner.ts` 的 `analyzeTaskSpec` 生成布尔 flags，`createCandidates` 按 `TaskGoalKind` 的 `switch` 产出写死候选，`evaluateConstraints` 检查 bbox/track/时序/OCR/配准、发布可用性、粗粒资源和风险门，`candidateInternalScore=4×quality+latency+resources+risk` 对可选候选排序。硬约束失败不能由评分抵消。`buildPlan` 构造文本路径；`planTaskRoute` 记录 mock API trace。`src/stores/taskCreation.ts` 通过 `sleep(90/95ms)` 显示阶段，`runTest` 从样例 `preview.testSummary` 取结果，`publishTask` 把记录插入 Pinia 数组。**实现缺口：即使 route 为 unsupported，`publishTask` 仍插入 `status:'published'` 记录，模拟响应才写 `blocked`，状态与发布门禁不一致。**另外 `getCandidateComponents` 会过滤找不到的 ID，未专门拒绝 unknown ID；约束主要检查 capability 是否存在，不校验 port、顺序、数据依赖和模态兼容。VLM 不可用时有 `unverified` 分支，但该前端不会实际执行人工复核。

可行编译器分五层：① 把自然语言用 LLM 转严格 JSON，保留来源 span 和未决问题，JSON Schema/Pydantic 校验数值范围、单位、互斥字段；② 规范化为谓词，例如 `helmet_on(person)` 必须先绑定同一人头部的头盔；③ 需求图按 typed capability 展开，建立 `VideoFrame→Detections→Tracks→Relations→Event`；④ 组件求解器在注册表中选类型、模态、设备和版本都兼容的节点，拓扑排序，拒绝环、悬空端口与资源超额；⑤ 冻结可复现 Artifact 并用真实样本测试。LLM 只提出候选；确定性校验决定能否发布。最小方案可用显式模板+规则覆盖常见任务，只有出现跨任务泛化需求时才引入 LLM 和复杂规划。

**REPRESENTATIVE IMPLEMENTATION：执行器接口** `run(frame: Frame, context: RunContext) -> TypedResult`；每个节点声明 `inputs: {port: schema}`、`outputs`、`timeout_ms`、`retry_policy`、`resource_class`。编译时 Kahn 拓扑排序为 O(V+E)，运行时从 `Map<node.port,value>` 取上游结果。失败只对幂等、瞬时错误重试；OOM/模型签名不匹配应停止或切回已验证备份；证据不足输出 `unverified`。视频状态按 `(task_id, camera_id, track_id)` 分区，记录单调 timestamp、最大间隙和 TTL；静态图片不应创建 tracker。模型初始化只在 worker 生命周期进行，warmup、输入 shape、预处理、后处理/NMS 与类别词表一起版本化。

## 5. 模型与视觉算法：按真实需求选复杂度

检测器在图像上输出 `(bbox,class,score)`；NMS 按 IoU 去重。小目标困难在于缩放到 640 后头盔可能只剩数像素，因此要记录头部像素宽度与分布，用原图 tile/多尺度、头部 crop、提高输入尺寸或专门头盔检测器，并评测每种尺度的 recall/latency。分类器对绑定的人头 crop 判“戴/未戴/不可见”；必须把不可见与未戴分开。分割输出像素 mask，适合液体面积/蔓延但标注成本高。OCR 管线先检测表盘/字符区域，透视矫正，再识别字符和单位，用正则/范围/相邻帧一致性验证；VLM 文字读数可作为低频复核，不宜把语言置信度当已校准概率。

跟踪将检测框关联成稳定 ID：预测位置可用 Kalman `x_t=F x_{t-1}+w, z_t=H x_t+v`，Hungarian 在 IoU/外观/运动的代价矩阵上分配；遮挡和交叉会 ID switch，需规定轨迹丢失 TTL，事件不能跨断轨随意累积。Optical flow 求相邻帧位移 `u,v`，经典亮度恒定近似 `I_x u+I_y v+I_t=0`；单一方程欠定，需要局部平滑/正则化。无人机相机运动需先用静态背景特征估计全局 homography/仿射，再求残差流；水的反光、树叶和画面抖动都能产生假流。图像配准在足够匹配点下用 RANSAC 估 H，使 `x'~Hx`，需检查重投影误差、内点率和几何覆盖；非平面、近景视差不能靠单个 H 完美修正。

VLM 只应在业务需要语义或歧义验证时调用。`VisualContextPlan` 需规定一张全景用于上下文、一张目标 crop 用于细节、必要时 head crop/多帧/参考图，并保持 `target_id` 与画面编号一致。Set-of-Mark 可给同帧候选对象叠数字标签，让提问“人 3 的头部是否戴帽”，但标签遮挡、错绑和裁剪顺序也会致错。视觉 token 配额受模型具体处理器和分辨率影响，应记录实际 token/延迟并做多尺度消融。PromptProgram 应编译成不可变 PromptArtifact，绑定 output schema；解析失败只有限次重试，无法校验时 abstain。缓存的是 prompt 组装结果，非图像变化时的模型判断。早期文档的 CoT/ReAct 增延迟数字是估计，且生产要求输出隐藏推理链时不应依赖其真实性。

模型路由可用 `P(错误|场景,观测,模型)` 与成本函数：先廉价检测；若质量门或事件歧义超过阈值，再采多帧/高分辨率或调用 VLM；仅最终高风险或仍不确定的事件进人工。固定置信度阈值不能跨场景泛用；需要按风险预算选择，在验证集上约束 `FN_rate≤ε`、延迟 p95 和 NPU 内存。所有 confidence 都需基于保留集校准；VLM 自述百分比不等于统计置信度。

## 6. 无人机安全帽巡检：事件级方案

**ARCHITECTURE DESIGN/前端模拟**：`task-video-helmet-compliance` 候选含 video quality gate、person/helmet detector、multi-object tracker、Kalman、relation rule、temporal state machine、evidence retriever、VLM verifier；`tests/mockRoutePlanner.spec.ts` 断言需要 Tracker/Temporal、VLM 不可用转未验证。**没有无人机视频真实推理或指标证据。**

可把事件定义为同一 `track_id` 的驾驶人 `p` 与车辆 `v` 关联，`riding(p,v)`、`head_visible(p)`、`helmet_on(p)` 同时在时间窗内判断。关联代价可结合人框脚点与车框/座位空间关系、共同运动、轨迹一致性；仅框重叠很脆弱。头部 ROI 可由人体关键点或上半身几何估计，先用 quality gate 判断头部像素/遮挡，再分类。hard negatives：远处黑发、帽檐、反光、车辆后座乘客、头被遮挡、相邻人的安全帽。时间状态机例如 `unknown→candidate_violation→confirmed`，只在连续可观测的 N 帧或 T 秒满足时确认，缺帧暂停计时；恢复窗口避免抖动。关键帧按清晰度、正面角度、目标尺度和多样性选 2–4 帧，保留全景证明人车关系和 crop 证明头部细节。VLM 仅验证可疑事件，输出绑定 target ID、证据帧和 `yes/no/insufficient`；人审用于高风险动作。

三路比较：直接 VLM 开发快且有开放语义，但对小目标、定位、跨帧身份和成本不利；专门检测+跟踪+规则延迟低、可解释且标注需求高；混合路线先专门模型筛选，再事件级 VLM 复核，适合长视频和歧义样本。应在同一冻结视频集按事件而非帧评测 Precision/Recall、首次告警延迟、每小时误报、VLM 调用率、设备资源；数据需按航线/日期/相机分组，避免近重复泄漏。

《视觉平台-3.pdf》第 19 章还列出五个**待实验候选**：A 整图直接 VLM；B Detector→Rider Relation→Tracker→Head Crop→Classifier→FSM；C B 的困难样本加 VLM；D 每个骑行者 crop 都交 VLM 再时序确认；E 只自动输出极高置信事件、其余 `unverified`。文档明确**不预设混合路线总优于直接 VLM**：若新模型在特定数据和预算内已满足定位、时序、精度与延迟，A 也可发布。D 的成本随目标数增长，E 的自动覆盖率较低但适合高风险场景。真正路线选择须经历硬约束、Scene/OOD、历史质量画像、当前数据评测、Risk Budget 与 Pareto。

## 7. 跑冒滴漏：PDF 方案、数学机制与批判性检验

**ARCHITECTURE DESIGN（`跑冒滴漏.pdf`，8 页）**：PDF 明确采用 Level 0 背景/ROI/温差过滤、Level 1 分割与光流、Level 2 VLM 或主动感知；设备级 Equipment Memory 保存多光照 RGB、热像均值/方差和 canonical pose；再用配准、归一化、差异图、语义过滤、时序物理线索和证据图形成判断。文中 `<2 ms`、`10–20 ms`、过滤 `80–90%`、`95%` 像素重合、`100%` 过滤飞虫、`<3 ms` 光流/滤波，以及各种置信阈值**均为方案陈述，未附可复现实验数据**。无色透明且与环境同温的气体对普通 RGB/热像确有可观测性盲区；无色液体化学成分也不能仅凭图像可靠鉴别。

RGB 可见颜色/纹理/形状，夜间和透明液体弱；热像看相对温差，受发射率、反射、日照、传感器漂移、热平衡影响，同温液体可能不可见。两相机需内外参、时间同步及视差：标定内参 K、畸变系数，外参 R,t；若观察表面近似平面，可用 `x_thermal~H x_rgb`，否则应有深度/分层映射。报告重投影误差和时间偏差；不能把两模态亮度直接相减。

固定视角参照检测：先以静态特征 RANSAC 配准并拒绝低内点帧，再做光照归一化（局部颜色/亮度统计、CLAHE 可试）与稳健背景更新；变化分数 `D_t(x)=|I_t(x)-I_ref(H^{-1}x)|`，对非目标 ROI、阴影和镜面反射做掩码。参考图需同相机、姿态、光照/季节版本。移动摄像机则先全局运动补偿再估局部残差 flow，并用边缘/纹理验证“流动”；旋转叶片、热气、镜头振动可是假阳性。液体蔓延可按分割 mask `A_t=∑M_t(x)` 和边界外扩速度 `ΔA/Δt` 测量，透视下像素面积不是物理面积，需平面标定；阴影/日照变化也可外扩。

PDF 提议 RGB 差异 `D_visual=1-SSIM(I_current,I_ref)` 或 DINOv2 特征距离，热像以 `Z_thermal=(T_current-μ_T)/σ_T` 检测异常。实现时必须在 σ 很小时加下界/稳健尺度，并区分热相机输出是辐射亮度还是真温度；跨日参考库需按设备工况和环境温度分组。SSIM 对局部结构有用但对残余视差、阴影和季节变化敏感；DINO 特征更语义稳健，却可能忽略小裂纹。PDF 的“6-DoF 误差用单个 Homography 消除”仅在平面或纯旋转条件近似成立，三维阀门/管道会有视差，所谓 95% 重合不能无条件引用。

滴漏周期性：沿固定管件 ROI 计算时间信号 `s_t`（亮度变化、blob count、局部流强），去趋势、抗锯齿并按真实时间重采样；自相关 `R(τ)=∑(s_t-μ)(s_{t-τ}-μ)` 峰或 FFT 功率谱可提示周期。只观察 1–2 个周期、帧率低于两倍滴频、相机振动同频或滴速不稳定时不可可靠判定；对 5 fps 视频，超过 2.5 Hz 的周期有混叠风险，且实际需要更高冗余采样。Kalman 可平滑滴点位置/速度但水滴生成、消失与形变违反单目标恒定动力学，需多目标 birth/death 逻辑。热噪声可用非均匀性校正、时域中值、坏点映射、背景差和持续性门限；过度平滑会抹掉小滴。

PDF 具体把 `S(t)=Σ_ROI |v_y(x,y,t)|` 送自相关，提出次峰/主峰 >0.6 与 `0.2–3 Hz`；将 `A(t)=mt+b` 的斜率 `m>ε` 且 `R²>0.8` 作为扩散线索；滴点跟踪使用 `[p_x,p_y,v_x,v_y]` 和 survival score（匹配 +1，中断 −2，约 5 帧）。这些是可测试的**候选阈值**。周期线索可被机械振动伪造；面积线性模型不适合地面排水、间歇滴漏和饱和积水。PDF 的重力方向 ±15°/cos≥0.95 也只适于自由落滴在正确世界坐标中；沿斜管壁、受风、受喷射压力、倾斜相机和 2D 投影都会偏离。不能声称“随机反光和飞虫 100% 被过滤”。

主动巡检时 Next-Best-View 在可达候选动作 `a` 中最大化预期信息增益 `IG(a)=H(Y|E)-E_{o|a,E}[H(Y|E,o)]`，减去移动时间、风险和能耗；相机位姿、碰撞约束、通信质量和遮挡必须进入安全控制。被动视频无需 RL/MDP。Physics-aware evidence graph 可把管接头位置、重力方向、滴落轨迹、下方积液、热差和时间先后表示成关系图；“上方漏点→下方液滴→地面积液”是可检验假设，气流、坡度、毛细作用和反射可破坏该几何启发。最低可行路线往往是固定 ROI + 背景差/分割 + 时序门限；只有复杂移动视角或严重反光才引入多模态/主动感知。所有阈值、检测率与延迟须通过真实站点样本验证。

PDF 列出四种主动算子：zoom/靠近提高目标像素、绕目标移动区别镜面高光、静止采多帧平均热噪声、单麦克风多位置采样声压；NBV 提议 `Utility=ΔH/(αT_move+βE_battery)`。这个比例目标若成本趋近零不稳定，工程上加安全约束和成本下界。2 秒采 30–60 帧热像与文中 9–15 FPS 热相机输入矛盾，按该帧率只可得 18–30 帧。单麦克风声压反推 3D 源位置有严重多解性：必须知道传播衰减/反射、姿态、背景噪声并有足够空间基线；EKF 不会凭空提供可观测性。RGB 引导热像 super-resolution 只把结构先验注入低分辨率温度图，可能“画出”热传感器不存在的细节，不能把 160×120 升采样视作真实 1920×1080 测温。温差应在原始热分辨率验证。证据图中“湿区必比干区冷”“积水必能沿重力反追到接缝”过强：热液体/日照/蒸发条件、管道压力、坡面、雨水和遮挡均可反例。把这些建成软证据和冲突说明，勿作为绝对硬门。

## 8. 实证优化与运行可靠性

冻结数据集须记录媒体 SHA-256、标注版本、采集设备/日期/场景、拆分规则和不可修改的 test split。切片至少包括远小目标、夜间、反光、雨雾、遮挡、抖动、相机更换、未知设备；按事件/站点分组避免邻帧跨训练与测试。逐候选运行相同数据，保存 `ExperimentSpec`（唯一变量、代码/model/prompt digest、环境）、逐样本 trace、混淆矩阵。`Precision=TP/(TP+FP)`、`Recall=TP/(TP+FN)`、`F1=2PR/(P+R)`；事件级与帧级分别报告，明确 abstain 的覆盖率及其样本错误率。小样本用 bootstrap 事件/站点级置信区间，不要把相邻帧当独立样本。发布用 Pareto 前沿：若 A 在精度、延迟、能耗、人工审阅成本上均不差于 B 且至少一项更好，B 可淘汰；再在风险约束内选**最小必要复杂度**。单变量实验/消融包括“无跟踪”“无 VLM”“单帧/多帧”“RGB/热像”“有无配准”，并保留挑战集回归。失败归因要区分观测不足、组件误检、绑定错、时序逻辑错、提示词/模型错、分布漂移及系统故障，定向修复后同时测新切片与老切片。

运行时为每帧/事件写 `RunTrace`：source/frame timestamp、task/route/model/prompt 版本、节点耗时、结果 hash、失败码、资源、decision/evidence URI。队列按 camera/task 限流，设置最大长度、最老帧时限和丢弃策略；实时流通常宁可丢旧帧，不积压产生“过期实时告警”。模型使用独立 worker/信号量、预热和资源准入；超时/崩溃熔断并记录降级。数据源断开、模态失配、低配准质量、VLM 超时都应转 `unverified`/`invalid_input`/`system_error`，不能当正常。通过低置信/高风险/漂移触发选择性验证或补帧；OOD 可用输入质量、embedding 距离、类别分布/置信度漂移，但阈值也需在 OOD 样本上校准。上线采取影子评估、canary、版本固定与一键回滚；安全动作必须人工/安全控制确认。早期文档提到 VLM 不可用降低告警阈值，这会增加误报并可能掩盖未验证状态，较新规则的 abstention 更稳妥。

## 9. 既有项目接入：最小可行适配

先审计入口脚本、模型文件/许可证、Python/系统依赖、预处理尺寸颜色顺序、输出坐标、后处理/NMS、线程安全和硬件 ABI；在隔离容器或进程中复现原 baseline。Adapter 把旧项目包装成 `load()/infer(InputEnvelope)->OutputEnvelope/health()`，标准化 bbox 坐标系、类别字典、分数定义、时间戳、错误码；模型 hash、依赖 lockfile、设备兼容性进入 `ComponentSpec`。以固定样本 smoke test 比对旧入口与 adapter 输出，允许预定数值容差，再测 p50/p95 延迟、峰值 RSS、并发、冷启动、失败恢复。只有 adapter 验证后进入 registry，保留原脚本供回归；不用为抽象统一而重写训练/推理内部。`kb/backend/app/services/inference/base.py` 已给出最小接口，但 `factory.py` 只是按配置构造实例、未调用 `load`；`MockBackend.infer` 无论输入帧是什么都返回固定结果。`db/session.py` 创建 SQLAlchemy engine，但 `TaskStore` 并未使用数据库。`backend/app/api/routes.py` 的 WS 接受连接、发一次 accepted、对 `frame=None` 调用 infer、再发一次 result 并关闭，不是视频帧泵。

## 10. 设计决策面试矩阵

| 决策 | 简单方案及适用条件 | 复杂方案、代价和验证 |
|---|---|---|
| 业务输入 | 固定模板+结构化字段，任务类型少且可控 | LLM 生成 TaskSpec 适合长尾；需 schema、澄清、注入防护、可追踪来源；测解析正确率/人工修正率 |
| 路由 | 单模型固定 pipeline，场景稳定、资源紧 | capability DAG 对跨任务复用有价值；注册/兼容/版本治理成本高；测新任务接入工时及质量 |
| VLM | 不调用或仅离线分析，确定性类别足够 | 事件级验证能处理歧义；有延迟/幻觉/成本；测每小时调用率、边界 case 增益和 p95 |
| 参考图 | 固定机位模板差，背景稳定 | 几何配准/多视角数据库适合移动视角；失败时需拒绝比较；测配准内点率与误报 |
| 时序 | N 连续帧门限，短事件/低成本 | FSM/HMM/贝叶斯适合缺帧、恢复、复杂状态；测事件延迟、抖动与断轨 |
| 证据 | 单截图低成本 | 多尺度/多帧/目标绑定增可审计性但增存储和隐私成本；测复核一致率 |
| 优化 | 人工选少量阈值，数据少 | 自动搜索/贝叶斯优化仅在冻结样本足够时有意义；须防过拟合并用独立 test 集 |
| 部署 | 单机 SQLite/文件适合边缘少任务 | 分布式队列/对象存储适合多站点；成本与一致性更复杂；测故障恢复和吞吐 |

## 11. 可执行性、测试与待补证据

已检查 `ai-vision-platform/tests/mockRoutePlanner.spec.ts`：断言单图不加 Tracker/Kalman、安全帽加 tracking/temporal、持续水流选 optical flow、OCR/registration、被动任务排除 RL、VLM 不可用 `unverified` 和输出硬约束。但由于 `node_modules` 缺失，本次未运行这些断言。未安装依赖，符合低空间约束。`kb/backend` 无可见 test suite；Python 环境也未为此新装包。对真实系统建议优先做：TaskSpec schema 边界与单位测试；组件 unknown ID/port/模态/版本/环与拓扑测试；测试发布 gate 原子性；WS 多帧/断连/超时测试；配准退化/光流全局运动合成图；时序缺帧与 ID switch；风险路由 VLM 故障及外部动作阻断；评估器事件级 TP/FP/FN 和数据泄漏检查。Mock 测试不能证明模型准确率。

**后续须复核**：① 个人贡献、实习起止月份与真实 FastAPI 模型调用需本人或运行日志确认；② 若能提供真实数据/实验日志，验证所有性能和质量指标；③ V7.1 原件需重新拷贝或修复后才能引用。当前不存在任何可独立证明的历史检测率、缩短工期比例、线上规模或个人独立决策记录。

## 12. NVIDIA 简历两条 Shenhao 主张逐条审计

来源为 NVIDIA JR2027337 定制简历 `Ruimeng_Yang.pdf` 与同目录 `.tex`，条目标记 `% Evidence: SH4`、`% Evidence: SH5`，但标记本身不是技术证明。简历写 **Jul. 2026–Aug. 2026**；本任务描述为 **May–Aug. 2026**，时间不一致。

**RESUME CLAIM SH4 原句**：“Integrated computer-vision and vision-language models into FastAPI workflows, keeping task settings separate from reusable processing logic to support inspection-specific behavior.” 技术断言拆解：① CV 与 VLM 被整合；② 工作流使用 FastAPI；③ task settings 与可复用逻辑分离；④ 能按巡检任务改变行为。**ARCHITECTURE DESIGN**：早期 Word 方案 FastAPI Task Supervisor→Model Router→YOLO/VLM→规则/告警，V12 的 VisualTaskSpec→CapabilityGraph→DAG 则给出更成熟、可复用的设计。**VERIFIED IMPLEMENTATION**：`kb/backend/app/models/task.py` 的 `TaskCreate(algorithm_type,target,condition,source_uri)` 与 `services/inference/base.py` 的 `InferenceBackend.load/infer/status` 分开；`api/routes.py` 用 FastAPI 处理任务和 WS；`factory.py` 按 `INFERENCE_BACKEND` 返回 mock/onnx/rknn 实例。这支持“接口分离和可选择后端骨架”。**缺口**：`ONNXBackend`/`RKNNBackend` 明写 stub；无真实 VLM backend、无帧获取与 CV/VLM 联动、无已执行真实模型证据；`TaskStore` 是内存列表，WS 仅在 `frame=None` 上调用一次 infer。面试可解释一种合理实现：持久 TaskSpec→按模态和能力选组件→backend warmup→帧预处理→CV 候选→低频 VLM 验证→规则/证据输出，但不得把代表性实现说成当前代码已完成。需要本人确认是否有未提供的私有代码/部署环境实现了原句更强含义。

**RESUME CLAIM SH5 原句**：“Evaluated model and pipeline alternatives on helmet-detection and industrial-leakage examples, inspecting failure cases and runtime constraints to guide integration choices.” 技术断言：比较候选模型/管线、用安全帽和工业泄漏两个任务、审视失败与运行约束、据此指导整合。**ARCHITECTURE DESIGN**：`视觉平台-3.pdf` 第 7/10 章与 V12 第 17–19 章要求硬约束、Scene/OOD/历史画像、冻结数据、最小差异实验、消融、risk budget/Pareto 和 directed repair；`跑冒滴漏.pdf` 给出 RGB/热像、背景差、flow、Kalman、FFT/自相关、NBV 多路线。**VERIFIED IMPLEMENTATION**：`mockRoutePlanner.ts` 对安全帽与持续水流有不同硬编码候选及约束；`src/mocks/engineering.ts` 有 mock Dataset/Evaluation/Failure Gallery；`tests/mockRoutePlanner.spec.ts` 写了相关路由断言。**缺口**：未见原始样本、模型输出、benchmark harness、度量计算、数据版本或消融报告；因此“evaluated”若指真实实验，需要个人提供记录确认。面试时能深入讲清楚如何公平比较：按相同事件测试集比较直接 VLM、检测/跟踪/规则、混合验证；泄漏比较 RGB 差异、时序 flow、热像融合及主动取证，按场景切片报事件级 P/R、误报每小时、p95 延迟和资源，保持一项变量差异。

## 13. V12 与《视觉平台-3》的独有设计细节

**ARCHITECTURE DESIGN**：V12 的定位是“纯思路版”，明确区分基础能力、按任务选择、待真实数据验证与不默认使用的方法；`视觉平台-3.pdf` 的 38 页进一步说明编译/实证/运行/知识闭环。二者共同强调 **Plan Compiler + Context Compiler 双重编译**：前者决定组件拓扑，后者决定 VLM 实际看到的全景、crop、关键帧、参考图、Set-of-Mark、图像顺序及 token 分配。只改文字 prompt 而不改视野，无法解决小目标信息缺失。Context 的 `target_id` 必须与检测/跟踪实体和 prompt 引用一致，并在 crop 坐标与原图坐标间保存可逆变换。

V12 的 `PromptProgram` 具体分为 `EvidenceProtocol`、`TaskDefinition`、`TargetBinding`、`ObservationSteps`、`HardNegatives`、`VisibilityPolicy`、`Demonstrations`、`DecisionPolicy`、`OutputSchema` 和 `Model-specific Compilation`。可实现为声明式 AST：先由业务侧冻结判断定义，按 `VisualContextPlan` 生成图像引用，选经审查的正负样例，最后针对模型编译消息格式/图像 token，并要求模型只报告原子观察；业务阈值、持续时间、复核策略由代码运行。优点是可重编译到不同模型并逐段消融；成本是 AST/schema 版本与模型适配器维护。对单一固定模型的少量任务，结构化模板足够。

V12/视觉平台-3 的 **Planner–Critic–Deterministic Validator**：Planner 提议多个 Route DAG；Critic 找反例（目标不可见、关系错绑、队列资源超额、VLM 主路高成本）；Validator 不依赖 LLM 判断而检查 DAG 无环、typed ports、组件已发布、模态/硬件/版本、输出覆盖、预算与风险门。Critic 的文本意见本身不能替代 validator；也不能用通用质量分覆盖硬约束。`SceneFingerprint` 某些目标尺度需先检测才能计算，视觉平台-3因此提出独立轻量 `Preflight Profiler`：其估计用于规划，不作为最终业务结论。`ObservabilityReport` 区分模型失败与物理证据不足，是阻止“大模型万能”误用的前置门。

《视觉平台-3》第 7 章路由选择顺序为：硬约束→场景匹配/OOD→历史 `RouteQualityProfile`→记忆可信度/适用范围→当前数据实证→Risk Budget→Pareto→业务偏好→最小必要复杂度。历史画像是带 task/scene、样本量、版本、置信区间和时间戳的条件统计，不能当全局性能常数。V12 的 optimizer 同时搜索 Plan、Component、Context、Prompt、Example、Model、Adaptation 和 Runtime Parameter，可按失败类型收缩搜索空间；候选多且评估贵时用 successive halving，连续阈值/crop scale 可用 Bayesian optimization，整张 DAG 仍需先过结构校验。

运行时状态是 `Primary→Acquire More Evidence→Verification→Fallback/Abstain` 的条件转移，而非所有帧都串行走全部步骤。`Evidence-first Escalation` 优先补可观测信息（更清晰帧、更近视角、参考图）再换大模型。`Runtime Risk Gate` 使用验证过的场景适用范围、质量、模型冲突、OOD 和业务风险作条件；风险估计只能基于有标签数据校准。Shadow Route 在不影响线上动作情况下比较候选，Route Regret 记录相对于可观察替代方案的损失，但影子结果若没有标签只能做代理指标，不能宣称真实 regret。

Experience Memory 在《视觉平台-3》第 14 章明确是四种：Task Memory（结构/业务约束）、Route Memory（已验证拓扑与适用域）、Failure & Repair Memory（失败模式、修复和**测得**结果，保留负经验）、Evidence Memory（代表性正负、hard negative、OOD 和 crop）。Memory consolidation 合并重复、记录 provenance、evidence strength、版本与 stale 状态；context-aware retrieval 按 TaskSpec、SceneFingerprint、约束和组件版本过滤。它是规划 prior，不是免验证的答案。文档提及 Design Voyager 可理解为“由历次设计/评估积累可检索经验”的方法启发；平台未显示已实现该研究系统。通用 LLM Planner 先用即可，只有积累足够高质量轨迹后才考虑专项蒸馏。

## 14. 架构演化：问题、修正和未解决的张力

**ARCHITECTURE DESIGN**：早期《智能视觉检测平台设计方案.docx》面向单机 RK3588 和有限任务，强调六类算法入口、YOLO 词表匹配、标准/严格模式、固定置信度和 VLM 提示词模板。其优点是实施路径短、用户界面简单、边缘设备易部署，对“已知目标是否存在”的任务足够直观。缺点不是六类完全无用，而是把**业务目标分类**当成**算法选择的充分信息**：同属于“条件识别”的单图戴帽与无人机视频戴帽，在 identity、可见性和事件时序上差异巨大；“词表外→VLM”不能保证 bbox、微小目标辨认、校准或实时性。单一 confidence 也无法表达“头部不可见”“目标错绑”“组件故障”。较新的 V12 和《视觉平台-3》在这些缺口上引入中间表示、可观测性、候选 DAG、实证选择和运行时风险门。`docs/AUTOMATIC_ROUTING_RULES.md` 是向较新设计靠近的前端原型规则，不等于后端已按它执行。

具体演化可视作四次解耦：① `Business Requirement` 与算法配置解耦，业务只定义判定边界、输出责任和风险；② Predicate 与 Component 解耦，`helmet_on(p)` 可以由专门分类器、关键点+规则或 VLM 观察实现；③ design-time route selection 与 runtime per-sample gate 解耦，避免每帧重新让 LLM 规划；④ observation、verification、fallback 解耦：观察证据不足要补证，模型输出冲突要验证，服务超时要 fallback，这三种情况的故障责任不同。架构复杂度也带来代价：Schema/Registry/版本管理、标注数据、实验平台和运维成本。因此在任务数量少、场景固定、单模型已达业务预算时，应保留模板化 pipeline，不应为了“平台化”引入无效组件。

一个值得在设计评审明确的问题是 **业务定义冻结与变化治理**。业务改“未戴帽持续 2 秒才告警”为 5 秒，理论上只需改 TemporalRule，但必须重评事件级指标和告警延迟；改变“头不可见时算未戴”则改变标签语义，旧数据集不再可直接比较。版本号应区分 `semantic_version`（标签/业务定义）和 `implementation_version`（路线/模型/阈值），不能把后者优化结果自动解释为前者改进。

## 15. 可执行编译：从中文需求走到 Artifact（REPRESENTATIVE IMPLEMENTATION）

示例输入：“无人机巡检道路时，对正在骑行电动车且头部清晰可见的人，若连续 2 秒未佩戴安全帽，则生成含骑行者位置、全景和头部关键帧的事件；头部不可见不得判违规；设备只有单路 5 FPS 边缘处理能力。”这里的 2 秒/5 FPS 是**演示输入**，不是历史项目配置。Compiler 首先提取实体 `Person p`、`Vehicle v`、属性 `helmet_on(p)`、关系 `riding(p,v)`、可观测条件 `head_visible(p)`、时序 `duration≥2s`、输出 `bbox/event/evidence`、例外 `head_not_visible→unknown` 和设备预算。需要澄清的是：骑行者与乘客如何定义、连续 2 秒是否允许短暂遮挡、镜头切换时是否继承事件、误报与漏报的优先级。LLM 不得替业务方臆造这些答案。

可表示的规格片段：

```json
{
  "task_id":"helmet-rider-demo", "semantic_version":"1.0.0",
  "input":{"modality":"video","nominal_fps":5,"camera_motion":"mobile"},
  "entities":["person","electric_bike"],
  "positive":"riding(person,bike) AND head_visible(person) AND NOT helmet_on(person)",
  "event_rule":{"min_duration_ms":2000,"identity_scope":"track_id"},
  "unknown_when":["head_occluded","head_effective_pixels_below_minimum","track_lost"],
  "output":{"event_bbox":true,"evidence":["full_scene","head_crop","keyframes"]},
  "deployment":{"device":"edge","max_p95_latency_ms":400,"source_count":1}
}
```

谓词图不是线性字符串。令 `P=person(p)`、`V=vehicle(v)`、`R=riding(p,v)`、`H=head_visible(p)`、`N=¬helmet_on(p)`、`T=sustained(R∧H∧N,p,2s)`，则 `R` 依赖 P,V 和关联证据，`N` 依赖 H 和头部定位，T 依赖稳定 identity 与带时间戳的观察；事件 `E=T∧quality_ok`。三值逻辑可用 `{true,false,unknown}`：若 `H=false/unknown`，`N` 不能被简单设为 true；`unknown` 应沿图传播到 E。一个可维护表示是 `PredicateNode{id,op,arguments,preconditions,unknown_policy,evidence_requirements}`，让代码规则和模型观察分开。

能力图把 P/V→Detection，R→Association，跨帧 p→Tracking，H→HeadLocalization+Visibility，N→Classifier 或 VLM、T→TemporalFSM，E→EvidenceBuilder。**Capability** 是接口能力，**Component** 是具体版本实现；例如 `tracking` 可由 ByteTrack、BoT-SORT 或既有 tracker 提供。Registry 搜索须按 `capability ∩ modality ∩ hardware ∩ approval ∩ version` 过滤，之后才做成本与质量比较。若目标必须给 bbox，纯自由文本 VLM 路线需要可靠定位组件或可验证的定位输出，不能只因能说“有人未戴帽”就通过。

候选 A（Direct VLM）、B（Detector→Association→Tracker→HeadClassifier→FSM）、C（B 的疑似事件进入 VLM）、D（每位骑行者 crop 进入 VLM）、E（高置信自动输出，其余 abstain）覆盖不同假设。静态检查对 A 发“小目标/时序/目标绑定风险” warning，对 D 发“目标数×调用频率可能超时” warning，对 B 发“遮挡时 head visibility 与 hard negative 覆盖” warning；warning 引导实验，只有硬约束失败才淘汰。对 C 编译 `VisualContextPlan`：清晰全景 1 张、骑行者 crop 1 张、头部 crop 1 张、相隔足够时间的关键帧 2–3 张，附每张与原图的坐标变换及 target ID；模型视觉 token 预算由实际 tokenizer 测量。`PromptProgram` 的 `ObservationSteps` 可以要求分别报告 `person_vehicle_relation`、`head_visible`、`helmet_evidence` 和证据帧 ID；最终 2 秒规则由 FSM 计算。

完整 Artifact 示例结构：

```yaml
artifact_id: helmet-rider-demo@route-3
semantic_spec_digest: sha256:...
route:
  nodes: [decode, quality, detect, associate, track, head_crop, classify, temporal, evidence, verify]
  edges: [decode.frame->quality.frame, quality.frame->detect.frame,
          detect.boxes->associate.boxes, associate.riders->track.observations,
          track.tracks->head_crop.tracks, head_crop.crops->classify.images,
          classify.states->temporal.observations]
  conditional: [temporal.suspected->verify.event_context]
component_digests: {detect: sha256:..., track: sha256:...}
model_digests: {helmet_classifier: sha256:...}
context_plan_digest: sha256:...
prompt_artifact_digest: sha256:...
runtime_policy: {verify_on: ambiguity, abstain_on: [head_invisible, severe_ood]}
evaluation_report: eval-2026-demo
rollback_to: helmet-rider-demo@route-2
```

图 validator 的形式化不变量：每个节点 id 唯一且在 Registry 存在；每条边源/目标 port 存在且 `schema_out <: schema_in`（坐标系、色彩空间、单位也属于 schema）；必需输入都有生产者或外部输入；Kahn 拓扑排序能消耗全部节点；条件分支可达且有终态；所有节点有超时/错误语义；资源峰值与设备预算兼容。以 5 FPS、每目标 VLM 800 ms 为例，若单实例串行，3 位骑行者每秒需 15 次调用，服务需求约 12 秒计算/秒，显然不能每帧每目标调用；只对事件疑似区间调用或改变路线。这里 800 ms 是用于容量推导的假设，不是测量。

```python
# REPRESENTATIVE IMPLEMENTATION；不是仓库代码
def validate_route(plan, registry, external_inputs, budget):
    ids = {n.id for n in plan.nodes}
    assert len(ids) == len(plan.nodes)
    for node in plan.nodes:
        spec = registry.require_published(node.component_id, node.version)
        validate_params(node.params, spec.parameter_schema)
        assert spec.device in budget.supported_devices
    for edge in plan.edges:
        src, dst = plan.node(edge.src), plan.node(edge.dst)
        assert compatible(src.output_schema(edge.src_port),
                          dst.input_schema(edge.dst_port))
    assert required_ports_satisfied(plan, external_inputs)
    order = topological_sort(plan)  # 无法排序全部节点即有环
    assert estimate_peak_memory(plan, order) <= budget.memory_bytes
    assert critical_path_p95(plan, order) <= budget.latency_p95_ms
    assert required_outputs_covered(plan) and safe_terminal_states(plan)
    return order
```

`critical_path_p95` 不能简单把节点 p95 相加当精确整体 p95：分布相关、并行/队列等待与尾延迟会改变结果。编译期用保守估算准入，发布前须在目标设备上压测。若每帧不同任务共享一个 NPU，测单任务延迟还不足以推导多任务吞吐。

## 16. Registry、typed contract 与异步执行器的工程细节（REPRESENTATIVE IMPLEMENTATION）

现有 `ComponentProfile` 只列 `inputTypes/outputTypes` 等宽泛枚举。真正允许自动拼装的契约需要**语义类型**：例如 `BoundingBoxes<FrameSpace, xyxy, pixels>` 与 `BoundingBoxes<CropSpace, cxcywh, normalized>` 都是 boxes，但不能直接连；热像 `Kelvin` 与 RGB 像素不能相加；视频 `timestamp` 应用单调时钟/来源时钟及同步误差。每个输出可携带 `frame_id`, `source_id`, `coordinate_space`, `transform_to_source`, `timestamp_ns`, `model_digest`, `confidence_definition`。参数 schema 要规定范围和相互依赖，如 `detection_interval≥1`、`max_track_gap_ms < event_merge_window_ms`；版本要至少区分代码、模型权重、预后处理和类别词表。

```typescript
// REPRESENTATIVE IMPLEMENTATION；可由 JSON Schema/Protobuf 生成跨语言类型
interface Port<T> { schemaId: string; schemaVersion: string; value: T }
interface Detection { xyxy: [number,number,number,number]; classId: string;
  score: number; frameId: string; coordinateSpace: 'source_pixels' }
interface ComponentManifest {
  id: string; version: string; digest: string; capabilities: string[];
  inputs: Record<string,{schemaId:string;required:boolean}>;
  outputs: Record<string,{schemaId:string}>;
  parametersSchema: object; supportedModalities: string[];
  runtime: {device:string;memoryBytes:number;warmupMs:number;maxConcurrency:number};
  failureModes: string[]; retryableErrors: string[]; fallbackCompatibleWith: string[];
}
```

Registry 的查找不能只看名称相似度；先按 capability 和硬条件形成可行集，再依据经验画像排序。一个组件依赖版本化前处理、某 CUDA/RKNN runtime 或字体/OCR 字典时，这些也属于依赖闭包。若 `A@2` 只接受 `Detections@2`，而检测器产 `Detections@1`，可插入有损/无损 converter，但 converter 也是正式组件，必须测开销和精度影响。升级组件版本可能改变 confidence 定义，因此旧阈值和校准器未必兼容。注册时应通过 conformance test：空输入、非法 shape、设备缺失、超时、线程/进程安全、坐标边界、确定性以及模型文件缺失。

执行器可以每路视频一个轻量逻辑 worker，但 NPU/VLM 实例应由设备池共享，不能简单“每任务一个模型副本”。异步架构是 `Source Reader → bounded latest-frame queue → preprocessing → graph scheduler → event/evidence sink`。Graph scheduler 对同一 `track_id` 保持有序，对无状态检测可以跨帧并行；帧 t 的结果迟到时，时序节点按事件时间处理并设置 watermark，超过允许迟到范围则标记过期，不能倒写已确认事件。Frame queue 容量 `K`、输入率 `λ`、服务率 `μ`；当 `λ>μ`，无界队列长度近似以 `(λ−μ)t` 增长，延迟和内存持续变坏。Latest-frame policy 可保实时观察，但对“每次滴落都计数”会丢事件，需按任务选择丢旧帧、均匀抽样、局部缓存或降低输入 FPS。

组件错误分类影响动作：`InvalidInput`（错误 shape/损坏帧）拒绝该帧并记录；`TransientIO` 可短重试并带 jitter；`ModelUnavailable/OOM` 熔断，切已验证 fallback 或 `unverified`；`SemanticUncertainty` 不重启服务，而是补证/复核；`DeadlineExceeded` 取消尚未开始的 VLM 调用，防止积压。副作用如告警、机器人动作应有幂等键 `task_id:event_id:action_version`。跨重启恢复事件状态需 checkpoint：track ID 仅在同一 stream epoch 有效，源重新连接后要换 epoch，避免错误续接。模型/配置热更新采用新 Artifact shadow-load、warmup、原子切换，再 drain 旧 worker；不能在一条事件中混用两个 threshold 版本。

现有 `kb` 的 `factory.get_inference_backend()` 复用同名 backend 单例，但并不调用 `load()`；`MockBackend.status().ready=True` 与 `loaded=False` 可同时出现。因此生产接口还应明确 `created/loading/ready/degraded/failed` 状态，并由启动时或首次请求的受控 warmup 负责加载。WebSocket 当前在 `frame=None` 上返回一次结果，真实视频应从 source reader 接收帧、附 `frame_id` 与时间戳，并考虑客户端慢消费时的 backpressure。`kb` 的 `TaskCreate.algorithm_type` 是裸 `str` 且默认 `yolo`，并未由 Pydantic `Literal` 限定，注释“yolo or vlm”不能代替运行时输入验证。持久化的 `database_url`/SQLAlchemy session 存在，但任务仍放在 `TaskStore` 的内存列表。

## 17. 主要视觉组件：数学、契约、替代和验证

### 17.1 Detection、classification、segmentation 与关键点

Detector 输入 `Tensor[B,C,H,W]`、输出原图坐标中的 `(bbox, class, score)`。对 letterbox 到 640 的图片，必须记录 scale 与 padding，再用逆变换返回原图：`x_src=(x_model-pad_x)/scale`。NMS 按类别与 IoU 抑制重复框，但近邻多人/安全帽会互相遮挡，过高 IoU 阈值可能留下重复，过低可能误删真实对象。对小头盔，若原图宽 12 px 经缩放只剩 3 px，局部纹理已不可靠；“先在大图找人，再裁头”可能比整图放大省算力，但若第一步漏检就无从补救。可比较 tiled inference、提高输入尺寸、专门 head detector、多尺度特征或利用 track 预测重访区域；切图需要跨 tile 合并与边界处理。

Classifier 以已定位 crop 输出头盔状态概率，训练/评测标签必须包括 `helmet`, `no_helmet`, `head_not_visible`, `not_rider` 或相应 reject 类；否则不可见样本被强迫映射到违规/正常。Segmentation 用 mask 计算水域面积、边缘或连通性，输出 `mask` 的坐标/像素面积与输入裁剪变换；面积判断受透视影响，物理面积需要平面单应/深度和尺度。Pose/关键点可估头部位置、可见度和人车姿态，但远距离关键点亦会失效。每个模块不只测整体 mAP/F1，还应按小目标像素、遮挡、视角、设备切片评估；局部 recall 上界限制整条串联管线 recall，例如 detector recall 0.90、head visibility recall 0.95、classifier recall 0.90，在独立近似下串联上界约 `0.90×0.95×0.90=0.77`，实际误差相关不能简单相乘，但说明早期漏检会传播。

### 17.2 Tracking、关联与时序状态

Kalman 对线性高斯状态使用预测 `x⁻_t=F x_{t−1}`, `P⁻_t=F P_{t−1}Fᵀ+Q`，更新 `K=P⁻Hᵀ(HP⁻Hᵀ+R)⁻¹`, `x_t=x⁻+K(z−Hx⁻)`。匀速模型可令状态 `[c_x,c_y,v_x,v_y,w,h]`，`F` 用真实 `Δt` 而非固定帧间隔。移动无人机时需先估相机全局运动，否则 Kalman 会将相机运动误当目标速度。关联成本 `C_ij=α(1−IoU)+β d_mahalanobis+γ d_appearance+δ d_relation`；匈牙利算法在门限后的成本矩阵找最小匹配，未匹配检测生成新轨迹、未匹配轨迹进入短暂 lost。ByteTrack 一类方法利用低分框补关联；BoT-SORT 类方法可加外观/相机运动补偿。它们是候选实现，现有仓库仅在 Registry mock 中出现 Tracker/Kalman 名称。

Person–vehicle association 是二部图匹配：候选人脚点/身体中心与车辆座位/上方 ROI 的几何关系、轨迹速度一致性和时间重叠形成边分数。单帧“人框与车框相交”会错绑路边行人、并排车辆和后座乘客；关系模块应给 `relation_id`, `person_track_id`, `vehicle_track_id`, `confidence`, `evidence_frames`，事件从同一绑定链获取头部 crop。业务若区分驾驶员与乘客，需要 pose、相对车辆前后位置与更多视角；若不可分，应输出 `unknown_role`。

明确的 FSM 可设 `UNKNOWN→OBSERVING→SUSPECTED→CONFIRMED→RECOVERING→CLOSED`。每条 track 用事件时间累积可观测的违规持续时长，而非帧数硬乘 1/FPS。例：t=0.0,0.2,0.4 秒连续看到未戴；t=0.6–1.4 秒遮挡；t=1.6 秒再看到未戴。若业务要求连续 2 秒**可见**，不能在遮挡期间照常计时；可暂停或重置，取决于经确认的业务规则。`N consecutive frames` 对降帧、RTSP 断流与不同 FPS 不等价于固定时长。HMM 在隐藏状态噪声高、转移规律可估时可用 `P(s_t|o_1:t)` 滤波；但需要可靠转移/发射概率、调参和解释，简单规则足够时 FSM 更适合。Bayesian fusion 同样需要校准条件概率，不能把两个未经校准的“0.9”相乘称为 0.99 置信。

### 17.3 OCR、配准、几何测量和变化检测

OCR 的稳健链路是定位表盘/铭牌→透视矫正→文本检测→识别→语法/单位/范围检查→多帧一致性。Homography 由至少四对非共线 2D 对应点求 `x'~Hx`，8 个自由度（尺度任意），常用 RANSAC 排错匹配。内点数多并不保证可靠：特征可能只在一个角落，远离该区域的外推误差仍大；要检查内点空间覆盖、重投影误差、条件数和目标 ROI 是否处于有效区域。若物体有深度起伏或相机平移，平面 homography 会在不同深度产生残差，应改局部平面、深度配准或限定任务视角。变化检测前还需匹配曝光、白平衡、局部阴影；否则像素差/SSIM 对光照极敏感。`SSIM=(2μ_xμ_y+C₁)(2σ_xy+C₂)/[(μ_x²+μ_y²+C₁)(σ_x²+σ_y²+C₂)]` 在窗口内比较亮度/对比/结构，可生成局部差异图，但小缺陷可能被窗口平均稀释。结构特征嵌入如 DINO 能抗部分光照变化，却可能过度不变而忽略需要检测的细小缺陷。应在真实负例（光照/姿态改变）和正例（划痕/漏液）上挑阈值。
## 18. 泄漏检测算法逐层展开：输入、推导、实际陷阱

以下按 `跑冒滴漏.pdf` 的结构补充；除数学推导外，阈值与性能数字均为设计候选。

### 18.1 物理可观测性与设备基线

泄漏不是一个单一视觉类别：可见外观可能是湿斑、油膜、滴点、喷流、结霜、温差或设备抖动；无色且与环境同温的气体对普通 RGB/热像可能没有直接信号。先写 `LeakObservabilityReport{medium,expected_signal,sensor_modalities,view_distance,target_pixels,known_blind_spots}`，再决定算法。热像测的是辐射亮度，经发射率、反射环境和大气校正才可近似温度；金属反射面尤易显示环境热源。透明液体的 RGB 证据可能只是折射或镜面高光，雨水与清洗液可同形。仅凭普通影像不能可靠识别无色液体化学成分。

设备基线 `EquipmentMemory` 应以设备 ID、相机、canonical pose、工况、环境温度与光照天气为键保存多参考图、热像均值 `μ_T(x,y)` 和方差 `σ_T²(x,y)`。当前疑似异常帧不能无条件更新 baseline，否则慢漏会被背景模型逐渐吸收；仅在高置信正常、姿态匹配、无遮挡时受控更新，并保存可回滚版本。热像 z-score `Z=(T−μ_T)/max(σ_T,σ_min)` 须给分母下界，设备工况/日照改变需先用非故障背景区域估全局偏置。PDF 提议 `Z>3`，但双侧异常、多像素比较和空间相关使整帧 FPR 不等于单点高斯尾概率；现场负例才可定阈值。

### 18.2 RGB–Thermal 标定、配准与同步

像素成像关系为 `λ[u,v,1]ᵀ=K[R|t][X,Y,Z,1]ᵀ`。RGB/热像各有内参、畸变和两者相对外参，可用两相机均可见的热标定板估计。跨模态同一点映射需要深度；单个 H 只适合近似平面或纯旋转，三维阀门、管道和地面分处不同深度时可用 LiDAR/SLAM 深度重投影，或按局部平面配准。热像 9–15 FPS 与 RGB 30 FPS 要按时间戳对齐，记录最大 `Δt`；机器人运动时，即使 100 ms 偏差也可产生明显假边缘。普通 RGB 特征不一定在热像可见，需共同几何边缘、专用靶标或互信息优化。输出配准质量、目标 ROI 重投影误差和有效像素 mask；质量差时拒绝精细像素差。

PDF 的 guided filter 假设局部 `q_i=a_k I_i+b_k`，让 RGB 边缘引导热像插值。它可减少显示 halo，但 RGB 边界不一定是温度边界，因此可能注入虚假细节。原始 160×120 温度须保留并用于温差验证；1920×1080 的“增强热图”不是同分辨率真实测温。若训练融合网络，除了 PSNR，还要测温度峰值误差、边缘位置误差和异常检出/FNR；物理靠近或光学焦距变化有时比算法升采样更有效。

### 18.3 背景建模、差分、SSIM 与移动相机

MOG2 将每像素历史颜色拟合为高斯混合，匹配常见成分视为背景；固定机位适用，移动机器人必须先配准或到 canonical pose 再建短时局部背景。学习率过快会吸收缓慢扩散的积液，过慢会把日照变化当持续前景。Level 0 的关键指标是候选 recall：若滤掉 90% 正常帧同时漏掉小滴，后级再强也无用；可随机抽一部分被滤帧进入审计，估计 filter miss rate。

参考差分先用静态特征 RANSAC 求 H，再做光照归一化与有效 ROI 差。SSIM 在局部窗口比较均值、方差和协方差：`SSIM=(2μ_xμ_y+C₁)(2σ_xy+C₂)/[(μ_x²+μ_y²+C₁)(σ_x²+σ_y²+C₂)]`；`1−SSIM` 作为差异图，对配准残差、阴影和小纹理均敏感。DINO 等深特征对光照更稳，可能又对微小裂纹过度不变。应逐级消融“无配准/有配准/加光照归一化/加语义过滤”，测真漏保留率、误报、延迟。移动相机先估静态背景全局变换 `G_t`，从局部光流 `f_t(x)` 中减去相机预测位移：`f_res(x)=f_t(x)−(G_t(x)−x)`。大视差、滚动快门、镜头水珠和动态背景会破坏单个 H，可改分层模型/SLAM 深度或标记不可判断。

### 18.4 Optical flow、重力与 Kalman

Farneback 的局部多项式与 TV-L1 的鲁棒正则都估计**图像纹理位移**，不能自动等同于水分子运动；透明滴点和镜面高光特别容易产生误导 flow。先相机补偿，再在候选 ROI 分析 `v_y`、方向分布、空间连贯和持续时间。PDF 的 ±15° 或 cos≥0.95 重力门限，需把 IMU 世界重力投影到目标深度的图像平面；未经投影的 2D flow 与 3D IMU 向量不能直接比较。自由落滴理想 `y(t)=y₀+v₀t+½gt²`，但沿斜管壁、风、压力喷流、碰撞和倾斜相机都可偏离方向条件，所以不宜全局硬拒绝。

对滴点可用状态 `x=[p_x,p_y,v_x,v_y]ᵀ` 的 Kalman，`F(Δt)` 用真实帧间隔，观测 centroid/size，量测噪声 R 随目标像素/模糊改变。PDF 的生存分数“匹配+1、断开−2、约 5 帧”是待标定启发式：30 FPS 的 5 帧仅 0.17 秒，5 FPS 则 1 秒。更稳妥地按物理时间与似然比累积 `logΛ=Σ log[p(o_t|drip)/p(o_t|noise)]`，短缺测允许补轨但设最大间隙。对连续液膜或沿壁流动，追单个 blob 反而不合适，分割面积或区域光流更贴合。

### 18.5 周期信号与积液扩散

PDF 令 `S(t)=Σ_ROI |v_y(x,y,t)|` 并用自相关次峰/主峰 >0.6、频率 0.2–3 Hz 作候选判据。实现要固定同一物理 ROI、按真实时间重采样、去均值/趋势和相机振动，再计算归一化 `ρ(τ)=Σ(S_t−μ)(S_{t−τ}−μ)/Σ(S_t−μ)²` 或 FFT。频率分辨率 `Δf≈1/T_window`：5 秒窗口只能约 0.2 Hz；检测 0.2 Hz 时只有一个周期，不能可靠证明周期。若采样 5 FPS，3 Hz 超过 2.5 Hz Nyquist，必然混叠。机械振动或周期闪灯可同频，必须与源位置、向下轨迹和液体形态联合判断。

积液 mask 面积 `A_t=Σ_x M_t(x)`，最小二乘斜率 `m=Σ(t−t̄)(A_t−Ā)/Σ(t−t̄)²`，`R²=1−Σ(A_t−mt−b)²/Σ(A_t−Ā)²`。PDF 的 `m>ε,R²>0.8` 是候选门限。透视使像素面积与平方米不同，地面坡度、排水、蒸发、遮挡和已饱和大水洼会破坏线性增长；旧油渍也可能因光照变动呈增长。可先把 mask 投影到地面平面估物理面积，再与源设备、温差和时间先后结合。`m≈0` 不能单独证明没有正在泄漏。

### 18.6 主动动作、声学与证据图

异构 EvidenceGraph 可包含设备节点、滴点轨迹、热差 ROI、湿区 mask、声学峰、帧时间；边如 `LocatedOn`、`DownstreamOf`、`Precedes`，都带变换误差和来源版本。**缺失证据与反证不同**：真漏可能无温差、被遮挡或液体沿坡流；PDF 的“湿区必冷”“沿重力反追必须碰到接缝”应改为有条件软证据，不能全局硬门。简单实现可用加权规则+冲突说明，数据足够时再估贝叶斯因子图；任何概率融合须校准相关性。

单麦克风移动采样若假设自由场衰减，可写 `S_k≈A/||p_k−s||^n+noise`。未知源强 A、反射、遮挡与背景噪声会使声源坐标 s 多解；EKF 只是递归估计工具，不解决观测不可辨识。可先把它当作靠近哪段设备的弱线索。

Next-Best-View 从 `{zoom, pan/tilt, hold, base_move}` 选 `argmax_a[IG(a)−λ_tT(a)−λ_eE(a)−λ_rRisk(a)]`，同时满足防碰撞、机械限位和时限。没有可靠观测模型时，可先用规则：像素不足→zoom，疑反光→换角，热噪声大→静止采样。PDF 称 2 秒 hold 得 30–60 热像帧，但若热相机是文中 9–15 FPS，只会得到 18–30 帧。独立零均值噪声平均 N 帧才近似使标准差降为 `σ/√N`；固定图案噪声、热漂移和相机抖动不满足此前提。每个动作要记录前后可判定率、错误率和成本，而不只记录图像“更清楚”。
## 19. 实证选择：数据、指标、实验和修复（REPRESENTATIVE IMPLEMENTATION）

`DatasetVersion` 应含 `dataset_id, manifest_digest, media_digest, label_schema_version, semantic_spec_version, split_policy, annotation_protocol, adjudication_status`。样本元数据包含 site/camera/device/date/lighting/target_size/occlusion/motion/compression。视频应按**航次、站点、设备或原始事件**划分 train/validation/test；随机拆帧会把邻近重复帧分到两边，虚增分数。Frozen test 不参与阈值搜索；新增挑战集必须创建数据版本。安全帽 ground truth 至少标 person、vehicle、rider relation、head visibility、helmet state、track/event 起止；泄漏 ground truth 至少标源设备、可见证据类型、发生窗口、液体区域和不确定/不可观测状态。标注分歧须审查是否来自定义不清。

`ExperimentSpec` 固定 TaskSpec/Route/Component/Model/Prompt/Context/Dataset 的 digest、硬件、随机种子、指标协议、对照版本和只改变的变量。逐样本 `EvaluationReport` 保存预测/真值、结果状态、失败原因、RunTrace、媒体引用；总表只写 F1 不足以定位错误。视频事件匹配需同时约束目标、时间窗口与空间位置。重复告警不应都计 TP：一次真实事件被告警三次，可计一 TP 和两次重复告警成本。分开报帧级、目标级和事件级指标；`coverage=确定性自动输出数/可评估数` 与 `selective_risk=这些输出的错误率` 一起报告，以免高拒答路线靠少回答得到漂亮 F1。

示例政策：事件漏检率 ≤5%、误报 ≤0.2 次/小时、p95 ≤1 秒、自动覆盖 ≥80%。这些数字仅演示。若 20 个独立真实事件全部检出，观察漏检 0%，却不能证明漏检风险 ≤5%；“零失败”95% 上界粗略为 `3/n≈15%`。要让上界接近 5%，约需 60 个独立事件零漏检，且样本需覆盖目标部署分布。Bootstrap 应按事件/航次/站点重采样，不按相关帧重采样。若证据不足以证明预算达标，应报告 insufficient evidence、增加采样或人工门禁，不应悄然放宽边界。

Pareto 维度可为 FN、FP、p95、内存、VLM/人工调用、unknown 和系统复杂度。A 在所有维度不差于 B 且至少一项严格更好才支配 B；不能把各指标未经业务确认地归一化成单个“综合分”覆盖安全门。`Route Health` 还包含跨场景鲁棒性、故障点、版本依赖和可回滚性。最终可用业务损失 `L=c_FN·FN+c_FP·FP+c_L·latency+c_H·review` 从前沿选路线，但权重须由业务方定义。最小必要复杂度可预设实质提升 ε：新组件没有给关键切片带来足够可重复收益，就从 DAG 删除。

安全帽候选比较依次可试 A 整图 VLM、A+head crop、A+SoM、A+多帧，以及 B 专门管线、B+事件级 VLM；每一步只改变一个因素，记录模型版本和 token。泄漏可试 RGB 差分→加配准→加光照归一化→加时序 flow→加热像→加主动视角；在雨水、金属反光、移动相机、同温液体等切片看增益。Ablation 反向移除复杂路线中的 tracker、VLM、参考图、物理规则；若性能不变或改善，原组件的价值未获证实。若新路线只修复一簇失败，却使其他 slice 或资源 SLA 恶化，Regression Gate 应阻止发布。

错误归因要找**最早偏离真值的节点**。最终漏报若源于 detector 从未提出目标，改 Prompt 无效；若 VLM 读到邻人的安全帽，改 target binding/SoM/裁剪；若液体 ROI 正确但误报来自背景吸收/日照，修 baseline 与质量门；若模型结果正确却重复告警，修事件生命周期和幂等。`FailureRecord` 记录样本 ID、预期/实际 trace、首个失败节点、根因假设和证据；`RepairRecord` 记录精确配置 diff、目标切片提升、其它切片回归及统计区间。局部修复失败后才扩大到完整 route replanning。

候选很多、评估 VLM 昂贵时可先用小且覆盖关键切片的子集做 successive halving，再在完整冻结集测少数路线；早期筛选仍须避免误杀稀有风险切片。阈值、crop scale、关键帧数等低维变量可用 Bayesian optimization；整张 DAG 必须先通过 validator，不能把非法图直接当黑盒超参。早期设计稿的“观察 3 天、p<0.05 自动判 A/B”未处理连续窥视、流量季节性、多站点相关或多重比较；实际应预先确定主指标、停表条件和分层分析。
## 20. Runtime Gate：有限状态决策和证据谱系（REPRESENTATIVE IMPLEMENTATION）

V12 的 `PRIMARY_RUNNING→PRIMARY_COMPLETE→RISK_EVALUATION` 后分 `ACCEPT / ACQUIRE_MORE_EVIDENCE / VERIFY / FALLBACK / ABSTAIN`。`VERIFY` 表示算法正常运行但证据或语义置信不足；`FALLBACK` 表示工程组件没正常运行。这一区分决定不同日志、SLA 和修复责任。`ACQUIRE_MORE_EVIDENCE` 优先等待下一帧、换关键帧、调 crop、重新定位、增分辨率/全景/参考图；若原始证据确实不存在，再大 VLM 也未必有价值。每条补证回路设次数/截止时间，防止无限循环。最终仍高风险时 `ABSTAIN`；对外部动作保持阻断。

风险特征可包括输入清晰度、目标像素、遮挡、分布相似度、detector/classifier 校准分数、模块冲突、多帧一致性、历史 RouteQualityProfile 适用度和设备健康。初期使用可审计规则与保留集校准的分数；积累标签后才能训练 `P(error|features,route)`。预测概率须在各 scene slice 做 reliability diagram、ECE/Brier score 和阈值回归。OOD 可用 embedding distance、密度、一类模型、已知严重输入缺陷规则；一个 OOD 分数不能证明所有未知场景都被识别。风险门要把 `quality_failure` 与 `semantic_ambiguity` 分开，避免把模糊图像的高模型分数误当确定。

```python
# REPRESENTATIVE IMPLEMENTATION；仅展示控制语义
def run_event(artifact, frames, deadline):
    obs = execute_primary(artifact.route, frames)
    if obs.component_failed:
        return execute_verified_fallback_or_abstain(artifact, obs)
    for _ in range(artifact.policy.max_evidence_steps):
        risk = calibrated_risk(obs, artifact.route_quality_profile)
        if risk.acceptable and obs.required_evidence_complete:
            return emit_result(obs, state='accepted')
        if can_acquire_more(obs, deadline):
            obs = acquire_next_evidence(obs, artifact.context_plan)
            continue
        if should_verify(obs, artifact.policy, deadline):
            obs = execute_verifier(obs, artifact.verification_route)
            continue
        break
    return emit_result(obs, state='unverified', external_action=False)
```

`RunTrace` 应按 trace/span 记录 source frame hash、事件时间、track/binding ID、每个组件的输入输出 hash、模型/Prompt/参数版本、设备/耗时、gate 状态与原因、证据 URI、最终告警动作。媒体按保存期限与权限存储，索引元数据与文件引用保持一致。影子路线只读同一输入，不得产生正式告警或机器人动作；有真实标签时才能估与生产路线的错误差，否则“路线后悔值”最多是代理信号。新版本经过离线回归→影子→canary→全量；每阶段检查新切片、unknown/verification/fallback 率与 p95。回滚恢复上一已验证 Artifact 及其阈值/模型/Prompt 整体，不应混搭版本。

## 21. Experience Memory 与 Design Voyager：让经验成为可检验先验

《视觉平台-3》第 14 章的 Task/Route/Failure & Repair/Evidence 四类记忆对应不同查询：新任务找相似谓词结构和已验证路线，已发生错误则找同类失败及修复效果，VLM 复核找有授权的代表性视觉例子。每条 `VerifiedMemoryEntry` 至少有 `scope{task_structure,scene,hardware}`, `versions`, `supporting_experiment_ids`, `sample_count`, `effect_with_interval`, `negative_cases`, `created_at`, `stale_at`, `evidence_strength`。只有“某路线曾成功”而无样本和版本的日志不应提升为长期建议。

检索先硬过滤版本/模态/设备/业务风险，再用结构化谓词图相似度、SceneFingerprint 距离和文本/视觉 embedding 重排。余弦相似度只能找“看起来像”，不能证明路线迁移有效；检索结果进入 Planner context 后仍要过图 validator 和当前数据实验。Negative Experience 要保存条件，例如“旧 VLM 版本在低于 8 px 头盔/高压缩场景漏检”不能永久禁止新版 VLM，也不能迁移到大目标近景。Memory consolidation 通过重复实验归并、冲突划分适用条件、版本过期标记和人工审核控制库质量。Design Voyager 是“用设计—评价—经验重用循环改进下一次设计”的明确类比；现有两个仓库没有该系统实现，不能宣称复现其算法。

## 22. 现有 CV 仓库接入：兼容与隔离的实际方案

Repository intake 先识别入口、权重来源/许可证、Python/系统库、CUDA/RKNN/ONNX ABI、输入预处理、输出后处理、颜色顺序、bbox 坐标、线程安全和启动成本。先在原环境跑固定样本并保存输入、原始 logits、后处理结果与耗时，构成 baseline；adapter 只包裹入口，把它映射到平台 `FrameEnvelope→Detections/Mask/Text`，保持原模型逻辑不重写。跨容器用 Protobuf/gRPC 或文件/共享内存：低频任务 JSON/HTTP 足够，高帧率大图用零拷贝/共享内存可省序列化，但增加生命周期复杂度。容器隔离用于环境冲突和不可信依赖，模型权重只读挂载、限制 CPU/RAM/NPU 与网络权限。

`AdapterSpec` 声明 runtime command、健康探针、模型 digest、输入/输出 schema、坐标变换、错误码、超时和最大并发。Smoke test 比较原脚本与 adapter 在同一媒体上的结果，数值容差按量化/设备预先设定；再测冷/热启动、单流/多流吞吐、p50/p95、RSS、设备占用、崩溃恢复。注册成功后将原入口保留为 regression baseline，变更 adapter 不应默默改变预处理。现有 `kb` 的 `InferenceBackend` 只有 `load/infer/status`，适合作最小边界，但尚缺生命周期状态、typed envelope、批量/异步 API 和真实模型会话；`ai-vision-platform` 的 registry 只可用于 UI 演示，不能当自动发现服务。
## 23. 仓库级执行路径与 API 契约审计（VERIFIED IMPLEMENTATION）

`ai-vision-platform/src/services/mockTaskParser.ts:126` 的 `parseTaskInput` 从 `TaskInput`/预设样例生成 `TaskSpec`；`mockRoutePlanner.ts:1102` 的 `planTaskRoute` 用 `analyzeTaskSpec→createCandidates→evaluateConstraints→deriveRejectionReasons→candidateInternalScore→buildPlan`；`stores/taskCreation.ts` 控制五个 UI 步骤，`runTest` 读取 `currentExample.preview.testSummary` 而非真实模型执行，`publishTask` 将 `PublishedTaskRecord` 写入 Pinia。`stores/taskStore.ts` 通过 computed `dynamicPublishedTasks` 将其映射为业务任务列表，包含 route summary、质量概览与运行概览；这是前端**状态联动**，没有对后端发出对应 HTTP 请求。`services/mockApiExecutor.ts` 的 `createMockApiCall` 用字符串 hash 生成固定 requestId/traceId 与 `80+(hash%240)` 的模拟耗时；这些看似真实的 trace ID 和 duration 不应当作实测网络或模型延迟。`generated/apiCatalog.ts` 为 API Explorer 展示目录，不能据此断言 `kb` 实现了这些 `/api/v1` 端点。

`src/types/component.ts` 的 `ComponentProfile` 有 capability、粗粒 input/output enum、modality、lifecycle/approval、runtime/device、latency/resource 等；`mocks/componentRegistry.ts` 是静态数组。`src/types/routing.ts` 的 `RouteCandidate.componentIds`、`RoutePlan.primaryPath/verificationPath/fallbackPath` 是数组，无 port/edge/参数。`evaluateConstraints` 检查 `OutputTrackIdRequired`、`VideoTemporalRuleRequired`、`OcrOutputRequired` 等存在性；`getCandidateComponents` 过滤未知 ID，未明确报 unknown；`candidateInternalScore` 用预置 high/medium/low 品质加权，而这些品质不是冻结集测量。`buildPlan.generatedAt` 是固定时间字符串。**值得设计测试的缺口**：unsupported 时 `publishTask()` 仍插入 `status:'published'` 的前端记录，而 mock API 的返回为 `blocked`；应把状态变更放在通过校验后，并保证事务性。

UI 的业务闭环也有真实的本地状态转换：`src/types/operations.ts` 定义 Event/Review/Feedback/Evidence 结构及枚举；`stores/eventStore.ts` 限制 ack/review/resolve/ignore/reopen 的允许状态，按当前角色授权，并同步关联告警与任务计数；`stores/reviewStore.ts` 的 `submitReview` 可将 FalsePositive 变成 resolved 事件、关闭告警、创建待批准 feedback 与 historical case。`tests/operationStores.spec.ts` 明确写了跨 store 联动、角色限制和 unverified 阻止外部动作的断言。这证明前端业务流程设计有具体状态语义，但其数据源为 `mocks/operations.ts`，不是实时推理产生的事件，也没有跨请求持久事务。生产后端必须把 event/review/alert/feedback 更新放进同一数据库事务或可靠 outbox；否则“事件已关闭但告警仍 active”会出现。

`kb/backend/app/api/routes.py` 实际 HTTP 合约是 `GET /api/health`、`GET /api/models/status`、`GET /api/models/class-vocab`、`GET/POST /api/tasks`，另有 `WS /ws/results/{task_id}`。POST 使用 `TaskCreate`，字段 `algorithm_type`、`target`、`condition`、`source_uri`；`algorithm_type` 是字符串而非 `Literal['yolo','vlm']`。任务只存 `TaskStore._tasks`，重启即丢。WS 接受连接，发送 `accepted`，然后以 `frame=None` 调用一次 backend `infer()`，发送 `result` 即关闭；未知 task ID 仍可调用 infer 并返回默认 task_config。`InferenceBackend` 是抽象 `load/infer/status`；factory 选择 mock/onnx/rknn，不调用 `load()`；ONNX/RKNN 的 `infer` 返回 stub 提示。配置含 SQLite URL、模型路径、默认 5 FPS、最多 4 任务、10 秒缓冲等，但 scheduler/datasource/router/alerts 目录没有实现服务。RK3588 compose 挂 `/dev/rknpu` 等设备和模型/存储卷，只证明部署配置位点，不证明设备上的模型已推理。`kb/frontend/src/App.vue` 只取 health、model status、tasks 展示最小控制台；它和丰富的 `ai-vision-platform` UI 不是同一前端构建产物。

轻量验证边界：`tests/mockRoutePlanner.spec.ts` 静态断言单图不加跟踪、水流选光流、OCR/registration、VLM 降级和硬约束；`tests/engineeringWorkspace.spec.ts` 测展示/权限/模拟 release gate，`tests/operationStores.spec.ts` 测本地业务状态。上次实跑 `npm run test:unit` 因 `node_modules` 缺失而退出 127；本次未安装大型依赖或重新运行。`kb` 的 FastAPI/Pydantic 依赖在当前 Python 环境不可用，未把静态代码阅读误写成执行结果。

## 24. 额外工程决策：何时引入复杂度

| 问题 | 简化路线 | 增强路线与适用门槛 | 主要风险与评估 |
|---|---|---|---|
| 自然语言解释 | 有限模板+结构化表单 | 长尾需求用 LLM 抽取，但必须澄清业务定义并做 schema/语义校验 | 比较字段抽取准确率、人工修正率；不能让 LLM 自填风险政策 |
| 算法规划 | 每任务一个模板 pipeline | 多候选 typed DAG 用于任务多、组件可复用的团队 | 注册与版本治理开销；衡量新任务交付工时及回归成本 |
| 小目标 | 提高输入尺寸或局部 crop | tile、专门检测器、主动靠近 | 更大延迟/边界漏检；按目标像素切片测 recall |
| 身份/时序 | 连续 N 帧 | 跟踪+FSM，缺帧多时可考虑 HMM | ID switch/状态复杂；测事件级误报、漏报与延迟 |
| 语义复核 | 固定模型直接输出 | 多尺度证据+按需 VLM；大规模可级联大小模型 | 目标错绑、token/延迟；测选择性调用净收益 |
| 变化检测 | 固定视角参考差 | 多参考、几何配准、深度/热像融合 | 基线漂移/热像假结构；测不同光照与机位的切片 |
| 动作选择 | 固定巡检位姿/规则式 zoom | NBV/MDP 适用于观察动作真实改变未来信息时 | 安全、可观测性和计算；测动作后错误率下降/成本 |
| 存储和调度 | 单机 SQLite、文件、单模型池 | 多站点异步队列/对象存储/分布式调度 | 一致性、部署复杂度；测断网、恢复与背压 |
| 经验复用 | 人工维护少量任务模板 | 带版本/置信度的 Experience Memory | 过期经验与负迁移；测检索后规划质量及真实重评结果 |

决策原则是先证明瓶颈在哪一层。比如漏检源于原图只有两像素头盔，应先改善观察/相机而非 LoRA；告警重复源于事件状态机，换更大 VLM 只增加成本；固定机位液体检测已达风险预算时，RGB–Thermal 融合与 NBV 的维护负担可能没有意义。任何“更先进”的模块应接受有对照的增益、资源和故障面审查。

## 25. 下一轮可验证的最小研究计划与个人事实边界

若取得真实媒体、模型和实验记录，优先验证：① 把简历 SH4 的 CV/VLM FastAPI 真实调用链定位到未提供的代码/部署日志，确认 `load→preprocess→infer→postprocess→route→event`；② 将 SH5 的候选比较还原为数据版本、实验变量和实际指标，而不是用设计 PDF 数字代替；③ 在同一安全帽视频集评 A–E，按目标像素、遮挡、移动相机和多人交叉切片；④ 在泄漏场景做 RGB、配准、时序、热像、主动视角逐项消融，特别包含雨水/反光/日照/同温液体负例；⑤ 用真实目标设备测冷启动、p95、吞吐、NPU/RAM 与队列积压；⑥ 验证 `unverified` 是否真实阻止外部动作、版本能否整包回滚。上述是**研究建议**，不是已发生的历史实验。

个人可核实范围仍只有简历文字和可见仓库/文档。`% Evidence: SH4/SH5` 是简历源文件内的内部标记，不等于模型上线或本人独立实施证明。实习月份冲突（任务描述 May–Aug. 与 NVIDIA PDF Jul.–Aug.）也须由当事人确认。面试讲述应准确分层：“我参与/设计/评估”的具体事实由本人补证；文档中标记 `REPRESENTATIVE IMPLEMENTATION` 的 schema、伪代码、数字演示和工程替代路线是技术理解，不能改写为已完成的项目结果。
## 26. 多模态上下文与 Prompt 编译：可复现的输入构造

`VisualContextPlan` 是“给模型看什么”的程序，不是一次性的裁图函数。每个视觉证据项应有 `evidence_id, source_frame_id, target_id, crop_xyxy_source, transform, image_role, resolution, quality_score, timestamp, token_estimate`；`image_role` 区分全景关系、目标主体、局部属性、参考图和时间补证。对安全帽，只有 head crop 会丢掉“这个人是否骑车”，只有全景会压缩头部细节，故多尺度输入必须保留双向映射和同一个 target ID。Set-of-Mark 编号要从检测/跟踪实体稳定生成，不允许不同帧的“3号”指向不同人；遮挡/编号叠加可能遮住头盔，本身也要消融。关键帧打分可以初期采用 `s=α·sharpness+β·target_pixels+γ·head_visibility−δ·motion_blur`，再加贪心多样性惩罚 `−λ max_j similarity(frame_i,selected_j)`；各权重不是通用定值，需按任务评测。

视觉 token 预算要看具体模型 processor：图像可能按 patch、tile 或动态分辨率切成 token，压缩策略不一定可跨模型迁移。若固定预算 B，全景、目标 crop、局部 crop 的分配可看成资源分配问题：在估计边际信息增益 `ΔQ_i(b_i)` 下求 `max ΣΔQ_i(b_i), Σb_i≤B`；但 `ΔQ` 需经验测量，不能从像素数直接推断。可先比较 `(全景低分辨率+头部高分辨率)` 与 `(全景高分辨率)`，记录事件级精度、VLM token 和 p95。选图顺序、参考图位置、正负示例先后均可能影响输出，应作为版本化实验变量。

`PromptProgram` 可实现为 AST：`TaskDefinition` 固定业务词义；`EvidenceProtocol` 定义图像编号/时间/坐标；`TargetBinding` 指定只判断哪个实体；`ObservationSteps` 让模型报“可见性、关系、属性”而非直接猜最终事件；`HardNegatives` 明确普通帽/头发/相邻人帽；`VisibilityPolicy` 强制看不清返回 `unknown`；`Demonstrations` 记录经批准的样例 ID 和版本；`OutputSchema` 用 enum/字段/范围要求结构化输出。模型专属 compiler 根据模型 API 生成消息和图像顺序，结果为含模型 digest、processor 版本、图像引用与 prompt hash 的 `PromptArtifact`。`OutputSchema` 解析成功只保证形状，不保证事实正确；应按证据 ID 复查引用、按业务代码执行 FSM。Few-shot 相似度检索需先过滤 label/scene/版本，再做多样性，防止近重复正例让模型偏置；训练/评测集中的示例不可泄漏到 test 评估。

模型适配属于后期实验变量：Prompt tuning/CoOp/CoCoOp 依赖特定视觉语言模型范式，不能直接套所有生成式 VLM；LoRA 学低秩增量 `ΔW=BA`，对稳定领域偏差有潜力，但需要标注、验证集与部署版本管理；蒸馏可把高成本 VLM 的困难样本知识转成小分类器，但教师错误会被继承，需人工校验 hard negatives；INT8/INT4 量化降低参数存储不保证推理同比加速，受硬件 kernel、激活、KV cache 和预后处理制约。正确采纳顺序是先保证任务/证据/路线，再比较 Prompt/模型，最后在收益足够且数据充分时做适配/压缩。这个顺序来自 V12 的方法采纳等级，并非某次历史实验结论。

## 27. Design Voyager 的明确映射及其边界

《视觉平台-3》第 18 章明确写平台方法受 Design Voyager “持续生成、自动验证、失败修复与经验积累”启发，抽象循环 `Retrieve→Propose→Compile→Evaluate→Verify→Repair→Archive`。映射为：persistent mechanic library→四类 Experience Memory；similarity retrieval→按 TaskSpec/Scene/约束/组件版本检索；proposal→CandidateRoute；compile check→确定性 Validator；automated playtest→冻结数据实验；baseline verification→与现有路线同条件比较；self-repair→Failure Attribution 和定向修复；similarity gate→Memory Consolidator 去重；persistent learning→经验证结果回流。视觉任务额外需要可观测性、VLM 视觉上下文编译、硬件运行门和漂移治理，因此只是方法论迁移，现有仓库不含 Design Voyager 代码。

如果以后训练专用 Planner，训练目标不应是 `(Task,Scene)→唯一最佳 DAG`：同一个任务在低成本/高召回等不同业务政策下可能有多个 Pareto 最优解。更合理是 `(VisualTaskSpec,SceneFingerprint,Constraints,Registry,Memory)→CandidateRouteSet`，再由 validator、真实实验和业务 policy 决定发布。训练数据应只用已验证 planning traces，保留拒绝候选及原因；否则模型会学到成功样例的选择偏差，也无法生成有信息量的对照路线。
## 28. 第二个编译走读：阀门滴漏需求到可检验路线（REPRESENTATIVE IMPLEMENTATION）

假设业务句子：“机器人每次停到阀门 A 前，对比标准状态；若发现接缝下方出现持续滴液或地面新积液，记录源位置并报警；看不清或只有阴影不要判异常。”Compiler 先拆语义：`asset=valve_A`，候选源 `joint_A`，异常为 `droplet_path` **或** `new_liquid_region`，排除为 shadow/reflection，未知条件为 pose 不匹配、配准失败、传感器盲区；输出源设备、区域、时间与证据。需澄清介质、最低可见量、观察时长、摄像机姿态容差、夜间是否有热像以及报警的 FP/FN 预算。`PredicateGraph` 可写 `valid_pose∧registered_reference∧[falling_droplets(source,t)∨growing_wet_region(downstream,t)]`；`thermal_anomaly` 只能是可选证据，不能强制为 true。相应 `CapabilityGraph` 包含 EquipmentMemory 查询、pose/quality gate、registration、RGB change、ROI segmenter、motion compensation、optical flow、temporal estimator、evidence builder，热像模块与主动动作按 SceneFingerprint 条件添加。

候选 R0：固定姿态 + RGB 参考差 + 规则；R1：R0 加相机运动补偿与时序光流；R2：R1 加热像对齐与温差；R3：R1 在高歧义时触发 zoom/换角；R4：全图 VLM。Validator 首先检查 R0 是否真有版本/姿态匹配的参考图；R2 是否有相机标定、时间同步和热像设备；R3 是否有机器人动作安全接口；R4 能否输出源位置和证据。所有合法路线再在同一站点/天气切片做 Level 0 recall、事件级 P/R、每小时误报、p95 和电量/计算成本评估。若某阀门管线前方有强视差，单 H R0/R1 可能只适用于接缝局部；若热像对同温微漏无信号，R2 的复杂度无收益。业务选择最终路线前应看最小差异实验而不是默认堆全部能力。

一个运行 trace 的演示：`t=0` pose gate 通过；`t=0.3` RANSAC 有效并选夜间参考；`t=1.0` 接缝下方 RGB 差异增大但热像无异常；`t=1.3–3.8` 稳定 ROI 内出现向下局部运动与新湿区；`t=4.0` 风险门发现反光可能，选择云台偏转补证；`t=4.8` 湿区仍锚定于设备且反光高光移位，输出 suspected leak 与完整证据；若偏转被挡或配准失败，输出 `unverified`，不能用热像“无异常”将其改为 confirmed normal。这是**演示流程**，时间、阈值和结果并非历史记录。
