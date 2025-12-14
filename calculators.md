# 计算公式详解 | Calculator Formulas

本文档详细说明《灰烬与钢铁》中各项计算器的公式和实现。

---

## 目录

1. [属性验证](#属性验证)
2. [Build 强度评分](#build-强度评分)
3. [武器伤害计算](#武器伤害计算)
4. [耐力消耗计算](#耐力消耗计算)
5. [生存效率指数](#生存效率指数)
6. [Build 编码系统](#build-编码系统)

---

## 属性验证

### 约束条件

```typescript
const MAX_ATTRIBUTE_POINTS = 100;  // 总点数上限
const MIN_ATTRIBUTE_VALUE = 10;    // 每项最低
const MAX_ATTRIBUTE_VALUE = 60;    // 每项最高
const DEFAULT_ATTRIBUTE_VALUE = 20; // 默认值
```

### 验证函数

```typescript
function validateAttributes(attributes: Attributes): {
  valid: boolean;
  total: number;
  remaining: number;
} {
  const { str, dex, sta, ins, fort } = attributes;
  const total = str + dex + sta + ins + fort;
  const remaining = 100 - total;

  const valid =
    total <= 100 &&
    str >= 10 && str <= 60 &&
    dex >= 10 && dex <= 60 &&
    sta >= 10 && sta <= 60 &&
    ins >= 10 && ins <= 60 &&
    fort >= 10 && fort <= 60;

  return { valid, total, remaining };
}
```

---

## Build 强度评分

### 评分维度

| 维度 | 权重分配 | 设计意图 |
|------|---------|---------|
| Offense | STR×2 + DEX×2 + INS | 力量和敏捷是输出核心 |
| Defense | FORT×3 + STA | 坚韧决定防御能力 |
| Survival | FORT×2 + STA×2 | 生存依赖坚韧+耐力 |
| Utility | INS×2 + DEX | 洞察提供实用性 |

### 计算示例

**均衡 Build (20/20/20/20/20)：**

```
Offense  = min(100, (20×2 + 20×2 + 20) / 3) = min(100, 33.3) = 33
Defense  = min(100, (20×3 + 20) / 2) = min(100, 40) = 40
Survival = min(100, (20×2 + 20×2) / 2) = min(100, 40) = 40
Utility  = min(100, (20×2 + 20) / 2) = min(100, 30) = 30
Total    = min(100, 100/5 + 0×2) = min(100, 20) = 20
```

**坦克 Build (20/10/25/10/35)：**

```
Offense  = min(100, (20×2 + 10×2 + 10) / 3) = 23
Defense  = min(100, (35×3 + 25) / 2) = 65
Survival = min(100, (35×2 + 25×2) / 2) = 60
Utility  = min(100, (10×2 + 10) / 2) = 15
```

---

## 武器伤害计算

### 缩放系数表

| 等级 | 系数 | 每10点属性加成 |
|------|------|---------------|
| S | 1.5 | +15 伤害 |
| A | 1.2 | +12 伤害 |
| B | 1.0 | +10 伤害 |
| C | 0.8 | +8 伤害 |
| D | 0.5 | +5 伤害 |
| E | 0.2 | +2 伤害 |

### 伤害计算流程

```
1. 基础伤害 = 刀刃.baseDamage

2. STR 加成 = STR × 刀刃.strScaling系数
3. DEX 加成 = DEX × 刀刃.dexScaling系数
4. 握柄加成 = 属性 × 握柄.scaling系数（如果有）

5. 总属性加成 = STR加成 + DEX加成 + 握柄加成

6. 姿态倍率 = 姿态.damageMultiplier

7. 最终伤害 = round((基础伤害 + 总属性加成) × 姿态倍率)
```

### 实际计算示例

**灰烬直刃 + 平衡姿态，属性 STR=30, DEX=20：**

```
刀刃数据: baseDamage=55, strScaling=C(0.8), dexScaling=C(0.8)

STR 加成 = 30 × 0.8 = 24
DEX 加成 = 20 × 0.8 = 16
总属性加成 = 24 + 16 = 40

姿态倍率 = 1.0 (平衡)

最终伤害 = round((55 + 40) × 1.0) = 95
```

---

## 耐力消耗计算

### 公式

```
基础消耗 = 20 + 武器总重量 × 2
姿态修正 = 姿态.staminaMultiplier
握柄修正 = 握柄.staminaCostMod（默认 1.0）

最终消耗 = round(基础消耗 × 姿态修正 × 握柄修正)
```

### 最大连击计算

```
耐力池 = STA × 10
最大连击 = floor(耐力池 / 最终消耗)
```

---

## 生存效率指数

生存效率指数 (SEI) 衡量在耐力耗尽前能造成的总伤害：

```
爆发潜力 = 单次伤害 × 最大连击
生存效率 = (爆发潜力 × 速度倍率) / 100
```

---

## Build 编码系统

### 编码格式

使用 Base64 编码的 JSON 字符串：

```json
{
  "attr": {
    "str": 20,
    "dex": 20,
    "sta": 20,
    "ins": 20,
    "fort": 20
  },
  "skills": {}
}
```

### 编码过程

1. 构建 JSON 对象
2. `JSON.stringify()` 序列化
3. `btoa()` Base64 编码

### 解码过程

1. `atob()` Base64 解码
2. `JSON.parse()` 反序列化
3. 验证数据结构

---

## 在线使用

所有公式已在以下工具中实现：

- [Build Planner](https://ofashandsteel-calculator.com/tools/build-planner?utm_source=github&utm_medium=docs&utm_campaign=calculator_repo)
- [AshForge 武器计算器](https://ofashandsteel-calculator.com/tools/ash-forge?utm_source=github&utm_medium=docs&utm_campaign=calculator_repo)
