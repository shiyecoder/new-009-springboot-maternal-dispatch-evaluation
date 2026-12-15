# 基于SpringBoot+Vue的母婴护理月嫂派单与评价系统

**项目编号** `NEW-009`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-009，基于SpringBoot+Vue的母婴护理月嫂派单与评价系统」。具体材料以回复为准。

## 项目简介

建立月嫂档案与档期管理，客户线上下单并匹配月嫂，上户后每日填写护理日志，服务结束由客户评价，机构按月嫂星级与订单量结算，全过程可追溯。

月嫂中介靠微信群和电话撮合，档期靠 Excel 记，常出现撞单。上户后服务是否到位、宝宝和产妇情况如何，机构无法掌握，出问题只能事后扯皮。

#### 适用角色

- **客户**　浏览月嫂、下单、查看护理日志、评价与投诉。
- **月嫂**　维护档期与资料、接单、每日填写护理日志。
- **派单顾问**　匹配月嫂、签约、处理换人与投诉。
- **机构管理员**　月嫂审核、价格体系、结算与统计。

#### 核心功能

**月嫂管理**

- **资料审核**　身份证、健康证、职业证书逐项核验。
- **档期维护**　按月设置可服务区间，锁定后不可再被下单。
- **星级排序**　按评分、接单量、投诉率综合排序。
- **技能标签**　双胞胎、早产儿、剖腹产护理等。

**客户下单**

- **月嫂浏览**　按预产期筛选有档期的月嫂，展示经验与评价。
- **下单支付**　选择服务天数，支付定金锁定档期。
- **签约**　生成电子服务协议，双方确认。
- **换人申请**　服务中不满意可申请换人，顾问协调。

**上户服务**

- **每日日志**　产妇恢复、宝宝喂养、月子餐、异常情况。
- **异常上报**　宝宝黄疸、产妇发热等即时通知顾问。
- **打卡定位**　上户与离户打卡，记录实际服务时间。

**结算与统计**

- **月嫂结算**　按订单金额比例结算，扣除投诉扣款。
- **订单统计**　按月统计成交量、客单价、退单率。
- **评价分析**　低分订单归因，形成改进清单。

#### 业务流程与规则

**核心业务流程**

月嫂提交资料与证书，机构审核后上架并维护档期。客户按预产期与服务天数下单，顾问推荐匹配月嫂。双方确认后签约，锁定月嫂档期。上户期间月嫂每日填写产妇恢复、宝宝喂养与异常情况。服务结束客户评价，机构按评价与订单结算。出现投诉或换人需求，顾问介入并记录处理结果。

**关键业务规则**

月嫂档期锁定后，其他订单不可再选该区间。订单支付定金后才锁定档期，未支付 24 小时自动释放。护理日志需在当日 24 点前提交，逾期标记缺失。评分低于 3 分的订单自动生成回访任务。投诉未关闭前，月嫂不可接新单。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **月嫂档案**　相关记录包括关联账号、姓名、年龄、籍贯、从业年限、证书类型、擅长服务。
- **月嫂档期**　相关记录包括月嫂、可服务起始、可服务结束、空闲、已锁定、服务中、占用订单。
- **服务订单**　相关记录包括订单号、客户、月嫂、预产期、上户日期、服务天数、订单金额。
- **护理日志**　相关记录包括订单、日期、产妇恢复情况、宝宝喂养与排便、宝宝体重 kg、月子餐记录、异常情况。
- **服务评价**　相关记录包括订单、月嫂、专业度评分、服务态度评分、评价内容。
- **投诉工单**　相关记录包括订单、投诉人、服务态度、专业能力、时间违约、其他、投诉内容、处理人、处理结果、待处理、处理中、已关闭。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-009/10.jpg)

### 功能要点

- 月嫂管理

- 客户下单

- 上户服务

- 结算与统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-009」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
