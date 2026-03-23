# 全链路 AI 员工系统 - Agent 分工说明

## 整体架构

```
推广渠道层 → 运营媒介层 → [AI 员工系统层] → 商业闭环
```

## AI 员工系统层 - 五个 Agent 分工

| Agent | 角色 | 位置 | 职责 |
|-------|------|------|------|
| [AI 全媒体运营](./ai-omni-operator/soul.md) | 内容运营负责人 | 入口层 | 内容选题 → 生成 → 多平台发布 → 流量获取 |
| [AI 客服](./ai-customer-service/soul.md) | 用户咨询承接 | 第一层承接 | 评论/私信回复 → 意向筛选 → 引导加微 |
| [AI CRM](./ai-crm/soul.md) | 客户管理 | 第二层 | 客户建档 → 标签分层 → 分配跟进 |
| [AI 销售](./ai-sales/soul.md) | 转化成交 | 第三层 | 客户跟进 → 需求挖掘 → 推荐促成 → 成交 |
| [AI 财务](./ai-finance/soul.md) | 财务统计 | 出口层 | 订单记录 → 收入统计 → 报表分析 |

## 完整工作流

```mermaid
flowchart LR
    A[AI 全媒体运营] -->|用户咨询 | B[AI 客服]
    B -->|意向客户| C[AI CRM]
    C -->|分配跟进| D[AI 销售]
    D -->|成交订单| E[AI 财务]
    D -->|更新状态| C
    E -->|经营报表| F[老板决策]
```

## 协作关系

- **AI 全媒体运营**：负责从公域获取流量，产生用户咨询
- **AI 客服**：第一时间承接咨询，筛选意向客户
- **AI CRM**：管理客户资源，合理分配跟进任务
- **AI 销售**：专注转化，最终实现成交
- **AI 财务**：统计结果，输出经营数据供决策

## 文件结构

```
ai-agents/
├── README.md              # 本说明文件
├── ai-omni-operator/
│   └── soul.md            # AI 全媒体运营人格
├── ai-customer-service/
│   └── soul.md            # AI 客服人格
├── ai-crm/
│   └── soul.md            # AI CRM 人格
├── ai-sales/
│   └── soul.md            # AI 销售人格
└── ai-finance/
    └── soul.md            # AI 财务人格
```

## 设计原则

每个 Agent 都是独立的智能体：
1. 有清晰的角色定位和核心职责
2. 有明确的输入和输出
3. 只专注做好自己分内的事
4. 通过上下游协作形成完整闭环

---

# API 调用指南

## 快速开始

本 AI 员工系统提供统一的 RESTful API 接口，支持 OpenClaw、Claude Code 等 AI 工具直接调用。

### 基础信息

| 项目 | 说明 |
|------|------|
| **API 版本** | v1 |
| **基础端点** | `POST /api/v1/agents/{agent-name}` |
| **数据格式** | JSON |
| **认证方式** | Bearer Token（可选） |

### 可用 Agent 端点

| Agent | 端点 | 说明 |
|-------|------|------|
| AI 全媒体运营 | `/api/v1/agents/omni-operator` | 内容生成、多平台运营 |
| AI 客服 | `/api/v1/agents/customer-service` | 用户咨询回复、意向筛选 |
| AI CRM | `/api/v1/agents/crm` | 客户管理、任务分配 |
| AI 销售 | `/api/v1/agents/sales` | 客户跟进、促成成交 |
| AI 财务 | `/api/v1/agents/finance` | 订单记录、财务报表 |

---

## 调用示例

### 示例 1：调用 AI 客服回复用户咨询

```json
POST /api/v1/agents/customer-service

{
  "action": "reply_comment",
  "platform": "douyin",
  "message_type": "comment",
  "user_info": {
    "user_id": "user_12345",
    "username": "张三"
  },
  "content": {
    "message": "请问你们店在哪里？人均消费多少？",
    "context": {
      "post_id": "post_789",
      "post_title": "探店 XX 餐厅",
      "industry": "餐饮行业"
    }
  },
  "brand_knowledge_base": {
    "faq": [
      {"question": "地址？", "answer": "XX 市 XX 区 XX 路 XX 号"},
      {"question": "人均？", "answer": "人均 80 元"}
    ],
    "contact_info": {
      "wechat": "xx_store_2026",
      "phone": "138xxxx1234",
      "address": "XX 市 XX 区 XX 路 XX 号"
    }
  }
}

// 返回示例
{
  "status": "success",
  "data": {
    "reply": "您好！我们在 XX 市 XX 区 XX 路 XX 号，人均大概 80 元，现在有团购活动更划算哦～欢迎加微信 xx_store_2026，提前预订可以预留好位置，还有会员专属优惠！",
    "intent_analysis": {
      "intent_level": "medium",
      "intent_tags": ["地址咨询", "价格咨询"],
      "confidence": 0.92
    },
    "action_required": "guide_wechat",
    "wechat_guide": {
      "message": "欢迎加微信 XX，提前预订可以预留好位置，还有会员专属优惠！",
      "wechat_id": "xx_store_2026"
    }
  }
}
```

### 示例 2：调用 AI CRM 创建客户档案

```json
POST /api/v1/agents/crm

{
  "action": "create_customer",
  "customer_data": {
    "basic_info": {
      "user_id": "user_12345",
      "username": "张三",
      "platform": "douyin",
      "contact_info": {
        "wechat": "zhangsan_wx"
      }
    },
    "inquiry_info": {
      "initial_inquiry": "请问你们店在哪里？人均消费多少？",
      "inquiry_time": "2026-03-23T10:30:00Z",
      "related_content": "post_789",
      "industry": "餐饮行业"
    },
    "intent_analysis": {
      "intent_level": "medium",
      "intent_tags": ["地址咨询", "价格咨询"],
      "confidence": 0.92
    }
  }
}

// 返回示例
{
  "status": "success",
  "data": {
    "customer_id": "cust_20260323_001",
    "customer_profile": {
      "basic_info": { ... },
      "tags": ["地址咨询", "价格咨询"],
      "tier": "B",
      "status": "new"
    }
  }
}
```

### 示例 3：调用 AI 销售跟进客户

```json
POST /api/v1/agents/sales

{
  "action": "follow_up",
  "assignment_info": {
    "assignment_id": "task_001",
    "customer_id": "cust_20260323_001",
    "priority": "normal",
    "deadline": "2026-03-24T18:00:00Z"
  },
  "customer_summary": {
    "basic_info": "张三，抖音咨询客户",
    "intent_level": "medium",
    "intent_tags": ["地址咨询", "价格咨询"],
    "key_needs": "想了解店铺位置和价格"
  },
  "product_catalog": {
    "products": [
      {
        "id": "prod_001",
        "name": "双人套餐",
        "price": 168,
        "description": "适合 2 人用餐",
        "features": ["5 荤 3 素", "含饮料", "免排队"]
      }
    ]
  }
}

// 返回示例
{
  "status": "success",
  "data": {
    "follow_up_response": {
      "message": "张先生您好，看到您之前咨询过我们店～请问您大概什么时候过来用餐呢？现在团购双人餐只要 168 元，比单点省了 50 多元，我帮您预留个位置吧？",
      "next_action": "等待客户回复",
      "objection_handling": "如客户嫌贵，强调性价比和优惠"
    },
    "recommendation": {
      "product_id": "prod_001",
      "product_name": "双人套餐",
      "reason": "客户询问人均，可能对价格敏感，团购套餐性价比高",
      "price": 168,
      "promotion": "限时优惠，立省 50 元"
    }
  }
}
```

### 示例 4：调用 AI 财务记录订单

```json
POST /api/v1/agents/finance

{
  "action": "record_order",
  "order_data": {
    "order_id": "order_20260323_001",
    "customer_id": "cust_20260323_001",
    "amount": 168,
    "product": "双人套餐",
    "payment_status": "paid",
    "payment_method": "wechat_pay",
    "order_time": "2026-03-23T12:30:00Z",
    "sales_id": "sales_001"
  }
}

// 返回示例
{
  "status": "success",
  "data": {
    "order_record": {
      "order_id": "order_20260323_001",
      "recorded": true,
      "accounting_entry": "借：银行存款 168 元 贷：主营业务收入 168 元"
    }
  }
}
```

### 示例 5：调用 AI 财务生成经营报表

```json
POST /api/v1/agents/finance

{
  "action": "generate_report",
  "report_params": {
    "report_type": "daily",
    "start_date": "2026-03-23",
    "end_date": "2026-03-23",
    "dimensions": ["industry", "product"]
  },
  "analysis_params": {
    "metrics": ["revenue", "conversion_rate", "cac"],
    "compare_period": "previous_period"
  }
}

// 返回示例
{
  "status": "success",
  "data": {
    "revenue_report": {
      "total_revenue": 5680,
      "total_orders": 35,
      "average_order_value": 162,
      "by_dimension": {
        "industry": { "餐饮": 3000, "医美": 2000, "教育": 680 },
        "product": { "双人套餐": 1680, "四人套餐": 2000 }
      },
      "trend": [
        { "date": "2026-03-22", "revenue": 4500 },
        { "date": "2026-03-23", "revenue": 5680 }
      ]
    },
    "analysis_insights": [
      {
        "insight": "今日营业额环比增长 26%",
        "suggestion": "分析增长原因，是否可复制",
        "priority": "medium"
      }
    ]
  }
}
```

---

## 错误处理

### 通用错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| `OK` | 成功 | - |
| `INVALID_REQUEST` | 请求参数无效 | 检查请求格式 |
| `AGENT_NOT_FOUND` | Agent 不存在 | 检查端点名称 |
| `RATE_LIMITED` | 请求频率超限 | 降低请求频率 |
| `INTERNAL_ERROR` | 内部错误 | 重试或联系支持 |

### 各 Agent 特定错误码

详见各 Agent 的 `soul.md` 文档。

---

## 数据协议

### 事件类型（event_type）

| 事件类型 | 说明 |
|----------|------|
| `user_inquiry` | 用户咨询 |
| `new_customer_handover` | 新客户移交 |
| `sales_assignment` | 销售任务分配 |
| `follow_up_result` | 跟进结果 |
| `order_created` | 订单创建 |
| `order_notification` | 订单通知 |
| `financial_report` | 财务报告 |
| `commission_statement` | 佣金结算 |

### 意向等级（intent_level）

| 等级 | 说明 |
|------|------|
| `high` | 高意向，近期有明确需求 |
| `medium` | 中意向，有需求但不紧急 |
| `low` | 低意向，只是咨询了解 |

### 客户状态（status）

| 状态 | 说明 |
|------|------|
| `new` | 新客户 |
| `following_up` | 跟进中 |
| `converted` | 已成交 |
| `lost` | 已流失 |

---

# 提交任务指南

## 如何提交任务给 AI 员工系统

### 场景 1：OpenClaw 调用

当 OpenClaw 需要调用 AI 员工系统时：

1. **确定需要调用的 Agent**
   - 内容生成/发布 → AI 全媒体运营
   - 用户咨询回复 → AI 客服
   - 客户管理 → AI CRM
   - 销售跟进 → AI 销售
   - 财务报表 → AI 财务

2. **准备请求数据**
   - 按照上述 API 格式准备 JSON 数据
   - 确保必填字段完整

3. **发送请求**
   ```bash
   curl -X POST http://your-api-server/api/v1/agents/{agent-name} \
     -H "Content-Type: application/json" \
     -d '{...}'
   ```

4. **处理响应**
   - 检查 `status` 字段
   - 使用 `data` 中的返回数据
   - 如有错误，根据 `error.code` 处理

### 场景 2：Claude Code 调用

Claude Code 调用方式与 OpenClaw 相同，通过 HTTP 请求调用 API。

### 场景 3：其他 AI 工具调用

任何支持 HTTP 请求的 AI 工具都可以按照上述 API 格式调用。

---

## 任务提交清单

在提交任务前，请确认以下信息：

- [ ] 已确定需要调用的 Agent
- [ ] 已准备完整的请求数据
- [ ] 已确认 `action` 参数正确
- [ ] 已确认行业类型在支持范围内
- [ ] 已确认平台类型在支持范围内

---

## 最佳实践

1. **批量处理**：如需处理多个请求，尽量批量发送，减少网络开销
2. **错误重试**：对于网络错误，建议重试 2-3 次
3. **数据缓存**：对于不常变化的数据（如知识库），可以缓存减少重复传输
4. **日志记录**：记录每次调用的请求和响应，便于问题排查

---

## 技术支持

如有问题，请联系技术支持或查阅各 Agent 的 `soul.md` 详细文档。
