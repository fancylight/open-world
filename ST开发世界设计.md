# Universal Living World（通用活世界）设计文档

## 项目背景

当前绝大多数 SillyTavern RPG、开发世界、AI互动世界都存在一个根本问题：

> 玩家视角推进 ≠ 世界推进

典型流程：

```text
玩家输入
↓
模型分析
↓
NPC回复
```

结果：

* 世界时间几乎不流动
* NPC只在玩家视野内存在
* 世界事件不会自行发展
* 所有角色围绕玩家旋转
* 长时间运行后变成聊天机器人而不是世界模拟器

例如：

```text
你：
吃饭了吗？

苏琴：
还没有。
```

现实中过去了数小时。

世界中只过去了几分钟。

因此：

* 公司不会裁员
* 丈夫不会回家
* 新租客不会搬入
* 邻居不会发生矛盾

整个世界被冻结。

---

## 项目目标

构建一个：

**Universal Living World（通用活世界）**

让世界在玩家看不见的时候仍然运行。

核心理念：

```text
玩家影响世界

而不是

世界围绕玩家运行
```

---

# 总体架构

```text
世界书（Lorebook）
↓
角色卡（Character）
↓
长期记忆层（DataTable）
↓
世界状态层（Variables）
↓
世界引擎（JS-Slash-Runner）
↓
LLM表现层
```

---

# 各层职责

## 1. 世界书（Lorebook）

负责：

* 国家
* 城市
* 地区
* 公司
* 学校
* 组织
* 法律
* 社会规则
* 文化规则
* 世界观设定

特点：

静态。

长期稳定。

不负责状态变化。

---

## 2. 角色卡（Character）

负责：

* 叙事风格
* 回复风格
* RP规则
* 输出格式

不负责：

* 世界推进
* 时间推进
* 事件推进

---

## 3. DataTable（长期记忆层）

负责：

### 人物档案

记录：

* 重要角色
* 基础资料
* 长期人格
* 社会关系

---

### 关系状态

记录：

* 好感度
* 婚姻满意度
* 风险偏好
* 主动程度
* 边界感

---

### 重大事件

记录：

* 长期事件
* 关键剧情
* 历史变化

---

特点：

用于记忆。

不用于运行世界。

---

# 世界状态层

推荐使用：

JS-Slash-Runner变量系统。

## worldState

```javascript
worldState = {
  currentDate: "",
  currentTime: "",
  weather: "",
  activeRegion: "",
  season: ""
}
```

负责：

世界当前状态。

---

# 事件系统

## Event Queue

核心系统。

```javascript
eventQueue = [
 {
   id: 1,
   name: "",
   type: "",
   location: "",
   participants: [],
   progress: 0,
   status: "",
   triggerCondition: ""
 }
]
```

---

## 示例

丈夫出差

```javascript
{
  id: 1,
  name: "丈夫出差",
  type: "relationship",
  location: "外地",
  participants: ["丈夫","苏琴"],
  progress: 40,
  status: "ongoing"
}
```

---

公司裁员

```javascript
{
  id: 2,
  name: "公司裁员",
  type: "social",
  progress: 20,
  status: "planning"
}
```

---

# NPC离线行为系统

## npcActivity

```javascript
npcActivity = {
  苏琴:{
    location:"公司",
    action:"加班",
    endTime:"20:00"
  }
}
```

---

用途：

模拟：

玩家看不见时的NPC行为。

例如：

* 工作
* 购物
* 睡觉
* 出差
* 约会
* 回家

---

# 时间系统

## 基础规则

每轮默认推进：

```text
15分钟
30分钟
1小时
```

根据场景决定。

---

## 特殊情况

连续对话：

```text
3分钟
5分钟
```

即可。

---

# 世界推进器

每轮执行：

```text
推进时间
↓
检查事件队列
↓
推进事件进度
↓
更新NPC状态
↓
生成平行事件
↓
写回变量
↓
发送给模型
```

---

# 平行事件系统

## 目标

让世界脱离玩家后继续运行。

---

## 每轮生成

```text
0~3个平行事件
```

例如：

* 公司开始裁员
* 丈夫改签航班
* 邻居发生争吵
* 新租客搬入
* 小区停电
* 商场活动开始

---

## 注意

并非所有事件都告诉玩家。

部分事件：

仅进入事件队列。

等待后续触发。

---

# 触发系统

事件可以拥有：

```javascript
triggerCondition
```

例如：

```javascript
{
  triggerCondition:[
    "时间达到2025-07-15",
    "玩家进入翠苑小区",
    "苏琴主动提起丈夫"
  ]
}
```

满足后：

进入正文。

---

# LLM职责

LLM不负责：

* 世界运行
* 时间推进
* 状态计算
* 事件结算

---

LLM负责：

表现层。

例如：

输入：

```javascript
{
  npc:"苏琴",
  fatigue:80,
  location:"公司",
  time:"19:30"
}
```

输出：

```text
苏琴揉了揉太阳穴。

她刚结束加班。

眼神里透着明显的疲惫。
```

---

# JS-Slash-Runner职责

利用：

* Variables
* Scripts
* Event Hooks
* ST事件监听

实现：

```text
世界状态管理
事件队列管理
时间推进
NPC离线行为
平行事件生成
```

---

# MVP（第一阶段）

目标：

验证世界不会冻结。

实现：

## worldState

```javascript
{
 currentTime,
 currentDate
}
```

---

## eventQueue

```javascript
[]
```

---

## npcActivity

```javascript
{}
```

---

## 每轮执行

```text
时间+30分钟
↓
随机推进1个事件
↓
随机更新1个NPC行为
↓
记录结果
```

---

# 第二阶段

增加：

* 多城市
* 多区域
* 社会事件
* 公司事件
* 家庭事件
* 经济事件

---

# 第三阶段

增加：

NPC自主决策系统

例如：

```text
风险偏好
+
边界感
+
好感度
+
当前情绪
```

共同决定：

NPC下一步行为。

---

# 最终目标

实现：

```text
世界书
+
长期记忆
+
事件队列
+
NPC行为
+
时间系统
+
世界推进器
```

共同构成：

一个持续运行的活世界。

而：

LLM仅负责将世界状态转换为自然语言表现。

不再承担世界引擎职责。
