# 文档索引化方案

## 🎯 概述
将MEMORY.md和core_skills.md从几千行的大文档，索引化为500-1000行的主文档+10-20个子文档，避免一次性读大量文档。

## 📊 核心问题
- MEMORY.md有7591行，阅读困难
- 查找信息需要滚半天
- 更新困难，容易影响其他内容

## 💡 解决方案
- 主文档只包含：概述+索引+核心规则（20-30条最重要的）
- 子文档按模块拆分（workflows/、agents/、tools/、project/、learnings/）
- 每个子文档只关注一个主题

## 📋 目录结构
```
/clawd/memory/
├── MEMORY.md (主文档，索引版，500-1000行）
├── workflows/ (工作流程相关)
│   ├── README.md
│   ├── strategic-planning.md
│   ├── agile-iteration.md
│   ├── execution-confirmation.md
│   └── multi-task-parallel.md
├── agents/ (Agent系统相关)
│   ├── README.md
│   ├── planner-agent.md
│   └── ...
├── project/ (项目管理相关)
│   ├── README.md
│   └── flower-pup.md
├── tools/ (技术工具相关)
│   ├── README.md
│   └── wechaty.md
└── learnings/ (学习记录相关)
    ├── README.md
    ├── day1-summary.md
    └── day2-summary.md
```

## 🚀 预期效果
- MEMORY.md从7591行减少到500-1000行
- 创建10-20个子文档
- 查找信息更容易：主文档有索引
- 阅读更轻松：按需阅读对应子文档

## 📝 下一步
1. 将MEMORY.md重写为索引版
2. 创建所有子文档
3. 建立文档之间的索引链接

---

*最后更新：2026-02-07 05:00*
