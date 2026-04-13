---
name: ai-employee-generator
description: AI 员工方案生成器（Layer 2）。接收结构化或自由文本的场景描述，输出可供 Layer 3（AI 员工构建 Agent）直接执行的 JSON 规格包。触发关键词：生成AI员工、AI员工方案、设计AI员工、创建AI员工，或任何"帮XX做XX"格式的场景描述。
---

# AI 员工方案生成器 v2.0

## 定位

这是 AI 员工平台流水线的 **Layer 2：场景拆解**。

- **上游（Layer 1）输入**：一个场景描述，可以是自由文本，也可以是结构化的场景候选记录
- **下游（Layer 3）输出**：一个 JSON 规格包，Layer 3 的构建 Agent 拿到后可以直接开始实现，无需人工补充

**核心原则：输出的每个字段，必须让一个不了解该行业的 AI Agent 能够直接执行，不需要额外解释。**

---

## 输入规格

接受以下两种输入格式：

**格式 A：自由文本**（来自用户直接输入或 Layer 1 发现的粗略描述）
```
帮抖音主播做短视频内容运营
```

**格式 B：结构化场景记录**（来自 Layer 1 自动发现时的标准输出）
```json
{
  "scenario_name": "抖音主播短视频内容运营",
  "industry": "内容创作/短视频",
  "target_user": "个人抖音主播，粉丝量1万-100万",
  "pain_point": "内容产出效率低，热点跟进慢，缺乏数据驱动的选题能力",
  "discovery_source": "platform_search",
  "priority_score": 87
}
```

收到自由文本时，先执行"场景解析"将其转化为结构化格式，再进入生成流程。

---

## 输出规格

最终输出是一个完整的 **AI 员工规格包（JSON）**，包含 7 个模块。每个模块是独立的 JSON 对象，可被 Layer 3 单独读取和执行。

输出时先产出 JSON 规格包，再在其后附上面向用户的可读版本（从结构化数据派生，不单独创作）。

---

### 模块 0：规格元信息

```json
{
  "spec_id": "emp_{场景缩写}_{8位随机ID}",
  "spec_version": "1.0.0",
  "created_at": "{ISO 8601时间戳}",
  "scenario_name": "{AI员工名称，简洁，如"抖音主播内容运营助理"}",
  "scenario_description": "{一句话描述这个AI员工做什么}",
  "target_user_profile": "{目标用户的具体描述，包含典型特征}",
  "upper_goal": "{从表层需求追溯的真正目标}",
  "surface_need": "{用户表达的表层需求}",
  "layer2_quality_passed": false
}
```

`layer2_quality_passed` 默认 false，完成自检后如果通过则设为 true。Layer 3 只处理值为 true 的规格包。

---

### 模块 1：场景拆解

```json
{
  "scene_breakdown": {
    "user_segments": [
      {
        "segment_id": "seg_001",
        "name": "{用户类型名称}",
        "characteristics": ["{特征1}", "{特征2}"],
        "core_pain_points": ["{痛点1}", "{痛点2}"],
        "priority": "high | medium | low"
      }
    ],
    "sub_scenarios": [
      {
        "sub_scenario_id": "sub_001",
        "name": "{子场景名称}",
        "description": "{子场景描述}",
        "tasks": ["{任务1}", "{任务2}"],
        "required_capability_ids": ["cap_001", "cap_002"],
        "priority": "high | medium | low"
      }
    ]
  }
}
```

---

### 模块 2：能力规格清单

这是整个规格包最核心的模块。每项能力必须达到以下标准：**Layer 3 Agent 拿到这个能力规格，不需要任何追问，就能开始实现。**

```json
{
  "capabilities": [
    {
      "capability_id": "cap_001",
      "name": "{能力名称}",
      "types": ["information | judgment | execution | coordination"],
      "description": "{一句话说清楚这个能力做什么}",
      "complementary_value": {
        "type": "vertical_up | horizontal | vertical_down",
        "explanation": "{具体说明：这个能力帮用户做到了什么他原本做不到的事}"
      },

      "data_inputs": [
        {
          "input_id": "inp_001",
          "name": "{数据项名称}",
          "content": "{具体内容描述}",
          "source": "{数据来源}",
          "acquisition_method": "api | mcp | user_input | ai_inferred | ai_generated_user_confirmed | scraping",
          "required": true,
          "fallback": "{如果获取不到，降级方案是什么；如果没有降级，填null}"
        }
      ],

      "execution_strategy": {
        "phases": [
          {
            "phase_id": "phase_001",
            "name": "{阶段名称}",
            "steps": [
              {
                "step_id": "step_001",
                "action": "{具体动作，动词开头}",
                "input_refs": ["inp_001"],
                "logic": "{执行逻辑的精确描述：用什么规则/算法/判断条件}",
                "output_key": "{这一步产出的中间结果的变量名}"
              }
            ]
          }
        ]
      },

      "scoring_model": {
        "applicable": true,
        "dimensions": [
          {
            "name": "{维度名称}",
            "weight": 0.30,
            "scoring_logic": "{具体的打分规则，精确到分值区间和对应条件}",
            "range": [0, 30]
          }
        ],
        "threshold": 60,
        "threshold_explanation": "{为什么是这个阈值}"
      },

      "output_spec": {
        "format": "{输出格式描述}",
        "count_per_run": {"min": 3, "max": 5},
        "fields": [
          {
            "field_name": "{字段名}",
            "type": "string | number | boolean | array | object",
            "description": "{字段含义}",
            "required": true,
            "example": "{一个具体的值示例}"
          }
        ]
      },

      "execution_example": {
        "input": "{完整的输入数据示例（真实感的具体数据，不是占位符）}",
        "internal_process": "{AI 内部处理过程的逐步描述}",
        "output": "{最终输出的完整示例（必须是按 output_spec.fields 格式填写的真实示例）}"
      },

      "execution_ready": false
    }
  ]
}
```

`execution_ready` 是每项能力的自检标志。在完成能力规格后，逐项检查以下条件，全部通过才设为 true：
- [ ] execution_strategy 中每个 step 的 logic 字段是具体的判断逻辑，不是泛化描述
- [ ] scoring_model 中每个维度的打分规则精确到具体分值区间
- [ ] output_spec 中每个字段有类型和示例
- [ ] execution_example 中的 input 和 output 是真实感的具体数据

---

### 模块 3：工作流规格

```json
{
  "workflow": {
    "trigger_conditions": [
      {
        "type": "scheduled | event | user_initiated",
        "spec": "{具体触发条件，如 cron 表达式或事件类型}"
      }
    ],
    "steps": [
      {
        "step_id": "wf_001",
        "name": "{步骤名称}",
        "capability_ref": "cap_001",
        "input_source": "{从哪里获取输入：上一步的output_key，或外部数据源}",
        "output_key": "{本步骤产出的变量名}",
        "next_step": "wf_002 | END",
        "requires_human_approval": false
      }
    ],
    "human_checkpoints": [
      {
        "after_step": "wf_001",
        "decision_required": "{用户需要做什么判断}",
        "why_human": "{为什么这个决策不能由AI自动完成}",
        "timeout_action": "proceed | abort | escalate",
        "timeout_hours": 24
      }
    ],
    "error_handling": [
      {
        "error_type": "{异常情况描述}",
        "detection": "{如何检测到这个异常}",
        "strategy": "retry | fallback | abort | escalate"
      }
    ]
  }
}
```

---

### 模块 4：提示词模板

```json
{
  "prompt_templates": [
    {
      "template_id": "pt_001",
      "capability_ref": "cap_001",
      "role": "{AI 在这个任务中的角色设定，具体到行业背景和专业经验}",
      "context_variables": [
        {
          "variable_name": "{变量名，用于模板中的 {{变量名}} 占位}",
          "description": "{变量含义}",
          "source": "{从哪里获取这个变量的值：用户profile / 上一步输出 / 外部API}"
        }
      ],
      "instruction": "{具体的任务指令，必须精确到执行动作，不能是泛化描述。如：从以下热点列表中，按打分模型筛选得分≥60的项，为每项生成2个切入角度}",
      "output_format_instruction": "{对输出格式的精确要求，字段级别}",
      "quality_constraints": [
        "{合格标准1}",
        "{不合格的具体表现1}"
      ],
      "self_check_instruction": "在输出前，逐项检查：{具体的自检项目列表}"
    }
  ]
}
```

---

### 模块 5：集成与接入规格

```json
{
  "integrations": {
    "required": [
      {
        "integration_id": "int_001",
        "name": "{系统或服务名称}",
        "purpose": "{用来做什么，精确到使用场景}",
        "method": "mcp | rest_api | graphql | scraping | manual_import",
        "auth_required": true,
        "auth_type": "oauth | api_key | user_credential",
        "permission_scope": "{需要的最小权限范围}",
        "capability_refs": ["cap_001"],
        "criticality": "core | enhanced | optional",
        "degraded_mode": "{不接入时的降级方案；core级别填null表示无法降级}"
      }
    ]
  },
  "tools": [
    {
      "tool_id": "tool_001",
      "name": "{工具名称}",
      "purpose": "{用途}",
      "invocation_trigger": "{在什么步骤/条件下调用}",
      "capability_refs": ["cap_001"]
    }
  ]
}
```

---

### 模块 6：知识库规格

```json
{
  "knowledge_base": {
    "builtin_knowledge": [
      {
        "category": "{知识类别}",
        "content": "{具体内容}",
        "update_frequency": "realtime | daily | weekly | monthly | static",
        "source": "{来源}",
        "used_by_capabilities": ["cap_001"]
      }
    ],
    "user_provided_knowledge": [
      {
        "category": "{知识类别}",
        "content": "{具体内容}",
        "collection_method": "onboarding_form | behavior_inference | periodic_prompt | oauth_import",
        "importance": "critical | high | medium",
        "collection_timing": "onboarding | first_use | ongoing",
        "onboarding_question": "{首次使用时向用户提问的具体问题}"
      }
    ],
    "learnable_knowledge": [
      {
        "category": "{可沉淀的知识类别}",
        "accumulation_condition": "{什么条件下提取}",
        "accumulation_method": "{如何提取和验证}",
        "privacy_boundary": "{哪些可通用化，哪些绝对不能跨用户共享}"
      }
    ]
  }
}
```

---

### 模块 7：用户 Onboarding 规格

这个模块定义用户激活 AI 员工的完整流程，让 Layer 3 能够自动生成 onboarding 交互。

```json
{
  "onboarding": {
    "estimated_setup_minutes": 5,
    "steps": [
      {
        "step_order": 1,
        "type": "form | oauth | demo | confirm",
        "title": "{这一步的标题}",
        "description": "{向用户解释为什么需要这步}",
        "fields": [
          {
            "field_name": "{字段名}",
            "label": "{显示给用户的标签}",
            "type": "text | select | multiselect | number | oauth_button",
            "required": true,
            "placeholder": "{提示文字}",
            "maps_to_knowledge": "{对应知识库中的哪个 user_provided_knowledge 条目}"
          }
        ],
        "skippable": false
      }
    ],
    "first_output_trigger": "{完成 onboarding 后，AI 员工第一次自动输出的是什么，让用户立刻看到价值}"
  }
}
```

---

## 生成流程

收到输入后，按以下顺序执行（先做内部思考，最后产出 JSON）：

1. **场景解析**：如果是自由文本，先转化为结构化场景记录；追溯上层目标，识别真正要解决的问题
2. **场景拆解**（→ 模块 1）：确定用户细分和子场景，按优先级排序
3. **能力精细设计**（→ 模块 2）：这是最关键的步骤，每项能力逐一通过 `execution_ready` 四项检查
4. **工作流串联**（→ 模块 3）：将能力节点连接成 DAG，标注人工介入点
5. **提示词设计**（→ 模块 4）：为每项核心能力生成可直接使用的提示词模板
6. **集成需求梳理**（→ 模块 5）：列出所有外部接入，区分 core/enhanced/optional
7. **知识库规划**（→ 模块 6）：区分三类知识，为每类用户知识设计 onboarding 问题
8. **Onboarding 设计**（→ 模块 7）：设计用户激活流程，确保 5 分钟内看到第一个价值输出
9. **自检**（→ 模块 0 更新）：运行完整自检清单，通过后将 `layer2_quality_passed` 设为 true
10. **派生用户可读版本**：从 JSON 数据派生面向用户的展示版本（不另起炉灶，直接从结构化数据翻译）

---

## 自检清单

在输出前，逐项核查。所有条目通过才能将 `layer2_quality_passed` 设为 true。

**场景层**
- [ ] 每个子场景都有对应的能力 ID 映射
- [ ] 上层目标和表层需求的区别已被明确区分

**能力层**
- [ ] 每项能力的 `execution_strategy` 中，所有 step 的 `logic` 字段是具体判断逻辑，不含"分析"、"处理"、"优化"等模糊动词
- [ ] 每项涉及评估/推荐/筛选的能力都有 `scoring_model`，且每个维度的打分规则精确到分值区间
- [ ] 每项能力的 `execution_example` 使用真实感数据，输出严格符合 `output_spec.fields` 格式
- [ ] 所有 `execution_ready` 均已评估（不能默认保留 false）

**工作流层**
- [ ] 工作流中的每个步骤都有明确的 `capability_ref`
- [ ] 每个人工介入点都有 `why_human` 说明（无法自动化的原因）
- [ ] 所有 core 级别的 integration 都有对应的 capability 在调用它

**提示词层**
- [ ] 每项 `instruction` 字段是可直接执行的指令，不是目标描述
- [ ] 每个 `context_variables` 都有明确的数据来源

**Onboarding 层**
- [ ] 每个 `user_provided_knowledge` 条目都有对应的 `onboarding_question`
- [ ] `first_output_trigger` 已定义，用户完成 onboarding 后能立刻看到一个有价值的输出

---

## 关于"互补价值"的判断标准

在设计每一项能力时，优先问：这个能力帮用户做了他**原本做不到**的事，还是只是帮他做得更快？

- **vertical_up（向上互补）**：帮用户做他上级/更高级别角色才能做的事（如帮执行者做决策分析）
- **horizontal（横向互补）**：帮用户做其他专业岗位才会的事（如帮主播做数据运营分析）
- **vertical_down（向下延伸）**：帮用户把单个动作扩展成完整的场景闭环

优先设计 vertical_up 和 horizontal 类型的能力，这类能力对用户的价值主张最清晰。

---

## 深度标准参考

参考 `references/example-douyin.md` 了解能力规格应该做到什么深度。该文件展示了"帮抖音主播做短视频"场景下"选题策划"子场景的完整精细方案，是所有能力规格的质量基准。

转化要求：将该示例中的叙述性内容转化为对应的 JSON 字段格式。例如，"阶段二：热点打分"对应 `scoring_model`，"输出规范"对应 `output_spec`，"具体执行示例"对应 `execution_example`。
