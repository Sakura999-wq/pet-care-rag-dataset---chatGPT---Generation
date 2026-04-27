# PetCareBook：程序员宠物就诊指南

> 本项目模仿 `Anduin2017/HowToCook` 的组织方式：使用纯 Markdown 文件、分类目录、统一模板，构建一个适合 RAG 的宠物就诊知识库。

## 项目定位

PetCareBook 不是兽医诊断系统，而是用于 RAG 项目的宠物就诊知识库数据集。

核心理念：

```text
小块检索，大块生成
```

- 检索阶段：使用子块进行精确匹配
- 生成阶段：根据 `parent_id` 回填完整父文档
- 去重阶段：同一父文档的多个子块只保留一个完整上下文
- 元数据增强：物种、品种、系统分类、风险等级、文件路径

## 目录结构

```text
PetCareBook/
├── README.md
├── LICENSE
├── visits/
│   ├── 猫/
│   │   ├── 消化系统/
│   │   ├── 呼吸系统/
│   │   └── ...
│   └── 狗/
│       ├── 消化系统/
│       ├── 皮肤问题/
│       └── ...
├── tips/
│   ├── 如何判断是否急诊.md
│   ├── 就医前如何记录症状.md
│   └── RAG父子块设计说明.md
└── rag/
    ├── metadata.csv
    ├── parent_index.jsonl
    └── child_chunks.jsonl
```

## Markdown模板

每个就诊场景是一个父文档，包含：

```text
标题
风险等级
分类
简介
品种提示
必备信息
判断逻辑
可能检查项目
常见处理方向
居家护理
禁忌
变化情况
RAG切块建议
```

## RAG使用建议

1. 将 `visits/**/*.md` 作为父文档。
2. 将 `rag/child_chunks.jsonl` 导入向量库。
3. 检索命中子块后，根据 `parent_id` 到 `rag/parent_index.jsonl` 找到完整父文档路径。
4. 将完整父文档交给 LLM 生成回答。

## 免责声明

本数据集仅用于学习和RAG项目实验，不替代执业兽医诊断、处方或急诊处理。
