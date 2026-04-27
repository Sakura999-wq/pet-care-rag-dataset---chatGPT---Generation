# RAG父子块设计说明

## 父文档

父文档是一个完整的宠物就诊场景，例如：

```text
金毛狗呕吐就诊指南
布偶猫尿闭就诊指南
```

## 子块

子块用于向量检索：

- overview_risk
- required_info
- triage
- diagnostics
- treatment
- home_care
- warnings

## 流程

```text
用户问题
  ↓
检索 child_chunks
  ↓
根据 parent_id 合并
  ↓
读取完整 Markdown 父文档
  ↓
交给 LLM 生成
```
