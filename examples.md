# 使用示例 | Examples

本文档提供实际的计算示例和 Build 配置参考。

---

## 示例 1：新手坦克 Build

### 配置

- **派系**: 七人教团 (Order)
- **属性分配**: STR 20 / DEX 10 / STA 25 / INS 10 / FORT 35

### 计算过程

**Build 评分：**

```javascript
const attributes = { str: 20, dex: 10, sta: 25, ins: 10, fort: 35 };

offense  = Math.min(100, (20*2 + 10*2 + 10) / 3) = 23
defense  = Math.min(100, (35*3 + 25) / 2) = 65
survival = Math.min(100, (35*2 + 25*2) / 2) = 60
utility  = Math.min(100, (10*2 + 10) / 2) = 15
total    = Math.min(100, 100/5) = 20
```

**推荐装备组合：**

```javascript
const weapon = {
  blade: '塔盾巨剑',      // baseDamage: 142, STR: S, DEX: E
  guard: '纯钢护手',      // defense: 30, FORT: A
  grip: '石缚握柄',       // speedMod: 0.88, STR: B
  stance: '防御姿态',     // dmg: 0.7×, spd: 0.8×, sta: 0.6×
};
```

**伤害计算：**

```javascript
// 1. 基础伤害
baseDmg = 142

// 2. STR 加成 (S级 = 1.5)
strBonus = 20 * 1.5 = 30

// 3. 握柄加成 (B级 = 1.0)
gripBonus = 20 * 1.0 = 20

// 4. 总伤害（防御姿态 0.7×）
finalDmg = round((142 + 30 + 20) * 0.7) = 134

// 5. 总重量
weight = 7.9 + 2.8 + 1.0 = 11.7kg

// 6. 耐力消耗
baseSwingCost = 20 + 11.7 * 2 = 43.4
finalSwingCost = round(43.4 * 0.6) = 26  // 防御姿态减耗

// 7. 最大连击
maxStamina = 25 * 10 = 250
maxCombo = floor(250 / 26) = 9

// 8. 爆发潜力
burstPotential = 134 * 9 = 1206
```

**最终数据：**

| 指标 | 数值 |
|------|------|
| 伤害 | 134 |
| 重量 | 11.7 kg |
| 防御 | 30 + FORT加成 |
| 耐力消耗 | 26/次 |
| 最大连击 | 9次 |
| 爆发潜力 | 1206 |

---

## 示例 2：敏捷刺客 Build

### 配置

- **派系**: 自由猎人 (Hunters)
- **属性分配**: STR 10 / DEX 35 / STA 15 / INS 30 / FORT 10

### 推荐装备

```javascript
const weapon = {
  blade: '獠牙细剑',      // baseDamage: 60, STR: D, DEX: S
  guard: '速扣护手',      // defense: 15, DEX: C
  grip: '羽毛握柄',       // speedMod: 1.28, DEX: B
  stance: '潜行姿态',     // dmg: 0.9×, spd: 1.4×, sta: 0.7×
};
```

### 伤害计算

```javascript
// DEX 加成 (S级 = 1.5)
dexBonus = 35 * 1.5 = 52.5

// 握柄 DEX 加成 (B级 = 1.0)
gripBonus = 35 * 1.0 = 35

// 总伤害（潜行姿态 0.9×）
finalDmg = round((60 + 52.5 + 35) * 0.9) = 133

// 总重量（超轻）
weight = 1.5 + 0.8 + 0.1 = 2.4kg

// 速度修正
speedMod = 1.28 * 1.4 = 1.79

// 每秒伤害估算
estimatedDPS = 133 * 1.79 = 238
```

---

## 示例 3：Build 码使用

### 生成 Build 码

```javascript
const attributes = { str: 25, dex: 25, sta: 20, ins: 15, fort: 15 };
const buildCode = encodeBuild(attributes);
console.log(buildCode);
// 输出: eyJhdHRyIjp7InN0ciI6MjUsImRleCI6MjUsInN0YSI6MjAsImlucyI6MTUsImZvcnQiOjE1fSwic2tpbGxzIjp7fX0=
```

### 解码 Build 码

```javascript
const code = "eyJhdHRyIjp7InN0ciI6MjUsImRleCI6MjUsInN0YSI6MjAsImlucyI6MTUsImZvcnQiOjE1fSwic2tpbGxzIjp7fX0=";
const result = decodeBuild(code);
console.log(result.attr);
// 输出: { str: 25, dex: 25, sta: 20, ins: 15, fort: 15 }
```

---

## 在线计算

懒得手算？使用在线工具：

- [Build Planner](https://ofashandsteel-calculator.com/tools/build-planner?utm_source=github&utm_medium=examples&utm_campaign=calculator_repo)
- [AshForge](https://ofashandsteel-calculator.com/tools/ash-forge?utm_source=github&utm_medium=examples&utm_campaign=calculator_repo)
