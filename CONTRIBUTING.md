# 贡献指南 | Contributing Guide

感谢你对本项目的关注！欢迎提交贡献。

---

## 如何贡献

### 报告问题

如果你发现：
- 计算公式有误
- 数据与游戏不符
- 文档有错别字或不清晰

请 [提交 Issue](https://github.com/YOUR_USERNAME/of-ash-and-steel-calculator/issues/new)

### 提交改进

1. Fork 本仓库
2. 创建分支 (`git checkout -b fix/formula-correction`)
3. 提交更改 (`git commit -m 'fix: 修正伤害计算公式'`)
4. 推送分支 (`git push origin fix/formula-correction`)
5. 创建 Pull Request

---

## 贡献类型

### 欢迎的贡献

- 修正计算公式
- 更新游戏数据（版本更新后）
- 添加新的计算器公式
- 改进文档表述
- 添加更多使用示例
- 翻译（其他语言）

### 不接受的贡献

- 游戏破解/作弊相关
- 与计算工具无关的内容
- 广告或垃圾链接

---

## 代码规范

### 公式格式

使用 TypeScript 风格的伪代码：

```typescript
// 好的示例
function calculateDamage(base: number, bonus: number): number {
  return Math.round(base + bonus);
}

// 避免
const dmg = b + bn; // 变量名不清晰
```

### 数据格式

使用 Markdown 表格：

```markdown
| 名称 | 数值 | 说明 |
|------|------|------|
| 示例 | 100 | 这是说明 |
```

---

## 行为准则

- 保持友善和尊重
- 欢迎建设性批评
- 专注于技术讨论

---

## 问题？

如有疑问，请访问 [在线工具站](https://ofashandsteel-calculator.com?utm_source=github&utm_medium=contributing&utm_campaign=calculator_repo) 或提交 Issue。
