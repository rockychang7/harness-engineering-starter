# Code Review 说明

## 1. 文档定位

- 本文件是 review 规则模板，用于定义轻量 review 和正式 review 的边界、输入和输出。

## 应该定义什么

- review 是否分层
- 什么场景必须做正式 review
- review 需要结合哪些依据
- 发现问题后如何流转
- review 结果如何输出
- `review-only` 等特殊场景如何处理

## 核心原则

- 所有代码改动都应经过最小必要 review。
- 正式 review 是否使用专门工具或 skill，应由项目自行规定。
- review 应聚焦规则符合性、静态风险和测试缺口，不替代测试与验收。
