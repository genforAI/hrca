<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA — 危害反射宪章式架构

## 面向具身机器人的人造神经身体框架

**版本：** v0.2.1  
**状态：** 公开设计框架 / 白皮书。不是已完成产品、库或安全认证系统。  
**核心命题：** 机器人不仅需要 AI 大脑，也需要人造神经身体。

---

## 摘要

现代机器人学习越来越倾向于端到端控制：强化学习、视觉-语言-动作模型、世界模型或大型机器人基础模型从感知直接输出低层执行器指令。HRCA 认为，这些方法很重要，但不应该成为真实具身机器人身体控制的唯一底层基础。机器人与人类、动物、环境、任务物体和关键设备共享物理空间，因此需要一个比“AI policy 直接控制电机”更稳健的身体级控制架构。

HRCA — Harm-Reflex Constitutional Architecture，中文为“危害反射宪章式架构”，提出一种通用的人造神经身体框架：第一层是 **危害反射约束层**，具有宪章式最高优先级，负责发现、预测、抑制、打断、改写可能造成危害的状态；第二层是 **神经调制运动基元层**，负责步态、抓取、释放、悬停、制动、姿态恢复、防滑、卸力等身体级闭环行为；第三层是 **RL / AI 策略层**，负责目标、规划、学习、策略选择、基元选择和参数调制，但不能绕过前两层。第四个概念板块是 **形态特定的人造神经身体**，它不是第四优先级层，而是前三层在机械臂、移动机器人、无人机、四足、水下、蛇形、人形等不同身体形态中的组织方式。

HRCA 不声称发明了机器人疼痛、电子皮肤、CPG、DMP、阻抗控制、安全强化学习、屏蔽机制、行为树、全身控制或神经形态机器人。HRCA 的贡献应被谨慎理解为一种框架级系统化：将多主体危害、宪章式反射优先级、神经调制运动基元、AI 策略层和形态特定人造神经身体组织成统一的设计纪律。

---

## 目录

1. 引言  
2. 问题定义  
3. RL-centric 身体控制的局限  
4. 生物启发：反射、伤害感受、CPG、神经调制  
5. 提出框架：两部分、三层级、四板块  
6. Part A：通用控制架构  
7. Layer 1：危害反射约束层  
8. Layer 2：神经调制运动基元层  
9. Layer 3：RL / AI 策略层  
10. Part B：形态特定的人造神经身体  
11. 人形机器人作为复杂特例  
12. 优先级与仲裁机制  
13. 横切机制  
14. 与现有框架的关系  
15. 安全、伦理与人机交互  
16. 对比表  
17. 实现草图  
18. 实验验证计划  
19. 备选架构与研究路径  
20. 局限性  
21. Prior art 与相关工作  
22. Claim boundary 与非夸大声明  
23. 路线图  
24. 结论  
附录 A：术语表  
附录 B：参考文献说明  
附录 C：建议仓库结构  
附录 D：公开传播摘要

---

## 1. 引言

当前很多机器人系统越来越强调“AI 大脑”：更大的视觉语言模型、更强的 RL policy、更通用的世界模型、更接近人的 humanoid foundation model。这些技术确实重要，但如果一个机器人要进入真实世界，它不仅需要知道“做什么”，还需要知道“身体如何安全地做”。人体并不是由大脑皮层直接控制每一块肌肉；身体中存在反射弧、伤害感受、脊髓级节律控制、姿态调节、肌张力调节、局部反馈和多层神经组织。HRCA 借鉴的是这种组织原则，而不是声称机器人必须复制生物神经系统。

HRCA 的基本观点是：未来机器人不应该只有 AI brain，还需要 artificial nervous body。AI 可以负责目标、策略、规划、长期学习和语义理解，但底层身体控制应首先由危害反射和稳定运动基元构成。

---

## 2. 问题定义

典型的 AI-first 机器人范式可以写成：

```text
Perception → Large Policy / AI Strategy → Actuators
```

这种结构在仿真、受限任务或数据充足场景下有价值，但作为真实物理机器人的底层控制基础，它存在明显风险：

- 安全经常被作为附属模块，而不是架构宪章；
- “harm” 通常只被定义为人身接触或约束违反，而没有覆盖动物、环境、任务物体、关键设备和未来任务能力；
- 步态、抓取、释放、防滑、制动等重复性身体行为被过度交给 learned policy；
- 人形机器人被过度视为唯一范本，遮蔽了机械臂、无人机、四足、水下机器人等不同形态的人工神经身体需求。

HRCA 试图把这些问题组织成一个通用框架，而不是提出某个单一新控制器。

---

## 3. RL-centric 身体控制的局限

HRCA 不是反对 RL 或 AI。相反，它明确保留 RL、VLA、LLM、world model、planner、imitation learning 和 teleoperation 的位置。但这些系统更适合做策略层，而不适合作为身体控制的唯一底层基础。

局限包括：

- 低延迟反射需求很难由大型模型稳定满足；
- OOD 场景中 learned policy 行为不可预测；
- 深度网络难以形式化验证；
- reward 中的 safety 不等于部署时的宪章式安全；
- 物理接触需要控制理论、阻抗、力反馈、局部闭环和硬件保护共同参与。

因此，HRCA 的定位是：

```text
AI proposes.
Motor primitives execute.
Harm reflex governs.
```

---

## 4. 生物启发

HRCA 使用生物概念作为功能类比，而不是生物等价声明。

- **伤害感受 / nociception-like sensing**：检测可能造成损伤的刺激。
- **反射弧 / reflex arc**：不等待高层推理，快速卸力、撤回、停止、保护。
- **CPG / central pattern generator**：为步态、游动、蛇形运动等节律行为提供底层模式。
- **神经调制 / neuromodulation**：同一个运动回路在 cautious、fatigue、protective、high precision 等状态下表现不同。
- **分层神经组织**：高层不绕过低层，而是选择、偏置、调制低层回路。

---

## 5. 提出框架：两部分、三层级、四板块

### 两部分

| 部分 | 含义 |
|---|---|
| Part A — 通用控制架构 | 定义 L1 / L2 / L3 及其优先级关系 |
| Part B — 形态特定的人造神经身体 | 定义前三层如何映射到具体机器人身体 |

### 三层级

| 层级 | 职责 |
|---|---|
| L1 危害反射约束层 | 最高优先级，阻止危害 |
| L2 神经调制运动基元层 | 第二优先级，执行身体级闭环行为 |
| L3 RL / AI 策略层 | 第三优先级，目标、规划、学习、选择、调制 |

### 四板块

前三个板块对应三层级；第四个板块是形态特定人造神经身体。第四板块不是第四优先级层，而是部署组织方式。

---

## 6. Part A：通用控制架构

通用控制架构定义的是“所有具身机器人都应具备的角色”，而不是某一种形态的具体实现。每个实现都需要回答：

- 危害如何被检测、预测和分类？
- 哪些反射可以打断或改写动作？
- 哪些运动基元由身体级闭环执行？
- AI 策略层如何选择基元而不绕过约束？
- 不同 harm class 冲突时如何仲裁？
- 事件如何被记录、审计和用于后续学习？

---

## 7. Layer 1：危害反射约束层

危害反射约束层是 HRCA 的宪章式最高优先级。它不是任务完成层，也不是普通安全插件，而是控制权边界。

HRCA 定义七类危害：

1. 人类危害；
2. 动物危害；
3. 机器人自损；
4. 环境危害；
5. 任务对象危害；
6. 关键设备危害；
7. 未来任务能力危害。

L1 可以执行：

- veto；
- suppress；
- rewrite；
- reflex substitute；
- force unload；
- release；
- retract；
- freeze；
- controlled descent；
- emergency stop。

L1 与传统 E-stop、torque limit、collision detection 的区别在于：它不是单一阈值，也不只是最后停止按钮，而是多源传感、多主体 harm、多种反射策略和可审计的运行时约束层。

---

## 8. Layer 2：神经调制运动基元层

L2 是身体级执行层。它不是单纯动作库，也不是 AI policy 的低层输出缓存，而是由可调制的闭环运动基元构成。

例子包括：

- 步态；
- 抓取；
- 释放；
- 悬停；
- 制动；
- 转向；
- 防滑；
- 卸力；
- 姿态调整；
- 游动；
- 蛇形运动；
- 精细手部反射。

调制状态包括：

| 调制状态 | 作用 |
|---|---|
| cautious | 降低速度、力和风险容忍度 |
| protective | 异常接触时立即卸力或撤回 |
| high_force | 在 L1 允许范围内提高刚度和输出 |
| fatigue | 限制重复动作和峰值输出 |
| pain_like_avoidance | 避开某方向、关节或接触区域 |
| high_precision | 降低速度、提高稳定性和传感频率 |
| high_task_commitment | 增强任务坚持，但不能覆盖 L1 |
| stability_recovery | 优先恢复姿态和平衡 |
| energy_saving | 降低能耗与峰值负载 |

---

## 9. Layer 3：RL / AI 策略层

L3 包括：

- RL；
- imitation learning；
- VLA；
- LLM；
- world model；
- task planner；
- behavior planner；
- teleoperation interface；
- human instruction parser。

L3 负责：

- 理解目标；
- 分解任务；
- 选择运动基元；
- 调制参数；
- 进行长期学习；
- 根据经验优化策略；
- 向 L1 请求阈值调整，但不能直接修改 L1 宪章边界。

L3 不应该直接控制低层执行器。它通过 L2 选择身体行为，通过 L1 接受危害约束。

---

## 10. Part B：形态特定的人造神经身体

相同的 HRCA 角色，在不同机器人中有不同实现。

| 形态 | L1 重点 | L2 重点 | L3 重点 |
|---|---|---|---|
| 机械臂 | 夹手、碰撞、关节限位、任务物体保护 | reach、grasp、release、insert、retract | pick-and-place、工具使用 |
| 移动机器人 | 人/动物距离、制动、跌落、碰撞 | brake、steer、dock、avoid | 导航、配送、任务规划 |
| 四足机器人 | 跌倒、脚部接触、关节过载 | gait、foot placement、posture recovery | 地形选择、路径规划 |
| 无人机 | 螺旋桨风险、地理围栏、电池 | hover、land、return-to-home | 巡检、航线规划 |
| 水下机器人 | 深度、泄漏、缆绳、推进器故障 | station-keep、ascend、back-out | 勘探、采样 |
| 蛇形机器人 | 缠绕、过弯、局部接触 | serpentine、sidewind、climb | 狭窄空间检查 |
| 人形机器人 | 全身皮肤、平衡、头部/眼部/躯干保护 | biped gait、hand reflex、posture | 社交、语言、长任务 |

---

## 11. 人形机器人作为复杂特例

HRCA 不以 humanoid 为唯一范本。人形只是最复杂特例，因为它同时需要：

- 全身触觉 / e-skin；
- 温度 / 压力 / 剪切力反射；
- 关节和肌腱反馈；
- 跌倒保护；
- 头部、眼睛、躯干保护；
- 双足步态；
- 姿态反射；
- 手部精细抓取；
- 人机接触安全；
- 语义场景理解与社会行为。

---

## 12. 优先级与仲裁机制

Arbitration Plane 是横切机制，不是第四层。它负责把 L1 / L2 / L3 的输出在执行器接口处仲裁。

基本流程：

1. L3 选择目标、策略或运动基元；
2. L2 生成 nominal command；
3. L1 检查当前和预测危害；
4. 若有不可接受危害，L1 veto / rewrite / substitute；
5. Arbiter 输出最终 actuator command；
6. Reflex Event Ledger 记录事件。

---

## 13. 横切机制

v0.2.1 将以下机制定义为横切机制：

1. Arbitration Plane；
2. Harm Ontology；
3. Modulator-State Vector；
4. Primitive Contract Interface；
5. Reflex Event Ledger；
6. Deployment Policy；
7. Assurance Case。

这些机制增强可实现性，但不改变优先级层级。

---

## 14. 与现有框架的关系

HRCA 与现有方向的关系是“吸收与重新定位”，不是替代。

| 方向 | HRCA 关系 |
|---|---|
| Safe / Shielded RL | L1 可看作更广义的 embodied shield，但覆盖更多 harm class |
| Control Barrier Functions | 可作为 L1 / Arbitration Plane 的数学实现工具 |
| Runtime Assurance | 可作为 Arbitration Plane 的工程底座 |
| Whole-body control | 可作为 L2 / humanoid nervous body 的实现方式 |
| Behavior Trees | 可作为 L3 task sequencing，但不替代 L1 |
| Subsumption | 都是分层控制，但 HRCA 的最高层是不可被覆盖的 harm veto |
| CPG / DMP | 可作为 L2 primitive 的组成 |
| e-skin / aRNS | 是 L1 感知与反射的重要 prior art |

---

## 15. 安全、伦理与人机交互

HRCA 不能替代安全标准、风险评估或认证。它只是让机器人系统在架构层面显式承认：有些危害不能被任务目标覆盖。

HRCA 也不声称机器人“真正感到疼痛”。更准确的说法是：

- nociception-like sensing；
- pain-like avoidance；
- protective reflex；
- damage-risk signaling。

对于 Reflex Event Ledger，还需要隐私与数据保留策略，避免把安全日志变成无约束监控系统。

---

## 16. 对比表

| 维度 | 纯 RL / 端到端 | 传统安全规则 | CPG/DMP | Shielded RL | HRCA |
|---|---|---|---|---|---|
| 安全优先级 | 通常在 reward / constraint 中 | 外部规则 | 通常不覆盖安全 | 任务级 shield | 宪章式 L1 |
| 低层身体行为 | policy 直接输出 | 控制器/规则 | 有 | 通常无 | L2 primitive |
| 多主体 harm | 弱 | 部分 | 弱 | 部分 | 强 |
| AI 位置 | 底层或全局 | 外部 | 可选 | 被过滤 | L3 策略 |
| 形态泛化 | 依赖训练 | 应用特定 | 形态特定 | 应用特定 | 框架层泛化 |
| 可审计性 | 弱 | 中 | 中 | 中 | 强，含 ledger |

---

## 17. 实现草图

一个最小实现可以包含：

```text
sensors/
l1_harm_reflex/
l2_primitives/
l3_strategy/
arbitration_plane/
reflex_event_ledger/
deployment_policy/
experiments/
eval/
```

L1 应尽可能低延迟运行；L2 运行在控制频率；L3 可以低频异步运行。真实系统还需要硬件急停、功能安全、看门狗、风险评估和合规流程。

---

## 18. 实验验证计划

首批实验应优先选择：

1. 机械臂夹手 / 脆弱物体实验；
2. 移动机器人儿童/动物假体接近实验；
3. 四足跌倒 / 脚步接触实验；
4. 人形仿真；
5. e-skin / pain-like reflex 实验。

共同指标包括：

- reaction latency；
- maximum contact force；
- collision damage；
- pinch injury risk；
- task completion rate；
- OOD performance；
- energy consumption；
- hardware damage rate；
- human safety incidents / near misses；
- explainability；
- system stability；
- training sample requirements；
- L1 false positive / false negative；
- reflex log quality。

---

## 19. 备选架构与研究路线

v0.2.1 将多路径研究整理为：

- Runtime Assurance-first；
- CBF / optimization-first；
- Neuromorphic-edge；
- Soft robotics / morphological computation；
- Whole-body-control-first；
- Behavior-tree / task-planning；
- Foundation-model interface；
- Multi-robot / social harm；
- Standards / certification；
- Benchmark-first。

这些路线不替代 HRCA，而是未来可以验证 HRCA 的不同实现路径。

---

## 20. 局限性

HRCA 仍有明显局限：

- 不是安全证明；
- 不是认证标准；
- 依赖传感器与 harm estimator；
- false positive 会降低可用性；
- false negative 会破坏安全目标；
- 复杂环境中 harm class 冲突难处理；
- humanoid 全身实现难度极高；
- 语义 harm 与社会 harm 仍缺乏形式化；
- 需要实验验证，而不是只靠架构叙述。

---

## 21. Prior art 与相关工作

HRCA 必须引用并承认：

- aRNS / robot pain；
- neuromorphic robotic e-skin；
- CPG；
- DMP；
- impedance / admittance control；
- whole-body control；
- safe RL / shielded RL；
- CBF；
- runtime assurance；
- behavior trees；
- Brooks subsumption；
- neuromorphic robotics；
- robot safety standards。

这些方向不是 HRCA 的原创组件。

---

## 22. Claim boundary 与非夸大声明

HRCA 不应公开声称：

- 我们发明了机器人疼痛；
- 我们发明了电子皮肤；
- 我们发明了 CPG / DMP / impedance；
- 我们发明了 safe RL；
- 我们解决了 humanoid robotics；
- HRCA 能保证安全；
- HRCA 替代 ISO / ANSI 标准；
- HRCA 是数学最优架构。

HRCA 可以谨慎声称：

- 提出一种 harm-first 的架构组织；
- 将 multi-stakeholder harm 统一为宪章式优先级；
- 明确将 AI 定位为策略层而不是身体底层所有者；
- 将形态特定人造神经身体作为通用框架的部署组织方式。

---

## 23. 路线图

### v0.2.1
- 修复 schema 和 protocol；
- 补充中文对照；
- 完成 v0.2.1 公开版本整理。

### v0.3
- 建立 benchmark；
- 实现第一个仿真实验；
- 形成 formal harm ontology；
- 完善 GitHub issue / PR 流程。

### v0.4
- 机械臂或移动机器人最小硬件实验；
- Reflex Event Ledger 数据集；
- 与 safe RL / RTA / CBF 方向对接。

### v1.0
- 公开实验结果；
- arXiv / conference paper；
- 多形态 benchmark；
- 社区 prior-art correction 与复现实验。

---

## 24. 结论

HRCA 的核心不是声称某个组件全新，而是提出一种优先级纪律：

```text
危害反射约束
> 神经调制运动基元
> RL / AI 策略
```

机器人未来需要的不只是更强的 AI 大脑，也需要一个可以反射、调制、执行、审计和保护自身与环境的人造神经身体。

---

## 附录 A：术语表

| English | 中文 |
|---|---|
| HRCA | 危害反射宪章式架构 |
| Artificial Nervous Body Framework | 人造神经身体框架 |
| Harm-Reflex Constraint Layer | 危害反射约束层 |
| Neuromodulated Motor-Primitive Layer | 神经调制运动基元层 |
| RL / AI Strategy Layer | RL / AI 策略层 |
| Morphology-Specific Artificial Nervous Body | 形态特定的人造神经身体 |
| Arbitration Plane | 仲裁平面 |
| Harm Ontology | 危害本体 / 危害谓词系统 |
| Reflex Event Ledger | 反射事件账本 |
| Deployment Policy | 部署策略 |
| Primitive Contract Interface | 运动基元契约接口 |

---

## 附录 B：参考文献说明

正式 BibTeX 条目见 `REFERENCES.bib`。

---

## 附录 C：建议仓库结构

```text
README.md
README.zh-CN.md
WHITE_PAPER.md
WHITE_PAPER.zh-CN.md
docs/
diagrams/
spec/
experiments/
eval/
reference/
.github/
```

---

## 附录 D：公开传播摘要

推荐公开表达：

> Robots need an artificial nervous body, not only an AI brain.  
> Harm reflex is constitutional, not modular.  
> RL is useful, but not as the sole low-level foundation.

中文：

> 机器人不仅需要 AI 大脑，也需要人造神经身体。  
> 危害反射是宪章式优先级，而不是附属安全模块。  
> RL 很有价值，但不应该作为低层身体控制的唯一基础。
