# Agent 任务链规划器

> 基于 CoT + ReAct 框架的 Agent 任务链可视化设计工具

<p align="center">
  <img src="https://img.shields.io/badge/React-18-blue" alt="React">
  <img src="https://img.shields.io/badge/Mermaid-10-orange" alt="Mermaid">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

## 功能特性

- ✨ **可视化设计** - 交互式表单配置任务链
- 🎨 **自动生成流程图** - Mermaid 时序图实时预览
- 📝 **导出设计文档** - Markdown 格式的完整设计文档
- 🔧 **JSON Schema** - 结构化配置，可直接用于开发
- 🎯 **Claude Code Skill** - 集成到 Claude Code，智能辅助设计

## 快速开始

### 在线使用

直接打开 `index.html` 文件即可在浏览器中使用。

```bash
# 克隆仓库
git clone https://github.com/Sylviedxg/agent-task-planner.git

# 打开工具
open index.html
# 或者使用本地服务器
python3 -m http.server 8000
# 访问 http://localhost:8000
```

### 集成到 Claude Code

将项目的 `.claude` 文件夹复制到您的项目根目录：

```bash
cp -r .claude /path/to/your/project/
```

重启 Claude Code 后，当您提到以下关键词时，Claude 会自动应用此技能：
- "设计 Agent 任务链"
- "规划多阶段对话流程"
- "意图识别和槽位提取"

## 使用指南

### 第一步：填写基础信息

- **意图名称** - 描述用户要完成的任务（如：创建Bug）
- **意图描述** - 详细说明任务目标
- **对接系统** - 外部系统名称（如：禅道、Jira）
- **槽位定义** - 任务所需的参数（名称、类型、必填性、来源优先级）

### 第二步：选择参与者

根据任务复杂度选择所需的参与者：
- **Agent** - 任务协调中心（必选）
- **LLM** - 语言理解与生成（必选）
- **长期记忆** - 用户配置存储
- **短期记忆** - 会话临时信息
- **知识库(RAG)** - 文档检索
- **工具API** - 外部系统对接

### 第三步：配置阶段

启用所需的执行阶段：
1. **意图识别** - 识别用户意图类型
2. **意图确认** - 上下文继承与确认
3. **槽位提取与记忆融合** - 提取参数并融合记忆
4. **槽位补全** - 追问缺失信息
5. **鉴权验证** - 登录态获取与验证
6. **执行前校验** - 去重/规则检查
7. **执行与反馈** - 调用API并返回结果

### 第四步：生成结果

点击"生成任务链"按钮，工具会自动生成：
- **流程图** - Mermaid 时序图，可下载 PNG/源码
- **设计文档** - 包含参与者定义、槽位定义、Prompt 模板、评测集等
- **JSON Schema** - 结构化配置文件

## 核心概念

### CoT (Chain of Thought)

思维链方法，将复杂任务分解为多个推理步骤，提高 LLM 的任务完成质量。

### ReAct (Reasoning + Acting)

结合推理和行动的框架：
- **Thought** - 分析当前状态
- **Action** - 选择执行工具
- **Observation** - 观察执行结果
- **Final Answer** - 返回最终答案

### 槽位管理

槽位是任务执行所需的参数。槽位来源优先级决定了信息获取顺序：

1. **短期记忆** - 当前会话提到的信息
2. **长期记忆** - 用户历史配置
3. **用户输入** - 本轮对话给出
4. **API 查询** - 从外部系统查询

### 记忆管理

| 记忆类型 | 写入时机 | 清空时机 | 存储内容 |
|----------|----------|----------|----------|
| 短期记忆 | 每轮对话 | 任务完成/意图切换 | query、槽位、auth_token |
| 长期记忆 | 用户确认配置时 | 不清空 | 用户配置、项目映射、登录凭证 |

## 应用场景

- 🐛 **创建 Bug** - 通过对话在禅道/Jira 中创建 Bug
- 📋 **查询订单** - 检索历史订单信息
- 📅 **预订会议室** - 收集时间、地点等信息并预订
- 🎫 **提交工单** - 创建客服工单并分配
- 📊 **生成报表** - 收集参数并生成数据报表

## 技术栈

- **React 18** - UI 框架
- **Mermaid.js** - 流程图渲染
- **html2canvas** - 图片导出
- **Noto Sans SC** - 中文字体
- **JetBrains Mono** - 代码字体

## 项目结构

```
agent-task-planner/
├── index.html              # 主应用（单文件）
├── .claude/
│   └── skills/
│       └── agent-task-planner/
│           └── SKILL.md    # Claude Code Skill
└── README.md               # 项目文档
```

## 导出格式

### Mermaid 时序图

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant A as Agent
    participant LLM as LLM
    participant SM as 短期记忆
    participant API as 系统API

    U->>A: [用户输入]
    A->>LLM: 意图识别
    LLM-->>A: 返回意图类型
    ...
```

### Markdown 设计文档

包含以下章节：
1. Agent 故事（用户交互流程）
2. 参与者定义
3. 槽位定义
4. 阶段定义
5. Prompt 模板
6. 槽位澄清场景
7. 记忆管理规则
8. 异常兜底策略
9. 评测集参考

### JSON Schema

```json
{
  "intent": {
    "name": "创建Bug",
    "description": "...",
    "targetSystem": "禅道"
  },
  "participants": [...],
  "slots": [...],
  "stages": [...]
}
```

## 最佳实践

1. **从用户故事开始** - 明确"谁"想"完成什么"
2. **合理设置槽位来源** - 减少用户追问次数
3. **善用长期记忆** - 存储用户偏好，提升后续对话效率
4. **设计异常兜底** - 确保任务不会卡死
5. **优化 Prompt 工程** - 提供清晰的输入输出格式

## 常见问题

### Q: 如何选择参与者？

A: 根据任务复杂度：
- 简单任务：Agent + LLM + 短期记忆
- 中等任务：+ 长期记忆（需记住用户配置）
- 复杂任务：+ 知识库(RAG) + BERT 分类器

### Q: 槽位来源优先级如何设置？

A: 优先使用已知信息：
1. 短期记忆（当前对话）
2. 长期记忆（历史配置）
3. 用户输入（本轮给出）
4. API 查询（外部获取）

### Q: 何时需要槽位补全阶段？

A: 当任务有多个必填槽位，且用户可能无法一次性提供时启用。

## 贡献指南

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 联系方式

- GitHub: [@Sylviedxg](https://github.com/Sylviedxg)
- 项目链接: [https://github.com/Sylviedxg/agent-task-planner](https://github.com/Sylviedxg/agent-task-planner)

---

**Built with ❤️ for Agent Developers**
