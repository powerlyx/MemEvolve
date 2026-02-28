# MemEvolve 新人上手指南

本文面向第一次接触该仓库的同学，帮助你快速理解：
- 代码库整体结构
- 关键模块与执行链路
- 入门后的学习路径建议

## 1. 仓库整体结构

仓库采用“外层项目说明 + 内层主代码目录”的组织方式：

- 根目录（当前层）
  - `README.md`：项目目标、环境准备、数据集准备与运行命令
  - `Flash-Searcher-main/`：**主代码目录**（大部分开发工作在这里）

- `Flash-Searcher-main/` 下的核心目录：
  - `MemEvolve/`：元进化框架（分析→生成→创建→验证）
  - `EvolveLab/`：统一的记忆系统抽象与各类 memory provider 实现
  - `FlashOAgents/`：Agent 执行框架（工具调用、step 轨迹等）
  - `run_flash_searcher_*.py`：针对不同数据集的运行入口
  - `evolve_cli.py`：MemEvolve 的 CLI 入口（推荐先读）
  - `mini-swe-agent/`：验证阶段会用到的自动修复/测试能力依赖
  - `data/`、`storage/`：数据输入与记忆持久化目录

## 2. 先理解“两个层次”

### 2.1 评测运行层（Run/Eval 层）

目标：让 Agent 在 GAIA / WebWalkerQA / xBench 等任务上运行，并产出轨迹日志。

核心文件：
- `run_flash_searcher_mm_gaia.py`
- `run_flash_searcher_webwalkerqa.py`
- `run_flash_searcher_mm_xbench.py`
- `base_agent.py`

你可以把它理解为：
1. 读取数据集样本
2. 用指定 memory provider 运行 Agent
3. 输出结果与轨迹（json/jsonl）

### 2.2 进化层（MemEvolve 层）

目标：利用轨迹自动“分析问题→生成新记忆系统→落地代码→做验证”。

核心文件：
- `MemEvolve/core/memory_evolver.py`：四阶段流程编排器
- `MemEvolve/core/auto_evolver.py`：多轮 tournament 式自动进化
- `MemEvolve/phases/`：分阶段实现
  - `phase_analyzer.py`
  - `phase_generator.py`
  - `memory_creator.py`
  - `phase_validator.py`
- `MemEvolve/utils/run_provider.py`：把数据集 runner 接入自动进化流程

## 3. 关键代码主线（建议按这个顺序读）

### Step 1：从 CLI 入口看系统能力
先读：`Flash-Searcher-main/evolve_cli.py`

它把流程拆成：
- `analyze`
- `generate`
- `create`
- `validate`
- `auto-evolve`（自动多轮）

这能让你在心里先建立“系统有哪些动作”的地图。

### Step 2：看四阶段 orchestrator
再读：`MemEvolve/core/memory_evolver.py`

它是单轮进化主控，主要负责：
- 维护 `work_dir/state.json` 状态
- 保存 `analysis_report.json`、`generated_system_*.json`、`created_system.json`、`validated_systems.json`
- 串联四个 phase

### Step 3：看自动多轮外循环
接着读：`MemEvolve/core/auto_evolver.py`

你会看到：
- checkpoint 与断点恢复
- 每轮 candidate 的生成/评估
- top-t 决赛与 winner 选择

这是“论文里 meta-evolution 机制”在工程上的体现。

### Step 4：看 EvolveLab 的抽象与 provider 映射
重点文件：
- `EvolveLab/memory_types.py`
- `EvolveLab/config.py`
- `EvolveLab/providers/*.py`

要掌握三件事：
1. `MemoryType` 枚举：系统支持哪些记忆范式
2. `PROVIDER_MAPPING`：memory type 如何映射到 provider 类与模块
3. provider 配置：各系统依赖哪些存储路径、检索参数、embedding 设置

## 4. 新人最该了解的“重要内容”

1. **入口和主工作目录不是同一层**
   - 运行说明在根目录 README
   - 代码开发主要在 `Flash-Searcher-main/`

2. **进化输出是文件驱动的**
   - 分析、生成、创建、验证每步都有落盘产物
   - 这些文件是调试与复现实验的核心证据

3. **新 memory system 的接入是结构化的**
   - 需要同步更新 `MemoryType`、`PROVIDER_MAPPING`、`EvolveLab/config.py`
   - `memory_creator.py` 会自动写入部分代码，但你仍要懂目标结构

4. **自动进化依赖数据集 runner 的一致输出格式**
   - `run_provider.py` 对日志位置与格式有明确假设
   - 若你新增数据集，先补齐 runner 和配置映射

5. **验证阶段不是“只跑单测”**
   - 还包含导入检查、小规模 smoke 运行、失败报告
   - 在工程实践上更接近“可运行性门禁”

## 5. 建议的后续学习路径

### 第 1 阶段（1~2 天）：跑通最小闭环
- 只选一个 provider（如 `agent_kb`）+ 一个数据集（如 `gaia`）
- 跑一次：`analyze -> generate -> create -> validate`
- 观察 `work_dir` 的状态与中间产物

目标：理解每一步“输入是什么、输出是什么”。

### 第 2 阶段（2~4 天）：读透一个 provider
- 选择 `lightweight_memory_provider.py`（实现相对清晰）
- 对照 `EvolveLab/config.py` 看参数如何影响行为
- 做 1~2 个小改动（如 top-k、阈值）并复测

目标：建立“配置→行为→结果”的因果直觉。

### 第 3 阶段（3~5 天）：理解 auto-evolve 的工程机制
- 跟读 `AutoEvolver.run()` 和 checkpoint 逻辑
- 人为中断一次任务，尝试从 checkpoint 恢复

目标：掌握真实大实验中的容错与恢复策略。

### 第 4 阶段（持续）：形成自己的实验模板
建议沉淀：
- 常用运行命令脚本
- 不同数据集的参数模板
- 常见报错与定位清单（模型、路径、provider 映射、依赖）

## 6. 新人常见坑（提前规避）

- 没有在 `Flash-Searcher-main/` 下执行命令，导致路径错位
- `.env` 未配置模型密钥或 base_url
- 数据集文件名与 README 要求不一致
- 新增 provider 后忘记同步 `MemoryType` / `PROVIDER_MAPPING` / config
- 只看终端输出，不检查 `work_dir` 中间产物

---

如果你是刚加入项目的开发者，推荐先跑通“单轮手动流程”再上“自动多轮”。
这样调试成本更低，也更容易建立系统心智模型。
