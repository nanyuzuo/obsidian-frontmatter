# Obsidian Frontmatter Generator

为 Obsidian 笔记自动生成规范的 YAML Frontmatter，助力构建强大的个人知识管理系统。

## 功能特性

- **智能识别笔记类型**：自动判断笔记属于 fleeting、literature、evergreen 或 moc 类型
- **自动生成层级标签**：根据笔记内容归类到合适的知识领域，使用斜杠分隔的嵌套结构
- **提取关联概念**：扫描笔记内容，将核心概念转换为 Obsidian 双链格式
- **别名生成**：从长标题提取简短同义词，便于在其他笔记中快速引用
- **知识价值评分**：根据完整性、结构化程度自动评估笔记价值（1-5分）
- **更新替换**：检测现有 frontmatter，自动删除旧的并生成新的

## 触发方式

以下短语会触发此技能：

- "添加 frontmatter"
- "更新 frontmatter"
- "整理笔记元数据"
- "Obsidian 笔记"
- "为笔记添加标签"
- "笔记属性"

或在处理 `.md` 文件时自动识别。

## 使用示例

### 示例 1：为新笔记添加 frontmatter

**输入**：
```
为我的笔记 "快速阅读技巧总结.md" 添加 frontmatter
```

**输出**：
```yaml
---
aliases:
  - 快速阅读
  - 阅读技巧
  - 阅读方法
tags:
  - 阅读/方法
  - 学习/技巧
  - 读书笔记
type: literature
status: completed
created: 2026-06-12
updated: 2026-06-12
related:
  - "[[如何阅读一本书]]"
  - "[[扫读]]"
  - "[[跳读]]"
rating: 4
---
```

### 示例 2：替换旧 frontmatter

**原始笔记**：
```yaml
---
aliases:
  - 旧别名
tags:
  - 旧标签
type: fleeting
status: inbox
---
```

**处理后**：
```yaml
---
aliases:
  - Python异步编程
  - asyncio详解
tags:
  - 技术/编程/Python
  - 技术/编程/异步
type: literature
status: completed
created: 2026-06-12
updated: 2026-06-12
related:
  - "[[事件循环]]"
  - "[[协程]]"
  - "[[asyncio]]"
rating: 4
---
```

## Frontmatter 字段说明

### 必填字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `aliases` | 数组 | 别名列表，便于双链引用 |
| `tags` | 数组 | 层级标签，使用 `/` 分隔，不带 `#` |
| `type` | 字符串 | 笔记类型（fleeting/literature/evergreen/moc） |
| `status` | 字符串 | 状态（inbox/processing/completed） |
| `created` | 日期 | 创建日期，格式 YYYY-MM-DD |
| `updated` | 日期 | 更新日期，格式 YYYY-MM-DD |

### 可选字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `related` | 数组 | 关联笔记双链，必须用引号包围 |
| `rating` | 数字 | 知识价值评分（1-5） |

## 笔记类型判断规则

| 类型 | 特征 | 示例 |
|------|------|------|
| `fleeting` | 碎片灵感、临时记录 | 突然想到的一个想法 |
| `literature` | 摘录、读书笔记、学习笔记 | 《如何阅读一本书》读书笔记 |
| `evergreen` | 逻辑严密、结构完整、有深度分析 | 宏观经济传导机制详解 |
| `moc` | 目录性质、索引链接汇总 | 知识管理工具索引 |

## 状态流转

```
inbox（待处理）→ processing（整理中）→ completed（已完成）
```

## 重要规则

1. **YAML 格式**：frontmatter 必须以 `---` 开头和结尾
2. **标签规范**：不带 `#` 号，使用斜杠层级如 `经济学/宏观`
3. **双链格式**：related 字段的双链必须用英文双引号包围

   ✅ 正确：`"[[概念名]]"`
   
   ❌ 错误：`[[概念名]]`（会导致 YAML 解析失败）

4. **正文保留**：处理时完整保留笔记正文，不做任何修改

## 安装位置

```
~/.claude/skills/obsidian-frontmatter/SKILL.md
```

## 适用场景

- 新建笔记需要添加元数据
- 批量整理旧笔记的 frontmatter
- 知识库迁移时统一 frontmatter 格式
- 笔记整理工作流自动化

## 与 Obsidian 配合使用

生成的 frontmatter 可直接在 Obsidian 中使用：

- **aliases**：在其他笔记中使用 `[[别名]]` 即可链接到原笔记
- **tags**：在 Obsidian 标签面板中按层级浏览
- **related**：在关系图谱中显示连接关系
- **type/status**：配合 Dataview 插件筛选笔记

---

*构建知识网络，从规范的 frontmatter 开始。*
