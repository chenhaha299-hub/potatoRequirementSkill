# 拆解示例

4 个完整示例，覆盖常见场景。格式即本技能的推荐输出格式（人话层 + 结构化层）。

---

## 示例 1：宠物咖啡店小程序

**用户原话**："我想做个宠物咖啡店的小程序，顾客能预约座位。"

**澄清后的需求**：给顾客用的小程序，预约带宠物到店；店员在网页后台看预约列表。不做支付，不做会员系统（MVP）。

**人话层**：
```
✅ 我理解你想做的是：宠物咖啡店预约小程序，顾客选时间订座，店员后台看订单
📋 建议分 4 步：
  第 1 步（先做）：顾客预约页面（选日期时段、填姓名电话、宠物数量）[约 3-5 天]
  第 2 步：店员管理后台（看预约、取消、备注）[约 3-5 天，可与第 3 步并行]
  第 3 步：微信登录 + 预约确认通知 [约 2-3 天]
  第 4 步（最后）：提审发布 + 店内扫码海报 [约 1-2 天]
🔀 第 2、3 步可以同时做
❓ 需要你确认：预约需要收费押金吗？店里有几个座位要显示剩余数量吗？
```

**结构化层**：
```yaml
project:
  name: 宠物咖啡店预约
  type: 新项目
  platform: 微信小程序 + 网页后台
  target_user: 到店顾客 + 店员
  core_problem: 电话预约易漏单、无记录
  assumptions: [暂不做支付, 暂不做会员系统]
decomposition:
  total_tasks: 6
  phases:
    - phase: 1
      sub_tasks:
        - id: customer-booking
          title: 顾客预约页
          type: concrete
          output: 选日期时段、填信息、提交成功页
          suggested_expert: 开发专家
          estimated_effort: medium
        - id: staff-dashboard
          title: 店员管理后台
          type: concrete
          depends_on: [customer-booking]  # 需要同一套数据结构
          parallelizable_with: [wechat-login]
          output: 预约列表、取消、备注
          suggested_expert: 开发专家
          estimated_effort: medium
        - id: wechat-login
          title: 微信登录
          type: concrete
          output: 微信授权登录
          suggested_expert: 登录认证专家
          estimated_effort: small
        - id: notify
          title: 预约确认通知
          type: pending
          depends_on: [wechat-login]  # 通知需要先有用户身份
          activation: 登录完成后
          output: 预约成功订阅消息
          suggested_expert: 开发专家
          estimated_effort: small
        - id: review-publish
          title: 提审发布
          type: concrete
          depends_on: [customer-booking, staff-dashboard, notify]
          output: 小程序上线
          suggested_expert: 打包发布专家
          estimated_effort: small
        - id: qr-poster
          title: 店内扫码物料
          type: concrete
          parallelizable_with: [review-publish]
          output: 小程序码海报
          estimated_effort: small
```

---

## 示例 2：个人记账网页工具

**用户原话**："想要个记账的，手机上能记，我老婆也能看。"

**澄清**：网页版（手机浏览器访问即可，不用装 App）；两人共享账本；只记日常开销，月末看分类报表。

**人话层**：
```
✅ 你想要的：一个手机浏览器能用的记账网页，你和你老婆共用一本账
📋 分 3 步：
  第 1 步（先做）：记一笔 + 分类 + 账本列表 [约 2-3 天]
  第 2 步：双人共享（邀请链接）+ 月度分类报表 [约 2-3 天]
  第 3 步（最后）：部署上线（域名 + 服务器）[约 1 天]
❓ 问一句：数据只有你们俩看，够安全就行对吧？
```

---

## 示例 3：小红书内容账号规划

**用户原话**："我想做个小红书号，分享 AI 工具，不知道能不能做起来。"

**澄清**：单人运营；目标引流到私域卖 AI 技能包；先跑 1 个月验证。

**人话层**：
```
✅ 你想做：AI 工具分享号，靠内容引流，以后卖自己的技能包
📋 分 3 步：
  第 1 步（先做）：定位 + 选题库（30 个选题）+ 3 篇试发文 [约 1 周]
  第 2 步：日更/周更内容生产流程（含 AI 辅助写稿）[持续]
  第 3 步：数据复盘（哪篇爆了）+ 私域承接（评论区引流话术）[第 2 周开始]
⚠️ 提醒：先验证有没有人看，再投入做产品，别先花钱做网站
```

---

## 示例 4：企业审批系统

**用户原话**："公司要个请假审批的系统，不想用纸质单了。"

**澄清**：内部 20 人使用；员工提交 → 主管审批 → 人事归档；需要权限区分；数据放公司自己的服务器。

**人话层**：
```
✅ 你要做：内部请假审批系统（员工提交、主管批、人事归档）
📋 分 4 步：
  第 1 步（先做）：员工提交 + 主管审批（最简单闭环）[约 3-4 天]
  第 2 步：权限体系（人事/主管/员工三种角色）[约 2 天]
  第 3 步：归档 + 导出报表 [约 2 天，可与第 2 步并行]
  第 4 步：部署到公司服务器（内网）[约 1 天]
⚠️ 注意：公司内网部署要提前问 IT 的服务器情况
```
