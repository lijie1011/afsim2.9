# AFSIM-SKILL 使用指南

> 版本：v1.0.2  
> 作者：lijie  
> 许可证：MIT License  
> 日期：2026年6月

---

## 目录

1. [项目介绍](#1-项目介绍)
2. [安装配置](#2-安装配置)
3. [命令系统](#3-命令系统)
4. [场景生成流程](#4-场景生成流程)
5. [学习文档结构](#5-学习文档结构)
6. [代码模板说明](#6-代码模板说明)
7. [输出结构](#7-输出结构)
8. [最佳实践](#8-最佳实践)
9. [故障排除](#9-故障排除)
10. [附录](#10-附录)

---

## 1. 项目介绍

### 1.1 概述

AFSIM-SKILL 是一个基于 Cursor/Trae 平台的 AI 辅助工具，旨在帮助用户快速生成符合 AFSIM（Advanced Framework for Simulation, Integration, and Modeling）规范的仿真场景脚本。

### 1.2 核心功能

| 功能 | 说明 |
|------|------|
| **代码生成** | 根据自然语言需求自动生成 AFSIM 场景代码 |
| **模板匹配** | 基于学习文档匹配最合适的代码模板 |
| **渐进披露** | 支持全自动和半自动两种生成模式 |
| **教训体系** | 内置错误处理和根因分析能力 |
| **成果管理** | 支持生成代码的验证和归档 |

### 1.3 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                      用户需求输入                           │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    需求解析引擎                             │
│  提取：平台类型、武器配置、任务场景、战场环境               │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    模块分解器                               │
│  顺序：特征 → 传感器 → 武器 → 平台 → 处理器 → 场景         │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    模板匹配系统                             │
│  从 refs/learn/ 匹配最优代码模板                           │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    代码合成器                               │
│  确保依赖正确、语法规范、命名统一                           │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    输出验证                                 │
│  output/staging/ → Warlock验证 → output/verified/         │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 安装配置

### 2.1 系统要求

| 组件 | 版本要求 |
|------|----------|
| Cursor/Trae | >= 0.20.0 |
| AFSIM Wizard/Warlock | >= 2.6.0 |
| 操作系统 | Windows 10/11 |

### 2.2 安装步骤

1. **克隆项目**
   ```bash
   git clone https://github.com/your-repo/afsim-skill.git
   cd afsim-skill
   ```

2. **安装依赖**
   ```bash
   python scripts/install.py
   ```

3. **配置路径**
   - 将 `afsim-skill` 目录添加到 Cursor/Trae 的工作区
   - 确保 AFSIM 安装路径已正确配置

### 2.3 目录结构

```
afsim-skill-master/
├── .cursor/commands/          # 命令定义文件
│   ├── afsim.md               # 主命令
│   ├── afsim-auto.md          # 自动生成命令
│   ├── afsim-learn.md         # 学习命令
│   └── afsim-debug.md         # 调试命令
├── memory/cold/               # 教训体系
│   ├── lesson-index.md        # 教训索引
│   └── lesson-root-causes.md  # 根因分类
├── output/verified/           # 已验证成果
│   ├── component/             # 组件库
│   ├── scenario/              # 场景库
│   └── template/              # 模板库
├── refs/                      # 参考文档
│   ├── learn/                 # 学习文档（核心）
│   ├── quick-ref.md           # 快速参考
│   ├── complete-ref.md        # 完整参考
│   ├── demos-index.md         # Demo索引
│   └── errors-ref.md          # 错误索引
├── templates/                 # 代码模板
│   ├── platform/              # 平台模板
│   ├── sensor/                # 传感器模板
│   ├── processor/             # 处理器模板
│   ├── weapon/                # 武器模板
│   └── script/                # 脚本模板
├── scripts/                   # 辅助脚本
│   ├── install.py             # 安装脚本
│   └── parse_doc.py           # 文档解析脚本
├── SKILL.md                   # 技能定义（核心）
├── README.md                  # 项目说明
└── USAGE_GUIDE.md             # 本指南
```

---

## 3. 命令系统

### 3.1 命令列表

| 命令 | 语法 | 功能 |
|------|------|------|
| `/afsim` | `/afsim` | 显示命令列表和快速参考 |
| `/afsim-auto` | `/afsim-auto <需求>` | 全自动代码生成 |
| `/afsim-auto step` | `/afsim-auto step <需求>` | 半自动逐模块确认 |
| `/afsim-learn` | `/afsim-learn <文档路径>` | 解析文档融入技能 |
| `/afsim-debug` | `/afsim-debug` | 报错处理和教训匹配 |

### 3.2 命令详解

#### 3.2.1 `/afsim` - 主命令

显示所有可用命令及快速参考信息。

**使用示例**：
```
/afsim
```

#### 3.2.2 `/afsim-auto` - 全自动生成

直接根据需求生成完整场景代码，无需用户确认。

**使用示例**：
```
/afsim-auto 创建一个红方 SAM 防空系统对抗蓝方战机的场景
/afsim-auto 生成一个包含 J-20 和 055 驱逐舰的海上作战场景
/afsim-auto 蓝方预警机指挥战斗机拦截红方轰炸机
```

#### 3.2.3 `/afsim-auto step` - 半自动生成

逐模块确认，用户可以在每个步骤中修改配置。

**使用示例**：
```
/afsim-auto step 创建一个防空作战场景
```

**交互流程**：
```
AI：确认平台类型：J-20 战斗机 + HQ-9 SAM 发射架？
用户：是
AI：确认武器配置：HQ-9B × 8 枚？
用户：改为 4 枚
AI：已更新武器配置为 HQ-9B × 4 枚
AI：确认传感器配置：搜索雷达 + 跟踪雷达？
用户：是
...
```

#### 3.2.4 `/afsim-learn` - 文档学习

将外部文档解析并融入技能的学习系统。

**使用示例**：
```
/afsim-learn d:/Sim/F2417/training
/afsim-learn d:/Sim/F2417/demos/platforms.txt
```

#### 3.2.5 `/afsim-debug` - 错误调试

粘贴 Warlock/Wizard 的报错信息，获取修正建议。

**使用示例**：
```
/afsim-debug
```

**交互流程**：
```
AI：请粘贴 Warlock/Wizard 的报错信息：
用户：Error: Unknown platform type 'INVALID_TYPE'
AI：匹配到教训：块结构错误 - 平台类型定义错误
AI：建议：检查 platform_type 定义，确保类型名称正确...
```

---

## 4. 场景生成流程

### 4.1 需求解析阶段

AI 会从用户输入中提取以下关键信息：

| 要素类型 | 提取内容 | 示例 |
|----------|----------|------|
| **平台类型** | 飞机、舰船、地面装备、导弹 | J-20 战斗机、055 驱逐舰 |
| **武器配置** | 武器类型、数量、发射方式 | HQ-9B × 4、YJ-18C × 16 |
| **传感器** | 雷达类型、探测范围、工作模式 | 搜索雷达、跟踪雷达 |
| **任务场景** | 任务类型、作战目标 | 防空拦截、对地打击、护航 |
| **战场环境** | 空间域、时间设定、地理范围 | 空中、海域、30 分钟 |
| **指挥关系** | 指挥官、数据链、通信网络 | 编队指挥、数据链网络 |

### 4.2 模块生成顺序

生成代码时遵循严格的依赖顺序：

```
1. 特征定义 (Signature)
   └── infrared_signature, optical_signature, radar_signature

2. 天线方向图 (Antenna Pattern)
   └── sine_pattern, rectangular_pattern

3. 传感器 (Sensor)
   └── WSF_RADAR_SENSOR, WSF_GEOMETRIC_SENSOR

4. 武器平台类型 (Weapon Platform)
   └── missile, bomb, jammer

5. 武器定义 (Weapon)
   └── WSF_EXPLICIT_WEAPON, WSF_IMPLICIT_WEAPON

6. 处理器 (Processor)
   └── WSF_TRACK_PROCESSOR, WSF_TASK_PROCESSOR

7. 平台类型 (Platform Type)
   └── 战斗机、舰船、雷达、指挥节点

8. 通信 (Comm)
   └── WSF_COMM_TRANSCEIVER, datalink

9. 区域定义 (Zone)
   └── 杀伤区、禁飞区、搜索区

10. 平台实例 (Platform Instance)
    └── 部署位置、航路、初始状态

11. 场景配置 (Scenario)
    └── 随机种子、结束时间、事件配置
```

### 4.3 代码合成规则

#### 4.3.1 Include 顺序

```text
include_once signatures/fighter_sigs.txt
include_once sensors/radar/acq_radar.txt
include_once weapons/sam/hq_9b.txt
include_once platforms/fighter/j-20.txt
include_once processors/task_processor.txt
include_once scenarios/blue_air_cap.txt
```

#### 4.3.2 变量命名规范

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| 平台类型 | 大驼峰 | `J-20`, `HQ_9B_MISSILE` |
| 武器 | 大驼峰 | `HQ_9B_WEAPON`, `YJ_18C` |
| 传感器 | 大驼峰 | `CV_SENSOR`, `ARGS_54` |
| 处理器 | 下划线分隔 | `H16_DATA_MGR`, `AUTO_CV_CONTROL` |
| 特征 | 下划线分隔 | `J_20_IR_SIGNATURE` |

---

## 5. 学习文档结构

### 5.1 文档分类

学习文档位于 `refs/learn/` 目录，按功能分类：

| 文档 | 内容 | 代码片段数 |
|------|------|-----------|
| `platform_types.md` | 平台类型定义 | 18 |
| `weapon.md` | 武器系统配置 | 12 |
| `sensor.md` | 传感器定义 | 8 |
| `processor.md` | 处理器配置 | 20 |
| `mover.md` | 运动组件 | 12 |
| `comm.md` | 通信配置 | 4 |
| `other.md` | 其他配置 | 10 |

### 5.2 文档优先级

代码生成时按以下优先级匹配模板：

1. **swdev/src/cv** → 国产装备配置（最高优先级）
2. **training/** → 训练场景
3. **demos/** → 官方示例
4. **templates/** → 基础模板

### 5.3 文档格式

每个学习文档遵循统一格式：

```markdown
---
source: 来源路径
date: 更新日期
category: 分类
---

## 来源: 来源描述

### 代码片段 N - 标题

```text
// AFSIM 代码内容
```
```

---

## 6. 代码模板说明

### 6.1 平台模板 (`templates/platform/`)

| 模板文件 | 说明 |
|----------|------|
| `air_platform.txt` | 空中平台基础模板 |
| `space_platform.txt` | 空间平台基础模板 |
| `global_config.txt` | 全局配置模板 |

**air_platform.txt 示例**：
```text
platform_type <TYPE_NAME> WSF_PLATFORM
   icon <ICON>
   category aircraft
   spatial_domain air
   
   mover WSF_AIR_MOVER
      maximum_speed <SPEED>
      maximum_altitude <ALT>
   end_mover
   
   fuel WSF_VARIABLE_RATE_FUEL
      rate <RATE>
      initial_quantity <INIT>
      maximum_quantity <MAX>
   end_fuel
end_platform_type
```

### 6.2 传感器模板 (`templates/sensor/`)

| 模板文件 | 说明 |
|----------|------|
| `radar_sensor.txt` | 雷达传感器模板 |
| `geometric_sensor.txt` | 几何传感器模板 |
| `antenna_pattern.txt` | 天线方向图模板 |

### 6.3 处理器模板 (`templates/processor/`)

| 模板文件 | 说明 |
|----------|------|
| `task_processor.txt` | 任务处理器模板 |
| `track_processor.txt` | 跟踪处理器模板 |

### 6.4 武器模板 (`templates/weapon/`)

| 模板文件 | 说明 |
|----------|------|
| `signature.txt` | 特征定义模板 |

### 6.5 脚本模板 (`templates/script/`)

| 模板文件 | 说明 |
|----------|------|
| `comm_transceiver.txt` | 通信收发器模板 |
| `observer_events.txt` | 观察者事件模板 |

---

## 7. 输出结构

### 7.1 staging 目录（临时成果）

生成的代码首先输出到 `output/staging/` 目录：

```
output/staging/
├── setup.txt          # 主配置文件
├── run_course.txt     # 运行脚本
├── platforms/         # 平台定义
│   ├── j-20.txt
│   ├── 055.txt
│   └── ...
├── weapons/           # 武器定义
│   ├── hq_9b.txt
│   ├── yj_18c.txt
│   └── ...
├── sensors/           # 传感器定义
│   ├── cv_sensor.txt
│   └── ...
├── processors/        # 处理器定义
│   ├── data_mgr.txt
│   ├── task_mgr.txt
│   └── ...
└── scenarios/         # 场景配置
    ├── blue_forces.txt
    ├── red_forces.txt
    └── ...
```

### 7.2 verified 目录（已验证成果）

经过 Warlock 验证且用户确认后，代码迁移到 `output/verified/`：

```
output/verified/
├── component/         # 可复用组件
├── scenario/          # 完整场景
└── template/          # 自定义模板
```

---

## 8. 最佳实践

### 8.1 需求描述技巧

**推荐格式**：
```
<蓝方/红方> <平台类型> <任务> <对抗目标>

示例：
- 蓝方 J-20 战斗机拦截红方轰炸机
- 红方 055 驱逐舰防空对抗蓝方战机
- 蓝方预警机指挥 F-22 编队执行制空任务
```

**包含详细信息**：
```
创建一个海上防空场景，包含：
- 蓝方：1 艘 055 驱逐舰（配备 HQ-9B × 8、HQ-10 × 24）
- 红方：4 架 J-10 战斗机（每架携带 4 枚空对空导弹）
- 场景时间：30 分钟
- 战场区域：东中国海
```

### 8.2 半自动模式使用建议

**何时使用半自动模式**：
- 复杂场景需要精细控制
- 学习 AFSIM 配置
- 需要自定义特定参数

**交互技巧**：
- 仔细阅读每步确认信息
- 可以随时修改数量、类型等参数
- 不确定时选择默认值

### 8.3 代码验证流程

1. **生成代码** → `output/staging/`
2. **Warlock 验证** → 检查语法错误
3. **Wizard 预览** → 确认配置正确性
4. **用户确认** → 迁移到 `output/verified/`

### 8.4 命名规范

| 元素 | 规范 | 示例 |
|------|------|------|
| 平台实例 | 小写 + 下划线 | `blue_j20_1`, `red_055_1` |
| 平台类型 | 大驼峰 | `J-20`, `HQ_9B_MISSILE` |
| 武器名称 | 大驼峰 | `HQ_9B_WEAPON` |
| 传感器名称 | 大驼峰 | `CV_SENSOR` |
| 处理器名称 | 下划线分隔 | `H16_DATA_MGR` |

---

## 9. 故障排除

### 9.1 常见错误

| 错误类型 | 表现 | 原因 | 解决方案 |
|----------|------|------|----------|
| **语法错误** | Warlock 报错 | 代码格式错误 | 使用 `/afsim-debug` 分析 |
| **依赖错误** | 找不到类型 | include 顺序错误 | 检查 include 顺序 |
| **运行时错误** | 仿真崩溃 | 配置参数不合理 | 检查速度、高度等参数 |
| **无输出** | 无代码生成 | 需求描述不清晰 | 提供更详细的需求 |

### 9.2 教训体系

AFSIM-SKILL 内置教训体系，包含：

**Layer 1 - 快速索引** (`refs/errors-ref.md`)
- 20+ 常见报错快速定位

**Layer 2 - 根因分类** (`memory/cold/lesson-root-causes.md`)
- 块结构错误
- 参数格式错误
- 语义理解错误

### 9.3 调试命令

使用 `/afsim-debug` 命令进行错误分析：

```
/afsim-debug
```

粘贴报错信息后，AI 会：
1. 匹配相关教训
2. 提供修正建议
3. 引用参考文档

---

## 10. 附录

### 10.1 AFSIM 核心概念

| 概念 | 说明 |
|------|------|
| **平台类型** | 定义平台的属性和行为 |
| **平台实例** | 平台类型的具体部署 |
| **武器** | 攻击能力定义 |
| **传感器** | 探测能力定义 |
| **处理器** | 决策和数据处理逻辑 |
| **通信** | 数据链和网络配置 |
| **航路** | 平台运动路径 |
| **区域** | 地理范围定义 |

### 10.2 运动组件类型

| 类型 | 适用平台 |
|------|----------|
| `WSF_AIR_MOVER` | 飞机、无人机 |
| `WSF_SURFACE_MOVER` | 舰船 |
| `WSF_GROUND_MOVER` | 地面车辆 |
| `WSF_SPACE_MOVER` | 卫星 |
| `WSF_GUIDED_MOVER` | 制导武器 |
| `WSF_STRAIGHT_LINE_MOVER` | 弹道导弹 |

### 10.3 常用图标

| 图标名称 | 对应平台 |
|----------|----------|
| `f-22`, `j-20`, `j-10` | 战斗机 |
| `nimitz`, `luyang` | 舰船 |
| `awacs`, `e3` | 预警机 |
| `radar`, `Flap_Lid` | 雷达 |
| `SA-10_Missile`, `aim120b` | 导弹 |
| `predator` | 无人机 |

### 10.4 单位转换

| 单位 | 转换关系 |
|------|----------|
| 1 kts | 1.852 km/h = 0.5144 m/s |
| 1 ft | 0.3048 m |
| 1 nm | 1852 m |
| 1 lb | 0.4536 kg |

---

## 结语

AFSIM-SKILL 旨在通过 AI 辅助提升 AFSIM 场景开发效率。遵循本指南的最佳实践，可以快速生成高质量的仿真场景代码。如有问题或建议，欢迎反馈！

---

*文档版本：v1.0.2*  
*最后更新：2026年6月*
