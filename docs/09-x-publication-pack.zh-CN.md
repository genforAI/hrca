<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# X / 公开传播包（中文对照）

本文档是 `docs/09-x-publication-pack.md` 的中文对照与改写。英文内容适合 X / GitHub 国际发布；中文内容适合中文社群解释和双语传播。

---

## 1. 极短单帖

机器人不应该只被设计成：

```text
AI / RL policy → 电机
```

我们提出 HRCA：

```text
危害反射约束
> 神经调制运动基元
> RL / AI 策略
```

不是反对 RL。  
而是反对让 AI 大脑直接拥有身体底层控制权。

机器人不仅需要 AI 大脑，也需要人造神经身体。

---

## 2. 10 条 thread 中文版

**1/10**  
我们正在发布一个机器人控制架构框架：HRCA — 危害反射宪章式架构。核心想法很简单：未来机器人不应该只是“AI policy 直接控制电机”。

**2/10**  
我们提出的优先级是：

1. 危害反射约束层  
2. 神经调制运动基元层  
3. RL / AI 策略层

AI 提议；运动基元执行；危害反射治理。

**3/10**  
第一层是危害反射约束层。它的目标不是完成任务，而是阻止不可接受的危害：人类、动物、机器人自身、环境、任务对象、关键设备和未来任务能力。

**4/10**  
这不是普通 emergency stop，也不是 torque limit。它是系统宪章级优先级：如果动作变得危险，L1 可以抑制、打断、改写或替换动作。

**5/10**  
第二层是神经调制运动基元层。步态、抓取、释放、防滑、卸力、悬停、制动、姿态恢复等身体行为，不应该每次都交给大模型从零计算。

**6/10**  
“神经调制”不是说机器人真的有化学神经递质，而是说同一个运动基元会根据 cautious、protective、fatigue、high precision、pain-like avoidance 等状态改变行为。

**7/10**  
第三层是 RL / AI 策略层。RL、VLA、LLM、world model 都很重要，但它们更适合负责目标、规划、学习、基元选择和参数调制，而不是直接拥有底层执行器。

**8/10**  
HRCA 不只适用于人形机器人。机械臂、移动机器人、无人机、四足、水下、蛇形、人形都可以拥有形态特定的人造神经身体。

**9/10**  
我们不声称发明 robot pain、e-skin、CPG、DMP、safe RL、shielding 或 neuromorphic robotics。这些都有 prior art。HRCA 是一种系统化框架，不是组件级发明。

**10/10**  
核心命题：

> Robots need an artificial nervous body, not only an AI brain.  
> 机器人不仅需要 AI 大脑，也需要人造神经身体。

---

## 3. 技术社群版

HRCA 是一个面向具身机器人的 harm-first 控制架构框架：

```text
Layer 1: Harm-Reflex Constraint
Layer 2: Neuromodulated Motor Primitives
Layer 3: RL / AI Strategy
```

它不反对 RL / VLA / LLM / world model，而是重新定位它们：AI 应该负责策略、学习、规划和调制，而不是直接绕过身体级反射和运动基元控制执行器。

真正可能的贡献不是发明 robot reflex，而是提出：

- multi-stakeholder harm；
- constitutional harm-reflex priority；
- neuromodulated primitive substrate；
- morphology-specific artificial nervous body；
- humanoid as special case, not canonical case。

---

## 4. 大众解释版

很多人想象未来机器人时，只想到更强的 AI 大脑。

但人类的身体不是这样运作的。我们碰到烫的东西时，不会先让大脑慢慢推理，而是身体先反射性缩回。

机器人也需要类似的身体级保护系统。

HRCA 的想法是：

1. 先不要造成危害；
2. 再把身体动作做好；
3. 最后才是 AI 去规划、学习、解释和选择策略。

这不是说 AI 不重要。恰恰相反，AI 很重要，但它不应该是机器人身体底层安全的唯一基础。

---

## 5. Prior-art honest 版本

HRCA 不声称发明整个领域。

机器人疼痛、电子皮肤、CPG、DMP、阻抗控制、安全 RL、shielding、runtime assurance、whole-body control 都有大量 prior art。

HRCA 尝试做的是一个更清晰的组织原则：

```text
Harm Reflex > Motor Primitives > AI Strategy
```

并将它扩展到不同机器人形态的人造神经身体。

---

## 6. “我们不声称什么”版本

我们不声称：

- 发明了机器人疼痛；
- 发明了 e-skin；
- 发明了 CPG / DMP；
- 发明了 safe RL；
- 解决了 humanoid robotics；
- HRCA 能保证安全；
- HRCA 可以替代安全标准。

我们声称的是：机器人控制架构需要一个更明确的身体级优先级纪律。

