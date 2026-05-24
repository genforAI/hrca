<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# 研究议程与备选架构路径（中文对照）

本文档是 `docs/13-research-agenda-and-alternative-architectures.md` 的中文对照版，面向希望进一步推进 HRCA 成为长期研究范式的读者。

## 1. HRCA v0.2.1 基线架构

当前基线架构为：

```text
L1 危害反射约束层
> L2 神经调制运动基元层
> L3 RL / AI 策略层
```

同时包含两个部分：

1. 通用控制架构；
2. 形态特定的人造神经身体。

横切机制包括 Arbitration Plane、Harm Ontology、Modulator-State Vector、Primitive Contract Interface、Reflex Event Ledger、Deployment Policy 和 Assurance Case。

---

## 2. 路径 A：Runtime Assurance-first

### 想法

将 HRCA 的 Arbitration Plane 与 Runtime Assurance / Simplex 架构深度结合：高性能但不完全可信的策略层可以提出动作，经过安全控制器或保障控制器审核后才进入执行器。

### 优势

- 更接近安全关键系统已有工程传统；
- 有助于形式化 fail-safe；
- 更容易和 control barrier functions、reachability、safety controller 对接。

### 风险

- 可能把 HRCA 退化成普通 safety filter；
- 容易弱化 L2 运动基元层的身体级执行意义。

### v0.2.1 决策

将 RTA 作为 Arbitration Plane 的重要实现路径，而不是替代 HRCA 的主架构。

---

## 3. 路径 B：形式化 Harm Predicate Calculus

### 想法

将 L1 中的 harm predicate 写成统一形式：

```text
H_i(state, command, context)
→ {severity, probability, imminence, reversibility, confidence}
```

### 优势

- 可以支持更严谨的理论分析；
- 可以与 temporal logic、CBF、reachability、risk bounds 对接；
- 有助于建立 benchmark。

### 风险

- 容易过早形式化；
- 真实世界的 harm 很多是语义性的、情境性的，不容易完全数学化。

### v0.2.1 决策

保留为未来研究方向，不在 release 中声称已经解决。

---

## 4. 路径 C：Reflex Event Ledger 作为学习底座

### 想法

每次 L1 干预都记录为事件，供 L3 离线学习、分析和改进策略。

### 优势

- 让 safety intervention 成为可学习数据；
- 有助于解释性、审计和错误复盘；
- 可以形成 future benchmark dataset。

### 风险

- 隐私与数据保留问题；
- 可能被误用为监控系统；
- 记录过多会增加系统复杂性。

### v0.2.1 决策

作为横切机制保留，并加入隐私 / retention note。

---

## 5. 路径 D：Deployment Policy 作为治理层

### 想法

不同部署环境应该有不同 harm thresholds、class priorities、privacy rules 和 threshold relaxation bounds。

### 优势

- 避免 AI 任意放松安全边界；
- 让伦理和部署选择显性化；
- 更适合医疗、工业、家庭、公共空间等不同场景。

### 风险

- 可能引入治理复杂性；
- 不同场景的 harm priority 可能存在争议。

### v0.2.1 决策

保留 Deployment Policy，但明确它不是控制层，而是部署配置与治理边界。

---

## 6. 路径 E：Layer 2 作为 Contract-Based Body API

### 想法

将 L2 设计成 AI 策略层调用身体能力的 API：

```text
select_primitive(name, params, modulator_state)
```

而不是让 L3 直接输出 actuator command。

### 优势

- 让 AI 和身体控制之间有清晰接口；
- 降低低层动作风险；
- 更适合开源实现和 benchmark。

### 风险

- primitive set 太小会限制能力；
- primitive set 太大又会变复杂。

### v0.2.1 决策

保留 Primitive Contract Interface 作为 spec 文件。

---

## 7. 路径 F：形态计算 / Soft Robotics

### 想法

让身体材料、机械限位、弹性结构、软体夹爪等承担一部分安全与运动基元功能。

### 优势

- 某些安全特性可以由物理结构自然实现；
- 降低控制负担；
- 符合 embodied intelligence / morphological computation 的思想。

### 风险

- 不同硬件差异大；
- 很难给出统一软件接口。

### v0.2.1 决策

作为未来 embodiment-specific artificial nervous body 的重要路径。

---

## 8. 路径 G：Neuromorphic-edge

### 想法

将 L1 / L2 的一部分放到事件驱动传感器、spiking hardware、memristive nociceptor、OECT artificial nerve 等低延迟硬件中。

### 优势

- 低延迟；
- 低功耗；
- 更接近人工神经身体的硬件形态。

### 风险

- 硬件成熟度不一；
- 难以快速复现；
- 与标准机器人软件栈集成复杂。

### v0.2.1 决策

作为长期研究路径，不作为首发实现要求。

---

## 9. 路径 H：Humanoid-first

### 想法

直接以人形机器人为核心场景，构建全身人工神经身体。

### 优势

- 传播吸引力强；
- 覆盖问题最复杂；
- 容易连接当前 humanoid 热点。

### 风险

- 会让 HRCA 被误解为 humanoid-only；
- 实验成本高；
- 很容易被 humanoid hype 淹没。

### v0.2.1 决策

拒绝 humanoid-first 作为主路线。人形是最复杂特例，不是唯一范本。

---

## 10. 推荐研究优先级

短期最稳路径：

1. 机械臂 + pinch / fragile-object 实验；
2. 移动机器人 + child / animal dummy 接近实验；
3. 仿真 quadruped + fall / contact reflex；
4. e-skin / local protective reflex；
5. Reflex Event Ledger 数据集；
6. L2 primitive contract benchmark。

长期路径：

1. Runtime assurance / CBF formalization；
2. humanoid full-body simulation；
3. neuromorphic edge prototype；
4. standards alignment；
5. cross-embodiment benchmark suite。

---

## 11. 什么会验证 HRCA

HRCA 的有效性需要实验证据，而不是仅靠架构叙述。

可验证结果包括：

- L1 反应延迟显著低于 AI-only / RL-only 控制；
- 最大接触力下降；
- OOD 场景下 near miss 下降；
- 任务成功率不严重下降；
- 训练样本需求减少；
- 干预事件可解释、可复盘；
- 多形态机器人可共享同一套 harm ontology / primitive contract 思想。

---

## 12. 什么会反驳 HRCA

HRCA 也应当是可证伪的。如果出现以下情况，需要调整框架：

- L1 false positive 过高导致机器人不可用；
- L1 false negative 过高导致安全优势不存在；
- L2 primitive contract 无法覆盖真实任务；
- AI 策略层绕过限制才能完成核心任务；
- 跨形态映射只是文字类比，无法形成可复用接口；
- 现有 RTA / CBF / WBC 框架可以更简洁地覆盖同样目标。

---

## 13. 下一版研究问题

v0.3 可以重点回答：

1. Harm predicate 是否能形式化为半格 / 偏序结构？
2. 多主体 harm 冲突如何排序？
3. Primitive interruptibility 如何分级？
4. Reflex Event Ledger 如何兼顾隐私与学习？
5. HRCA benchmark 应该先选机械臂还是移动机器人？
6. L1 / L2 / L3 的最低接口标准是什么？
7. 如何与 ROS 2 / real-time middleware / safety PLC 对接？
