<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=200&section=header&text=%E5%88%98%E8%8F%81&fontSize=60&fontColor=ffffff&animation=fadeIn&desc=Backend%20%2F%20AI%20Application%20Developer&descAlignY=78&descSize=16" alt="刘菁" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?lines=Hi%2C+I'm+Liu+Jing;Backend+%26+AI+Application+Developer;FastAPI+%C2%B7+Spring+Boot+%C2%B7+LangGraph+%C2%B7+Vue&font=Fira+Code&size=20&center=true&vCenter=true&pause=1200&width=480&height=45&color=7AA2F7" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://github.com/loadingIII"><img src="https://img.shields.io/badge/GitHub-loadingIII-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="mailto:17819622464@163.com"><img src="https://img.shields.io/badge/Email-17819622464%40163.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

## 关于我

- 广东工业大学 · 信息管理与信息系统（主辅修班），辅修计算机科学与技术
- GPA 4.053 / 5.0（专业前 10%），大学英语六级
- 求职方向：后端开发 / AI 应用开发
- 熟悉 Python、Java，常用 Spring Boot、FastAPI、MySQL、Redis、LangChain / LangGraph
- 日常使用 Claude Code、Codex 等 AI 编程工具提效

## 技术栈

**语言**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
</p>

**后端与 AI**

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/MyBatis-D33B29?style=flat-square" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-6C3AE0?style=flat-square" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square" />
</p>

**前端与工具**

<p>
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

## 实习经历

**深圳市灵图数字文化科技有限公司** ｜ 后端开发实习生 ｜ 广州 ｜ 2026.06 – 2026.08

参与 LinkTo AI 动画生产平台开发，主要负责后端接口逻辑、前端页面设计与联调测试：

- 基于 FastAPI + MongoDB 构建 Thread / Attempt 异步任务模型，轮询映射推理服务的任务进程，实现任务全生命周期状态流转、实时进度查询与一键重试
- 基于 MySQL 事务与行级锁设计复式记账积分系统，采用冻结 / 结算两阶段计费，保证计费原子性与幂等，做到不超扣、不重扣、全程可审计
- 优化分镜图 AI 解析方案，支持多图批量分析，并补充结构化 JSON 异常处理与降级保护，提升解析效率与系统稳定性
- 借助 Codex 开发 Teable 卡片分配提醒桌面端工具，提升团队成员之间的协作效率

## 项目经历

### 智慧餐饮平台 · 2026.01 – 2026.04

`Java` `Spring Boot` `MyBatis` `FastAPI` `LangGraph` `MySQL` `Redis` `RAG` `ChromaDB`

- 针对点餐缺乏引导、响应慢等痛点，在传统业务链路上构建多智能体服务，支持订单咨询、菜品推荐、点餐引导；通过 HTTP 内部请求串联传统业务与 AI 服务，实现协同调用的一体化架构
- 基于 LangGraph 编排多 Agent：Supervisor 负责任务拆解与节点调度，按场景调用子 Agent，基于 State 管理多 Agent 状态，实现各 Agent 上下文隔离与跨 Agent 按需信息互通
- RAG 检索优化：将文档处理为 Markdown，按二级标题 + 重叠窗口切分文本；多查询重写用户提问 + RRF 重排序融合多路结果，实现去重与相关性排序，召回率从 54.1% 提升到 82.6%
- Redis 存储与缓存：热点数据缓存、用户会话管理与上下文压缩存储；MQ 异步通知保证热点数据最终一致性，布隆过滤器优化缓存穿透，看门狗 + 分布式锁应对高并发场景
- 使用 Docker Compose 一键编排部署，实现开发与生产环境一致、部署完全可复现

### 其他项目

| 项目 | 简介 | 技术栈 |
| --- | --- | --- |
| **[StudySaviorPro](https://github.com/loadingIII/StudySaviorPro)** | 期末复习智能助手：上传资料构建知识库，支持知识问答检索与大模型结构化出题 | `LangChain` `FastAPI` `Vue` |
| **[FeiShu_IM_competition](https://github.com/loadingIII/FeiShu_IM_competition)** | 飞书 AI 产品创新赛 · 基于 IM 的办公协同智能助手 | `Python` `LLM` |
| **[TravelGuideSharingPlatform](https://github.com/loadingIII/TravelGuideSharingPlatform)** | JavaWeb 课程设计 · 旅游攻略分享平台 | `Spring Boot` `Vue` |
| **[MindScribe](https://github.com/loadingIII/MindScribe)** | 个人生图项目，开发中 | `JavaScript` |

---

<p align="center"><i>把想法做成能跑的东西。</i></p>
