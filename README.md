# Of Ash and Steel - Game Calculator Reference

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Game](https://img.shields.io/badge/Game-Of%20Ash%20and%20Steel-purple)](https://store.steampowered.com/app/OfAshAndSteel)

> 🎮 《灰烬与钢铁》(Of Ash and Steel) 游戏计算器公式、数据参考和使用指南
>
> Game calculator formulas, data reference and usage guide for "Of Ash and Steel"

---

## 📖 项目简介 | Introduction

本仓库整理了《灰烬与钢铁》游戏中的核心计算公式和数据，包括：

- **Build 强度评分计算** - 基于属性分配的进攻/防御/生存/实用评分
- **武器伤害计算** - 刀刃+护手+握柄组合的最终伤害计算
- **耐力消耗计算** - 武器重量和姿态对耐力的影响
- **Build 编码/解码** - 可分享的 Build 配置码

This repository contains core calculation formulas and data for the game "Of Ash and Steel", including Build power scoring, weapon damage calculation, stamina cost calculation, and Build encoding/decoding.

---

## 🔗 在线工具 | Online Tools

想要直接使用可视化计算器？访问我们的在线工具站：

**[👉 ofashandsteel-calculator.com](https://ofashandsteel-calculator.com?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)**

| 工具 | 链接 | 功能 |
|------|------|------|
| Build 规划器 | [Build Planner](https://ofashandsteel-calculator.com/tools/build-planner?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo) | 属性分配 + 评分可视化 |
| 武器锻造计算器 | [AshForge](https://ofashandsteel-calculator.com/tools/ash-forge?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo) | 武器组合伤害计算 |

---

## 📊 核心计算公式 | Core Formulas

### 1. Build 强度评分 (Build Power)

```typescript
interface BuildPower {
  offense: number;   // 进攻评分 (0-100)
  defense: number;   // 防御评分 (0-100)
  survival: number;  // 生存评分 (0-100)
  utility: number;   // 实用评分 (0-100)
  total: number;     // 总评分 (0-100)
}
```

**计算公式：**

| 维度 | 公式 | 说明 |
|------|------|------|
| 进攻 (Offense) | `min(100, (STR×2 + DEX×2 + INS) / 3)` | 力量和敏捷贡献最大 |
| 防御 (Defense) | `min(100, (FORT×3 + STA) / 2)` | 坚韧是核心 |
| 生存 (Survival) | `min(100, (FORT×2 + STA×2) / 2)` | 坚韧和耐力平衡 |
| 实用 (Utility) | `min(100, (INS×2 + DEX) / 2)` | 洞察为主 |
| 总评 (Total) | `min(100, 总属性点/5 + 技能数×2)` | 综合评估 |

**代码实现：**

```typescript
function calculateBuildPower(attributes: Attributes, skillCount: number = 0): BuildPower {
  const { str, dex, sta, ins, fort } = attributes;
  const totalAttr = str + dex + sta + ins + fort;

  return {
    offense: Math.min(100, Math.round((str * 2 + dex * 2 + ins) / 3)),
    defense: Math.min(100, Math.round((fort * 3 + sta) / 2)),
    survival: Math.min(100, Math.round((fort * 2 + sta * 2) / 2)),
    utility: Math.min(100, Math.round((ins * 2 + dex) / 2)),
    total: Math.min(100, Math.round(totalAttr / 5 + skillCount * 2)),
  };
}
```

---

### 2. 武器伤害计算 (Weapon Damage)

**计算流程：**

```
最终伤害 = (基础伤害 + 属性加成) × 姿态倍率
```

**属性加成 (Scaling Bonus)：**

```typescript
const SCALING_MULTIPLIERS = {
  S: 1.5,   // 极佳
  A: 1.2,   // 优秀
  B: 1.0,   // 良好
  C: 0.8,   // 一般
  D: 0.5,   // 较差
  E: 0.2,   // 极差
};

function getScalingBonus(grade: ScalingGrade, attributeValue: number): number {
  return attributeValue * SCALING_MULTIPLIERS[grade];
}
```

**完整伤害计算：**

```typescript
function calculateWeaponStats(blade, guard, grip, attributes, stance) {
  // 1. 基础伤害
  const baseDmg = blade.baseDamage || 0;

  // 2. 属性加成
  let bonusDmg = 0;
  bonusDmg += getScalingBonus(blade.strScaling, attributes.str);
  bonusDmg += getScalingBonus(blade.dexScaling, attributes.dex);
  if (grip?.strScaling) bonusDmg += getScalingBonus(grip.strScaling, attributes.str);
  if (grip?.dexScaling) bonusDmg += getScalingBonus(grip.dexScaling, attributes.dex);

  // 3. 姿态修正
  const stanceDmgMod = stance?.damageMultiplier || 1.0;
  const finalDmg = Math.round((baseDmg + bonusDmg) * stanceDmgMod);

  // 4. 总重量
  const weight = (blade.weight || 0) + (guard?.weight || 0) + (grip?.weight || 0);

  // 5. 耐力消耗 = (20 + 重量×2) × 姿态消耗倍率 × 握柄消耗倍率
  const baseSwingCost = 20 + weight * 2;
  const finalSwingCost = Math.round(
    baseSwingCost * (stance?.staminaMultiplier || 1.0) * (grip?.staminaCostMod || 1.0)
  );

  // 6. 最大连击 = 耐力池 / 单次消耗
  const maxStamina = attributes.sta * 10;
  const maxCombo = Math.floor(maxStamina / finalSwingCost);

  // 7. 爆发潜力 = 单次伤害 × 最大连击
  const burstPotential = finalDmg * maxCombo;

  return {
    damage: finalDmg,
    weight: weight.toFixed(1),
    staminaCost: finalSwingCost,
    maxCombo,
    burstPotential,
    survivalEfficiency: (burstPotential * (stance?.speedMultiplier || 1.0) / 100).toFixed(1),
  };
}
```

---

### 3. Build 编码/解码 (Build Code)

用于分享和导入 Build 配置：

```typescript
// 编码
function encodeBuild(attributes: Attributes, skills?: Record<string, number>): string {
  const data = { attr: attributes, skills: skills || {} };
  return btoa(JSON.stringify(data));
}

// 解码
function decodeBuild(buildCode: string): { attr: Attributes; skills: Record<string, number> } | null {
  try {
    const data = JSON.parse(atob(buildCode));
    if (data.attr && typeof data.attr.str === 'number') {
      return { attr: data.attr, skills: data.skills || {} };
    }
    return null;
  } catch {
    return null;
  }
}
```

**示例 Build 码：**

```
eyJhdHRyIjp7InN0ciI6MjAsImRleCI6MjAsInN0YSI6MjAsImlucyI6MjAsImZvcnQiOjIwfSwic2tpbGxzIjp7fX0=
```

解码后：`{ str: 20, dex: 20, sta: 20, ins: 20, fort: 20 }`

---

## 📋 数据参考 | Data Reference

### 属性系统 (Attributes)

| 属性 | 缩写 | 范围 | 描述 |
|------|------|------|------|
| 力量 | STR | 10-60 | 物理攻击 & 重型输出 |
| 敏捷 | DEX | 10-60 | 精准打击 & 远程投射 |
| 耐力 | STA | 10-60 | 行动经济调节器 |
| 洞察 | INS | 10-60 | 信息处理 & 暴击 |
| 坚韧 | FORT | 10-60 | 容错能力 & 生存 |

**约束**：总点数上限 100 点，每项最低 10 点

---

### 战斗姿态 (Stances)

| 姿态 | 伤害倍率 | 速度倍率 | 耐力倍率 | 特效 |
|------|---------|---------|---------|------|
| 平衡姿态 | 1.0× | 1.0× | 1.0× | 标准战斗姿态 |
| 力量姿态 | 1.5× | 0.6× | 1.4× | 攻击造成更高硬直 |
| 敏捷姿态 | 0.7× | 1.3× | 0.7× | 攻击速度提升 |
| 防御姿态 | 0.7× | 0.8× | 0.6× | 格挡消耗降低50% |
| 狂战姿态 | 1.8× | 1.1× | 1.8× | 受伤+20%，伤害+80% |
| 精准姿态 | 1.3× | 1.0× | 1.1× | 暴击率+25% |
| 潜行姿态 | 0.9× | 1.4× | 0.7× | 背刺伤害翻倍 |
| 决斗姿态 | 1.4× | 1.2× | 1.3× | 完美格挡后可反击 |

---

### 派系 (Factions)

| 派系 | 特点 | 装备风格 |
|------|------|---------|
| 中立 (Neutral) | 无派系限制 | 均衡型装备 |
| 七人教团 (Order) | 高防高坚韧 | 重甲、高伤害武器 |
| 自由猎人 (Hunters) | 高敏高速度 | 轻甲、高速武器 |

---

## 🎯 推荐 Build 预设

| Build | 派系 | 属性分配 | 适合场景 |
|-------|------|---------|---------|
| 重甲坦克 | 教团 | STR 20 / DEX 10 / STA 25 / INS 10 / FORT 35 | 新手、PvE、Boss战 |
| 敏捷刺客 | 猎人 | STR 10 / DEX 35 / STA 15 / INS 30 / FORT 10 | 高爆发、PvP |
| 均衡战士 | 中立 | STR 20 / DEX 20 / STA 20 / INS 20 / FORT 20 | 全场景 |
| 狂战士 | 中立 | STR 35 / DEX 10 / STA 30 / INS 10 / FORT 15 | 高伤害、速杀 |

---

## 🛠️ 使用方式

### 方式一：使用在线工具（推荐）

访问 [ofashandsteel-calculator.com](https://ofashandsteel-calculator.com?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo) 使用可视化界面

### 方式二：在代码中使用公式

将上述公式复制到你的项目中，TypeScript/JavaScript 均可使用

### 方式三：参考本文档手动计算

按照公式说明，使用计算器或表格工具进行计算

---

## 📁 仓库结构

```
.
├── README.md                 # 项目说明（本文件）
├── docs/
│   ├── calculators.md        # 详细计算公式
│   ├── data-reference.md     # 完整数据表
│   └── examples.md           # 使用示例
├── CONTRIBUTING.md           # 贡献指南
└── LICENSE                   # MIT 许可证
```

---

## 🤝 贡献指南

欢迎提交 Issue 或 Pull Request！

- 发现公式错误？请提交 Issue
- 有新的计算需求？请提交 Feature Request
- 想添加更多数据？请提交 PR

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## ⚠️ 免责声明

- 本仓库的计算公式和数据来源于社区测试和逆向分析，非官方数据
- 游戏名称、派系名称等属于游戏开发商所有
- 本项目仅供学习和参考，不保证数据的绝对准确性
- 游戏更新可能导致公式变化，请以游戏实际为准

---

## 📄 许可证

本项目采用 [MIT License](./LICENSE) 开源许可

---

## 🔗 相关链接

- 🎮 [Steam 商店页面](https://store.steampowered.com/app/OfAshAndSteel)
- 🌐 [在线计算器工具站](https://ofashandsteel-calculator.com?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)
- 📖 [游戏百科](https://ofashandsteel-calculator.com/wiki?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)
- 📚 [攻略中心](https://ofashandsteel-calculator.com/guide?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)

---

<p align="center">
  Made with ❤️ by <a href="https://ofashandsteel-calculator.com?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo">Of Ash and Steel Calculator</a>
</p>
