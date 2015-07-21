> **该系列文章是网上的Prolog学习资料：www.learnprolognow.org的中文翻译。希望能够通过翻译此学习资料，达到两个目的：第一、系统学习prolog的知识；第二、提升英文文章理解和翻译能力。**

## 内容提要：

   给出一些Prolog编程的简单例子；

   Prolog的基本结构：事实，规则和查询；

---

## 环境说明

> 本系列文章使用的Prolog运行环境是：SWI-Prolog，官网地址是[这里](http://www.swi-prolog.org)。

> Prolog中只有三种基础结构：**事实（facts）**，**规则（rules）**和**查询（queries）**。事实和规则的集合称为知识库（knowledge base）（或者称为数据库，为了和传统意义上的数据库进行区分，统一使用知识库），Prolog的编程几乎就是在编写知识库。换种说法，Prolog编程基本上等于编写由有趣的事实和规则组合而成的知识库。