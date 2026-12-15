# 农田灌溉计划与用水统计系统

**项目编号** `017`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 017，农田灌溉计划与用水统计系统」。具体材料以回复为准。

## 项目简介

系统面向灌区、合作社或农场，管理地块、作物、水源、渠道、用水申请、灌溉计划、任务执行、水表记录、费用和节水分析。不控制水泵或阀门，用人工抄表和任务打卡保证可实现。

#### 适用角色

- **种植户**　维护承包地块、作物，提交用水申请并查看费用。
- **调度员**　综合水源可用量、渠道和优先级编制计划。
- **放水员**　执行任务，记录开始结束表数、时间、实际水量和异常。
- **灌区管理员**　维护台账、审批计划、计费规则、水权定额和统计。

#### 核心功能

- **基础档案**　管理水源、干支渠、闸口、水表、地块、面积、土壤类型、作物和生育阶段。
- **水权定额**　按年度、地块或种植户分配用水定额，系统计算已用和剩余。
- **用水申请**　种植户选择地块、作物、期望日期、申请水量和紧急程度。
- **计划编制**　调度员根据水源、渠道容量、作物阶段和申请时间安排时段。
- **冲突校验**　同一闸口和渠段不可安排超过容量的重叠任务，超定额需额外审批。
- **任务执行**　放水员记录开始/结束表数、水量、现场照片和受水人确认。
- **异常处置**　渠道堵塞、漏水、设备故障和水量不足可中断任务并改期。
- **费用台账**　按实际用水量和分段单价计算，支持免费定额与超额加价。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统根据作物类型、生育阶段、地块面积、土壤保水等级和人工录入的近期降雨量计算建议用水量，与定额进行对比并提示偏差。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **灌溉计划编制**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **执行任务页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **用量确认单**　单独呈现“作物阶段用水建议”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **申请**　待审核→待排程→已安排/已驳回。任务：待执行→进行中→已完成。
- 已开始任务不可直接删除，中断后必须录入实际水量和原因。
- 已生成费用的任务不可普通修改，调整需审批记录。

- **主流程**　计划编制→用水审核→任务下达→灌溉执行→用量确认→归档。

#### 系统设计

**技术要求**

地块、渠道和水表照片支持上传。数量和费用使用精确数值类型。系统支持日历排程和移动端执行页，不开发复杂智能优化算法。

#### 可演示的业务场景

**统计与验收**

统计水源供水量、作物用水、亩均用水、定额使用率、时段负荷、异常损失和费用。验收覆盖定额扣减、超额审批、时段/容量冲突、任务中断、表数校验、费用核算和部门数据权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/017/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 017」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
