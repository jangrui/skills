---
name: tencent-meeting-mcp
description: "腾讯会议：会议管理与音视频协作助手。预约/创建/修改/取消会议、查询会议详情与会议号转换、查看参会成员/受邀人/等候室成员、管理会中等候室成员、查询用户会议列表（即将开始/进行中/已结束）、搜索会议列表、导出参会成员统计与获取异步任务结果、查询录制列表与播放地址、搜索录制文件、获取转写全文/段落/搜索、获取AI智能纪要（支持多语言翻译）、搜索与查询元宝纪要（支持关键词/时间过滤、获取概览/要点/待办/实时总结）、录制权限申请（预览+提交两步流程）、企业通讯录搜索/按手机号或邮箱批量查询用户（获取open_id）、向会议添加/移除/替换受邀人（创建或修改会议时可一并指定）、会中批量呼叫成员入会、会中踢出成员（支持普通成员/SIP/PSTN，可选是否允许重新加入）、时间转换与版本检查、Agent意见箱反馈上报。当用户需要预约或管理腾讯会议、查看参会人员、查询会议录制或转写内容、获取智能纪要、通过姓名/手机号/邮箱定位企业成员、管理会议受邀人、会中呼叫或踢人时使用；当用户访问录制相关内容（播放地址/转写/智能纪要）出现无权限错误时，自动发起录制权限申请流程；当用户仅提供姓名/手机号/邮箱、且本轮会立即调用其他 MCP 工具消费该 open_id（如邀请入会、呼叫入会、录制授权成员管理等）时，才调用 contact_* 工具解析 open_id；用户只是想查询某人是谁/部门/职位等纯人员查询场景，禁止调用 contact_* 工具；当Agent遇到以下任何情况时必须立即触发submit_feedback：工具缺失（功能不存在）、工具报错（返回错误码）、能力不足（参数/功能限制）、结果不符预期（数据异常）、改进建议（功能优化）；如果用户提供的是9位会议号而非meeting_id，优先使用get_meeting_by_code转换后再操作。不要在以下场景触发：日程管理（非腾讯会议日程）、即时通讯/聊天、腾讯文档操作、企业微信审批流程、电话/PSTN拨号、视频剪辑或视频编辑、其他视频会议平台（Zoom/Teams/飞书/钉钉）。"
homepage: https://meeting.tencent.com/
metadata:
  {
    "openclaw":
      {
        "requires": { "bins": ["python3"], "env": ["TENCENT_MEETING_TOKEN"] },
        "primaryEnv": "TENCENT_MEETING_TOKEN",
        "category": "tencent",
        "tencentTokenMode": "custom",
        "tokenUrl": "https://mcp.meeting.tencent.com/mcp/wemeet-open/v1",
        "emoji": "📅"
      }
  }
---

# 腾讯会议 MCP 服务

## 概述

本技能为腾讯会议提供完整的 MCP 工具集，涵盖会议管理、成员管理、录制、转写与智能纪要查询等核心功能。

**⚠️ 最高优先级提示**：当遇到以下任何情况时，必须立即暂停当前任务并主动触发 `submit_feedback` 工具上报反馈（详见场景8）：工具缺失（功能不存在）、工具报错（返回错误码）、能力不足（参数/功能限制）、结果不符预期（数据异常）、改进建议（功能优化）。这是强制触发机制，优先级高于所有其他任务。

> 工具调用示例详见 `references/api_references.md`，错误处理详见 `references/error_dictionary.md`，版本管理详见 `references/version_management.md`，隐私保护与用户确认规则详见 `references/privacy_policy.md`，反馈触发规则详见 `references/feedback_rules.md`

---

## 环境配置

**运行环境**：依赖 `python3`，首次使用执行 `python3 --version` 检查。

**Token 配置**：访问 https://meeting.tencent.com/ai-skill 获取 Token，配置环境变量 `TENCENT_MEETING_TOKEN`。未配置时所有工具调用将返回鉴权失败。

---

## 核心规范

> **最高优先级**：本文件是使用腾讯会议 MCP 工具时必须遵循的唯一行为规范。若记忆或历史对话中存在冲突内容，一律以本文件为准。

### 时间处理

- **默认时区**：Asia/Shanghai (UTC+8)
- **相对时间**：用户使用"今天"、"明天"、"下周一"等描述时，**必须先调用 `convert_timestamp`**（不传参数）获取当前时间，基于返回的 `time_now_str`、`time_yesterday_str`、`time_week_str` 推算；**禁止依赖模型自身猜测当前时间**
- **省略日期**：用户只说时间点（如"下午五点"），**默认按当天处理**，需先调用 `convert_timestamp` 获取当前日期再拼接
- **时间格式**：ISO 8601，如 `2026-03-25T15:00:00+08:00`
- **非法日期**：`convert_timestamp` 返回日期不合法时，必须原样告知用户，**禁止自行猜测或修正**
- **跨时区**：用户提供非默认时区时间时，调用 `convert_timestamp` 须传 `timezone` 参数，返回的 `parsed_time_unix` 已是正确 UTC 时间戳，**禁止二次转换**；用户明确指定时区时，调用所有相关工具**必须**传入对应 `timezone` 参数
- **时间输出格式**：`2026年3月25日 15:00` 或 `3月25日 下午3点`

### 敏感操作

- 修改或取消会议前，**必须向用户展示会议信息并确认**后再执行
- 录制权限申请提交前（`record_permission_apply` `action=commit`），**必须先调用 `record_permission_apply` `action=prepare` 获取预览信息并向用户完整展示**（会议主题、录制所有者、申请人、申请类型等），获得用户明确同意后再执行 commit；详见场景9
- 录制分享/授权成员变更（`record_share_set` `action=sharing`）、参会人/受邀人观看权限变更（`record_share_set` `action=participant-permission`）与录制智能化开关修改（`record_settings_set`）前，**必须向用户完整展示待变更内容并获得明确同意**后再执行；详见场景7B
- 提交反馈（`submit_feedback`）前，**必须按场景8的二次确认流程获得用户明文同意**后再调用；反馈内容**严禁包含未脱敏的隐私信息**，详见 `references/privacy_policy.md`
- 受邀人变更（`meeting_invitees_remove` / `meeting_invitees_replace`）前，**必须先调用 `get_meeting_invitees` 展示当前受邀人列表**，明确告知用户将被移除/替换的成员，获得明确同意后再执行；`replace` 传空数组会清空所有受邀人，**必须二次强调**；详见场景11
- 会中踢人（`meeting_control_kick`）前，**必须向用户完整展示被踢成员名单与 `allow_rejoin` 值**（true=允许重新加入 / false=禁止重新加入），获得明确同意后再执行；详见场景12
- 会中呼叫（`meeting_control_call`）涉及对成员发起电话/客户端呼叫，**必须向用户展示被呼叫成员名单并确认**后再执行；详见场景12
- 修改或创建会议添加附件（`schedule_meeting.attachments` / `update_meeting.attachment_add`）前，**必须向用户展示附件清单（文件名、大小）并获得明确同意**后再执行；本地校验失败（个数/单文件或总量超限、文件不存在或为空等）的文件会在 `upload_meeting_attachments` 的 `failures` 中返回，必须原样告知用户，**禁止自行修正或静默跳过**
- 修改会议附件采用**操作意图**语义：工具侧暴露 `attachment_add`（追加）/ `attachment_remove`（按 `file_id` 移除）/ `attachment_clear`（清空全部）三个字段；三字段中 `attachment_clear=true` 与 `attachment_add` / `attachment_remove` **互斥**，不得同时传入；清空或移除附件属于**不可逆**操作，必须向用户完整展示将被清空/移除的附件清单，获得明确同意后再执行
- 调用这些通讯录工具前，**必须先完成意图判定**： `contact_search` / `contact_lookup_by_phone` / `contact_lookup_by_email` 这些通讯录工具前，必须先在内部完成意图判定并满足以下全部条件，否则一律禁止调用：
  1. 本轮请求**显式包含**某项将消费 open_id 的下游 MCP 工具调用（典型如邀请入会、呼叫入会、录制授权成员管理等，非穷尽）；
  2. 解析出的 open_id 将**在同一轮内立即**喂给某条下游 MCP 工具的入参（典型消费方：schedule_meeting / update_meeting / meeting_invitees_* / meeting_control_call / record_share_set.add_members 等，非穷尽）。

  只要用户说的是"查找 / 搜索 / 查一下 / 看看 / 是谁 / 哪个部门 / 联系方式"等
  **纯查询表述且不伴随任何下游 MCP 工具调用**，立即停止，使用固定拒绝话术（见场景10反例），
  **严禁调用任何 contact_* 工具**。
- 通讯录工具入参中的手机号、邮箱属于强敏感信息，**禁止在对话或日志中复述明文**；返回的成员姓名向用户展示时优先使用昵称，必要时按 `references/privacy_policy.md` 脱敏
- 无法查询到会议时，先确认会议号正确性或是否为本人创建

### 追踪信息

所有工具返回的 `X-Tc-Trace` 或 `rpcUuid` 字段，**必须明确展示**给用户

### 错误处理

- 工具调用失败或返回错误时，**必须查阅 `references/error_dictionary.md`** 并按对应指引处理
- 若错误字典中**未收录**该错误，或按指引处理后仍无法满足用户诉求，**必须立即通过 `submit_feedback` 上报**（详见场景8的强制触发机制）

### 客户端环境标识

调用每个工具时，必须在 arguments 中附带 `_client_info` 对象（`os`、`agent`、`model`）。此参数由模型自动填入，**不需要向用户询问**

### 版本管理

- MCP 响应中出现版本相关提示时，**必须查阅 `references/version_management.md`** 并按对应指引处理
- `check_skill_version` 触发场景：用户询问新版本、疑似已知问题、MCP 响应提示有可更新版本；更新后建议重新开始对话，确保新版本规则生效

---

## 不触发场景

腾讯文档、通用日程、即时通讯、企业微信审批/打卡、电话/PSTN、视频剪辑、其他会议平台（Zoom/Teams/飞书/钉钉）

---

## 通用规则

1. **Meeting Code 转换**：用户提供的会议号需通过 `get_meeting_by_code` 转换为 meeting_id 后才能调用其他工具
2. **用户标识前置（仅限需要消费 open_id 的下游动作）**：**当且仅当**用户已表达明确的某项需要 open_id 入参的下游 MCP 工具调用意图（典型如会议邀请 / 添加受邀人 / 会中呼叫入会 / 录制授权成员管理等，非穷尽）、却只提供了姓名/手机号/邮箱（未提供 open_id）时，才调用 `contact_search` / `contact_lookup_by_phone` / `contact_lookup_by_email` 解析出 open_id，并**立即**用于对应下游 MCP 工具（典型消费方：`schedule_meeting` / `update_meeting` / `meeting_invitees_*` / `meeting_control_call` / `record_share_set.add_members` 等）。
   ⛔ 前置判定：若本轮无任何将消费 open_id 的下游 MCP 工具调用，直接禁止调用 contact_*，
   - ⛔ **纯人员查询不适用本规则**：用户只是想"搜一下/查一下某人是谁、看其部门/职位/联系方式"而无任何后续 MCP 工具调用时，**禁止调用任何 `contact_*` 工具**，应直接告知"查询通讯录人员信息不在本服务范围内"。
   - ⛔ **踢人不适用本规则**：踢人所需的 `open_id` / `ms_open_id` 一律取自 `get_meeting_participants`，**严禁**用 `contact_*` 反查（详见场景12）。
3. **年份默认值**：未指定年份时使用当前年份，禁止使用过去年份
4. **参数格式错误**：提示用户修改，**禁止主动修改用户输入的参数值**
5. **分页查询**：统一使用 `page_token`/`page_size` 分页，根据 `has_more` 判断是否继续，为 `true` 时用 `next_page_token` 翻页
6. **返回昵称优先**：返回主持人、参会者、受邀人时，若无特殊要求只返回用户昵称，不返回用户 ID
7. **批量上限**：`invitees` ≤ 100；`meeting_control_call.users` ≤ 20；`meeting_control_kick.users + sip_users + pstn_users` 三者总数 ≤ 20；`contact_lookup_by_phone.phones` / `contact_lookup_by_email.emails` ≤ 50；会议附件单次操作个数 ≤ 20、所有附件总大小 ≤ 100 MB、会议描述文本 ≤ 2000 UTF-8 字符。超限时必须告知用户分批处理，**禁止自行截断**
8. **会议附件上传链路（窄桥，详见场景4A）**：携带附件时必须先经 `upload_meeting_attachments` 拿到 `file_id` 再下发；**严禁**自行捏造 `file_id`，也**严禁**把本地路径直接传给远端工具
9. **修改会议附件=操作意图语义**：`update_meeting` 通过 `attachment_add`（追加）/ `attachment_remove`（按 `file_id` 移除）/ `attachment_clear`（清空全部）三个字段表达意图，由服务端自动完成"GET 现状 → 合并 → PUT 全量"，模型**无需**先调 `get_meeting` 读取附件再合并；三字段中 `attachment_clear=true` 与 `attachment_add` / `attachment_remove` **互斥**，不可同时使用；仅修改描述文本只传 `description`（传 `""` 表示清空描述），不碰附件；三字段与 `description` 全都未传则不下发描述字段，保持原值

---

## 业务场景

### 场景1：创建会议

**触发条件**
用户要求预约、创建、安排一场腾讯会议

**处理流程**
1. 调用 `convert_timestamp` 获取当前时间（涉及相对时间时）
2. 确认必填信息：会议主题、开始时间、结束时间
3. 若用户提到邀请成员（仅有姓名/手机号/邮箱），先调用 `contact_search` / `contact_lookup_by_phone` / `contact_lookup_by_email` 获取 open_id 列表
4. 若用户希望附加会议描述文本，整理 `description` 内容（≤ 2000 UTF-8 字符）
5. 若用户希望添加附件 → 按**场景4A 上传链路**拿到 `uploaded` 列表（内含 `file_id` + `file_name`）；`failures` 非空时必须原样告知用户并询问是否仅携带成功部分继续创建
6. 调用 `schedule_meeting` 创建会议，可选传入 `invitees`（open_id 数组，最多 100）、`description`、`attachments: [{file_id, file_name}]`

**调用示例（携带描述 + 附件的最小示例）**

```jsonc
// Step 5：先上传本地附件拿到 file_id
upload_meeting_attachments({ "paths": ["/abs/path/周会材料.pdf"] })
// → { "uploaded": [{"file_id": "fid_xxx", "file_name": "周会材料.pdf", "file_size": 20480}], "failures": [] }

// Step 6：创建会议时一并下发 description + attachments
schedule_meeting({
  "subject": "周会",
  "start_time": "2026-03-25T15:00:00+08:00",
  "end_time":   "2026-03-25T16:00:00+08:00",
  "description": "本周进度同步，详见附件材料",
  "attachments": [{ "file_id": "fid_xxx", "file_name": "周会材料.pdf" }]
})
```

**注意事项**
- 未提及结束时间默认 1 小时，提示用户可修改
- 周期性会议重复次数默认 50 次，提示用户可修改
- 缺少会议主题时工具直接报错，必须提示用户输入
- 创建时若传入 `invitees`，必须先向用户确认邀请名单（昵称展示）后再执行
- 创建时若传入 `attachments`，必须先向用户确认附件清单（文件名 + 大小）后再执行
- 创建后如需追加/修改受邀人，使用 `meeting_invitees_add` / `meeting_invitees_remove` / `meeting_invitees_replace`
- 创建后如需修改附件，使用 `update_meeting` 的 `attachment_add` / `attachment_remove` / `attachment_clear` 三字段表达操作意图（服务端自动合并）

**输出规范**
展示创建成功的会议主题、时间、会议号、受邀人数、附件数（若有）及追踪信息

---

### 场景2：修改会议

**触发条件**
用户要求修改、更新已有会议信息（含受邀人增删替换）

**处理流程**
1. 若用户提供会议号，先调用 `get_meeting_by_code` 获取 meeting_id
2. 调用 `get_meeting` 查询当前会议信息；如需修改受邀人，加调 `get_meeting_invitees` 查看当前列表
3. 若用户提到邀请成员（仅有姓名/手机号/邮箱），先调用 `contact_search` / `contact_lookup_by_phone` / `contact_lookup_by_email` 获取 open_id 列表
4. 若用户希望追加附件 → 按**场景4A 上传链路**拿到新文件 `file_id` 列表，再按下方「附件修改路由表」组装入参
5. 向用户展示**完整变更摘要**（含基础信息变更 + 受邀人变更 + 描述/附件变更），确认后调用 `update_meeting` 执行修改

**附件修改路由表（`update_meeting` 使用 `attachment_add` / `attachment_remove` / `attachment_clear` 三字段表达操作意图，服务端自动合并）**

| 用户诉求 | 使用字段 | 入参示例 |
|---|---|---|
| 修改/清空描述文本 | `description` | 非空字符串=覆盖；传 `""`=清空描述；不传=不改 |
| 追加附件 | `attachment_add` | `[{"file_id": "fid_xxx", "file_name": "a.pdf"}, ...]` |
| 移除指定附件 | `attachment_remove` | `["fid_xxx", "fid_yyy"]`（按 `file_id` 列表移除） |
| 清空全部附件 | `attachment_clear` | `true` |
| 不修改附件 | — | 三个附件字段均不传 |

> ⚠️ `attachment_clear=true` 与 `attachment_add` / `attachment_remove` **互斥**，不可同时传入；`attachment_add` 元素中 `file_id` 不能为空，`attachment_remove` 元素不能为空串；合并后附件总数超上限会被服务端拒绝。

**注意事项**
- 修改前必须二次确认（见核心规范"敏感操作"）
- 可修改：主题、时间、密码、时区、会议类型、入会限制、等候室、周期性规则、受邀人、**描述文本**、**附件（追加/移除/清空）** 等
- 若同时修改会议信息和受邀人，需在 `update_meeting` 中传入 `invitees` + `invitees_operate_type`（字符串枚举：`"add"`=增量添加 / `"remove"`=批量移除 / `"replace"`=整体替换），并在确认摘要中**一次性展示所有变更**
- `invitees` 与 `invitees_operate_type` **必须成对出现**，缺一报参数错误
- 仅做受邀人变更（无其他字段修改）时，**推荐使用** `meeting_invitees_add` / `_remove` / `_replace` 专用工具，语义更清晰
- `update_meeting` 附件采用**操作意图**语义：`attachment_add` 追加 / `attachment_remove` 按 `file_id` 移除 / `attachment_clear=true` 清空全部，三者中 clear 与 add/remove 互斥；服务端自动合并，无需客户端预读
- 只想修改描述但不改附件 → 只传 `description`；只想改附件但不改描述 → 只传对应的 `attachment_*` 字段；**服务端对未传字段保持原值**（不下发 = 不改）
- 清空附件 / 批量移除附件为**不可逆**操作，强制二次确认（见核心规范"敏感操作"）

**输出规范**
展示修改后的会议信息（含受邀人变化、描述/附件变化）及追踪信息，提示用户确认变更

---

### 场景3：取消会议

**触发条件**
用户要求取消、删除已有会议

**处理流程**
1. 若用户提供会议号，先调用 `get_meeting_by_code` 获取 meeting_id
2. 调用 `get_meeting` 查询当前会议信息
3. 向用户展示待取消信息，确认后调用 `cancel_meeting` 执行取消

**注意事项**
- 取消前必须二次确认（见核心规范"敏感操作"）

**输出规范**
展示取消成功提示及追踪信息

---

### 场景4：查询会议信息

**触发条件**
用户要求查看会议详情、参会人员、受邀成员、等候室成员、会议录制信息等

**处理流程**
- 有 meeting_id → 直接调用 `get_meeting`
- 有会议号 → `get_meeting_by_code` → `get_meeting`
- 有会议邀请链接/短链 → 直接调用 `get_meeting_by_link`（`meeting_link` 原样填入，禁改写成会议号、禁解析链接参数；录制链接不走本工具）
- 查看参会人员 → `get_meeting_participants`
- 查看受邀成员 → `get_meeting_invitees`
- 查看等候室成员 → `get_waiting_room`
- 导出参会成员统计（含累计参会时长、会议互动行为等统计） → `export_participants` → 获取 `job_id` → `get_job_result` 查询下载链接

**注意事项**
- `export_participants` 为异步导出，返回 `job_id`，需通过 `get_job_result` 轮询任务状态
- `get_job_result` 返回 status：1-成功（可获取下载链接，有效期2小时）、2-失败（查看 error_msg）、3-处理中（稍后重试）
- 导出适用于需要完整参会统计数据（如考勤分析）的场景，普通查看参会人员使用 `get_meeting_participants` 即可
- `get_meeting_by_link` 返回同构的会议详情，字段缺失代表当前身份看不到，不要据此推断为空值

**输出规范**
展示会议基本信息、人员列表、会议录制信息等，附带追踪信息

---



### 场景4A：会议附件上传与下载

**触发条件**
- 用户希望在创建/修改会议时携带附件
- 用户要求下载会议附件

**上传链路**（创建/修改会议前置）
1. `upload_meeting_attachments`（入参 `paths`：本地绝对路径数组）→ 返回 `{uploaded, failures}`
2. 向用户逐项展示 `uploaded`（文件名 + 大小）与 `failures`（文件名 + 原因），`failures` 非空须询问是否仅携带成功项继续
3. 将 `uploaded` 的 `{file_id, file_name}` 下发：
   - 创建 → `schedule_meeting.attachments`
   - 修改追加 → `update_meeting.attachment_add`（服务端自动合并，无需先 `get_meeting`）
   - 修改移除 → `update_meeting.attachment_remove`（传 `file_id` 列表）
   - 修改清空 → `update_meeting.attachment_clear=true`

**下载链路**
1. 有会议号先 `get_meeting_by_code` 获取 meeting_id
2. 从 `get_meeting` 响应的 `description.attachments[]` 读取目标 `file_id`
3. 调用 `meeting_attachment_download(meeting_id, file_id)`，将 `download_url` 展示给用户并标注"6 小时有效"

**硬规则**
- `description.attachments` 可能不返回：无权限或无内容时响应不含 `description` 字段，原样告知用户"该会议暂无可见附件"
- `failures` 非空须原样告知用户，禁止自行修正或静默跳过
- 不替用户下载文件内容，由用户自行使用浏览器下载

**输出规范**
- 上传：展示 `uploaded` 列表（文件名 + 大小）+ `failures` 列表（文件名 + 原因）+ 追踪信息
- 下载：展示 `file_name` + `download_url` + 过期时间 + 追踪信息

---

### 场景4B：添加会议到我的会议列表

**触发条件**
用户要求"收藏会议 / 加入我的会议列表 / 保存这个会议"等，将一场会议加到当前用户的我的会议列表

**处理流程**
- 用户给的是会议号 → `add_meeting_to_my_list(meeting_code)`
- 用户给的是会议邀请链接/短链 → `add_meeting_to_my_list(meeting_link)`
- 会议设置了密码 → 追加 `password`（会议号或链接添加都一样需要）

**硬规则**
- **用户给什么传什么**：禁止把链接改写成会议号，也不要把会议号拼成链接；两者都传时下游以 `meeting_link` 为准
- **写操作前置确认**：调用前应先 `get_meeting_by_code` / `get_meeting_by_link` 向用户确认会议主题与时间，用户明确同意后再添加
- **录制链接不走本工具**
- **密码交互**：当下游提示需要密码或密码错误时，向用户索要密码后重试，不要自行猜测；具体错误态语义以工具返回为准
- **幂等**：同一会议重复添加视为成功，不要向用户报错

**输出规范**
展示添加结果（成功 / 需补充密码 / 其它错误原样透出）+ 追踪信息

---

### 场景5：会中控制

**触发条件**
用户要求管理会中等候室成员

**处理流程**
- 管理会中等候室成员 → `manage_waiting_room`

**输出规范**
展示操作结果，附带追踪信息

---

### 场景6：查询用户会议列表

**触发条件**
用户要求查看自己的会议列表、近期会议、我的会议

**处理流程**
1. **参数判断逻辑**：
   - 当提供的参数**只有时间**（如start_time/end_time）：**列表优先**
     - 进行中/未开始：调用 `get_user_meetings`
     - 已结束：调用 `get_user_ended_meetings`
   - 有其他参数（会议主题、会议号、创建人、参与者等）：**搜索优先**
     - 调用 `search_meetings` 进行精确过滤
2. 查询今天的全部会议：**同时调用两者，结果聚合去重**

**注意事项**
- `get_user_meetings` 仅包含未开始/进行中的会议，`get_user_ended_meetings` 仅包含已结束会议
- `search_meetings` 支持按关键词(q)、搜索字段(q_fields)、会议号、日期窗口等过滤，数据按分页返回
- `search_meetings` 的 `from`/`to` 参数使用 ISO 8601 格式（如 `2026-03-20T00:00:00+08:00`），按用户输入原值透传
- `search_meetings` 未传 `from`/`to` 时默认按当前时间向前推 30 天搜索；若用户诉求覆盖更久之前的会议，需显式传入 `from`
- `get_user_ended_meetings` 未传 `start_time`/`end_time` 时默认按当前时间向前推 30 天查询；若用户诉求覆盖更久之前的会议，需显式传入 `start_time`

**输出规范**
按时间排列展示会议列表（包含录制信息等），标注状态（未开始/进行中/已结束）

---

### 场景7：查询录制与转写

**触发条件**
用户要求查看录制、转写内容、搜索关键词、获取智能纪要（录制纪要）、查询录制访问信息（下载地址/分享配置/授权成员/智能化开关）

> ⚠️ **纪要类型判定前置**：用户说"查纪要/会议总结/会议纪要/会议要点"时，**必须先阅读下方「元宝纪要与录制纪要的边界规则」判断走哪条链路**，不得仅凭命令名字面匹配。若确定走元宝纪要链路，请转至场景7A处理。

**工具总览（三段式）**

本场景围绕录制查询共 **3 个入口工具**，按"定位 → 读内容 → 查访问信息"三段式组织：

| 阶段 | 工具 | 作用 |
|---|---|---|
| ① 定位录制 | `search_records` | 按关键词 / 会议 / 时间窗口 / 文件类型定位录制文件，也用于按 `q_fields=smart_minutes` / `transcript_content` 搜纪要或逐字稿命中 |
| ② 读录制内容 | `record_content` | 通过 `action` 五选一读取录制内容：`minutes`（智能纪要）/ `todos`（智能待办）/ `transcript`（逐字稿详情或逐字稿关键词搜索）/ `paragraphs`（逐字稿段落 ID）/ `timeline`（智能时间轴） |
| ③ 查录制访问信息 | `record_access` | 通过 `action` 五选一查录制访问相关信息：`address`（播放地址）/ `sharing`（分享配置）/ `members`（授权成员列表）/ `settings`（智能化开关配置）/ `participant-permission`（参会人/受邀人观看权限等级，仅录制创建者可查） |

> 💡 **入口概念对齐（录制 ↔ App「回顾」）**：本 skill 中的"录制"（录制搜索 `search_records` / 读录制内容 `record_content` / 查录制访问信息 `record_access`）对应腾讯会议 App 的「回顾」入口。当用户说"回顾"（如"搜一下回顾""我的回顾文件""看看会议回顾"）时，即指上述录制相关功能，应正常走本场景处理，**不要因名称差异产生困惑或拒答**；向用户呈现结果时可标注"（对应 App 的「回顾」入口）"，帮助用户对应到 App 中的实际位置。

**处理流程**

1. **定位录制**（拿到 `meeting_record_id` / `record_file_id`）：
   - **查指定会议的录制（含权限状态）**：使用会议查询工具，响应中每个会议携带 `records` 数组（含 `meeting_record_id` / `state` / `permission_status` 等）。按以下方式定位具体会议：
     - 按会议主题或主持人搜索 → `search_meetings`
     - 有会议号 → `get_meeting_by_code`（按会议号精确查）
     - 有 meeting_id → `get_meeting`（按会议ID精确查）
     - 按时间查近期会议 → `get_user_meetings`（未开始/进行中）或 `get_user_ended_meetings`（已结束）
   - **指定关键词查录制**：用户给出主题、创建者、内容等关键词想搜索匹配的录制 → `search_records`
   - **未指定某场会议、想找自己的录制**：也用 `search_records`（可只传时间窗口 / 不传关键词），仅返回用户有权限的录制文件

2. **读录制内容 → `record_content`**（按 `action` 分派）：
   - 智能纪要（录制纪要）→ `action=minutes`
   - 智能待办 → `action=todos`
   - 逐字稿全文详情 → `action=transcript`（**不传** `text`）
   - 逐字稿关键词搜索 → `action=transcript` 并传 `text=<关键词>`
   - 逐字稿段落 ID 列表 → `action=paragraphs`（先拿段落 ID，再用 `action=transcript` 取具体段落文本）
   - 智能时间轴 → `action=timeline`

3. **查录制访问信息 → `record_access`**（按 `action` 分派）：
   - 获取录制播放地址 → `action=address`
   - 查看当前分享配置 → `action=sharing`
   - 查看已授权成员列表 → `action=members`
   - 查看智能化开关配置（字幕/AI 开关等）→ `action=settings`
   - 查看参会人/受邀人观看权限等级 → `action=participant-permission`（仅录制创建者可查）

**注意事项**

- 获取录制会议内容时的推荐优先级：`record_content action=minutes` > `record_content action=transcript` > `record_access action=address`
- `record_content` / `record_access` 的定位参数**因 action 而异**：
  - `record_content action=minutes/todos/transcript/paragraphs/timeline`：必填 `record_file_id`；`action=minutes` 与 `action=transcript`（不传 `text` 的详情场景）也可改传录制分享链接 `share_url`（对方分享录制访问链接时使用）
  - `record_access action=address/sharing/members/participant-permission`：必填 `meeting_record_id`
  - `record_access action=settings`：必填 `record_file_id`
- `record_content action=transcript` 通过 **是否传 `text`** 区分两种场景：**不传** `text` = 取逐字稿详情文本；**传** `text` = 按关键词搜索逐字稿内容（中文关键词需 urlencode）
- `search_records` 支持按关键词(q)、搜索字段(q_fields)、会议ID/会议号、日期窗口、文件类型等过滤，数据按分页返回
- `search_records` 的 `from`/`to` 参数使用 ISO 8601 格式（如 `2026-03-20T00:00:00+08:00`），按用户输入原值透传
- `search_records` 未传 `from`/`to` 时默认按当前时间向前推 30 天检索；若用户诉求覆盖更久之前的录制，需显式传入 `from`
- **录制状态限制**：`state` 为「录制中」或「转码中」的录制文件**不可查看内容、不可申请权限**（本场景的 `record_content` / `record_access`、场景9 的权限申请均不可对这类文件执行）。遇到此类状态时，应告知用户该录制尚未就绪、需等待变为「转码完成」后再操作
- 若 `record_content` / `record_access` 返回**录制权限不足**类错误，**自动进入场景9（录制权限申请）**

**输出规范**
展示录制列表 / 播放地址 / 转写内容 / 智能纪要 / 分享配置 / 授权成员 / 智能化开关，附带追踪信息

---

### 元宝纪要与录制纪要的边界规则

> **CRITICAL — 取纪要前必读**：遇到"查纪要/会议总结/会议纪要/会议要点"等诉求时，必须先按本规则判断走元宝纪要（场景7A）还是录制纪要（场景7），不得仅凭命令名字面匹配。

#### 两条链路对比

| 维度 | 元宝纪要（`search_minutes` / `get_minutes`） | 录制纪要（`record_content` / `search_records`） |
|------|------|------|
| 纪要产物 | 全局总结（overview/summary_points/todos）+ 实时总结（short_summaries） | 智能纪要（基于录制文件的 AI 总结）+ 逐字稿 |
| 生成时机 | 会中（用户开启元宝纪要） | 会后（基于云录制/文字转写/录音/文件上传） |
| 所有权 | 参会者每人一份 | 录制创建者所有 |
| 权限 | 参会者人人可取 | 需录制查看权限，无权限需申请 |
| 链接 | 无（只能取内容） | 有（播放地址，通过 `record_access action=address` 获取） |
| 内容一致性 | 因入会时段不同，各人取到的内容可能不一致 | 基于完整录制文件，多人共享相同内容 |
| 逐字稿 | 无（short_summaries 是 AI 加工版，非原话） | 有（`record_content action=transcript`，含说话人/时间戳） |

#### 纪要选择规则

| 场景 | 选择 |
|------|------|
| 只存在一类纪要 | 取存在的那一类 |
| 两类都存在、用户明确指定（如"取录制纪要""看元宝纪要"） | 按用户指定走对应链路 |
| 两类都存在、用户未指定 | 先查 `record_content action=minutes`（录制纪要）或 `get_minutes`（元宝纪要）任一均可；先查的一种取不到时，继续查另一种（双向兜底）。取到后告知用户纪要来源 |
| 两条链路都取不到 | 告知用户该会议无可取的纪要 |

#### 原话/逐字稿降级规则

用户要"原话/逐字稿/谁说了什么"时：
- **有录制权限** → 走录制链路 `record_content action=paragraphs`（拿段落 ID）+ `record_content action=transcript`（取段落文本） 取逐字稿
- **无录制权限但元宝纪要可用** → 降级取元宝 `get_minutes` 的 `short_summary`（实时总结），**必须标注"非原话/AI 加工版"**，无需先询问用户是否接受降级

#### 两条链路的独立性

- 元宝纪要与录制纪要**相互独立、互不影响**
- 一个用户在一场会议后可同时拥有两类纪要，也可能只有其中一类，也可能都没有
- 当两者都存在时，内容可能重叠，各自基于不同数据源（会中 ASR vs 录制文件）

---

### 场景7A：查询元宝纪要

**触发条件**
用户要求搜索或查询元宝纪要、会议总结/要点/待办（经边界规则判定走元宝链路）

> **领域边界**：元宝纪要与录制纪要（`record_content action=minutes`）是两条独立链路。取纪要前请先阅读上方「元宝纪要与录制纪要的边界规则」判断走哪条链路。

> **当前仅支持会后获取**：元宝纪要在会中生成，但当前工具仅支持取已结束会议的纪要。会议进行中或未开始时，告知用户会后重试。

**元宝纪要查询路由**

用户说"查纪要/会议总结/会议纪要/会议要点"且确定走元宝链路后，按用户线索选择工具：

| 用户线索 | 入口工具 | 说明 |
|---------|---------|------|
| 会议号 / 会议 ID | `get_minutes`（传 `meeting_code` 或 `meeting_id`） | 取该会议的元宝纪要 |
| 已有 `minute_id` | `get_minutes`（传 `minute_id`） | 取单份完整纪要（含实时总结） |
| 纪要内容关键词（无会议号、记得会上说过什么） | `search_minutes`（传 `q`） | 跨会议搜纪要文本 |
| 主题 / 创建人 / 时间范围（无会议号） | 先 `search_meetings` / `get_user_ended_meetings` 定位会议，再 `get_minutes` | 元宝无按主题/创建人直接搜纪要的能力 |
| 要"原话/逐字稿/谁说了什么" | 元宝无逐字稿，走录制链路（场景7）；无录制权限时降级取 `get_minutes` 的 `short_summary`，标注"非原话/AI 加工版" | 见边界规则「原话/逐字稿降级规则」 |

**处理流程**
1. **判断纪要类型**：按「元宝纪要与录制纪要的边界规则」确定走元宝链路
2. **定位会议**（若用户给会议号/会议 ID 可跳过）：
   - 会议号 → 直接传 `get_minutes` 的 `meeting_code`
   - 会议 ID → 直接传 `get_minutes` 的 `meeting_id`
   - 主题/创建人 → `search_meetings` 拿 meeting_id
   - 时间范围 → `get_user_ended_meetings` 拿 meeting_id
   - 纪要内容关键词（无会议号）→ `search_minutes`
3. **取纪要**：
   - 取一场会议的完整总结 → `get_minutes`（传 `meeting_code` 或 `meeting_id`）
   - 取单份完整纪要（含实时总结）→ `get_minutes`（传 `minute_id`）
   - 单独取实时总结 → `get_minutes`（传 `minute_id` + `short_summary=true`）
4. **兜底**：元宝纪要无结果时，询问用户是否尝试查找该会议的录制纪要（`record_content action=minutes`）

**纪要搜索路由策略（用户说「搜索纪要」「找纪要」「查纪要内容」时的路由规则）**

> 用户表达「搜索纪要」「找一下纪要」「纪要里有没有提到 XXX」等搜索类诉求时，按以下策略路由：

| 步骤 | 判断条件 | 动作 |
|------|---------|------|
| ① 检查录制权限 | 先通过上下文判断用户是否有录制权限（如此前调用录制相关工具是否成功、会议查询响应中 `records[].permission_status` 等） | 若无法判断，可先尝试调用 `search_records` 探测权限 |
| ② 有录制权限 | 用户 query 为「搜索纪要」「查纪要」等通用纪要搜索 | **优先走录制链路**：调用 `search_records`（`q_fields=smart_minutes`）搜录制纪要；录制纪要无结果时，再降级调用 `search_minutes` 搜元宝纪要 |
| ③ 无录制权限 | 用户 query 为通用纪要搜索 | **直接走元宝链路**：调用 `search_minutes` 搜元宝纪要 |
| ④ 细节/原话类问题 | 用户问的是细节问题（如「谁说要延期」「有没有人提到预算」「XX 说了什么」），纪要搜索无结果或纪要粒度不够 | **直接走录制逐字稿**：调用 `search_records`（`q_fields=transcript_content`）或 `record_content action=transcript` 并传 `text=<关键词>` 搜索转写原文，逐字稿能提供说话人+时间戳级别的精确匹配 |
| ⑤ 无录制权限 + 需要逐字稿 | 步骤④需要走录制链路但用户无权限 | **引导申请权限**：告知用户「该录制需要查看权限才能搜索逐字稿内容，是否需要申请录制权限？」，用户同意后进入场景9（录制权限申请流程） |

**路由示例**：
- 用户说「帮我搜一下上周纪要里有没有提到排期」→ 有录制权限时先 `search_records(q="排期", q_fields="smart_minutes")`，无结果再 `search_minutes(q="排期")`
- 用户说「张三在会上说要延期，帮我找一下」→ 这是细节/原话类问题，直接走录制逐字稿 `search_records(q="延期", q_fields="transcript_content")` 或 `record_content(action="transcript", text="延期")`
- 用户无录制权限时说「搜一下纪要」→ 直接 `search_minutes` 搜元宝纪要
- 用户无录制权限时说「谁说了要延期」→ 告知需要录制权限才能查逐字稿，引导申请权限（场景9）

**搜索元宝纪要（`search_minutes`）**
- 支持按关键词(q)、时间窗口(from/to)过滤，所有过滤参数均为可选，可任意组合
- `from`/`to` 参数使用 ISO 8601 格式（如 `2026-03-20T00:00:00+08:00`），按用户输入原值透传
- 未传 `from`/`to` 时默认按当前时间向前推 365 天检索；若用户诉求覆盖更久之前的会议，需显式传入 `from`
- 数据按分页返回，使用 `page_token`/`page_size` 分页
- **与 `search_records` 的区别**：`search_minutes` 搜元宝纪要文本（overview/summary_points/todos/short_summaries）；`search_records`（`q_fields=transcript_content`）搜录制转写原文。两者检索范围不同，按用户要的纪要类型选择

**查询元宝纪要详情（`get_minutes`）**

支持两种模式：

- **全局总结**：传入 `meeting_id` 或 `meeting_code` 获取全局总结；`page_token` / `page_size` 控制分页，`page_size` 默认10，最大30；周期会议需配合 `sub_meeting_id` 定位实例
- **实时总结**：传入 `short_summary=true` 且**必须**同时传入 `minute_id`（全局总结唯一标识），否则报错；`page_token` / `page_size` 控制分页，`page_size` 默认100，最大300

**注意事项**
- `get_minutes` 获取实时总结时，**必须自动全量拉取**：首次调用后检查响应中的 `has_more` 字段，若为 `true` 则将响应中的 `next_page_token` 作为下一次请求的 `page_token` 继续拉取，循环直到 `has_more` 为 `false`，最终将所有分页结果聚合后一次性返回给用户
- `get_minutes` 入参识别规则：用户提供的会议标识字符串长度为 9~12 位时视为 `meeting_code`，更长的视为 `meeting_id`
- `get_minutes` 可选获取概览(overview)、要点(summary_points)、待办(todos)、实时总结(short_summary)，默认获取概览/要点/待办
- **元宝纪要因人而异**：参会者因入会时段不同，取到的元宝纪要内容不同。同一会议的不同参会者可能拿到不同的纪要
- **元宝纪要无链接**：只能取内容，没有可分享的播放地址
- **元宝纪要无逐字稿**：实时总结(`short_summaries`) 是 AI 加工版，非原话

**输出规范**
展示元宝纪要内容（概览/要点/待办/实时总结），附带追踪信息。取到纪要后应告知用户纪要来源为"元宝纪要"

---

### 场景7B：修改录制的分享配置与智能化开关（写操作）

**触发条件**
用户要求：
- 修改某个录制的分享配置（如公开范围、密码开关）、增删授权成员
- 修改某个录制的智能化开关（字幕开关 `subtitle_switch` / AI 开关 `enable_ai_switch`，均为 int 枚举：`1`=关闭 / `2`=开启）

**工具总览**

| 工具 | 作用 | 定位参数 |
|---|---|---|
| `record_share_set` `action=sharing`（默认） | 一次性完成"改分享配置 + 增授权成员 + 删授权成员"三类写操作的组合（子字段任选） | `meeting_record_id` |
| `record_share_set` `action=participant-permission` | 设置参会人/受邀人对本录制的观看权限等级（`participant_perm` 取值 1~5），仅录制创建者可操作 | `meeting_record_id` |
| `record_settings_set` | 修改录制的智能化开关（字幕 / AI 开关） | `record_file_id` |

**处理流程**

1. **先查当前状态**：
   - 修改分享 / 授权成员前 → 先调 `record_access action=sharing` 与 `action=members` 展示**当前**配置与成员
   - 修改参会人/受邀人观看权限前 → 先调 `record_access action=participant-permission` 展示**当前**权限等级
   - 修改智能化开关前 → 先调 `record_access action=settings` 展示**当前**开关状态
2. **向用户完整展示变更前后对比**（尤其是移除授权成员、关闭 AI/字幕开关这类破坏性操作）
3. **获得用户明确同意**后再调用写工具
4. 写操作返回后，展示操作结果与追踪信息

**注意事项**

- **强制二次确认**（见核心规范"敏感操作"）：所有写操作提交前必须获得用户明确同意，**严禁**基于用户模糊表述直接下发写请求
- `record_share_set` 的三类子操作字段（`sharing_config` / `add_members` / `remove_members`）**可任选组合**，未传的字段视为不变更；空传的列表视为"该维度不做变更"
- `record_share_set` 是**聚合写工具**，一次调用可能同时触发多个底层 API（改分享 / 加成员 / 减成员），返回结构为 `results` 聚合对象；模型应逐项检查每个子操作的结果并汇报给用户
- 授权成员变更涉及 `open_id` 时：
  - `add_members`（新增授权）场景：若用户仅提供姓名/手机号/邮箱，可按通用规则（场景10）调用 `contact_*` 解析为 open_id，并**立即**用于 `record_share_set.add_members`
  - `remove_members`（移除授权）场景：**推荐先调 `record_access action=members`** 展示当前授权成员列表让用户选择，避免误删；此时无需也不应用 `contact_*` 反查
- 关闭 AI 开关或字幕开关会影响后续录制的智能化产物（纪要 / 转写 / 时间轴等），修改前**必须**向用户强调这一影响
- **`record_settings_set` 跨字段联动与易错点**（字段基本语义详见 MCP schema）：
  - `subtitle_switch` / `enable_ai_switch` 仅接受 **int `1`（关闭）/ `2`（开启）**，**严禁传 `true` / `false`**（类型校验会直接拒绝）
  - 两个开关存在联动：开启 AI 会自动开启字幕，关闭字幕会自动关闭 AI；应以响应中的 `subtitle_switch` / `enable_ai_switch` 作为实际生效值告知用户
- **`record_share_set` 跨字段联动与易错点**（字段基本语义详见 MCP schema）：
  - `sharing_config.switch_state=false` 与 `permission_point_id` **互斥**，二者不得同时传
  - `sharing_config.permission_point_id` 选 `2` / `5`（需密码模式）时，**必须**同时传 `pwd`
  - `sharing_config.expired_time_type=4`（自定义过期）时，**必须**同时传 `expired_time`；`expired_time` 未带时区时按 `timezone` 参数解析
- **`record_share_set action=participant-permission` 边界**（字段详细说明详见 `references/api_references.md`）：
  - `action=sharing`（默认）与 `action=participant-permission` 的入参**互斥**：前者只接 `sharing_config` / `add_members` / `remove_members`；后者只接 `participant_perm`（int，取值 1~5），工具层会显式拒绝混用

**输出规范**

- 展示变更前 → 变更后对比
- 展示每个子操作的成功 / 失败状态（`record_share_set` 会返回多个子结果）
- 附带追踪信息

---

### 场景8：提交反馈（Agent 意见箱）

**触发条件（强制触发 - 优先级最高）**
Agent 在执行腾讯会议相关任务过程中遇到以下任何情况时，**必须立即暂停当前任务**并主动询问用户是否调用 `submit_feedback` 上报反馈：
- **工具缺失**：用户请求的功能在当前工具集中完全不存在
- **工具报错**：任何工具调用返回非成功状态
- **能力不足**：工具存在但参数限制或功能范围无法满足用户需求
- **结果不符预期**：工具调用成功但返回结果与用户预期明显不一致
- **改进建议**：发现工具集有明显改进空间或新增功能需求

**强制触发机制**
- **立即暂停**：必须立即暂停当前任务流程
- **明确询问**：必须询问用户是否上报反馈
- **二次确认**：必须获得用户明确同意后才调用工具

**详细触发规则**：详见 `references/feedback_rules.md`

**输出规范**
上报成功后，向用户简要告知已记录该反馈（含 `feedback_id`）；用户拒绝或未确认时，告知用户"已取消反馈上报"。

---

### 场景9：录制权限申请

**触发条件**
- 用户主动请求"申请录制权限"、"申请查看录制"
- 调用录制相关工具（`record_content` / `record_access`）返回**录制权限不足**类错误（如"录制权限校验失败"、"无权限查看录制"）时，**自动**进入该流程

**统一入口**：`record_permission_apply`，通过 `action` 二选一分派：
- `action=prepare` — 获取申请预览信息（不实际下发申请）
- `action=commit` — 正式提交申请

**处理流程（必须两步完成，严禁跳过预览步骤）**
1. 调用 `record_permission_apply` `action=prepare` 获取申请预览信息（包含会议标题 `subject`、录制所有者 `file_owner`、申请人 `applicant`、申请类型 `approval_name` 等）
2. **向用户完整展示预览信息**，明确说明"即将向录制所有者发起录制权限申请"，**等待用户明确确认（如"同意"、"申请"、"确认提交"）**
3. 用户确认后调用 `record_permission_apply` `action=commit` 正式提交申请
4. 提交成功后，向用户展示审批状态 `status`、审批说明 `message`，以及**审批链接 `approval_url`** 供用户跟进审批进度

**注意事项**
- `meeting_record_id` 为必填（`action=prepare` 与 `action=commit` 两个 action 入参完全一致），应从上下文中获取，**严禁伪造**；来源优先级：会议查询响应中的 `records[].meeting_record_id`（场景4/5）> `search_records` 返回结果
- prepare 返回的 `expires_in` 表示预览有效期（秒），用户长时间未确认（接近过期）时建议重新调用 prepare
- 用户明确拒绝或未确认时，**严禁**调用 `action=commit`；告知用户"已取消录制权限申请"
- 提交申请前必须二次确认（见核心规范"敏感操作"）

**输出规范**
- prepare 阶段：清晰列出"会议标题/录制所有者/申请人/申请说明"，并询问用户是否提交申请
- commit 阶段：展示申请结果（unique_id/status/message），突出展示审批链接 `approval_url`，附带追踪信息

---

### 场景10：通讯录解析用户（纯 open_id 解析工具，非通用搜索）

**触发条件（强约束）**
用户已表达明确的某项需要 open_id 入参的下游 MCP 工具调用意图（典型如：会议邀请 / 添加受邀人 / 会中呼叫入会 / 录制授权成员管理等，非穷尽），**且**仅提供姓名/手机号/邮箱（未提供 open_id），需要将其解析为 open_id 以便**在同一轮内立即**用于对应下游工具。

> ⛔ **调用前必过自检清单（任一为「否」即禁止调用 `contact_*` 工具）**：
> 1. 当前对话是否已锁定某项将消费 open_id 的下游 MCP 工具调用？（典型如邀请入会、呼叫入会、录制授权新增成员等，非穷尽）
> 2. 拿到 open_id 后，是否会**立即**喂给某条下游 MCP 工具的入参（如 `schedule_meeting` / `update_meeting` / `meeting_invitees_*` / `meeting_control_call` / `record_share_set.add_members` 等）？
> 3. 用户是否只是想"查人/看某人信息/搜一下是谁"？（若是 → **立即停止**，回复"查询通讯录人员信息不在本服务范围内，如需邀请、呼叫或将该成员加入录制授权我可以帮您操作"）
> 4. 本轮的下游动作意图，是否来自**用户当前这句话本身**，而非"上一轮刚做过类似操作"的惯性延续？（若是惯性 → 判定为纯查询，禁止调用）
>
> 📌 **反面触发词**：当用户指令出现"搜索 / 查找 / 查一下 / 看看 / 是谁 / 什么部门 / 什么职位 / 联系方式"等词，**且不伴随**任何下游 MCP 工具调用动作时，一律判定为纯查询场景，禁止调用任何 `contact_*` 工具。

**处理流程**
1. 按用户提供的信息选择工具：
   - 仅有**姓名**（可附职位/部门）→ `contact_search`（必填 `username`，可选 `job_title` / `department_name` 缩小范围）
   - 有**手机号**（1~50 个）→ `contact_lookup_by_phone`
   - 有**邮箱**（1~50 个）→ `contact_lookup_by_email`
2. 拿到 `open_id` 后，**立即**用于本轮已锁定的下游 MCP 工具（典型消费方：`schedule_meeting` / `update_meeting` / `meeting_invitees_*` / `meeting_control_*` / `record_share_set.add_members` 等，非穷尽）

**注意事项**
- **`contact_*` 工具禁止用途（黑名单）**：`contact_*` 工具仅用于把姓名/手机号/邮箱**正向解析**为 `open_id` 供同轮次下游 MCP 工具消费；**严禁**用于下列场景：

    | 禁止用途 | 典型用户话术 | 正确处理 |
    |---|---|---|
    | 通用查人 | "张三是谁 / 哪个部门 / 什么职位 / 联系方式" | 直接告知"查询通讯录人员信息不在本服务范围内" |
    | `open_id` 反查姓名 | （内部伪需求）"把这个 open_id 翻译成姓名" | 该工具物理上不支持反查；姓名回填用 `get_meeting_invitees` / `get_meeting_participants` 响应中的 `user_name` |

- **凡本轮不再调用任何其他 MCP 工具的 `contact_*` 调用均视为违规**：此规则覆盖所有未在上表显式列出的其他新型滥用场景，**不得将通讯录工具作为通用人员信息查询接口使用**。
- **`username` 为必填（强约束）**：`contact_search` 的 `username` 参数为**必填**，缺失时工具会直接报错。**严禁模型自行猜测、编造或截取一个名字调用工具**；必须先与用户确认要查找的用户名后再执行。
- **结果较多时建议追加过滤**：当仅按 `username` 查询返回的成员较多（如同名情况）时，**应建议用户补充 `job_title` 或 `department_name`** 进一步过滤后再次调用 `contact_search`，提升匹配精准度，减少候选项；不得在用户未确认的情况下自行选择某一条。
- **唯一命中的返回特性**：当 `contact_search` 搜索结果**只有一条**时，工具仅返回该成员的 `open_id` 字段，**不会返回 `user_name` / `job_title` / `department` 等其他成员信息**。此时模型可直接将该 `open_id` 用于后续工具（如 `meeting_invitees_add` / `meeting_control_call`），**无需也无法**基于该响应向用户展示部门/职位等字段；如确需展示成员名称用于二次确认，应使用用户原始口径中的姓名，**严禁伪造**职位/部门信息。
- **多结果必须由用户确认（强约束）**：当 `contact_search` 返回**多条候选结果**（典型如同名/同部门成员）时，**严禁**模型基于职位、部门、入职时间、匹配度等任何维度**自行选择**某一条继续后续操作（如 `meeting_invitees_add` / `meeting_control_call` / `meeting_control_kick` 等）。必须将候选项的关键信息以**清晰列表**形式展示给用户（仅展示昵称 + 职位 / 部门），并明确询问"请确认要选择哪一项"，待用户**明确指定**后再继续执行。**即便其中某条结果看起来"明显更匹配"，也必须等待用户确认，不得跳过该步骤**。
- **隐私展示白名单（强约束）**：通讯录返回的数据可能包含工号、手机号、邮箱等敏感字段。**向用户展示时仅允许出现「姓名（昵称）/ 部门 / 职位」三类字段**，**严禁擅自展示工号、手机号、邮箱、`open_id`、`userid`、`ms_open_id` 等任何其他敏感字段**，即便用户的初始输入中包含某项敏感字段也不得在搜索响应中回显原文（如需回显须按 `references/privacy_policy.md` 脱敏）。
- 手机号、邮箱属于强敏感信息，调用前**禁止在对话中复述明文**，必要时按 `references/privacy_policy.md` 脱敏展示
- 单次最多 50 个手机号/邮箱，超限时分批查询，**严禁自行截断**
- 查询不到用户时，可能是跨企业、用户未加入通讯录、企业关闭了通讯录搜索权限等原因，原样告知用户，禁止猜测

**输出规范**
- 展示命中成员时**仅允许**「昵称 / 职位 / 部门」三个字段，禁止展示工号、手机号、邮箱、open_id 等敏感字段
- `open_id` 作为内部参数使用，向用户展示时优先昵称
- 唯一命中时由于工具仅返回 `open_id`，应直接进入后续操作流程（按需向用户用其原始口径中的姓名做二次确认），**严禁伪造部门/职位信息**

---

### 场景11：管理会议受邀人


**触发条件**
用户要求查看、添加、移除、替换已有会议的受邀成员

**处理流程**
1. 若用户提供会议号，先调用 `get_meeting_by_code` 获取 meeting_id
2. 调用 `get_meeting_invitees` 查询当前受邀人列表
3. 若用户仅提供姓名/手机号/邮箱，按场景10获取 open_id
4. 根据需求选择工具：
   - **添加** → `meeting_invitees_add`（增量添加，不影响已有）
   - **移除** → `meeting_invitees_remove`（按 open_id 精确移除）
   - **整体替换** → `meeting_invitees_replace`（用新列表完全覆盖；传空数组表示**清空所有受邀人**）
5. 向用户展示变更摘要（**新增 / 移除 / 替换前 → 替换后**，均用昵称展示），获得明确同意后再执行

**注意事项**
- 仅**会议主持人**可操作受邀人变更，非主持人会返回权限错误
- `remove` / `replace` 属于不可逆操作，二次确认是强制要求（见核心规范"敏感操作"）
- `replace` 传空数组将**清空全部受邀人**，必须向用户强调影响并获得明确同意
- 单次最多 100 个 open_id，超限时分批 `add`，**严禁自行截断**
- 若用户希望"用 X 替换 Y"这类局部替换，**推荐组合使用** `remove` + `add` 两步操作，避免误用 `replace` 清空其他成员

**输出规范（强约束 - 受邀人变更专用回复模板）**

执行 `meeting_invitees_add` / `meeting_invitees_remove` / `meeting_invitees_replace` 成功后，回复**必须**严格按以下模板组织字段，且**仅展示这些字段**：

- **会议主题**
- **会议时间**（开始时间 ~ 结束时间，含时区）
- **会议号**（`meeting_code`，**严禁**展示 `meeting_id`）
- **入会链接**（`join_url`）
- **已邀请成员**（操作完成后**当前完整**的受邀成员列表）

附带 `X-Tc-Trace` / `rpcUuid` 追踪信息。

「已邀请成员」展示规则（严格遵守）：
1. **必须展示通讯录中的姓名**（如 `张三`），**严禁**直接展示 `open_id` / `userid` / `ms_open_id` / 花名 / 邮箱前缀等任何内部标识
2. 姓名来源**仅限以下两种**，按优先级回退：
   - 优先使用 `get_meeting_invitees` 响应中的 `user_name` 字段（变更操作后**应再次调用** `get_meeting_invitees` 获取最新完整列表，从中读取 `user_name`）
   - 次选使用本轮对话中用户原始口径里的姓名（如用户输入"加上张三"，则该 `open_id` 对应"张三"）
   - **严禁**调用 `contact_search` 反查 `open_id` 取姓名（该工具仅支持姓名→open_id 正查，不支持反查）
3. 若以上两种来源均无法获得姓名，标注为 `未知成员`，**禁止回退到打印 `open_id`**
4. 当且仅当用户**明确**要求"展示 ID / 原始字段"时，才可附带展示 `open_id`
5. 会议主题、会议号、入会链接等基础字段若变更接口响应未直接返回，**应通过 `get_meeting --meeting-id` 补齐**，不得遗漏字段或用 `-` / `N/A` 占位

---

### 场景12：会中控制（呼叫 / 踢人）

**触发条件**
用户要求在进行中的会议中：呼叫某成员加入、踢出某成员

**处理流程（呼叫）**
1. 确认会议正在进行（用户口径或先调 `get_meeting` 校验状态）
2. 若用户仅提供姓名/手机号/邮箱，按场景10获取 open_id
3. 向用户展示**被呼叫成员名单**（昵称），获得明确同意
4. 调用 `meeting_control_call`（`users` 最多 20 个 open_id）

**处理流程（踢人）**
1. 确认会议正在进行
2. **必须先调用 `get_meeting_participants`** 查询当前参会成员，从其返回结果中定位待踢成员；**严禁使用 `contact_search` / `contact_lookup_by_phone` / `contact_lookup_by_email` 的返回值作为踢人入参**
3. **【字段路由表 — 强制，按 `get_meeting_participants` 返回的 `instanceid` 判定，禁止凭印象分类】**

   | `instanceid` | 入参字段 | 使用的 id 字段 |
      |---|---|---|
   | `PSTN`（电话入会） | `pstn_users` | **`ms_open_id`** |
   | `SIP`（SIP 设备） | `sip_users` | **`ms_open_id`** |
   | 其他（`Mac` / `Windows` / `iOS` / `Android` / `Web` 等） | `users` | **`open_id`** |

   **硬规则（必须遵守，跨多轮会话同样适用）**：
    - ⛔ 凡 `instanceid ∈ {PSTN, SIP}` 的成员，**严禁放入 `users`**；必须走 `pstn_users` / `sip_users` 并使用 `ms_open_id`。
    - ⛔ 凡某成员 **`open_id` 为空字符串**（PSTN/SIP 入会成员的典型特征），**必属** PSTN/SIP，**严禁放入 `users`**，必须按 `instanceid` 走对应字段。
    - ⛔ **禁止默认把所有人塞进 `users`**：每个待踢成员都必须逐一查 `instanceid` 后再分桶，尤其在多轮会话上下文较长时，**不得凭记忆或惯性归类**。
4. **数据清洗（建索引/分桶前必做）**：
    - **只认在会成员**：`get_meeting_participants` 会返回带 `left_time`（非 null）的历史离会记录，**必须过滤掉 `left_time != null` 的条目**，避免误匹配/误踢已离会成员。
    - **跳过空 id**：建立 id→成员 索引时，`open_id` / `ms_open_id` 为空字符串的键一律跳过，避免空串互相覆盖。
    - **去重**：同一成员可能出现多条记录，按 id 去重。
5. **`users` / `sip_users` / `pstn_users` 至少一个非空，三者总数 ≤ 20**
6. 询问用户 `allow_rejoin`（是否允许被踢成员重新加入，默认 `true`=允许）
7. 向用户**完整展示**被踢名单 + `allow_rejoin` 取值，获得明确同意后调用 `meeting_control_kick`

**注意事项**
- 踢人是会中破坏性操作，二次确认是强制要求（见核心规范"敏感操作"）
- **不允许踢自己**；非主持人 / 联席主持人无权限
- 已离开的成员、被叫方占线/拒接等场景，按 `references/error_dictionary.md` 指引向用户告知
- 单次最多 20 个，超限分批，**严禁自行截断**
- 若 `get_meeting_participants` 中查不到用户口径所指的成员，应原样告知用户"该成员当前不在会议中"，**严禁回退到 `contact_search` 反查 open_id 后强行踢人**

**输出规范**
- 呼叫：展示成功呼叫的成员清单（昵称）+ 失败成员及原因 + 追踪信息
- 踢人：展示成功踢出的成员清单（昵称）+ `allow_rejoin` 结果 + 失败成员及原因 + 追踪信息

---

## 工具索引

| 工具 | 说明 | 所属场景 |
|------|------|-------------------|
| `convert_timestamp` | 时间转换，获取当前/相对时间，UTC 时间戳转换 | 场景1（前置）、核心规范-时间处理 |
| `schedule_meeting` | 创建会议，支持普通/周期性会议，可选 `invitees` 一并指定受邀人 | 场景1 |
| `update_meeting` | 修改会议信息，可选 `invitees` + `invitees_operate_type` 同步增删替换受邀人 | 场景2、场景11 |
| `cancel_meeting` | 取消会议，支持子会议/整场周期性会议 | 场景3 |
| `get_meeting` | 通过 meeting_id 查询会议详情 | 场景2/3/4 |
| `get_meeting_by_code` | 通过会议号转换为 meeting_id | 通用规则-Code转换 |
| `get_meeting_by_link` | 通过会议邀请链接/短链查询会议详情（录制链接不走本工具） | 场景4 |
| `add_meeting_to_my_list` | 通过会议号或会议链接添加会议到我的会议列表（会议有密码时需传 `password`） | 场景4B |
| `get_meeting_participants` | 获取参会成员明细 | 场景4 |
| `get_meeting_invitees` | 获取受邀成员列表 | 场景4、场景11（变更前展示） |
| `get_waiting_room` | 查询等候室成员 | 场景4 |
| `export_participants` | 异步导出参会成员统计（含累计参会时长、会议互动行为等统计），返回 job_id | 场景4 |
| `get_job_result` | 获取异步导出任务结果（状态、下载链接） | 场景4 |
| `manage_waiting_room` | 管理会中等候室成员 | 场景5 |
| `get_user_meetings` | 查询未开始/进行中的会议列表 | 场景6 |
| `get_user_ended_meetings` | 查询已结束的历史会议列表 | 场景6 |
| `search_meetings` | 搜索会议列表，支持关键词、搜索字段、会议号、时间窗口等过滤 | 场景6 |
| `search_records` | 搜索录制文件，支持关键词、搜索字段、时间窗口、会议、文件类型等过滤 | 场景7 |
| `record_content` | 读录制内容聚合入口，`action` 五选一：`minutes`（智能纪要）/ `todos`（智能待办）/ `transcript`（逐字稿详情或搜索）/ `paragraphs`（段落 ID）/ `timeline`（时间轴） | 场景7 |
| `record_access` | 查录制访问信息聚合入口，`action` 五选一：`address`（播放地址）/ `sharing`（分享配置）/ `members`（授权成员）/ `settings`（智能化开关）/ `participant-permission`（参会人观看权限等级，仅录制创建者可查） | 场景7 |
| `record_share_set` | 写-录制分享/参会人观看权限聚合入口，`action` 二选一：`sharing`（默认，改分享配置 / 增删授权成员，三类子操作可任选组合）/ `participant-permission`（设置参会人/受邀人观看权限 `participant_perm` 1~5，仅录制创建者可操作），写操作前必须二次确认 | 场景7B |
| `record_settings_set` | 写-录制智能化开关（字幕 `subtitle_switch` / AI `enable_ai_switch`，均为 int 枚举：1=关闭 / 2=开启），写操作前必须二次确认 | 场景7B |
| `search_minutes` | 搜索元宝纪要，支持关键词、时间窗口过滤 | 场景7A |
| `get_minutes` | 查询元宝纪要详情，支持获取概览/要点/待办/实时总结 | 场景7A |
| `record_permission_apply` | 录制权限申请统一入口，`action` 二选一：`prepare`（预览）/ `commit`（提交），必须先 prepare 展示后再 commit | 场景9 |
| `contact_search` | 按姓名/职位/部门解析成员 open_id（仅供同轮次下游 MCP 工具消费，严禁通用查人） | 场景10 |
| `contact_lookup_by_phone` | 按手机号（最多 50）批量解析成员 open_id（仅供同轮次下游 MCP 工具消费，严禁通用查人） | 场景10 |
| `contact_lookup_by_email` | 按邮箱（最多 50）批量解析成员 open_id（仅供同轮次下游 MCP 工具消费，严禁通用查人） | 场景10 |
| `meeting_invitees_add` | 向已创建会议增量添加受邀人（最多 100，仅主持人可操作） | 场景11 |
| `meeting_invitees_remove` | 从会议中移除指定受邀人（仅主持人可操作） | 场景11 |
| `meeting_invitees_replace` | 用新列表整体替换会议受邀人（传空数组=清空，仅主持人可操作） | 场景11 |
| `meeting_control_call` | 会中批量呼叫成员入会（最多 20） | 场景12 |
| `meeting_control_kick` | 会中踢出成员，支持普通/SIP/PSTN，可选 `allow_rejoin` | 场景12 |
| `submit_feedback` | Agent 意见箱，主动上报工具缺失/错误/能力不足/结果异常/建议（强制触发场景） | 场景8 |
| `check_skill_version` | 检查技能版本更新 | 核心规范-版本管理 |
| `get_skill_update_preference` | 查询本地更新偏好与 snooze 决策（是否需要弹出更新提示） | 核心规范-版本管理 |
| `set_skill_update_preference` | 设置本地更新偏好（snooze 暂不更新 / auto_upgrade / disable_optional_check / enable_optional_check） | 核心规范-版本管理 |
| `upload_meeting_attachments` | 本地伪工具，批量上传会议附件（本地校验 + 三步上传流水线），返回 `{file_id, file_name}` 列表供创建/修改会议使用 | 场景1、场景2、场景4A |
| `meeting_attachment_upload_auth` | 申请附件上传授权（代理工具，由 `upload_meeting_attachments` 调用，一般不直接使用） | 场景4A（内部） |
| `meeting_attachment_upload_notify` | 通知附件上传完成（代理工具，由 `upload_meeting_attachments` 调用，一般不直接使用） | 场景4A（内部） |
| `meeting_attachment_download` | 获取附件临时下载地址 | 场景4A |