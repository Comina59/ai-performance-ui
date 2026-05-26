# 目标更SMART模块 前端实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为AI绩效考核模块的"目标更SMART"功能开发完整前端页面，包含目标管理CRUD、AI起草(F1.1)、AI润色(F1.2)、SMART体检(F1.3)及绩效周期配置。

**Architecture:** 基于若依Vue2+ElementUI框架，遵循现有代码模式（API层独立、页面组件化、dicts字典、mixin混入）。API层按功能域拆分为5个文件；页面层采用主页面+子组件模式，AI功能通过弹窗交互；SMART体检使用echarts雷达图可视化。

**Tech Stack:** Vue 2.6 + Element UI 2.15 + Vuex 3 + Vue Router 3 + ECharts 5 + Axios

---

## 文件结构

### 新建文件

| 文件路径 | 职责 |
|----------|------|
| `src/api/performance/goal.js` | 目标管理CRUD + 提交/审核/退回接口 |
| `src/api/performance/goalDraft.js` | F1.1 AI起草接口（起草/采纳/合并采纳） |
| `src/api/performance/goalPolish.js` | F1.2 AI润色接口（润色/撤销） |
| `src/api/performance/goalSmartCheck.js` | F1.3 SMART体检接口（单条/批量/结果/应用建议） |
| `src/api/performance/cycle.js` | 绩效周期配置CRUD接口 |
| `src/views/performance/goal/index.vue` | 目标列表主页面 |
| `src/views/performance/goal/components/GoalFormDialog.vue` | 目标新增/编辑表单弹窗 |
| `src/views/performance/goal/components/AiDraftDialog.vue` | AI起草弹窗（3套方案展示+采纳） |
| `src/views/performance/goal/components/AiPolishDialog.vue` | AI润色弹窗（差异对比+确认/撤销） |
| `src/views/performance/goal/components/SmartCheckDialog.vue` | SMART体检弹窗（雷达图+建议+应用） |
| `src/views/performance/cycle/index.vue` | 绩效周期管理页面 |

### 修改文件

| 文件路径 | 修改内容 |
|----------|----------|
| `src/router/index.js` | 添加performance模块动态路由 |

---

## Task 1: API层 — 目标管理接口

**Files:**
- Create: `src/api/performance/goal.js`

- [ ] **Step 1: 创建目标管理API文件**

```js
import request from '@/utils/request'

export function listGoal(query) {
  return request({
    url: '/performance/goal/list',
    method: 'get',
    params: query
  })
}

export function getGoal(id) {
  return request({
    url: '/performance/goal/' + id,
    method: 'get'
  })
}

export function addGoal(data) {
  return request({
    url: '/performance/goal',
    method: 'post',
    data: data
  })
}

export function updateGoal(data) {
  return request({
    url: '/performance/goal',
    method: 'put',
    data: data
  })
}

export function delGoal(ids) {
  return request({
    url: '/performance/goal/' + ids,
    method: 'delete'
  })
}

export function submitGoal(id) {
  return request({
    url: '/performance/goal/submit/' + id,
    method: 'put'
  })
}

export function approveGoal(id) {
  return request({
    url: '/performance/goal/approve/' + id,
    method: 'put'
  })
}

export function rejectGoal(id, rejectReason) {
  return request({
    url: '/performance/goal/reject/' + id,
    method: 'put',
    params: { rejectReason }
  })
}
```

---

## Task 2: API层 — AI起草接口

**Files:**
- Create: `src/api/performance/goalDraft.js`

- [ ] **Step 1: 创建AI起草API文件**

```js
import request from '@/utils/request'

export function draftGoal(data) {
  return request({
    url: '/performance/goal/draft',
    method: 'post',
    data: data
  })
}

export function adoptScheme(generateId, schemeIndex) {
  return request({
    url: '/performance/goal/draft/adopt',
    method: 'post',
    params: { generateId, schemeIndex }
  })
}

export function mergeAndAdopt(generateId, mergedContent) {
  return request({
    url: '/performance/goal/draft/merge',
    method: 'post',
    params: { generateId, mergedContent }
  })
}
```

---

## Task 3: API层 — AI润色接口

**Files:**
- Create: `src/api/performance/goalPolish.js`

- [ ] **Step 1: 创建AI润色API文件**

```js
import request from '@/utils/request'

export function polishGoal(data) {
  return request({
    url: '/performance/goal/polish',
    method: 'post',
    data: data
  })
}

export function undoPolish(id) {
  return request({
    url: '/performance/goal/polish/undo/' + id,
    method: 'post'
  })
}
```

---

## Task 4: API层 — SMART体检接口

**Files:**
- Create: `src/api/performance/goalSmartCheck.js`

- [ ] **Step 1: 创建SMART体检API文件**

```js
import request from '@/utils/request'

export function smartCheck(data) {
  return request({
    url: '/performance/goal/smart-check',
    method: 'post',
    data: data
  })
}

export function batchSmartCheck(data) {
  return request({
    url: '/performance/goal/smart-check/batch',
    method: 'post',
    data: data
  })
}

export function getSmartCheckResult(id) {
  return request({
    url: '/performance/goal/smart-check/result/' + id,
    method: 'get'
  })
}

export function applySuggestion(checkId, dimension) {
  return request({
    url: '/performance/goal/smart-check/apply-suggestion',
    method: 'post',
    params: { checkId, dimension }
  })
}

export function getBatchSmartCheckStatus(batchId) {
  return request({
    url: '/performance/goal/smart-check/batch/status',
    method: 'get',
    params: { batchId }
  })
}
```

---

## Task 5: API层 — 绩效周期接口

**Files:**
- Create: `src/api/performance/cycle.js`

- [ ] **Step 1: 创建绩效周期API文件**

```js
import request from '@/utils/request'

export function listCycle(query) {
  return request({
    url: '/performance/cycle/list',
    method: 'get',
    params: query
  })
}

export function addCycle(data) {
  return request({
    url: '/performance/cycle',
    method: 'post',
    data: data
  })
}

export function updateCycle(data) {
  return request({
    url: '/performance/cycle',
    method: 'put',
    data: data
  })
}

export function delCycle(ids) {
  return request({
    url: '/performance/cycle/' + ids,
    method: 'delete'
  })
}
```

---

## Task 6: 绩效周期管理页面

**Files:**
- Create: `src/views/performance/cycle/index.vue`

- [ ] **Step 1: 创建绩效周期管理页面**

```vue
<template>
  <div class="app-container">
    <el-form :model="queryParams" ref="queryForm" size="small" :inline="true" v-show="showSearch" label-width="88px">
      <el-form-item label="周期编码" prop="cycleCode">
        <el-input v-model="queryParams.cycleCode" placeholder="请输入周期编码" clearable @keyup.enter.native="handleQuery" />
      </el-form-item>
      <el-form-item label="周期名称" prop="cycleName">
        <el-input v-model="queryParams.cycleName" placeholder="请输入周期名称" clearable @keyup.enter.native="handleQuery" />
      </el-form-item>
      <el-form-item label="状态" prop="status">
        <el-select v-model="queryParams.status" placeholder="请选择状态" clearable>
          <el-option label="禁用" :value="0" />
          <el-option label="启用" :value="1" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" icon="el-icon-search" size="mini" @click="handleQuery">搜索</el-button>
        <el-button icon="el-icon-refresh" size="mini" @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" plain icon="el-icon-plus" size="mini" @click="handleAdd">新增</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" plain icon="el-icon-edit" size="mini" :disabled="single" @click="handleUpdate">修改</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="danger" plain icon="el-icon-delete" size="mini" :disabled="multiple" @click="handleDelete">删除</el-button>
      </el-col>
      <right-toolbar :showSearch.sync="showSearch" @queryTable="getList"></right-toolbar>
    </el-row>

    <el-table v-loading="loading" :data="cycleList" @selection-change="handleSelectionChange">
      <el-table-column type="selection" width="55" align="center" />
      <el-table-column label="周期编码" align="center" prop="cycleCode" />
      <el-table-column label="周期名称" align="center" prop="cycleName" />
      <el-table-column label="开始日期" align="center" prop="startTime" width="120" />
      <el-table-column label="结束日期" align="center" prop="endTime" width="120" />
      <el-table-column label="状态" align="center" prop="status" width="100">
        <template slot-scope="scope">
          <el-tag :type="scope.row.status === 1 ? 'success' : 'danger'">{{ scope.row.status === 1 ? '启用' : '禁用' }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="创建时间" align="center" prop="createTime" width="160">
        <template slot-scope="scope">
          <span>{{ parseTime(scope.row.createTime) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="操作" align="center" class-name="small-padding fixed-width">
        <template slot-scope="scope">
          <el-button size="mini" type="text" icon="el-icon-edit" @click="handleUpdate(scope.row)">修改</el-button>
          <el-button size="mini" type="text" icon="el-icon-delete" @click="handleDelete(scope.row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <pagination v-show="total > 0" :total="total" :page.sync="queryParams.pageNum" :limit.sync="queryParams.pageSize" @pagination="getList" />

    <el-dialog :title="title" :visible.sync="open" width="500px" append-to-body>
      <el-form ref="form" :model="form" :rules="rules" label-width="100px">
        <el-form-item label="周期编码" prop="cycleCode">
          <el-input v-model="form.cycleCode" placeholder="请输入周期编码，如2026Q1" />
        </el-form-item>
        <el-form-item label="周期名称" prop="cycleName">
          <el-input v-model="form.cycleName" placeholder="请输入周期名称，如2026年第一季度" />
        </el-form-item>
        <el-form-item label="开始日期" prop="startTime">
          <el-date-picker v-model="form.startTime" type="date" value-format="yyyy-MM-dd" placeholder="选择开始日期" style="width: 100%"></el-date-picker>
        </el-form-item>
        <el-form-item label="结束日期" prop="endTime">
          <el-date-picker v-model="form.endTime" type="date" value-format="yyyy-MM-dd" placeholder="选择结束日期" style="width: 100%"></el-date-picker>
        </el-form-item>
        <el-form-item label="状态" prop="status">
          <el-radio-group v-model="form.status">
            <el-radio :label="1">启用</el-radio>
            <el-radio :label="0">禁用</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button type="primary" @click="submitForm">确 定</el-button>
        <el-button @click="cancel">取 消</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import { listCycle, addCycle, updateCycle, delCycle } from "@/api/performance/cycle"

export default {
  name: "PerformanceCycle",
  data() {
    return {
      loading: true,
      ids: [],
      single: true,
      multiple: true,
      showSearch: true,
      total: 0,
      cycleList: [],
      title: "",
      open: false,
      queryParams: {
        pageNum: 1,
        pageSize: 10,
        cycleCode: undefined,
        cycleName: undefined,
        status: undefined
      },
      form: {},
      rules: {
        cycleCode: [{ required: true, message: "周期编码不能为空", trigger: "blur" }],
        cycleName: [{ required: true, message: "周期名称不能为空", trigger: "blur" }],
        startTime: [{ required: true, message: "开始日期不能为空", trigger: "change" }],
        endTime: [{ required: true, message: "结束日期不能为空", trigger: "change" }]
      }
    }
  },
  created() {
    this.getList()
  },
  methods: {
    getList() {
      this.loading = true
      listCycle(this.queryParams).then(response => {
        this.cycleList = response.rows
        this.total = response.total
        this.loading = false
      })
    },
    cancel() {
      this.open = false
      this.reset()
    },
    reset() {
      this.form = {
        id: undefined,
        cycleCode: undefined,
        cycleName: undefined,
        startTime: undefined,
        endTime: undefined,
        status: 1
      }
      this.resetForm("form")
    },
    handleQuery() {
      this.queryParams.pageNum = 1
      this.getList()
    },
    resetQuery() {
      this.resetForm("queryForm")
      this.handleQuery()
    },
    handleSelectionChange(selection) {
      this.ids = selection.map(item => item.id)
      this.single = selection.length !== 1
      this.multiple = !selection.length
    },
    handleAdd() {
      this.reset()
      this.open = true
      this.title = "新增绩效周期"
    },
    handleUpdate(row) {
      this.reset()
      const id = row.id || this.ids[0]
      listCycle({ pageNum: 1, pageSize: 1 }).then(() => {
        const data = row.id ? row : this.cycleList.find(c => c.id === id)
        if (data) {
          this.form = { ...data }
          this.open = true
          this.title = "修改绩效周期"
        }
      })
    },
    submitForm() {
      this.$refs["form"].validate(valid => {
        if (valid) {
          if (this.form.id != undefined) {
            updateCycle(this.form).then(() => {
              this.$modal.msgSuccess("修改成功")
              this.open = false
              this.getList()
            })
          } else {
            addCycle(this.form).then(() => {
              this.$modal.msgSuccess("新增成功")
              this.open = false
              this.getList()
            })
          }
        }
      })
    },
    handleDelete(row) {
      const cycleIds = row.id || this.ids
      this.$modal.confirm('是否确认删除所选数据项？').then(function() {
        return delCycle(cycleIds)
      }).then(() => {
        this.getList()
        this.$modal.msgSuccess("删除成功")
      }).catch(() => {})
    }
  }
}
</script>
```

---

## Task 7: 目标表单弹窗组件

**Files:**
- Create: `src/views/performance/goal/components/GoalFormDialog.vue`

- [ ] **Step 1: 创建目标表单弹窗组件**

```vue
<template>
  <el-dialog :title="title" :visible.sync="visible" width="720px" append-to-body @close="handleClose">
    <el-form ref="form" :model="form" :rules="rules" label-width="100px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="员工ID" prop="employeeId">
            <el-input v-model="form.employeeId" placeholder="请输入员工ID" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="员工姓名" prop="employeeName">
            <el-input v-model="form.employeeName" placeholder="请输入员工姓名" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="部门ID" prop="deptId">
            <el-input v-model="form.deptId" placeholder="请输入部门ID" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="部门名称" prop="deptName">
            <el-input v-model="form.deptName" placeholder="请输入部门名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="直属主管ID" prop="leaderId">
            <el-input v-model="form.leaderId" placeholder="请输入直属主管ID" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="绩效周期" prop="cycleCode">
            <el-select v-model="form.cycleCode" placeholder="请选择绩效周期" style="width: 100%">
              <el-option v-for="item in cycleOptions" :key="item.cycleCode" :label="item.cycleName" :value="item.cycleCode" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="岗位名称" prop="postName">
            <el-input v-model="form.postName" placeholder="请输入岗位名称" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="职级" prop="levelName">
            <el-input v-model="form.levelName" placeholder="请输入职级" />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="目标类型" prop="goalType">
            <el-select v-model="form.goalType" placeholder="请选择目标类型" style="width: 100%">
              <el-option label="个人目标" :value="1" />
              <el-option label="团队目标" :value="2" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="目标强度" prop="difficulty">
            <el-select v-model="form.difficulty" placeholder="请选择目标强度" style="width: 100%">
              <el-option label="保守" :value="1" />
              <el-option label="平衡" :value="2" />
              <el-option label="挑战" :value="3" />
            </el-select>
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="目标标题" prop="goalTitle">
            <el-input v-model="form.goalTitle" placeholder="请输入目标标题" />
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="目标内容" prop="goalContent">
            <el-input v-model="form.goalContent" type="textarea" :rows="4" placeholder="请输入目标完整内容" />
          </el-form-item>
        </el-col>
        <el-col :span="24">
          <el-form-item label="备注" prop="remark">
            <el-input v-model="form.remark" type="textarea" :rows="2" placeholder="请输入备注" />
          </el-form-item>
        </el-col>
      </el-row>
    </el-form>
    <div slot="footer" class="dialog-footer">
      <el-button type="primary" @click="submitForm">确 定</el-button>
      <el-button @click="handleClose">取 消</el-button>
    </div>
  </el-dialog>
</template>

<script>
import { addGoal, updateGoal, getGoal } from "@/api/performance/goal"
import { listCycle } from "@/api/performance/cycle"

export default {
  name: "GoalFormDialog",
  props: {
    visible: { type: Boolean, default: false },
    editId: { type: Number, default: null }
  },
  data() {
    return {
      title: "",
      form: {},
      cycleOptions: [],
      rules: {
        employeeId: [{ required: true, message: "员工ID不能为空", trigger: "blur" }],
        employeeName: [{ required: true, message: "员工姓名不能为空", trigger: "blur" }],
        deptId: [{ required: true, message: "部门ID不能为空", trigger: "blur" }],
        deptName: [{ required: true, message: "部门名称不能为空", trigger: "blur" }],
        leaderId: [{ required: true, message: "直属主管ID不能为空", trigger: "blur" }],
        cycleCode: [{ required: true, message: "绩效周期不能为空", trigger: "change" }],
        goalType: [{ required: true, message: "目标类型不能为空", trigger: "change" }],
        createSource: [{ required: true, message: "创建来源不能为空", trigger: "change" }]
      }
    }
  },
  watch: {
    editId: {
      immediate: true,
      handler(val) {
        if (val) {
          this.title = "修改目标"
          this.loadDetail(val)
        } else {
          this.title = "新增目标"
          this.resetForm()
        }
      }
    },
    visible(val) {
      if (val) {
        this.loadCycleOptions()
      }
    }
  },
  methods: {
    loadCycleOptions() {
      listCycle({ pageNum: 1, pageSize: 100, status: 1 }).then(res => {
        this.cycleOptions = res.rows || []
      })
    },
    loadDetail(id) {
      getGoal(id).then(res => {
        this.form = { ...res.data }
      })
    },
    resetForm() {
      this.form = {
        id: undefined,
        employeeId: undefined,
        employeeName: undefined,
        deptId: undefined,
        deptName: undefined,
        leaderId: undefined,
        cycleCode: undefined,
        cycleName: undefined,
        postName: undefined,
        levelName: undefined,
        goalTitle: undefined,
        goalContent: undefined,
        goalType: 1,
        difficulty: 2,
        status: 0,
        createSource: 1,
        relatedGoalId: undefined,
        remark: undefined
      }
      this.$nextTick(() => {
        if (this.$refs.form) this.$refs.form.clearValidate()
      })
    },
    submitForm() {
      this.$refs["form"].validate(valid => {
        if (valid) {
          const action = this.form.id ? updateGoal(this.form) : addGoal(this.form)
          action.then(() => {
            this.$modal.msgSuccess(this.form.id ? "修改成功" : "新增成功")
            this.$emit("success")
            this.handleClose()
          })
        }
      })
    },
    handleClose() {
      this.resetForm()
      this.$emit("update:visible", false)
    }
  }
}
</script>
```

---

## Task 8: AI起草弹窗组件

**Files:**
- Create: `src/views/performance/goal/components/AiDraftDialog.vue`

- [ ] **Step 1: 创建AI起草弹窗组件**

```vue
<template>
  <el-dialog title="AI起草目标" :visible.sync="visible" width="900px" append-to-body @close="handleClose" :close-on-click-modal="false">
    <div v-if="step === 'input'">
      <el-form ref="draftForm" :model="draftForm" :rules="draftRules" label-width="100px">
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="岗位名称" prop="position">
              <el-input v-model="draftForm.position" placeholder="请输入岗位名称" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="职级" prop="level">
              <el-input v-model="draftForm.level" placeholder="请输入职级，如P6" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="绩效周期" prop="period">
              <el-select v-model="draftForm.period" placeholder="请选择绩效周期" style="width: 100%">
                <el-option v-for="item in cycleOptions" :key="item.cycleCode" :label="item.cycleName" :value="item.cycleCode" />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="倾向策略" prop="aggressiveness">
              <el-select v-model="draftForm.aggressiveness" placeholder="请选择倾向策略" style="width: 100%">
                <el-option label="保守" value="conservative" />
                <el-option label="平衡" value="balanced" />
                <el-option label="挑战" value="challenging" />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="上级OKR" prop="parentOkr">
              <el-input v-model="draftForm.parentOkr" placeholder="请输入上级OKR（选填）" />
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="意图描述" prop="intent">
              <el-input v-model="draftForm.intent" type="textarea" :rows="3" placeholder="请描述你的目标意图，5-500字" maxlength="500" show-word-limit />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="参考历史" prop="referenceHistory">
              <el-switch v-model="draftForm.referenceHistory"></el-switch>
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="handleClose">取 消</el-button>
        <el-button type="primary" :loading="draftLoading" @click="handleDraft">AI 起草</el-button>
      </div>
    </div>

    <div v-if="step === 'result'">
      <el-alert :title="'AI已生成3套方案（Token消耗：' + tokenCost + '）'" type="success" :closable="false" style="margin-bottom: 16px" />
      <el-tabs v-model="activeScheme" type="border-card">
        <el-tab-pane v-for="(scheme, idx) in schemes" :key="idx" :label="strategyLabel(scheme.strategy)" :name="String(idx)">
          <div class="scheme-card">
            <h4>目标内容</h4>
            <p>{{ scheme.goalMain }}</p>
            <el-divider />
            <h4>SMART分析</h4>
            <el-row :gutter="10">
              <el-col :span="8"><strong>S-具体性：</strong>{{ scheme.smartS }}</el-col>
              <el-col :span="8"><strong>M-可衡量：</strong>{{ scheme.smartM }}</el-col>
              <el-col :span="8"><strong>A-可达成：</strong>{{ scheme.smartA }}</el-col>
            </el-row>
            <el-row :gutter="10" style="margin-top: 8px">
              <el-col :span="8"><strong>R-相关性：</strong>{{ scheme.smartR }}</el-col>
              <el-col :span="8"><strong>T-时限性：</strong>{{ scheme.smartT }}</el-col>
              <el-col :span="8">
                <strong>SMART预评分：</strong>
                <el-tag :type="scheme.smartScore >= 80 ? 'success' : scheme.smartScore >= 60 ? 'warning' : 'danger'">
                  {{ scheme.smartScore }}分
                </el-tag>
              </el-col>
            </el-row>
          </div>
        </el-tab-pane>
      </el-tabs>
      <div style="margin-top: 16px; text-align: right">
        <el-button @click="step = 'input'">返回修改</el-button>
        <el-button type="warning" @click="handleMerge">合并采纳</el-button>
        <el-button type="primary" @click="handleAdopt">采纳当前方案</el-button>
      </div>
    </div>

    <el-dialog title="合并方案" :visible.sync="mergeVisible" width="600px" append-to-body>
      <el-input v-model="mergedContent" type="textarea" :rows="6" placeholder="请编辑合并后的目标内容" />
      <div slot="footer" class="dialog-footer">
        <el-button @click="mergeVisible = false">取 消</el-button>
        <el-button type="primary" @click="submitMerge">确认采纳</el-button>
      </div>
    </el-dialog>
  </el-dialog>
</template>

<script>
import { draftGoal, adoptScheme, mergeAndAdopt } from "@/api/performance/goalDraft"
import { listCycle } from "@/api/performance/cycle"

export default {
  name: "AiDraftDialog",
  props: {
    visible: { type: Boolean, default: false }
  },
  data() {
    return {
      step: "input",
      draftLoading: false,
      draftForm: {
        position: "",
        level: "",
        period: "",
        parentOkr: "",
        intent: "",
        aggressiveness: "balanced",
        referenceHistory: true
      },
      draftRules: {
        position: [{ required: true, message: "岗位名称不能为空", trigger: "blur" }],
        period: [{ required: true, message: "绩效周期不能为空", trigger: "change" }],
        intent: [
          { required: true, message: "意图描述不能为空", trigger: "blur" },
          { min: 5, max: 500, message: "长度在5到500个字符之间", trigger: "blur" }
        ]
      },
      cycleOptions: [],
      schemes: [],
      recordId: null,
      tokenCost: 0,
      activeScheme: "0",
      mergeVisible: false,
      mergedContent: ""
    }
  },
  watch: {
    visible(val) {
      if (val) {
        this.loadCycleOptions()
      }
    }
  },
  methods: {
    loadCycleOptions() {
      listCycle({ pageNum: 1, pageSize: 100, status: 1 }).then(res => {
        this.cycleOptions = res.rows || []
      })
    },
    strategyLabel(strategy) {
      const map = { conservative: "保守方案", balanced: "平衡方案", challenging: "挑战方案" }
      return map[strategy] || strategy
    },
    handleDraft() {
      this.$refs["draftForm"].validate(valid => {
        if (valid) {
          this.draftLoading = true
          draftGoal(this.draftForm).then(res => {
            this.recordId = res.data.recordId
            this.tokenCost = res.data.tokenCost
            this.schemes = res.data.schemes
            this.activeScheme = "0"
            this.step = "result"
          }).finally(() => {
            this.draftLoading = false
          })
        }
      })
    },
    handleAdopt() {
      const schemeIndex = Number(this.activeScheme)
      adoptScheme(this.recordId, schemeIndex).then(() => {
        this.$modal.msgSuccess("方案采纳成功，已创建草稿目标")
        this.$emit("success")
        this.handleClose()
      })
    },
    handleMerge() {
      this.mergedContent = this.schemes.map(s => s.goalMain).join("\n\n")
      this.mergeVisible = true
    },
    submitMerge() {
      if (!this.mergedContent.trim()) {
        this.$modal.msgWarning("合并内容不能为空")
        return
      }
      mergeAndAdopt(this.recordId, this.mergedContent).then(() => {
        this.$modal.msgSuccess("合并采纳成功，已创建草稿目标")
        this.mergeVisible = false
        this.$emit("success")
        this.handleClose()
      })
    },
    handleClose() {
      this.step = "input"
      this.schemes = []
      this.recordId = null
      this.tokenCost = 0
      this.draftForm = {
        position: "",
        level: "",
        period: "",
        parentOkr: "",
        intent: "",
        aggressiveness: "balanced",
        referenceHistory: true
      }
      this.$emit("update:visible", false)
    }
  }
}
</script>

<style scoped>
.scheme-card {
  padding: 12px;
}
.scheme-card h4 {
  margin: 0 0 8px 0;
  color: #303133;
}
.scheme-card p {
  color: #606266;
  line-height: 1.6;
  margin: 0 0 8px 0;
}
</style>
```

---

## Task 9: AI润色弹窗组件

**Files:**
- Create: `src/views/performance/goal/components/AiPolishDialog.vue`

- [ ] **Step 1: 创建AI润色弹窗组件**

```vue
<template>
  <el-dialog title="AI润色目标" :visible.sync="visible" width="800px" append-to-body @close="handleClose" :close-on-click-modal="false">
    <div v-if="step === 'input'">
      <el-form ref="polishForm" :model="polishForm" :rules="polishRules" label-width="100px">
        <el-form-item label="目标" prop="goalId">
          <el-select v-model="polishForm.goalId" placeholder="请选择要润色的目标" style="width: 100%">
            <el-option v-for="item in goalOptions" :key="item.id" :label="item.goalTitle || ('目标#' + item.id)" :value="item.id" />
          </el-select>
        </el-form-item>
        <el-form-item label="润色风格" prop="style">
          <el-radio-group v-model="polishForm.style">
            <el-radio-button label="concise">精炼</el-radio-button>
            <el-radio-button label="formal">正式</el-radio-button>
            <el-radio-button label="dataDriven">数据导向</el-radio-button>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="润色强度" prop="intensity">
          <el-radio-group v-model="polishForm.intensity">
            <el-radio-button label="light">轻度</el-radio-button>
            <el-radio-button label="medium">中度</el-radio-button>
            <el-radio-button label="heavy">重度</el-radio-button>
          </el-radio-group>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="handleClose">取 消</el-button>
        <el-button type="primary" :loading="polishLoading" @click="handlePolish">AI 润色</el-button>
      </div>
    </div>

    <div v-if="step === 'result'">
      <el-alert title="润色完成" type="success" :closable="false" style="margin-bottom: 16px" />
      <el-row :gutter="20">
        <el-col :span="12">
          <h4>原始内容</h4>
          <div class="content-box original">{{ polishResult.original }}</div>
        </el-col>
        <el-col :span="12">
          <h4>润色后内容</h4>
          <div class="content-box polished">{{ polishResult.polished }}</div>
        </el-col>
      </el-row>
      <el-divider />
      <h4>差异对比</h4>
      <div class="diff-box" v-html="polishResult.diffHtml"></div>
      <el-divider />
      <h4>改进点</h4>
      <ul class="improvements">
        <li v-for="(item, idx) in polishResult.improvements" :key="idx">{{ item }}</li>
      </ul>
      <div style="margin-top: 16px; text-align: right">
        <el-button @click="handleUndo">撤销润色</el-button>
        <el-button @click="step = 'input'">返回修改</el-button>
        <el-button type="primary" @click="handleConfirm">确认润色</el-button>
      </div>
    </div>
  </el-dialog>
</template>

<script>
import { polishGoal, undoPolish } from "@/api/performance/goalPolish"
import { listGoal } from "@/api/performance/goal"

export default {
  name: "AiPolishDialog",
  props: {
    visible: { type: Boolean, default: false },
    goalId: { type: Number, default: null }
  },
  data() {
    return {
      step: "input",
      polishLoading: false,
      polishForm: {
        goalId: null,
        style: "concise",
        intensity: "medium"
      },
      polishRules: {
        goalId: [{ required: true, message: "请选择要润色的目标", trigger: "change" }]
      },
      goalOptions: [],
      polishResult: {
        polishId: null,
        original: "",
        polished: "",
        improvements: [],
        diffHtml: ""
      }
    }
  },
  watch: {
    visible(val) {
      if (val) {
        this.loadGoalOptions()
        if (this.goalId) {
          this.polishForm.goalId = this.goalId
        }
      }
    }
  },
  methods: {
    loadGoalOptions() {
      listGoal({ pageNum: 1, pageSize: 100, status: 0 }).then(res => {
        this.goalOptions = res.rows || []
      })
    },
    handlePolish() {
      this.$refs["polishForm"].validate(valid => {
        if (valid) {
          this.polishLoading = true
          polishGoal(this.polishForm).then(res => {
            this.polishResult = res.data
            this.step = "result"
          }).finally(() => {
            this.polishLoading = false
          })
        }
      })
    },
    handleUndo() {
      undoPolish(this.polishResult.polishId).then(() => {
        this.$modal.msgSuccess("润色已撤销，内容已恢复为原文")
        this.$emit("success")
        this.handleClose()
      })
    },
    handleConfirm() {
      this.$modal.msgSuccess("润色结果已确认")
      this.$emit("success")
      this.handleClose()
    },
    handleClose() {
      this.step = "input"
      this.polishForm = { goalId: null, style: "concise", intensity: "medium" }
      this.polishResult = { polishId: null, original: "", polished: "", improvements: [], diffHtml: "" }
      this.$emit("update:visible", false)
    }
  }
}
</script>

<style scoped>
.content-box {
  padding: 12px;
  border: 1px solid #ebeef5;
  border-radius: 4px;
  min-height: 120px;
  line-height: 1.6;
  color: #606266;
  white-space: pre-wrap;
}
.content-box.polished {
  border-color: #67c23a;
  background: #f0f9eb;
}
.diff-box {
  padding: 12px;
  border: 1px solid #ebeef5;
  border-radius: 4px;
  line-height: 1.8;
}
.diff-box >>> del {
  background: #fde2e2;
  color: #f56c6c;
  text-decoration: line-through;
  padding: 0 2px;
}
.diff-box >>> ins {
  background: #e1f3d8;
  color: #67c23a;
  text-decoration: none;
  padding: 0 2px;
}
.improvements {
  padding-left: 20px;
  color: #606266;
}
.improvements li {
  line-height: 2;
}
h4 {
  margin: 0 0 8px 0;
  color: #303133;
}
</style>
```

---

## Task 10: SMART体检弹窗组件

**Files:**
- Create: `src/views/performance/goal/components/SmartCheckDialog.vue`

- [ ] **Step 1: 创建SMART体检弹窗组件**

```vue
<template>
  <el-dialog title="SMART体检" :visible.sync="visible" width="900px" append-to-body @close="handleClose" :close-on-click-modal="false">
    <div v-if="!checkResult">
      <el-empty description="请选择目标进行SMART体检" v-if="!loading" />
      <div v-else style="text-align: center; padding: 40px 0">
        <i class="el-icon-loading" style="font-size: 32px"></i>
        <p>正在进行SMART体检...</p>
      </div>
    </div>

    <div v-if="checkResult">
      <el-row :gutter="20" style="margin-bottom: 20px">
        <el-col :span="8" style="text-align: center">
          <div class="score-circle" :class="gradeClass">
            <div class="score-number">{{ checkResult.totalScore }}</div>
            <div class="score-label">总分</div>
          </div>
        </el-col>
        <el-col :span="8" style="text-align: center">
          <div class="grade-badge" :class="gradeClass">
            <span class="grade-letter">{{ checkResult.grade }}</span>
          </div>
          <div style="margin-top: 8px; color: #909399">{{ checkResult.isQualified ? '合格' : '待优化' }}</div>
        </el-col>
        <el-col :span="8">
          <div ref="radarChart" style="width: 100%; height: 220px"></div>
        </el-col>
      </el-row>

      <el-divider />

      <h4 style="margin-bottom: 12px">五维度详情</h4>
      <el-table :data="dimensionList" border style="width: 100%">
        <el-table-column label="维度" align="center" width="100">
          <template slot-scope="scope">
            <el-tag>{{ scope.row.key }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="维度名称" align="center" prop="name" width="120" />
        <el-table-column label="得分" align="center" width="80">
          <template slot-scope="scope">
            <span :style="{ color: scope.row.score >= 4 ? '#67c23a' : scope.row.score >= 3 ? '#e6a23c' : '#f56c6c' }">
              {{ scope.row.score }}/{{ scope.row.maxScore }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="问题描述" prop="issue" :show-overflow-tooltip="true" />
        <el-table-column label="优化建议" prop="suggestion" :show-overflow-tooltip="true" />
        <el-table-column label="操作" align="center" width="100">
          <template slot-scope="scope">
            <el-button size="mini" type="text" @click="handleApplySuggestion(scope.row.key)" :disabled="scope.row.score === 5">
              应用建议
            </el-button>
          </template>
        </el-table-column>
      </el-table>

      <el-collapse style="margin-top: 16px">
        <el-collapse-item title="改写示例" name="rewrite">
          <div v-for="item in dimensionList" :key="item.key" style="margin-bottom: 8px">
            <el-tag size="small" style="margin-right: 8px">{{ item.key }}</el-tag>
            <span>{{ item.rewriteExample }}</span>
          </div>
        </el-collapse-item>
      </el-collapse>
    </div>
  </el-dialog>
</template>

<script>
import * as echarts from 'echarts'
import { smartCheck, applySuggestion } from "@/api/performance/goalSmartCheck"

const DIMENSION_NAMES = {
  S: 'Specific 具体性',
  M: 'Measurable 可衡量',
  A: 'Achievable 可达成',
  R: 'Relevant 相关性',
  T: 'Time-bound 时限性'
}

export default {
  name: "SmartCheckDialog",
  props: {
    visible: { type: Boolean, default: false },
    goalId: { type: Number, default: null }
  },
  data() {
    return {
      loading: false,
      checkResult: null,
      chart: null
    }
  },
  computed: {
    gradeClass() {
      if (!this.checkResult) return ''
      const g = this.checkResult.grade
      if (g === 'S') return 'grade-s'
      if (g === 'A') return 'grade-a'
      if (g === 'B') return 'grade-b'
      if (g === 'C') return 'grade-c'
      return 'grade-d'
    },
    dimensionList() {
      if (!this.checkResult || !this.checkResult.dimensions) return []
      return Object.keys(this.checkResult.dimensions).map(key => ({
        key,
        name: DIMENSION_NAMES[key] || key,
        ...this.checkResult.dimensions[key]
      }))
    }
  },
  watch: {
    visible(val) {
      if (val && this.goalId) {
        this.doCheck()
      }
    }
  },
  methods: {
    doCheck() {
      this.loading = true
      this.checkResult = null
      smartCheck({ goalId: this.goalId }).then(res => {
        this.checkResult = res.data
        this.$nextTick(() => {
          this.renderRadar()
        })
      }).finally(() => {
        this.loading = false
      })
    },
    renderRadar() {
      if (!this.$refs.radarChart || !this.checkResult) return
      this.chart = echarts.init(this.$refs.radarChart)
      const dims = this.checkResult.dimensions
      const keys = Object.keys(dims)
      this.chart.setOption({
        radar: {
          indicator: keys.map(k => ({ name: k, max: 5 })),
          shape: 'polygon'
        },
        series: [{
          type: 'radar',
          data: [{
            value: keys.map(k => dims[k].score),
            name: 'SMART评分',
            areaStyle: { opacity: 0.2 },
            lineStyle: { color: '#409EFF' },
            itemStyle: { color: '#409EFF' }
          }]
        }]
      })
    },
    handleApplySuggestion(dimension) {
      applySuggestion(this.checkResult.checkId, dimension).then(() => {
        this.$modal.msgSuccess("优化建议已应用")
        this.doCheck()
        this.$emit("success")
      })
    },
    handleClose() {
      this.checkResult = null
      if (this.chart) {
        this.chart.dispose()
        this.chart = null
      }
      this.$emit("update:visible", false)
    }
  }
}
</script>

<style scoped>
.score-circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 4px solid #e6a23c;
  margin: 0 auto;
}
.score-circle.grade-s { border-color: #f56c6c; }
.score-circle.grade-a { border-color: #67c23a; }
.score-circle.grade-b { border-color: #e6a23c; }
.score-circle.grade-c { border-color: #909399; }
.score-circle.grade-d { border-color: #909399; }
.score-number { font-size: 28px; font-weight: bold; color: #303133; }
.score-label { font-size: 12px; color: #909399; }
.grade-badge {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin: 10px auto;
}
.grade-badge.grade-s { background: #fef0f0; }
.grade-badge.grade-a { background: #f0f9eb; }
.grade-badge.grade-b { background: #fdf6ec; }
.grade-badge.grade-c { background: #f4f4f5; }
.grade-badge.grade-d { background: #f4f4f5; }
.grade-letter { font-size: 36px; font-weight: bold; }
.grade-badge.grade-s .grade-letter { color: #f56c6c; }
.grade-badge.grade-a .grade-letter { color: #67c23a; }
.grade-badge.grade-b .grade-letter { color: #e6a23c; }
.grade-badge.grade-c .grade-letter { color: #909399; }
.grade-badge.grade-d .grade-letter { color: #909399; }
</style>
```

---

## Task 11: 目标列表主页面

**Files:**
- Create: `src/views/performance/goal/index.vue`

- [ ] **Step 1: 创建目标列表主页面**

```vue
<template>
  <div class="app-container">
    <el-form :model="queryParams" ref="queryForm" size="small" :inline="true" v-show="showSearch" label-width="88px">
      <el-form-item label="绩效周期" prop="cycleCode">
        <el-select v-model="queryParams.cycleCode" placeholder="请选择周期" clearable style="width: 200px">
          <el-option v-for="item in cycleOptions" :key="item.cycleCode" :label="item.cycleName" :value="item.cycleCode" />
        </el-select>
      </el-form-item>
      <el-form-item label="目标状态" prop="status">
        <el-select v-model="queryParams.status" placeholder="请选择状态" clearable style="width: 200px">
          <el-option label="草稿" :value="0" />
          <el-option label="已提交" :value="1" />
          <el-option label="已审核" :value="2" />
          <el-option label="已驳回" :value="3" />
        </el-select>
      </el-form-item>
      <el-form-item label="目标类型" prop="goalType">
        <el-select v-model="queryParams.goalType" placeholder="请选择类型" clearable style="width: 200px">
          <el-option label="个人目标" :value="1" />
          <el-option label="团队目标" :value="2" />
        </el-select>
      </el-form-item>
      <el-form-item label="目标强度" prop="difficulty">
        <el-select v-model="queryParams.difficulty" placeholder="请选择强度" clearable style="width: 200px">
          <el-option label="保守" :value="1" />
          <el-option label="平衡" :value="2" />
          <el-option label="挑战" :value="3" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" icon="el-icon-search" size="mini" @click="handleQuery">搜索</el-button>
        <el-button icon="el-icon-refresh" size="mini" @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" plain icon="el-icon-plus" size="mini" @click="handleAdd">新增</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" plain icon="el-icon-edit" size="mini" :disabled="single" @click="handleUpdate">修改</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="danger" plain icon="el-icon-delete" size="mini" :disabled="multiple" @click="handleDelete">删除</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="warning" plain icon="el-icon-magic-stick" size="mini" @click="handleAiDraft">AI起草</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="info" plain icon="el-icon-edit-outline" size="mini" :disabled="single" @click="handleAiPolish">AI润色</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" plain icon="el-icon-data-analysis" size="mini" :disabled="single" @click="handleSmartCheck">SMART体检</el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button type="success" plain icon="el-icon-data-analysis" size="mini" :disabled="multiple" @click="handleBatchSmartCheck">批量体检</el-button>
      </el-col>
      <right-toolbar :showSearch.sync="showSearch" @queryTable="getList"></right-toolbar>
    </el-row>

    <el-table v-loading="loading" :data="goalList" @selection-change="handleSelectionChange">
      <el-table-column type="selection" width="55" align="center" />
      <el-table-column label="目标标题" align="center" prop="goalTitle" :show-overflow-tooltip="true" min-width="160" />
      <el-table-column label="员工姓名" align="center" prop="employeeName" width="100" />
      <el-table-column label="部门" align="center" prop="deptName" width="120" />
      <el-table-column label="绩效周期" align="center" prop="cycleName" width="120" />
      <el-table-column label="目标类型" align="center" prop="goalType" width="100">
        <template slot-scope="scope">
          <el-tag :type="scope.row.goalType === 1 ? '' : 'warning'" size="small">{{ scope.row.goalType === 1 ? '个人' : '团队' }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="目标强度" align="center" prop="difficulty" width="100">
        <template slot-scope="scope">
          <el-tag :type="scope.row.difficulty === 1 ? 'info' : scope.row.difficulty === 2 ? '' : 'danger'" size="small">
            {{ scope.row.difficulty === 1 ? '保守' : scope.row.difficulty === 2 ? '平衡' : '挑战' }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="状态" align="center" prop="status" width="100">
        <template slot-scope="scope">
          <el-tag :type="statusTagType(scope.row.status)" size="small">{{ statusLabel(scope.row.status) }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="创建来源" align="center" prop="createSource" width="100">
        <template slot-scope="scope">
          <el-tag :type="scope.row.createSource === 1 ? 'info' : 'success'" size="small">{{ sourceLabel(scope.row.createSource) }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="创建时间" align="center" prop="createTime" width="160">
        <template slot-scope="scope">
          <span>{{ parseTime(scope.row.createTime) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="操作" align="center" width="220" class-name="small-padding fixed-width">
        <template slot-scope="scope">
          <el-button size="mini" type="text" icon="el-icon-edit" @click="handleUpdate(scope.row)">修改</el-button>
          <el-button size="mini" type="text" icon="el-icon-delete" @click="handleDelete(scope.row)">删除</el-button>
          <el-dropdown size="mini" @command="(cmd) => handleCommand(cmd, scope.row)">
            <el-button size="mini" type="text">更多<i class="el-icon-arrow-down el-icon--right"></i></el-button>
            <el-dropdown-menu slot="dropdown">
              <el-dropdown-item v-if="scope.row.status === 0" command="submit" icon="el-icon-check">提交</el-dropdown-item>
              <el-dropdown-item v-if="scope.row.status === 1" command="approve" icon="el-icon-circle-check">审核通过</el-dropdown-item>
              <el-dropdown-item v-if="scope.row.status === 1" command="reject" icon="el-icon-circle-close">审核退回</el-dropdown-item>
              <el-dropdown-item v-if="scope.row.status === 3" command="submit" icon="el-icon-refresh">重新提交</el-dropdown-item>
              <el-dropdown-item command="polish" icon="el-icon-edit-outline">AI润色</el-dropdown-item>
              <el-dropdown-item command="smartCheck" icon="el-icon-data-analysis">SMART体检</el-dropdown-item>
            </el-dropdown-menu>
          </el-dropdown>
        </template>
      </el-table-column>
    </el-table>

    <pagination v-show="total > 0" :total="total" :page.sync="queryParams.pageNum" :limit.sync="queryParams.pageSize" @pagination="getList" />

    <goal-form-dialog :visible.sync="formVisible" :edit-id="editId" @success="getList" />
    <ai-draft-dialog :visible.sync="draftVisible" @success="getList" />
    <ai-polish-dialog :visible.sync="polishVisible" :goal-id="polishGoalId" @success="getList" />
    <smart-check-dialog :visible.sync="smartCheckVisible" :goal-id="smartCheckGoalId" @success="getList" />

    <el-dialog title="审核退回" :visible.sync="rejectVisible" width="500px" append-to-body>
      <el-form ref="rejectForm" :model="rejectForm" :rules="rejectRules" label-width="100px">
        <el-form-item label="驳回原因" prop="rejectReason">
          <el-input v-model="rejectForm.rejectReason" type="textarea" :rows="3" placeholder="请输入驳回原因" />
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="rejectVisible = false">取 消</el-button>
        <el-button type="primary" @click="submitReject">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import { listGoal, delGoal, submitGoal, approveGoal, rejectGoal } from "@/api/performance/goal"
import { batchSmartCheck, getBatchSmartCheckStatus } from "@/api/performance/goalSmartCheck"
import { listCycle } from "@/api/performance/cycle"
import GoalFormDialog from "./components/GoalFormDialog"
import AiDraftDialog from "./components/AiDraftDialog"
import AiPolishDialog from "./components/AiPolishDialog"
import SmartCheckDialog from "./components/SmartCheckDialog"

export default {
  name: "PerformanceGoal",
  components: { GoalFormDialog, AiDraftDialog, AiPolishDialog, SmartCheckDialog },
  data() {
    return {
      loading: true,
      ids: [],
      single: true,
      multiple: true,
      showSearch: true,
      total: 0,
      goalList: [],
      cycleOptions: [],
      queryParams: {
        pageNum: 1,
        pageSize: 10,
        employeeId: undefined,
        cycleCode: undefined,
        status: undefined,
        goalType: undefined,
        difficulty: undefined
      },
      formVisible: false,
      editId: null,
      draftVisible: false,
      polishVisible: false,
      polishGoalId: null,
      smartCheckVisible: false,
      smartCheckGoalId: null,
      rejectVisible: false,
      rejectRow: null,
      rejectForm: { rejectReason: "" },
      rejectRules: {
        rejectReason: [{ required: true, message: "驳回原因不能为空", trigger: "blur" }]
      }
    }
  },
  created() {
    this.getList()
    this.loadCycleOptions()
  },
  methods: {
    getList() {
      this.loading = true
      listGoal(this.queryParams).then(response => {
        this.goalList = response.rows
        this.total = response.total
        this.loading = false
      })
    },
    loadCycleOptions() {
      listCycle({ pageNum: 1, pageSize: 100, status: 1 }).then(res => {
        this.cycleOptions = res.rows || []
      })
    },
    statusLabel(status) {
      const map = { 0: '草稿', 1: '已提交', 2: '已审核', 3: '已驳回' }
      return map[status] || '未知'
    },
    statusTagType(status) {
      const map = { 0: 'info', 1: 'warning', 2: 'success', 3: 'danger' }
      return map[status] || 'info'
    },
    sourceLabel(source) {
      const map = { 1: '手动', 2: 'AI起草', 3: 'AI润色', 4: 'AI重写' }
      return map[source] || '未知'
    },
    handleQuery() {
      this.queryParams.pageNum = 1
      this.getList()
    },
    resetQuery() {
      this.resetForm("queryForm")
      this.handleQuery()
    },
    handleSelectionChange(selection) {
      this.ids = selection.map(item => item.id)
      this.single = selection.length !== 1
      this.multiple = !selection.length
    },
    handleAdd() {
      this.editId = null
      this.formVisible = true
    },
    handleUpdate(row) {
      this.editId = row.id || this.ids[0]
      this.formVisible = true
    },
    handleDelete(row) {
      const goalIds = row.id || this.ids
      this.$modal.confirm('是否确认删除所选目标？').then(function() {
        return delGoal(goalIds)
      }).then(() => {
        this.getList()
        this.$modal.msgSuccess("删除成功")
      }).catch(() => {})
    },
    handleAiDraft() {
      this.draftVisible = true
    },
    handleAiPolish() {
      const row = this.$refs.queryForm && this.goalList.find(g => this.ids.includes(g.id))
      this.polishGoalId = this.ids[0]
      this.polishVisible = true
    },
    handleSmartCheck() {
      this.smartCheckGoalId = this.ids[0]
      this.smartCheckVisible = true
    },
    handleBatchSmartCheck() {
      this.$modal.confirm('是否对选中的' + this.ids.length + '条目标进行批量SMART体检？').then(() => {
        batchSmartCheck({ goalIds: this.ids }).then(res => {
          const batchId = res.data
          this.$modal.msgSuccess("批量体检已提交，批次ID：" + batchId)
          this.pollBatchResult(batchId)
        })
      }).catch(() => {})
    },
    pollBatchResult(batchId) {
      const timer = setInterval(() => {
        getBatchSmartCheckStatus(batchId).then(res => {
          const results = res.data || []
          if (results.length > 0) {
            clearInterval(timer)
            const summary = results.map(r => '目标#' + r.checkId + ': ' + r.totalScore + '分(' + r.grade + ')').join('\n')
            this.$alert(summary, '批量体检结果', { confirmButtonText: '确定' })
          }
        }).catch(() => {
          clearInterval(timer)
        })
      }, 3000)
    },
    handleCommand(command, row) {
      if (command === 'submit') {
        this.$modal.confirm('确认提交该目标？').then(() => {
          submitGoal(row.id).then(() => {
            this.$modal.msgSuccess("提交成功")
            this.getList()
          })
        }).catch(() => {})
      } else if (command === 'approve') {
        this.$modal.confirm('确认审核通过该目标？').then(() => {
          approveGoal(row.id).then(() => {
            this.$modal.msgSuccess("审核通过")
            this.getList()
          })
        }).catch(() => {})
      } else if (command === 'reject') {
        this.rejectRow = row
        this.rejectForm.rejectReason = ""
        this.rejectVisible = true
      } else if (command === 'polish') {
        this.polishGoalId = row.id
        this.polishVisible = true
      } else if (command === 'smartCheck') {
        this.smartCheckGoalId = row.id
        this.smartCheckVisible = true
      }
    },
    submitReject() {
      this.$refs["rejectForm"].validate(valid => {
        if (valid) {
          rejectGoal(this.rejectRow.id, this.rejectForm.rejectReason).then(() => {
            this.$modal.msgSuccess("已退回")
            this.rejectVisible = false
            this.getList()
          })
        }
      })
    }
  }
}
</script>
```

---

## Task 12: 路由注册

**Files:**
- Modify: `src/router/index.js`

- [ ] **Step 1: 在dynamicRoutes中添加绩效模块路由**

在 `src/router/index.js` 的 `dynamicRoutes` 数组末尾添加以下路由配置：

```js
{
  path: '/performance/goal',
  component: Layout,
  hidden: true,
  permissions: ['performance:goal:list'],
  children: [
    {
      path: 'index',
      component: () => import('@/views/performance/goal/index'),
      name: 'PerformanceGoal',
      meta: { title: '目标管理', activeMenu: '/performance/goal' }
    }
  ]
},
{
  path: '/performance/cycle',
  component: Layout,
  hidden: true,
  permissions: ['performance:cycle:list'],
  children: [
    {
      path: 'index',
      component: () => import('@/views/performance/cycle/index'),
      name: 'PerformanceCycle',
      meta: { title: '绩效周期', activeMenu: '/performance/cycle' }
    }
  ]
}
```

---

## 自检清单

### 1. 规格覆盖

| 需求 | 对应Task |
|------|----------|
| 目标列表分页查询 | Task 11 |
| 目标详情 | Task 7 (GoalFormDialog loadDetail) |
| 新增目标 | Task 7 |
| 修改目标 | Task 7 |
| 删除目标 | Task 11 |
| 提交目标 | Task 11 (handleCommand submit) |
| 审核通过 | Task 11 (handleCommand approve) |
| 审核退回 | Task 11 (handleCommand reject + rejectDialog) |
| F1.1 AI起草 | Task 8 |
| F1.1 采纳方案 | Task 8 (handleAdopt) |
| F1.1 合并采纳 | Task 8 (handleMerge/submitMerge) |
| F1.2 AI润色 | Task 9 |
| F1.2 撤销润色 | Task 9 (handleUndo) |
| F1.3 单条SMART体检 | Task 10 |
| F1.3 批量SMART体检 | Task 11 (handleBatchSmartCheck) |
| F1.3 获取体检结果 | Task 4 API + Task 10 |
| F1.3 应用优化建议 | Task 10 (handleApplySuggestion) |
| 绩效周期CRUD | Task 6 |
| 路由注册 | Task 12 |

### 2. 占位符扫描

无TBD/TODO/占位符，所有代码完整。

### 3. 类型一致性

- API函数名与页面import一致
- 接口参数与API文档字段名一致
- 枚举值映射与文档第六节一致
