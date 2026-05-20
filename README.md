# Harness Engineering Starter

一个用于构建“仓库内 Agent 协作规则”的通用模板仓库。

## 仓库定位

这个仓库提供的是一套文档骨架和路由方式，用来帮助团队在真实项目中约束 Agent 的工作边界、执行路径和交付留痕。

它默认回答的是：

- 入口规则应该定义什么
- 工作流应该覆盖哪些阶段
- 架构文档应该记录哪些事实
- 领域入口文档应该如何继续路由
- 任务文档和生成产物应该如何分层管理

它不直接回答某个具体项目“已经采用了什么技术栈”或“应该如何编码”。
这些内容应由真实项目在复制模板后补齐。

## 模板原则

- 模板文件只描述“应该定义什么”，不直接替代真实项目规则。
- 占位说明、示例目录和示例命名在被项目确认前，都不能当成事实使用。
- 项目事实、领域规则、生成产物应分开维护。
- 只保留与你的项目匹配的模板文件；不适用的目录和文档应删除或替换。

## 推荐定制顺序

1. `AGENTS.md`
2. `docs/WORKFLOW.md`
3. `docs/ARCHITECTURE.md`
4. `docs/guides/`
5. `docs/project/`
6. `docs/rules/` 或项目等价目录

## 建议目录角色

```text
AGENTS.md                 仓库级入口规则
docs/WORKFLOW.md          执行路径选择
docs/ARCHITECTURE.md      系统结构事实
docs/guides/              通用流程与文档模板
docs/project/             当前项目事实与硬约束
docs/rules/               领域或专题规则
docs/tasks/               任务文档
docs/generated/           生成产物
docs/templates/           可复用模板
docs/references/          参考资料
```

目录名称不是硬性标准。
只要职责边界稳定、引用一致、便于检索，就可以按项目需要调整。

## 如何使用这个仓库

### 1. 先替换入口文档

优先把以下文件改成你的真实项目入口：

- `AGENTS.md`
- `docs/WORKFLOW.md`
- `docs/ARCHITECTURE.md`

### 2. 再补项目事实

根据项目实际情况补齐：

- 技术栈与兼容边界
- 项目级硬规则
- 业务背景与核心术语
- API、数据访问、异常、测试等事实文档

### 3. 最后补领域规则

当某个领域已经有稳定约束时，再把具体细则下沉到：

- `docs/guides/` 下的流程型文档
- `docs/rules/` 下的领域型文档
- `.agents/skills/` 下的可复用自动化流程

## 适用方式

这个仓库更适合作为起点，而不是终点。

你应当把它当成：

- 一个模板骨架
- 一个可裁剪的路由系统
- 一个帮助 Agent 和人类共享上下文的规则入口

而不是：

- 一个固定不变的标准答案
- 一个直接可用于所有项目的通用规范
- 一个替代真实项目事实的占位仓库

## License

This repository is licensed under the MIT License. See `LICENSE` for details.
