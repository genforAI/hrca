<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA — 危害反射宪章式架构

## 面向具身机器人的人造神经身体框架

> **机器人不仅需要 AI 大脑，也需要人造神经身体。**

**状态：** v0.2.1 公开设计框架。本文档是设计框架 / 白皮书项目，不是已完成产品、机器人库或安全认证系统。

---

## TL;DR

当前许多机器人学习系统倾向于：

```text
感知 → 大型学习策略 / AI policy → 电机
```

HRCA 提出不同的底层组织方式：

```text
Layer 1: 危害反射约束层
> Layer 2: 神经调制运动基元层
> Layer 3: RL / AI 策略层
```

AI 可以规划、学习、选择技能、调节参数，但不应该绕过身体级反射系统和运动基元直接拥有执行器控制权。

---

## 两部分 / 三层级 / 四板块

### Part A — 通用控制架构

通用控制架构定义三个优先级层：

1. **危害反射约束层（Harm-Reflex Constraint Layer）**
  最高优先级。负责阻止、抑制、打断、改写可能造成危害的状态或动作。
2. **神经调制运动基元层（Neuromodulated Motor-Primitive Layer）**
  第二优先级。负责身体级、闭环、可复用的运动行为，例如步态、抓取、释放、悬停、制动、防滑、卸力、姿态恢复等。
3. **RL / AI 策略层（RL / AI Strategy Layer）**
  第三优先级。负责目标理解、规划、学习、策略选择、基元选择、参数调制和长期适应。

### Part B — 形态特定的人造神经身体

第四个概念板块不是第四个优先级层，而是前三层在不同机器人形态中的组织方式。机械臂、移动机器人、无人机、四足、水下机器人、蛇形机器人、人形机器人都可以拥有不同的人造神经身体。

---

## 核心规则

```text
危害反射约束层
> 神经调制运动基元层
> RL / AI 策略层
```

这不是信息流顺序，而是执行器控制权的优先级顺序。

---

## HRCA 是什么

HRCA 是：

- 一种机器人控制架构框架；
- 一种 harm-first / body-first 的设计纪律；
- 一种将 prior art 重新组织到统一优先级结构中的系统化方案；
- 一种面向不同机器人形态的人造神经身体框架；
- 一个可继续发展为实验、规范、benchmark 和开源项目的白皮书起点。

HRCA 不是：

- 已完成机器人产品；
- 已认证安全系统；
- 替代 ISO / ANSI / RIA 等安全标准的方案；
- 证明机器人必然安全的数学定理；
- 声称发明 robot pain、e-skin、CPG、DMP、impedance control、safe RL 或 neuromorphic robotics 的工作。

---

## 为什么不用 aRNS / Artificial Robot Nervous System

“Artificial Robot Nervous System / aRNS” 已经在机器人疼痛与反射相关文献中使用。为避免 prior-art 混淆，HRCA 将其作为必须引用的相关工作，而不是项目名称。

因此本项目采用：

```text
HRCA — Harm-Reflex Constitutional Architecture
An Artificial Nervous Body Framework for Embodied Robots
```

HRCA 是核心技术名；Artificial Nervous Body Framework 是更完整的公开表达。

---

## 谨慎可声称的贡献

HRCA 可谨慎声称：

- 将人类、动物、机器人自身、环境、任务对象、关键设备、未来任务能力统一为 multi-stakeholder harm；
- 将 harm reflex 定义为宪章式优先级，而不是辅助安全模块；
- 明确提出 `Harm Reflex > Neuromodulated Motor Primitives > RL / AI Strategy`；
- 将 AI 定位为策略、选择、规划、学习和调制模块，而不是底层执行器所有者；
- 将人形机器人视为形态特定人工神经身体的复杂特例，而不是唯一范本。

---

## 快速阅读路径

1. `README.md` / `README.zh-CN.md`：项目入口。
2. `WHITE_PAPER.md` / `WHITE_PAPER.zh-CN.md`：完整白皮书。
3. `docs/01-architecture.md`：架构细节。
4. `docs/12-cross-cutting-mechanisms.md`：横切机制。
5. `docs/13-research-agenda-and-alternative-architectures.md`：未来研究路线。
6. `docs/14-bilingual-glossary-and-cn-index.md`：中英术语与中文索引。

---

## 目录结构

```text
README.md / README.zh-CN.md
WHITE_PAPER.md / WHITE_PAPER.zh-CN.md
docs/
diagrams/
spec/
experiments/
eval/
reference/
.github/
```

---

## 许可

建议默认采用：

- 文档 / 图表：CC BY 4.0；
- schema / reference skeleton / future code：Apache-2.0；
- `REFERENCES.bib`：CC0 1.0。

具体说明见 `LICENSE` 和 `LICENSE_RECOMMENDATION.md`。

---

## 引用方式

```bibtex
@techreport{hrca2026,
  author       = {Hall, Justin},
  title        = {{HRCA}: Harm-Reflex Constitutional Architecture --
                  An Artificial Nervous Body Framework for Embodied Robots},
  type         = {White paper},
  number       = {v0.2.1},
  year         = {2026},
  url          = {https://github.com/genforAI/hrca},
  note         = {Public design framework. Not a completed product.}
}
```

---

## 贡献方式

欢迎贡献：

- prior-art correction；
- 架构术语改进；
- 安全边界与 claim boundary 建议；
- 实验协议；
- benchmark scenarios；
- ROS 2 / simulation skeleton；
- 中英文翻译与文档改进。

请避免过度声称原创性，也不要将 HRCA 描述成已经认证安全的系统。

---

## 公共安全声明

HRCA 不能保证任何具体机器人实现的安全。真实机器人系统仍然需要硬件安全、功能安全、风险评估、标准合规、实验验证、审计、操作流程和法律/伦理审查。