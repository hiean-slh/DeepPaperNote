# DeepPaperNote

> 📋 创意来源：[917Dhj/DeepPaperNote](https://github.com/917Dhj/DeepPaperNote)
> 
> 此仓库为个人备份，适配 OpenClaw skill 系统使用。所有修改仅限格式适配和 Obsidian 集成，原始创意和核心理念归原作者所有。

---

为单篇论文生成高质量精读笔记的 OpenClaw skill，输出 Obsidian 兼容的 Markdown 格式。

## 笔记结构

每篇笔记严格遵循以下结构：

```markdown
---
tags: [papers/xxx]
date: YYYY-MM-DD
doi: 10.xxx
---

# 论文标题

## 核心信息
- 标题 / 标题翻译
- 作者 / 机构 / 期刊 / 发表年份
- DOI / 关键词

## 原文摘要翻译

## 创新点

## 核心内容
### 研究背景
### 方法
### 关键结果
### 深度分析

## 局限与展望

## 一句话总结
```

## 使用方法

在 OpenClaw 中触发：
- "给这篇论文生成深度笔记"
- "写一篇高质量论文精读笔记"
- "把这篇文章整理成 obsidian 笔记"
- 直接给 DOI / URL / arXiv ID / PDF 路径

## 配置

环境变量 `DEEPPAPERNOTE_OBSIDIAN_VAULT` 指定 Obsidian vault 路径，笔记自动存入。

## 许可

原项目许可跟随 [917Dhj/DeepPaperNote](https://github.com/917Dhj/DeepPaperNote)。本仓库仅为个人备份使用。
