<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="TheGentry5 — engineering notes">
</picture>

<p align="center">
  <a href="https://github.com/TheGentry5?tab=repositories">仓库</a> &nbsp;·&nbsp;
  <a href="mailto:2846667599@qq.com">邮箱</a>
</p>

<br>

<table>
<tr>
<td width="58%" valign="top">

### ▍关于

信息管理与信息系统专业，本科在读。

写代码的重心在三件事：**把服务部署稳**、**把大模型接进真实业务**、**把功能测明白**。做完一个项目会顺手留下环境搭建、部署步骤和接口说明，让下一个人（通常是几个月后的我）能直接跑起来。

- 🔧 现在主要在推进 **Ragent**（企业级 RAG / Agent 平台）的后端与部署
- 🧪 最近在整理接口联调用例和回归清单，补测试这一块的短板
- 📝 这个主页用来记录项目和三块方向的实践，不做履历堆砌

</td>
<td width="42%" valign="top">

### ▍技术栈

**后端**
`Java` `Spring Boot` `MyBatis-Plus` `Sa-Token`

**数据**
`MySQL` `Redis` `Redisson` `Milvus`

**前端**
`Vue 3` `Vite` `React` `Ant Design`

**运维**
`Linux` `Docker` `Nginx` `Git`

**测试**
`JUnit` `Mockito` `Postman`

</td>
</tr>
</table>

---

### ▍项目

<table>
<tr>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/RAG">Ragent</a>** · 企业级 RAG / Agent 平台

Java 17 + Spring Boot 3.5 的四模块后端（framework / infra-ai / mcp-server / bootstrap）配 React 管理端。做的是知识库从上传到召回这一整条链路：Tika 解析文档、Milvus 存向量、Redis 缓存会话、S3 落原始文件。

`Spring Boot` `Milvus` `MyBatis-Plus` `Sa-Token`

</td>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/Frozen-seafood-traceability-system">冷冻海产品溯源系统</a>** · 食品安全溯源

覆盖养殖 → 加工 → 批发 → 零售四环节的批号流转，链尾自动生成溯源码供消费者扫码查询。含冷链温度曲线与阈值告警、质量事件处置流程、管理端统计大屏。

`Spring Boot` `Vue 3` `MySQL` `ECharts`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/SkyDelivery">苍穹外卖</a>** · 餐饮管理后台

多模块 Spring Boot 后端配管理端，覆盖菜品、订单流转、购物车、员工权限与营业数据统计；WebSocket 推送实时来单，接入微信支付。

`Spring Boot` `WebSocket` `微信支付` `ECharts`

</td>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/factory-system">印刷厂 AI 排产系统</a>** · 制造业场景

React 19 + Vite + Ant Design 前端配 Express 服务，接入 DeepSeek 做排产建议与设备故障问答，附带应收应付财务模块和分组权限。

`React` `Express` `Ant Design` `DeepSeek API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/DianpingProject">点评平台</a>** · 本地生活服务

Spring Boot + MyBatis 实现的商户、探店笔记、优惠券下单与关注关系，统一异常返回体加登录拦截器，接口按模块拆分。

`Spring Boot` `MyBatis` `MySQL`

</td>
<td width="50%" valign="top">

**<a href="https://github.com/TheGentry5/AI-manufacturing">AI 赋能制造业</a>** · 立项与方案

项目计划书与系统原型，记录需求梳理、排产算法取舍和落地路径，是上面前端系统的立项底稿。

`需求分析` `方案设计`

</td>
</tr>
</table>

---

### ▍在记录什么

| 方向 | 关注的具体问题 |
| --- | --- |
| **运维** | 单体服务从本地到服务器的完整部署链路、Nginx 反代与 HTTPS、容器化与日志排查 |
| **大模型应用** | RAG 的召回质量怎么评估、文档切分与向量库选型、Agent 工具调用的失败兜底 |
| **测试** | 接口用例怎么按业务链写、Mock 的边界在哪、回归清单如何避免漏项 |

> 原则：只写自己真跑过的东西。没验证过的结论不写进来。

---

<p align="center">
  <sub>持续更新 · 有问题欢迎开 issue 或邮件</sub>
</p>
