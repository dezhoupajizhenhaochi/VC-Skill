# VC-Skill

Volcengine / 火山引擎设计系统 Claude Skill 集合。

## Skills

| 文件 | 说明 |
|------|------|
| [SKILL.md](SKILL.md) | Volcengine Design System 主 Skill — 布局、色彩、排版、组件架构、交互规范 |
| [SKILL_OKLCH_Enhanced.md](SKILL_OKLCH_Enhanced.md) | OKLCH 灰色色阶生成器 — 12 阶色板、双模态 Chroma、WCAG 校验、gray-dark-mode 精确参考色板 |

## Reference

| 文件 | 内容 |
|------|------|
| [reference/ref-layout-system.md](reference/ref-layout-system.md) | 4 种布局模型、容器系统、侧边栏配置 |
| [reference/ref-color-system.md](reference/ref-color-system.md) | 原始色阶、CSS 变量、语义 Token、深色模式 |
| [reference/ref-typography.md](reference/ref-typography.md) | 字体系统、13 级字号体系 |
| [reference/ref-component-architecture.md](reference/ref-component-architecture.md) | CVA + cn() + data-slot 组件架构 |
| [reference/ref-component-states.md](reference/ref-component-states.md) | 组件状态规范 |
| [reference/ref-component-taxonomy.md](reference/ref-component-taxonomy.md) | 组件分类体系 |
| [reference/ref-form-system.md](reference/ref-form-system.md) | 表单系统规范 |
| [reference/ref-interaction-patterns.md](reference/ref-interaction-patterns.md) | 交互模式规范 |

## 使用方式

在 Claude Code 中将 SKILL.md 或 SKILL_OKLCH_Enhanced.md 作为 Skill 文件加载，即可在对话中触发对应能力。
