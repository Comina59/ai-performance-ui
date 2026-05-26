# AI绩效考核模块 — 前端接口文档

> 模块① 目标更SMART（F1.1 AI起草 / F1.2 AI润色 / F1.3 SMART体检）
>
> 基础路径：`/performance`
>
> 通用响应格式（AjaxResult）：
> ```json
> { "code": 200, "msg": "操作成功", "data": { ... } }
> ```
>
> 分页响应格式（TableDataInfo）：
> ```json
> { "total": 100, "rows": [ ... ], "code": 200, "msg": "查询成功" }
> ```
>
> 分页请求参数（Query）：`pageNum`（页码，从1开始）、`pageSize`（每页条数）

---

## 一、目标管理 CRUD

### 1.1 分页查询目标列表

- **URL**：`GET /performance/goal/list`
- **权限**：暂无

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | int | 否 | 页码，默认1 |
| pageSize | int | 否 | 每页条数，默认10 |
| employeeId | String | 否 | 员工ID |
| cycleCode | String | 否 | 绩效周期编码（如2026Q1） |
| status | Integer | 否 | 状态：0-草稿 1-已提交 2-已审核 3-已驳回 |
| goalType | Integer | 否 | 目标类型：1-个人目标 2-团队目标 |
| difficulty | Integer | 否 | 目标强度：1-保守 2-平衡 3-挑战 |

**响应 data.rows[] 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 目标ID |
| employeeId | String | 员工ID |
| employeeName | String | 员工姓名 |
| deptId | String | 部门ID |
| deptName | String | 部门名称 |
| leaderId | String | 直属主管ID |
| cycleCode | String | 绩效周期编码 |
| cycleName | String | 周期名称 |
| postName | String | 岗位名称 |
| levelName | String | 职级 |
| goalTitle | String | 目标标题 |
| goalContent | String | 目标完整内容 |
| goalType | Integer | 目标类型 1-个人 2-团队 |
| difficulty | Integer | 目标强度 1-保守 2-平衡 3-挑战 |
| status | Integer | 状态 0-草稿 1-已提交 2-已审核 3-已驳回 |
| rejectReason | String | 驳回原因 |
| createSource | Integer | 创建来源 1-手动 2-AI起草 3-AI润色 4-AI重写 |
| relatedGoalId | Long | 关联历史目标ID |
| createTime | String | 创建时间 |
| updateTime | String | 更新时间 |

---

### 1.2 获取目标详情

- **URL**：`GET /performance/goal/{id}`
- **权限**：暂无

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 目标ID |

**响应 data 字段**：同 1.1 单条目标对象

---

### 1.3 新增目标

- **URL**：`POST /performance/goal`
- **Content-Type**：`application/json`

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| employeeId | String | 是 | 员工ID |
| employeeName | String | 是 | 员工姓名 |
| deptId | String | 是 | 部门ID |
| deptName | String | 是 | 部门名称 |
| leaderId | String | 是 | 直属主管ID |
| cycleCode | String | 是 | 绩效周期编码 |
| cycleName | String | 否 | 周期名称 |
| postName | String | 否 | 岗位名称 |
| levelName | String | 否 | 职级 |
| goalTitle | String | 否 | 目标标题 |
| goalContent | String | 否 | 目标完整内容 |
| goalType | Integer | 是 | 目标类型 1-个人 2-团队，默认1 |
| difficulty | Integer | 否 | 目标强度 1-保守 2-平衡 3-挑战，默认2 |
| status | Integer | 否 | 状态，默认0（草稿） |
| createSource | Integer | 是 | 创建来源 1-手动 2-AI起草 3-AI润色 4-AI重写 |
| relatedGoalId | Long | 否 | 关联历史目标ID |
| remark | String | 否 | 备注 |

**响应**：

```json
{ "code": 200, "msg": "操作成功" }
```

---

### 1.4 修改目标

- **URL**：`PUT /performance/goal`
- **Content-Type**：`application/json`

**Body 参数**：同 1.3，必须包含 `id` 字段

---

### 1.5 删除目标

- **URL**：`DELETE /performance/goal/{ids}`
- **说明**：软删除，将 is_deleted 置为 1

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ids | Long[] | 是 | 目标ID数组，多个用逗号分隔 |

---

### 1.6 提交目标

- **URL**：`PUT /performance/goal/submit/{id}`
- **说明**：将目标状态从 草稿(0) → 已提交(1)

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 目标ID |

---

### 1.7 审核通过

- **URL**：`PUT /performance/goal/approve/{id}`
- **说明**：将目标状态从 已提交(1) → 已审核(2)

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 目标ID |

---

### 1.8 审核退回

- **URL**：`PUT /performance/goal/reject/{id}`
- **说明**：将目标状态从 已提交(1) → 已驳回(3)

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 目标ID |

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| rejectReason | String | 是 | 驳回原因 |

---

## 二、F1.1 AI起草目标

### 2.1 AI起草目标

- **URL**：`POST /performance/goal/draft`
- **Content-Type**：`application/json`
- **说明**：根据用户意图，AI生成3套目标方案（保守/平衡/挑战）

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| position | String | 是 | 岗位名称 |
| level | String | 否 | 职级 |
| period | String | 是 | 绩效周期（如2026Q1） |
| parentOkr | String | 否 | 上级OKR |
| intent | String | 是 | 用户意图描述，5-500字 |
| aggressiveness | String | 否 | 倾向策略：conservative/balanced/challenging，默认balanced |
| referenceHistory | Boolean | 否 | 是否参考历史目标，默认true |

**请求示例**：

```json
{
  "position": "客服主管",
  "level": "P6",
  "period": "2026Q1",
  "parentOkr": "提升客户满意度至90%",
  "intent": "把客服质检合格率提到95%",
  "aggressiveness": "balanced",
  "referenceHistory": true
}
```

**响应 data 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| recordId | Long | AI生成记录ID |
| tokenCost | Integer | Token消耗量 |
| schemes | Array | 3套方案列表 |

**schemes[] 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| schemeIndex | Integer | 方案序号 0/1/2 |
| strategy | String | 策略：conservative/balanced/challenging |
| goalMain | String | 目标主体内容 |
| smartS | String | S-具体性描述 |
| smartM | String | M-可衡量性描述 |
| smartA | String | A-可达成性描述 |
| smartR | String | R-相关性描述 |
| smartT | String | T-时限性描述 |
| smartScore | Integer | SMART预评分(0-100) |

**响应示例**：

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "recordId": 1001,
    "tokenCost": 1200,
    "schemes": [
      {
        "schemeIndex": 0,
        "strategy": "conservative",
        "goalMain": "在2026Q1期间，稳步推进把客服质检合格率提到95%，确保基础指标达标，目标完成率不低于90%",
        "smartS": "具体明确的目标描述",
        "smartM": "可量化的指标衡量",
        "smartA": "可实现的行动方案",
        "smartR": "与业务相关的价值",
        "smartT": "有明确的时间节点",
        "smartScore": 82
      },
      {
        "schemeIndex": 1,
        "strategy": "balanced",
        "goalMain": "在2026Q1期间，系统提升把客服质检合格率提到95%，核心指标提升15%，关键节点按月复盘",
        "smartScore": 78
      },
      {
        "schemeIndex": 2,
        "strategy": "challenging",
        "goalMain": "在2026Q1期间，突破性实现把客服质检合格率提到95%，核心指标提升30%，建立行业标杆实践",
        "smartScore": 85
      }
    ]
  }
}
```

---

### 2.2 采纳方案

- **URL**：`POST /performance/goal/draft/adopt`
- **说明**：采纳指定方案，自动创建一条草稿目标

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| generateId | Long | 是 | AI生成记录ID |
| schemeIndex | Integer | 是 | 方案序号（0/1/2） |

**响应**：

```json
{ "code": 200, "msg": "操作成功" }
```

---

### 2.3 合并方案并采纳

- **URL**：`POST /performance/goal/draft/merge`
- **说明**：将多套方案内容合并后采纳，自动创建一条草稿目标

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| generateId | Long | 是 | AI生成记录ID |
| mergedContent | String | 是 | 合并后的目标内容 |

**响应**：

```json
{ "code": 200, "msg": "操作成功" }
```

---

## 三、F1.2 AI润色目标

### 3.1 AI润色目标

- **URL**：`POST /performance/goal/polish`
- **Content-Type**：`application/json`
- **说明**：对已有目标内容进行AI润色，返回润色结果及差异对比

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| goalId | Long | 是 | 目标ID |
| style | String | 否 | 润色风格：concise(精炼)/formal(正式)/dataDriven(数据导向)，默认concise |
| intensity | String | 否 | 润色强度：light/medium/heavy，预留字段 |

**请求示例**：

```json
{
  "goalId": 1,
  "style": "formal",
  "intensity": "medium"
}
```

**响应 data 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| polishId | Long | 润色记录ID（用于撤销） |
| original | String | 原始内容 |
| polished | String | 润色后内容 |
| improvements | String[] | 改进点列表 |
| diffHtml | String | 差异对比HTML（`<del>`原文`</del><ins>`润色`</ins>`） |

**响应示例**：

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "polishId": 2001,
    "original": "做好客服工作",
    "polished": "正式版：做好客服工作",
    "improvements": [
      "优化了表述方式，使其更加正式",
      "调整了语句结构，提升可读性",
      "补充了关键信息描述"
    ],
    "diffHtml": "<del>做好客服工作</del><ins>正式版：做好客服工作</ins>"
  }
}
```

---

### 3.2 撤销润色

- **URL**：`POST /performance/goal/polish/undo/{id}`
- **说明**：撤销润色，将目标内容恢复为润色前的原文

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 润色记录ID（即 polishId） |

**响应**：

```json
{ "code": 200, "msg": "操作成功" }
```

---

## 四、F1.3 AI检查目标（SMART体检）

### 4.1 单条SMART体检

- **URL**：`POST /performance/goal/smart-check`
- **Content-Type**：`application/json`
- **说明**：对单条目标进行SMART五维度体检，返回评分、等级和优化建议

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| goalId | Long | 是 | 目标ID |

**请求示例**：

```json
{ "goalId": 1 }
```

**响应 data 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| checkId | Long | 体检记录ID |
| totalScore | Integer | SMART总分(0-100) |
| grade | String | 等级：S(≥90) / A(≥80) / B(≥70) / C(≥60) / D(<60) |
| isQualified | Boolean | 是否合格（≥80分） |
| dimensions | Object | 五维度详情，key为 S/M/A/R/T |

**dimensions[key] 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| score | Integer | 该维度得分(0-5) |
| maxScore | Integer | 满分(5) |
| issue | String | 问题描述 |
| suggestion | String | 优化建议 |
| rewriteExample | String | 改写示例 |

**响应示例**：

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "checkId": 3001,
    "totalScore": 80,
    "grade": "A",
    "isQualified": true,
    "dimensions": {
      "S": {
        "score": 4,
        "maxScore": 5,
        "issue": "Specific维度良好",
        "suggestion": "可进一步细化Specific描述",
        "rewriteExample": "当前描述已较完善"
      },
      "M": {
        "score": 5,
        "maxScore": 5,
        "issue": "Measurable维度良好",
        "suggestion": "可进一步细化Measurable描述",
        "rewriteExample": "当前描述已较完善"
      },
      "A": {
        "score": 3,
        "maxScore": 5,
        "issue": "Achievable维度不足",
        "suggestion": "建议增强目标的Achievable特性",
        "rewriteExample": "优化后的目标描述示例"
      },
      "R": {
        "score": 4,
        "maxScore": 5,
        "issue": "Relevant维度良好",
        "suggestion": "可进一步细化Relevant描述",
        "rewriteExample": "当前描述已较完善"
      },
      "T": {
        "score": 4,
        "maxScore": 5,
        "issue": "Time-bound维度良好",
        "suggestion": "可进一步细化Time-bound描述",
        "rewriteExample": "当前描述已较完善"
      }
    }
  }
}
```

---

### 4.2 批量SMART体检

- **URL**：`POST /performance/goal/smart-check/batch`
- **Content-Type**：`application/json`
- **说明**：对多条目标批量进行SMART体检，返回批次ID，可通过批次ID查询进度和结果

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| goalIds | Long[] | 是 | 目标ID列表 |

**请求示例**：

```json
{ "goalIds": [1, 2, 3] }
```

**响应 data**：批次ID（String）

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

---

### 4.3 获取体检结果

- **URL**：`GET /performance/goal/smart-check/result/{id}`

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Long | 是 | 体检记录ID（即 checkId） |

**响应 data 字段**：同 4.1 响应结构

---

### 4.4 应用优化建议

- **URL**：`POST /performance/goal/smart-check/apply-suggestion`
- **说明**：一键应用某条体检建议，将体检记录状态标记为"已优化"

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| checkId | Long | 是 | 体检记录ID |
| dimension | String | 是 | 维度标识：S/M/A/R/T |

**响应**：

```json
{ "code": 200, "msg": "操作成功" }
```

---

### 4.5 查询批量体检结果

- **URL**：`GET /performance/goal/smart-check/batch/status`

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchId | String | 是 | 批次ID |

**响应 data**：SmartCheckResultVO 数组，每项结构同 4.1

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": [
    { "checkId": 3001, "totalScore": 80, "grade": "A", "isQualified": true, "dimensions": { ... } },
    { "checkId": 3002, "totalScore": 72, "grade": "B", "isQualified": false, "dimensions": { ... } }
  ]
}
```

---

## 五、绩效周期配置

### 5.1 周期列表

- **URL**：`GET /performance/cycle/list`

**Query 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNum | int | 否 | 页码，默认1 |
| pageSize | int | 否 | 每页条数，默认10 |
| cycleCode | String | 否 | 周期编码（模糊查询） |
| cycleName | String | 否 | 周期名称（模糊查询） |
| status | Integer | 否 | 状态：0-禁用 1-启用 |

**响应 data.rows[] 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 周期配置ID |
| cycleCode | String | 周期编码（唯一） |
| cycleName | String | 周期名称 |
| startTime | String | 开始日期（yyyy-MM-dd） |
| endTime | String | 结束日期（yyyy-MM-dd） |
| status | Integer | 状态 0-禁用 1-启用 |
| createTime | String | 创建时间 |
| updateTime | String | 更新时间 |

---

### 5.2 新增周期

- **URL**：`POST /performance/cycle`
- **Content-Type**：`application/json`

**Body 参数**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cycleCode | String | 是 | 周期编码（唯一，如2026Q1） |
| cycleName | String | 是 | 周期名称（如2026年第一季度） |
| startTime | String | 是 | 开始日期（yyyy-MM-dd） |
| endTime | String | 是 | 结束日期（yyyy-MM-dd） |
| status | Integer | 否 | 状态 0-禁用 1-启用，默认1 |

---

### 5.3 修改周期

- **URL**：`PUT /performance/cycle`
- **Content-Type**：`application/json`

**Body 参数**：同 5.2，必须包含 `id` 字段

---

### 5.4 删除周期

- **URL**：`DELETE /performance/cycle/{ids}`
- **说明**：软删除

**Path 参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ids | Long[] | 是 | 周期ID数组，多个用逗号分隔 |

---

## 六、枚举值速查

### 目标状态（status）

| 值 | 含义 | 可流转至 |
|----|------|----------|
| 0 | 草稿 | 1（提交） |
| 1 | 已提交 | 2（通过）/ 3（退回） |
| 2 | 已审核 | — |
| 3 | 已驳回 | 1（重新提交） |

### 目标类型（goalType）

| 值 | 含义 |
|----|------|
| 1 | 个人目标 |
| 2 | 团队目标 |

### 目标强度（difficulty）

| 值 | 含义 |
|----|------|
| 1 | 保守 |
| 2 | 平衡 |
| 3 | 挑战 |

### 创建来源（createSource）

| 值 | 含义 |
|----|------|
| 1 | 手动创建 |
| 2 | AI起草 |
| 3 | AI润色 |
| 4 | AI重写 |

### 润色风格（style）

| 值 | 含义 |
|----|------|
| concise | 精炼 |
| formal | 正式 |
| dataDriven | 数据导向 |

### SMART等级（grade）

| 值 | 分数范围 | 含义 |
|----|----------|------|
| S | ≥90 | 优秀 |
| A | ≥80 | 合格 |
| B | ≥70 | 待优化 |
| C | ≥60 | 需改进 |
| D | <60 | 不合格 |

### SMART维度（dimension）

| Key | 含义 | 满分 |
|-----|------|------|
| S | Specific 具体性 | 5 |
| M | Measurable 可衡量 | 5 |
| A | Achievable 可达成 | 5 |
| R | Relevant 相关性 | 5 |
| T | Time-bound 时限性 | 5 |

### 体检处理状态（handleStatus）

| 值 | 含义 |
|----|------|
| 0 | 未处理 |
| 1 | 已优化 |
| 2 | 无需修改 |
| 3 | 已驳回 |

---

## 七、前端对接注意事项

1. **分页接口**：`/list` 接口使用若依标准分页，Query 传 `pageNum` + `pageSize`，响应为 `TableDataInfo` 格式（`total` + `rows`）
2. **非分页接口**：其余接口响应为 `AjaxResult` 格式（`code` + `msg` + `data`），`code=200` 表示成功
3. **软删除**：删除操作为软删除，数据库记录仍存在，查询时自动过滤 `is_deleted=0`
4. **AI能力**：当前为 Mock 实现，后续替换真实 LLM 时接口契约不变，仅后端实现变更
5. **润色撤销**：撤销润色会自动将目标内容恢复为润色前原文，前端无需额外处理
6. **批量体检**：批量体检为同步执行（当前Mock），返回 batchId 后可通过 `/batch/status` 查询全部结果
7. **SMART评分规则**：总分 = (S+M+A+R+T) × 4，满分100；合格线为80分
