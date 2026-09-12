# 三层日志相关表结构

核对日期：2026-09-12。来源：当前开发 PostgreSQL public schema 的只读系统目录查询；未读取业务内容、未修改数据库。

本文件整理当前结构，不提出 schema 变更。前 11 张为核心表，后 4 张为调用上下文辅助表。

## 页面与数据来源

| 页面 | 来源 |
|---|---|
| 任务列表 | application_run_log_tasks |
| 多成员任务运行详情 | application_run_log_tasks.user_input / final_output，经后端组装 |
| 单成员运行详情 | application_run_conversation_message_items |
| 对话日志节点树 | application_run_trace_nodes + application_run_trace_node_contents |
| 投影就绪情况 | application_run_trace_projection_statuses |

## 关系边界

- application_run_log_tasks.id 复用任务 anchor 的运行 ID，并外键引用 application_run_log_summaries.flow_run_id。
- member_run_ids 是 uuid[]，不是独立任务成员关系表，也没有对数组元素逐个设置外键。
- parent_task_run_id 的数据库外键指向 flow_runs.id；其业务语义是父任务 anchor。
- summaries.log_task_run_id 指向任务 anchor；flow_run_id 指向本次运行。
- trace_nodes.parent_trace_node_id 构成展示树；source_flow_run_id / source_trace_node_id 指向跨运行来源。不是所有 trace 节点都是一次 node_runs 执行。
- callback_tasks.node_run_id 表达回调的执行归属；客户端工具事实也可从原生消息投影进入 trace。
- task.status、task.outcome、trace_projection_statuses.status 分别为任务执行状态、回答观察结果、投影构建状态。
- 调用次数：summaries.invocation_count 为 generate 调用贡献 1；compaction_count 为 compact 调用贡献 1，task 层求和。
- unique_node_count 在任务层对成员求和，不代表跨成员去重后的 node_id 数量。

## 表清单

| 表 | 职责 |
|---|---|
| application_conversations | 日志会话身份；一条会话可关联多个任务。 |
| application_run_log_tasks | 任务级物理投影；第一层列表，也是多次调用任务第二层输入与最终回答的来源。 |
| application_run_log_summaries | 单次运行摘要投影；任务统计的汇总输入。 |
| application_run_conversation_message_items | 单次运行的消息投影；保存系统、用户、助手等消息及原生消息。 |
| application_run_trace_nodes | 第三层展示树的节点投影；包括真实执行节点和 Tools、Rounds、Agents 等分组。 |
| application_run_trace_node_contents | trace 节点内容投影，与 trace 节点按 trace_node_id 关联。 |
| application_run_trace_projection_statuses | trace 投影构建状态、版本、水位与错误；不是业务运行状态。 |
| flow_runs | 单次工作流运行事实；包含输入、输出、错误与日志身份上下文。 |
| node_runs | 节点执行事实；同一工作流节点可多次执行。 |
| flow_run_callback_tasks | 运行时回调任务；绑定具体运行和节点，保存回调请求与响应。不是所有客户端工具调用都必然有该表记录。 |
| flow_run_events | 运行事件事实；通过 sequence 保存运行内事件顺序。 |
| runtime_spans | 细粒度执行 span；支持父子 span 和具体调用身份。 |
| runtime_context_projections | 运行上下文版本及其来源、压缩、输入引用。 |
| runtime_canonical_contents | 按应用与内容哈希去重的不可变 JSON 内容。 |
| runtime_invocation_context_bindings | 将调用 span 绑定到实际使用的上下文版本。 |

## application_conversations

日志会话身份；一条会话可关联多个任务。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| external_conversation_id | text | 是 | — |
| external_user | text | 否 | — |
| api_key_id | uuid | 否 | — |
| title | text | 否 | — |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |
| client_protocol | text | 否 | — |
| client_thread_id | text | 否 | — |

### 约束

```sql
FOREIGN KEY (api_key_id) REFERENCES api_keys(id) ON DELETE SET NULL;
UNIQUE (application_id, api_key_id, external_user, external_conversation_id);
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
NOT NULL created_at;
NOT NULL external_conversation_id;
NOT NULL id;
PRIMARY KEY (id);
FOREIGN KEY (scope_id) REFERENCES workspaces(id) ON DELETE CASCADE;
NOT NULL scope_id;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_conversations_application_id_api_key_id_externa_key ON public.application_conversations USING btree (application_id, api_key_id, external_user, external_conversation_id);
CREATE UNIQUE INDEX application_conversations_pkey ON public.application_conversations USING btree (id);
CREATE INDEX application_conversations_api_key_idx ON public.application_conversations USING btree (api_key_id, created_at DESC, id DESC);
CREATE INDEX application_conversations_application_idx ON public.application_conversations USING btree (application_id, created_at DESC, id DESC);
CREATE INDEX application_conversations_external_id_idx ON public.application_conversations USING btree (external_conversation_id, created_at DESC, id DESC);
CREATE INDEX application_conversations_external_user_idx ON public.application_conversations USING btree (external_user, created_at DESC, id DESC);
CREATE INDEX application_conversations_scope_created_idx ON public.application_conversations USING btree (scope_id, created_at DESC, id DESC);
CREATE UNIQUE INDEX application_conversations_client_identity ON public.application_conversations USING btree (application_id, api_key_id, COALESCE(external_user, ''::text), client_protocol, client_thread_id) WHERE (client_thread_id IS NOT NULL);
```

## application_run_log_tasks

任务级物理投影；第一层列表，也是多次调用任务第二层输入与最终回答的来源。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| member_run_ids | uuid[] | 是 | — |
| parent_task_run_id | uuid | 否 | — |
| is_root | boolean | 否 | [生成列] (parent_task_run_id IS NULL) |
| log_conversation_id | uuid | 否 | — |
| client_thread_id | text | 否 | — |
| client_turn_id | text | 否 | — |
| subagent_kind | text | 否 | — |
| run_mode | text | 是 | — |
| status | text | 是 | — |
| outcome | text | 是 | — |
| user_input | text | 否 | — |
| final_output | text | 否 | — |
| final_output_run_id | uuid | 否 | — |
| target_node_id | text | 否 | — |
| title | text | 是 | — |
| external_user | text | 否 | — |
| created_by | uuid | 否 | — |
| authorized_account | text | 否 | — |
| api_key_id | uuid | 否 | — |
| api_key_name_snapshot | text | 否 | — |
| publication_version_id | uuid | 否 | — |
| external_conversation_id | text | 否 | — |
| external_trace_id | text | 否 | — |
| compatibility_mode | text | 否 | — |
| idempotency_key | text | 否 | — |
| call_kind | text | 是 | — |
| invocation_count | bigint | 是 | 0 |
| compaction_count | bigint | 是 | 0 |
| total_tokens | bigint | 否 | — |
| input_tokens | bigint | 否 | — |
| output_tokens | bigint | 否 | — |
| input_cache_hit_tokens | bigint | 否 | — |
| input_cache_hit_rate | double precision | 否 | — |
| unique_node_count | bigint | 是 | 0 |
| tool_callback_count | bigint | 是 | 0 |
| started_at | timestamp with time zone | 是 | — |
| finished_at | timestamp with time zone | 否 | — |
| created_at | timestamp with time zone | 是 | — |
| updated_at | timestamp with time zone | 是 | — |

### 约束

```sql
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
NOT NULL call_kind;
NOT NULL compaction_count;
NOT NULL created_at;
FOREIGN KEY (final_output_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
FOREIGN KEY (id) REFERENCES application_run_log_summaries(flow_run_id) ON DELETE CASCADE;
NOT NULL id;
NOT NULL invocation_count;
FOREIGN KEY (log_conversation_id) REFERENCES application_conversations(id) ON DELETE SET NULL;
CHECK ((cardinality(member_run_ids) >= 1));
NOT NULL member_run_ids;
CHECK ((outcome = ANY (ARRAY['final_answer_observed'::text, 'in_progress'::text, 'no_final_answer'::text])));
NOT NULL outcome;
FOREIGN KEY (parent_task_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
PRIMARY KEY (id);
NOT NULL run_mode;
FOREIGN KEY (scope_id) REFERENCES workspaces(id) ON DELETE CASCADE;
NOT NULL scope_id;
NOT NULL started_at;
NOT NULL status;
NOT NULL title;
NOT NULL tool_callback_count;
NOT NULL unique_node_count;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_log_tasks_pkey ON public.application_run_log_tasks USING btree (id);
CREATE INDEX application_run_log_tasks_root_page ON public.application_run_log_tasks USING btree (application_id, is_root, created_at DESC, id DESC);
CREATE INDEX application_run_log_tasks_started ON public.application_run_log_tasks USING btree (application_id, is_root, started_at DESC, id DESC);
CREATE INDEX application_run_log_tasks_parent ON public.application_run_log_tasks USING btree (parent_task_run_id) WHERE (parent_task_run_id IS NOT NULL);
CREATE INDEX application_run_log_tasks_scope ON public.application_run_log_tasks USING btree (scope_id, created_at DESC);
```

## application_run_log_summaries

单次运行摘要投影；任务统计的汇总输入。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| flow_run_id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| run_mode | text | 是 | — |
| status | text | 是 | — |
| target_node_id | text | 否 | — |
| title | text | 是 | — |
| input_payload | jsonb | 是 | '{}'::jsonb |
| external_user | text | 否 | — |
| authorized_account | text | 否 | — |
| api_key_id | uuid | 否 | — |
| publication_version_id | uuid | 否 | — |
| external_conversation_id | text | 否 | — |
| external_trace_id | text | 否 | — |
| compatibility_mode | text | 否 | — |
| idempotency_key | text | 否 | — |
| total_tokens | bigint | 否 | — |
| unique_node_count | bigint | 是 | 0 |
| tool_callback_count | bigint | 是 | 0 |
| started_at | timestamp with time zone | 是 | — |
| finished_at | timestamp with time zone | 否 | — |
| created_at | timestamp with time zone | 是 | — |
| updated_at | timestamp with time zone | 是 | — |
| log_created_at | timestamp with time zone | 是 | now() |
| log_updated_at | timestamp with time zone | 是 | now() |
| api_key_name_snapshot | text | 否 | — |
| scope_id | uuid | 是 | — |
| id | uuid | 否 | [生成列] flow_run_id |
| input_tokens | bigint | 否 | — |
| output_tokens | bigint | 否 | — |
| input_cache_hit_tokens | bigint | 否 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |
| input_cache_hit_rate | double precision | 否 | — |
| log_conversation_id | uuid | 否 | — |
| log_task_run_id | uuid | 否 | — |
| parent_run_id | uuid | 否 | — |
| caused_by_run_id | uuid | 否 | — |
| call_kind | text | 是 | 'generate'::text |
| invocation_count | bigint | 否 | [生成列] 
CASE
    WHEN (call_kind = 'generate'::text) THEN 1
    ELSE 0
END |
| compaction_count | bigint | 否 | [生成列] 
CASE
    WHEN (call_kind = 'compact'::text) THEN 1
    ELSE 0
END |

### 约束

```sql
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
CHECK ((call_kind = ANY (ARRAY['generate'::text, 'compact'::text, 'count_tokens'::text])));
NOT NULL call_kind;
FOREIGN KEY (caused_by_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
NOT NULL input_payload;
FOREIGN KEY (log_conversation_id) REFERENCES application_conversations(id) ON DELETE SET NULL;
NOT NULL log_created_at;
FOREIGN KEY (log_task_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
NOT NULL log_updated_at;
FOREIGN KEY (parent_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
PRIMARY KEY (flow_run_id);
NOT NULL run_mode;
NOT NULL scope_id;
NOT NULL started_at;
CHECK ((status = ANY (ARRAY['queued'::text, 'running'::text, 'waiting_callback'::text, 'waiting_human'::text, 'paused'::text, 'succeeded'::text, 'incomplete'::text, 'failed'::text, 'cancelled'::text])));
NOT NULL status;
NOT NULL title;
NOT NULL tool_callback_count;
NOT NULL unique_node_count;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_log_summaries_pkey ON public.application_run_log_summaries USING btree (flow_run_id);
CREATE INDEX application_run_log_summaries_created_idx ON public.application_run_log_summaries USING btree (application_id, created_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_summaries_finished_idx ON public.application_run_log_summaries USING btree (application_id, finished_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_summaries_scope_application_idx ON public.application_run_log_summaries USING btree (scope_id, application_id, created_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_summaries_scope_created_id_idx ON public.application_run_log_summaries USING btree (scope_id, created_at, id);
CREATE INDEX application_run_log_summaries_scope_created_idx ON public.application_run_log_summaries USING btree (scope_id, created_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_summaries_started_idx ON public.application_run_log_summaries USING btree (application_id, started_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_summaries_updated_idx ON public.application_run_log_summaries USING btree (application_id, updated_at DESC, flow_run_id DESC);
CREATE INDEX application_run_log_task_page ON public.application_run_log_summaries USING btree (application_id, log_task_run_id, created_at, flow_run_id);
CREATE INDEX application_run_log_conversation_page ON public.application_run_log_summaries USING btree (log_conversation_id, created_at, flow_run_id);
```

## application_run_conversation_message_items

单次运行的消息投影；保存系统、用户、助手等消息及原生消息。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| display_sequence | bigint | 是 | — |
| source_kind | text | 是 | — |
| role | text | 否 | — |
| content | text | 否 | — |
| query | text | 否 | — |
| model | text | 否 | — |
| answer | text | 否 | — |
| detail_run_id | uuid | 否 | — |
| can_open_detail | boolean | 是 | — |
| is_current | boolean | 是 | — |
| status | text | 是 | — |
| started_at | timestamp with time zone | 是 | — |
| finished_at | timestamp with time zone | 否 | — |
| projection_version | integer | 是 | 1 |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| native_message | jsonb | 否 | — |
| log_conversation_id | uuid | 否 | — |
| source_item_key | text | 否 | — |

### 约束

```sql
UNIQUE (flow_run_id, projection_version, display_sequence);
NOT NULL projection_version;
NOT NULL display_sequence;
NOT NULL can_open_detail;
FOREIGN KEY (log_conversation_id) REFERENCES application_conversations(id) ON DELETE SET NULL;
CHECK ((projection_version >= 1));
NOT NULL application_id;
CHECK ((display_sequence >= 0));
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL created_at;
FOREIGN KEY (detail_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
NOT NULL id;
NOT NULL is_current;
CHECK (((native_message IS NULL) OR (jsonb_typeof(native_message) = 'object'::text)));
PRIMARY KEY (id);
FOREIGN KEY (scope_id) REFERENCES workspaces(id) ON DELETE CASCADE;
NOT NULL scope_id;
CHECK ((source_kind = ANY (ARRAY['imported_context'::text, 'current_run'::text])));
NOT NULL source_kind;
NOT NULL started_at;
NOT NULL status;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_conversation__flow_run_id_projection_versio_key ON public.application_run_conversation_message_items USING btree (flow_run_id, projection_version, display_sequence);
CREATE UNIQUE INDEX application_run_conversation_message_items_pkey ON public.application_run_conversation_message_items USING btree (id);
CREATE INDEX application_run_conversation_message_items_run_sequence_idx ON public.application_run_conversation_message_items USING btree (application_id, flow_run_id, projection_version, display_sequence, id);
CREATE INDEX application_run_conversation_message_items_scope_created_id_idx ON public.application_run_conversation_message_items USING btree (scope_id, created_at, id);
CREATE UNIQUE INDEX application_run_message_source_key ON public.application_run_conversation_message_items USING btree (log_conversation_id, source_item_key) WHERE ((source_item_key IS NOT NULL) AND (log_conversation_id IS NOT NULL));
```

## application_run_trace_nodes

第三层展示树的节点投影；包括真实执行节点和 Tools、Rounds、Agents 等分组。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| trace_node_id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| parent_trace_node_id | uuid | 否 | — |
| stable_locator | text | 是 | — |
| node_kind | text | 是 | — |
| owner_kind | text | 否 | — |
| owner_id | text | 否 | — |
| order_key | text | 是 | — |
| node_id | text | 否 | — |
| node_type | text | 否 | — |
| node_alias | text | 是 | — |
| status | text | 是 | — |
| started_at | timestamp with time zone | 是 | — |
| finished_at | timestamp with time zone | 否 | — |
| duration_ms | bigint | 否 | — |
| metrics_payload | jsonb | 是 | '{}'::jsonb |
| has_children | boolean | 是 | false |
| child_count | bigint | 是 | 0 |
| has_content | boolean | 是 | false |
| content_ref | text | 否 | — |
| projection_version | integer | 是 | — |
| source_watermark | text | 是 | — |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| node_mode | text | 否 | — |
| id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |
| source_flow_run_id | uuid | 否 | — |
| source_trace_node_id | uuid | 否 | — |
| parent_callback_task_id | uuid | 否 | — |
| parent_tool_call_id | text | 否 | — |
| trace_relation_kind | text | 否 | — |

### 约束

```sql
CHECK ((child_count >= 0));
NOT NULL child_count;
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
NOT NULL has_children;
NOT NULL has_content;
NOT NULL id;
NOT NULL metrics_payload;
NOT NULL node_alias;
NOT NULL node_kind;
NOT NULL order_key;
FOREIGN KEY (parent_trace_node_id) REFERENCES application_run_trace_nodes(trace_node_id) ON DELETE CASCADE DEFERRABLE INITIALLY DEFERRED;
PRIMARY KEY (trace_node_id);
CHECK ((projection_version > 0));
NOT NULL projection_version;
NOT NULL scope_id;
FOREIGN KEY (source_flow_run_id) REFERENCES flow_runs(id) ON DELETE SET NULL;
NOT NULL source_watermark;
NOT NULL stable_locator;
NOT NULL started_at;
NOT NULL status;
NOT NULL trace_node_id;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_trace_nodes_pkey ON public.application_run_trace_nodes USING btree (trace_node_id);
CREATE INDEX application_run_trace_nodes_children_idx ON public.application_run_trace_nodes USING btree (flow_run_id, parent_trace_node_id, order_key, trace_node_id);
CREATE INDEX application_run_trace_nodes_owner_idx ON public.application_run_trace_nodes USING btree (flow_run_id, owner_kind, owner_id);
CREATE INDEX application_run_trace_nodes_projection_idx ON public.application_run_trace_nodes USING btree (flow_run_id, projection_version, source_watermark);
CREATE INDEX application_run_trace_nodes_scope_created_id_idx ON public.application_run_trace_nodes USING btree (scope_id, created_at, id);
CREATE INDEX application_run_trace_nodes_scope_flow_owner_idx ON public.application_run_trace_nodes USING btree (scope_id, flow_run_id, owner_kind, owner_id);
CREATE INDEX application_run_trace_nodes_scope_flow_parent_order_idx ON public.application_run_trace_nodes USING btree (scope_id, flow_run_id, parent_trace_node_id, order_key, trace_node_id);
CREATE INDEX application_run_trace_nodes_source_flow_run_idx ON public.application_run_trace_nodes USING btree (source_flow_run_id) WHERE (source_flow_run_id IS NOT NULL);
CREATE UNIQUE INDEX application_run_trace_nodes_stable_locator_idx ON public.application_run_trace_nodes USING btree (flow_run_id, stable_locator);
CREATE INDEX application_run_trace_nodes_trace_relation_idx ON public.application_run_trace_nodes USING btree (flow_run_id, trace_relation_kind) WHERE (trace_relation_kind IS NOT NULL);
```

## application_run_trace_node_contents

trace 节点内容投影，与 trace 节点按 trace_node_id 关联。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| trace_node_id | uuid | 是 | — |
| content_kind | text | 是 | — |
| payload | jsonb | 是 | '{}'::jsonb |
| source_refs | jsonb | 是 | '[]'::jsonb |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |

### 约束

```sql
NOT NULL content_kind;
NOT NULL created_at;
NOT NULL flow_run_id;
NOT NULL id;
NOT NULL payload;
PRIMARY KEY (trace_node_id);
NOT NULL scope_id;
NOT NULL source_refs;
FOREIGN KEY (trace_node_id) REFERENCES application_run_trace_nodes(trace_node_id) ON DELETE CASCADE;
NOT NULL trace_node_id;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_trace_node_contents_pkey ON public.application_run_trace_node_contents USING btree (trace_node_id);
CREATE INDEX application_run_trace_node_contents_scope_created_id_idx ON public.application_run_trace_node_contents USING btree (scope_id, created_at, id);
CREATE INDEX application_run_trace_node_contents_scope_flow_created_trace_id ON public.application_run_trace_node_contents USING btree (scope_id, flow_run_id, created_at, trace_node_id);
```

## application_run_trace_projection_statuses

trace 投影构建状态、版本、水位与错误；不是业务运行状态。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| flow_run_id | uuid | 是 | — |
| projection_version | integer | 是 | — |
| status | text | 是 | — |
| source_watermark | text | 是 | — |
| attempt_count | integer | 是 | 0 |
| last_attempt_at | timestamp with time zone | 否 | — |
| last_success_at | timestamp with time zone | 否 | — |
| last_error_code | text | 否 | — |
| last_error_stage | text | 否 | — |
| last_error_source_kind | text | 否 | — |
| last_error_source_locator | text | 否 | — |
| last_error_message | text | 否 | — |
| last_error_ref | text | 否 | — |
| retriable | boolean | 是 | false |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |

### 约束

```sql
NOT NULL projection_version;
NOT NULL source_watermark;
CHECK ((projection_version > 0));
NOT NULL attempt_count;
CHECK ((attempt_count >= 0));
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
NOT NULL id;
PRIMARY KEY (flow_run_id, projection_version);
NOT NULL retriable;
NOT NULL scope_id;
CHECK ((status = ANY (ARRAY['pending'::text, 'running'::text, 'succeeded'::text, 'failed'::text, 'stale'::text, 'partial'::text])));
NOT NULL status;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX application_run_trace_projection_statuses_pkey ON public.application_run_trace_projection_statuses USING btree (flow_run_id, projection_version);
CREATE INDEX application_run_trace_projection_statuses_scope_created_id_idx ON public.application_run_trace_projection_statuses USING btree (scope_id, created_at, id);
CREATE INDEX application_run_trace_projection_statuses_scope_status_updated_ ON public.application_run_trace_projection_statuses USING btree (scope_id, status, updated_at, flow_run_id);
CREATE INDEX application_run_trace_projection_statuses_status_idx ON public.application_run_trace_projection_statuses USING btree (status, updated_at DESC);
```

## flow_runs

单次工作流运行事实；包含输入、输出、错误与日志身份上下文。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| flow_id | uuid | 是 | — |
| flow_draft_id | uuid | 是 | — |
| compiled_plan_id | uuid | 否 | — |
| run_mode | text | 是 | — |
| target_node_id | text | 否 | — |
| status | text | 是 | — |
| input_payload | jsonb | 是 | '{}'::jsonb |
| output_payload | jsonb | 是 | '{}'::jsonb |
| error_payload | jsonb | 否 | — |
| created_by | uuid | 是 | — |
| started_at | timestamp with time zone | 是 | now() |
| finished_at | timestamp with time zone | 否 | — |
| created_at | timestamp with time zone | 是 | now() |
| debug_session_id | text | 是 | ''::text |
| flow_schema_version | text | 是 | ''::text |
| document_hash | text | 是 | ''::text |
| api_key_id | uuid | 否 | — |
| publication_version_id | uuid | 否 | — |
| external_user | text | 否 | — |
| external_conversation_id | text | 否 | — |
| external_trace_id | text | 否 | — |
| compatibility_mode | text | 否 | — |
| idempotency_key | text | 否 | — |
| updated_at | timestamp with time zone | 是 | now() |
| title | text | 是 | ''::text |
| scope_id | uuid | 是 | — |
| updated_by | uuid | 否 | — |
| import_job_id | uuid | 否 | — |
| import_source_run_id | text | 否 | — |
| assistant_conversation_id | uuid | 否 | — |
| log_context | jsonb | 否 | — |

### 约束

```sql
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
FOREIGN KEY (application_id, assistant_conversation_id) REFERENCES assistant_conversations(application_id, conversation_id) ON DELETE RESTRICT;
FOREIGN KEY (compiled_plan_id) REFERENCES flow_compiled_plans(id) ON DELETE RESTRICT;
NOT NULL created_at;
FOREIGN KEY (created_by) REFERENCES users(id);
NOT NULL created_by;
NOT NULL debug_session_id;
NOT NULL document_hash;
FOREIGN KEY (flow_draft_id) REFERENCES flow_drafts(id) ON DELETE CASCADE;
NOT NULL flow_draft_id;
FOREIGN KEY (flow_id) REFERENCES flows(id) ON DELETE CASCADE;
NOT NULL flow_id;
NOT NULL flow_schema_version;
NOT NULL id;
UNIQUE (id, scope_id, application_id);
FOREIGN KEY (import_job_id) REFERENCES run_archive_import_jobs(id) ON DELETE SET NULL;
NOT NULL input_payload;
NOT NULL output_payload;
PRIMARY KEY (id);
CHECK ((run_mode = ANY (ARRAY['debug_node_preview'::text, 'debug_flow_run'::text, 'published_api_run'::text, 'workflow_http_run'::text, 'workflow_schedule_run'::text, 'assistant_execution'::text])));
NOT NULL run_mode;
NOT NULL scope_id;
NOT NULL started_at;
CHECK ((status = ANY (ARRAY['queued'::text, 'running'::text, 'waiting_callback'::text, 'waiting_human'::text, 'paused'::text, 'succeeded'::text, 'incomplete'::text, 'failed'::text, 'cancelled'::text])));
NOT NULL status;
NOT NULL title;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX flow_runs_pkey ON public.flow_runs USING btree (id);
CREATE INDEX flow_runs_application_started_idx ON public.flow_runs USING btree (application_id, started_at DESC, id DESC);
CREATE INDEX flow_runs_debug_snapshot_document_idx ON public.flow_runs USING btree (application_id, created_by, flow_draft_id, debug_session_id, flow_schema_version, document_hash, started_at DESC, id DESC);
CREATE INDEX flow_runs_debug_snapshot_idx ON public.flow_runs USING btree (application_id, created_by, flow_draft_id, debug_session_id, started_at DESC, id DESC);
CREATE INDEX flow_runs_import_job_idx ON public.flow_runs USING btree (import_job_id) WHERE (import_job_id IS NOT NULL);
CREATE UNIQUE INDEX flow_runs_published_idempotency_unique_idx ON public.flow_runs USING btree (application_id, api_key_id, idempotency_key) WHERE ((run_mode = 'published_api_run'::text) AND (api_key_id IS NOT NULL) AND (idempotency_key IS NOT NULL));
CREATE INDEX flow_runs_scope_created_id_idx ON public.flow_runs USING btree (scope_id, created_at, id);
CREATE INDEX flow_runs_scope_started_id_idx ON public.flow_runs USING btree (scope_id, started_at, id);
CREATE INDEX flow_runs_scope_updated_id_idx ON public.flow_runs USING btree (scope_id, updated_at, id);
CREATE UNIQUE INDEX flow_runs_workflow_schedule_idempotency_unique_idx ON public.flow_runs USING btree (application_id, idempotency_key) WHERE ((run_mode = 'workflow_schedule_run'::text) AND (idempotency_key IS NOT NULL));
CREATE INDEX flow_runs_assistant_conversation_started_idx ON public.flow_runs USING btree (assistant_conversation_id, started_at, id) WHERE (assistant_conversation_id IS NOT NULL);
CREATE UNIQUE INDEX flow_runs_id_scope_application_unique ON public.flow_runs USING btree (id, scope_id, application_id);
CREATE UNIQUE INDEX uq_flow_runs_active_assistant_conversation ON public.flow_runs USING btree (assistant_conversation_id) WHERE ((assistant_conversation_id IS NOT NULL) AND (run_mode = 'assistant_execution'::text) AND (compatibility_mode = 'embedded_assistant'::text) AND (status = ANY (ARRAY['queued'::text, 'running'::text, 'waiting_callback'::text, 'waiting_human'::text, 'paused'::text])));
CREATE INDEX flow_runs_log_conversation ON public.flow_runs USING btree (application_id, api_key_id, ((log_context ->> 'log_conversation_id'::text))) WHERE (log_context IS NOT NULL);
CREATE INDEX flow_runs_log_task ON public.flow_runs USING btree (((log_context ->> 'log_task_run_id'::text))) WHERE (log_context IS NOT NULL);
```

## node_runs

节点执行事实；同一工作流节点可多次执行。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| node_id | text | 是 | — |
| node_type | text | 是 | — |
| node_alias | text | 是 | — |
| status | text | 是 | — |
| input_payload | jsonb | 是 | '{}'::jsonb |
| output_payload | jsonb | 是 | '{}'::jsonb |
| error_payload | jsonb | 否 | — |
| metrics_payload | jsonb | 是 | '{}'::jsonb |
| started_at | timestamp with time zone | 是 | now() |
| finished_at | timestamp with time zone | 否 | — |
| debug_payload | jsonb | 是 | '{}'::jsonb |
| scope_id | uuid | 是 | — |
| node_run_id | uuid | 否 | [生成列] id |
| created_at | timestamp with time zone | 是 | now() |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |

### 约束

```sql
NOT NULL created_at;
NOT NULL debug_payload;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
UNIQUE (id, flow_run_id);
NOT NULL id;
NOT NULL input_payload;
NOT NULL metrics_payload;
NOT NULL node_alias;
NOT NULL node_id;
NOT NULL node_type;
NOT NULL output_payload;
PRIMARY KEY (id);
NOT NULL scope_id;
NOT NULL started_at;
CHECK ((status = ANY (ARRAY['pending'::text, 'ready'::text, 'running'::text, 'streaming'::text, 'waiting_tool'::text, 'waiting_callback'::text, 'waiting_human'::text, 'retrying'::text, 'succeeded'::text, 'failed'::text, 'cancelled'::text, 'skipped'::text])));
NOT NULL status;
```

### 索引

```sql
CREATE UNIQUE INDEX node_runs_pkey ON public.node_runs USING btree (id);
CREATE INDEX node_runs_flow_node_started_idx ON public.node_runs USING btree (flow_run_id, node_id, started_at DESC, id DESC);
CREATE INDEX node_runs_scope_created_id_idx ON public.node_runs USING btree (scope_id, created_at, id);
CREATE INDEX node_runs_scope_flow_created_idx ON public.node_runs USING btree (scope_id, flow_run_id, created_at DESC, id DESC);
CREATE INDEX node_runs_scope_node_created_idx ON public.node_runs USING btree (scope_id, node_run_id, created_at DESC, id DESC);
CREATE UNIQUE INDEX node_runs_id_flow_unique ON public.node_runs USING btree (id, flow_run_id);
```

## flow_run_callback_tasks

运行时回调任务；绑定具体运行和节点，保存回调请求与响应。不是所有客户端工具调用都必然有该表记录。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| node_run_id | uuid | 是 | — |
| callback_kind | text | 是 | — |
| status | text | 是 | — |
| request_payload | jsonb | 是 | '{}'::jsonb |
| response_payload | jsonb | 否 | — |
| external_ref_payload | jsonb | 否 | — |
| created_at | timestamp with time zone | 是 | now() |
| completed_at | timestamp with time zone | 否 | — |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |

### 约束

```sql
NOT NULL callback_kind;
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
UNIQUE (id, flow_run_id);
NOT NULL id;
FOREIGN KEY (node_run_id) REFERENCES node_runs(id) ON DELETE CASCADE;
NOT NULL node_run_id;
PRIMARY KEY (id);
NOT NULL request_payload;
NOT NULL scope_id;
CHECK ((status = ANY (ARRAY['pending'::text, 'completed'::text, 'cancelled'::text])));
NOT NULL status;
```

### 索引

```sql
CREATE UNIQUE INDEX flow_run_callback_tasks_pkey ON public.flow_run_callback_tasks USING btree (id);
CREATE INDEX flow_run_callback_tasks_flow_created_idx ON public.flow_run_callback_tasks USING btree (flow_run_id, created_at DESC, id DESC);
CREATE INDEX flow_run_callback_tasks_scope_created_id_idx ON public.flow_run_callback_tasks USING btree (scope_id, created_at, id);
CREATE INDEX flow_run_callback_tasks_scope_flow_created_idx ON public.flow_run_callback_tasks USING btree (scope_id, flow_run_id, created_at DESC, id DESC);
CREATE INDEX flow_run_callback_tasks_scope_node_created_idx ON public.flow_run_callback_tasks USING btree (scope_id, node_run_id, created_at DESC, id DESC);
CREATE UNIQUE INDEX flow_run_callback_tasks_id_flow_unique ON public.flow_run_callback_tasks USING btree (id, flow_run_id);
```

## flow_run_events

运行事件事实；通过 sequence 保存运行内事件顺序。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| node_run_id | uuid | 否 | — |
| sequence | bigint | 是 | — |
| event_type | text | 是 | — |
| payload | jsonb | 是 | — |
| created_at | timestamp with time zone | 是 | now() |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |
| resume_timeline_description | text | 否 | — |
| resume_timeline_description_projected | boolean | 是 | false |

### 约束

```sql
NOT NULL created_at;
NOT NULL event_type;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
UNIQUE (flow_run_id, sequence);
NOT NULL id;
FOREIGN KEY (node_run_id) REFERENCES node_runs(id) ON DELETE CASCADE;
NOT NULL payload;
PRIMARY KEY (id);
NOT NULL resume_timeline_description_projected;
CHECK ((resume_timeline_description_projected OR (resume_timeline_description IS NULL)));
NOT NULL scope_id;
NOT NULL sequence;
```

### 索引

```sql
CREATE UNIQUE INDEX flow_run_events_flow_run_id_sequence_key ON public.flow_run_events USING btree (flow_run_id, sequence);
CREATE UNIQUE INDEX flow_run_events_pkey ON public.flow_run_events USING btree (id);
CREATE INDEX flow_run_events_flow_sequence_idx ON public.flow_run_events USING btree (flow_run_id, sequence);
CREATE INDEX flow_run_events_scope_created_id_idx ON public.flow_run_events USING btree (scope_id, created_at, id);
CREATE INDEX flow_run_events_scope_flow_sequence_idx ON public.flow_run_events USING btree (scope_id, flow_run_id, sequence, id);
CREATE INDEX flow_run_events_scope_node_sequence_idx ON public.flow_run_events USING btree (scope_id, node_run_id, sequence, id);
```

## runtime_spans

细粒度执行 span；支持父子 span 和具体调用身份。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| node_run_id | uuid | 否 | — |
| parent_span_id | uuid | 否 | — |
| kind | text | 是 | — |
| name | text | 是 | — |
| status | text | 是 | — |
| capability_id | text | 否 | — |
| input_ref | text | 否 | — |
| output_ref | text | 否 | — |
| error_payload | jsonb | 否 | — |
| metadata | jsonb | 是 | '{}'::jsonb |
| started_at | timestamp with time zone | 是 | — |
| finished_at | timestamp with time zone | 否 | — |
| scope_id | uuid | 是 | — |
| created_at | timestamp with time zone | 是 | now() |
| updated_at | timestamp with time zone | 是 | now() |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |

### 约束

```sql
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
UNIQUE (id, flow_run_id);
NOT NULL id;
NOT NULL kind;
NOT NULL metadata;
NOT NULL name;
FOREIGN KEY (node_run_id) REFERENCES node_runs(id) ON DELETE CASCADE;
FOREIGN KEY (parent_span_id) REFERENCES runtime_spans(id) ON DELETE CASCADE;
PRIMARY KEY (id);
NOT NULL scope_id;
NOT NULL started_at;
NOT NULL status;
NOT NULL updated_at;
```

### 索引

```sql
CREATE UNIQUE INDEX runtime_spans_pkey ON public.runtime_spans USING btree (id);
CREATE INDEX runtime_spans_flow_parent_started_idx ON public.runtime_spans USING btree (flow_run_id, parent_span_id, started_at, id);
CREATE INDEX runtime_spans_scope_created_id_idx ON public.runtime_spans USING btree (scope_id, created_at, id);
CREATE INDEX runtime_spans_scope_flow_started_id_idx ON public.runtime_spans USING btree (scope_id, flow_run_id, started_at, id);
CREATE UNIQUE INDEX runtime_spans_id_flow_unique ON public.runtime_spans USING btree (id, flow_run_id);
```

## runtime_context_projections

运行上下文版本及其来源、压缩、输入引用。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| node_run_id | uuid | 否 | — |
| llm_turn_span_id | uuid | 否 | — |
| projection_kind | text | 是 | — |
| merge_stage_ref | text | 否 | — |
| source_transcript_ref | text | 否 | — |
| source_item_refs | jsonb | 是 | '[]'::jsonb |
| compaction_event_id | uuid | 否 | — |
| summary_version | text | 否 | — |
| model_input_ref | text | 是 | — |
| model_input_hash | text | 是 | — |
| compacted_summary_ref | text | 否 | — |
| previous_projection_id | uuid | 否 | — |
| token_estimate | bigint | 否 | — |
| provider_continuation_metadata | jsonb | 是 | '{}'::jsonb |
| created_at | timestamp with time zone | 是 | now() |
| scope_id | uuid | 是 | — |
| created_by | uuid | 否 | — |
| updated_by | uuid | 否 | — |
| application_id | uuid | 否 | — |
| context_sequence | bigint | 否 | — |
| transition_kind | text | 否 | — |
| transition_actor | text | 否 | — |
| declared_compaction_provenance | jsonb | 否 | — |
| actual_content_id | uuid | 否 | — |

### 约束

```sql
FOREIGN KEY (actual_content_id) REFERENCES runtime_canonical_contents(id) ON DELETE RESTRICT;
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
FOREIGN KEY (compaction_event_id) REFERENCES runtime_events(id) ON DELETE SET NULL;
CHECK ((context_sequence >= 0));
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
NOT NULL id;
FOREIGN KEY (llm_turn_span_id) REFERENCES runtime_spans(id) ON DELETE SET NULL;
NOT NULL model_input_hash;
NOT NULL model_input_ref;
FOREIGN KEY (node_run_id) REFERENCES node_runs(id) ON DELETE CASCADE;
FOREIGN KEY (actual_content_id, scope_id, application_id) REFERENCES runtime_canonical_contents(id, scope_id, application_id) ON DELETE RESTRICT;
UNIQUE (id, scope_id, application_id, flow_run_id);
FOREIGN KEY (previous_projection_id, scope_id, application_id, flow_run_id) REFERENCES runtime_context_projections(id, scope_id, application_id, flow_run_id) ON DELETE RESTRICT;
FOREIGN KEY (flow_run_id, scope_id, application_id) REFERENCES flow_runs(id, scope_id, application_id) ON DELETE CASCADE;
PRIMARY KEY (id);
FOREIGN KEY (previous_projection_id) REFERENCES runtime_context_projections(id) ON DELETE SET NULL;
NOT NULL projection_kind;
NOT NULL provider_continuation_metadata;
NOT NULL scope_id;
NOT NULL source_item_refs;
CHECK ((transition_actor = ANY (ARRAY['host'::text, 'client'::text, 'provider'::text])));
CHECK ((transition_kind = ANY (ARRAY['initial'::text, 'append'::text, 'callback'::text, 'retry'::text, 'declared_compaction'::text, 'observed_replacement'::text])));
```

### 索引

```sql
CREATE UNIQUE INDEX runtime_context_projections_pkey ON public.runtime_context_projections USING btree (id);
CREATE INDEX runtime_context_projections_flow_created_idx ON public.runtime_context_projections USING btree (flow_run_id, created_at, id);
CREATE INDEX runtime_context_projections_scope_created_id_idx ON public.runtime_context_projections USING btree (scope_id, created_at, id);
CREATE INDEX runtime_context_projections_scope_flow_created_id_idx ON public.runtime_context_projections USING btree (scope_id, flow_run_id, created_at, id);
CREATE UNIQUE INDEX runtime_context_projections_flow_context_sequence_idx ON public.runtime_context_projections USING btree (flow_run_id, context_sequence) WHERE (context_sequence IS NOT NULL);
CREATE UNIQUE INDEX runtime_context_projections_owned_identity_unique ON public.runtime_context_projections USING btree (id, scope_id, application_id, flow_run_id);
```

## runtime_canonical_contents

按应用与内容哈希去重的不可变 JSON 内容。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| content_hash | text | 是 | — |
| content | jsonb | 是 | — |
| byte_size | bigint | 是 | — |
| created_at | timestamp with time zone | 是 | now() |

### 约束

```sql
UNIQUE (application_id, content_hash);
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
FOREIGN KEY (application_id, scope_id) REFERENCES applications(id, scope_id) ON DELETE CASCADE;
CHECK ((byte_size >= 0));
NOT NULL byte_size;
CHECK ((content_hash ~ '^sha256:[0-9a-f]{64}$'::text));
NOT NULL content_hash;
NOT NULL content;
NOT NULL created_at;
NOT NULL id;
UNIQUE (id, scope_id, application_id);
PRIMARY KEY (id);
FOREIGN KEY (scope_id) REFERENCES workspaces(id) ON DELETE CASCADE;
NOT NULL scope_id;
```

### 索引

```sql
CREATE UNIQUE INDEX runtime_canonical_contents_pkey ON public.runtime_canonical_contents USING btree (id);
CREATE UNIQUE INDEX runtime_canonical_contents_application_id_content_hash_key ON public.runtime_canonical_contents USING btree (application_id, content_hash);
CREATE UNIQUE INDEX runtime_canonical_contents_id_scope_id_application_id_key ON public.runtime_canonical_contents USING btree (id, scope_id, application_id);
CREATE INDEX runtime_canonical_contents_scope_application_created_idx ON public.runtime_canonical_contents USING btree (scope_id, application_id, created_at, id);
```

## runtime_invocation_context_bindings

将调用 span 绑定到实际使用的上下文版本。

物理类型：普通实体表。

| 字段 | PostgreSQL 类型 | NOT NULL | 默认值 / 生成表达式 |
|---|---|---|---|
| invocation_span_id | uuid | 是 | — |
| scope_id | uuid | 是 | — |
| application_id | uuid | 是 | — |
| flow_run_id | uuid | 是 | — |
| context_version_id | uuid | 是 | — |
| created_at | timestamp with time zone | 是 | now() |

### 约束

```sql
FOREIGN KEY (context_version_id, scope_id, application_id, flow_run_id) REFERENCES runtime_context_projections(id, scope_id, application_id, flow_run_id) ON DELETE RESTRICT;
FOREIGN KEY (flow_run_id, scope_id, application_id) REFERENCES flow_runs(id, scope_id, application_id) ON DELETE CASCADE;
FOREIGN KEY (invocation_span_id, flow_run_id) REFERENCES runtime_spans(id, flow_run_id) ON DELETE CASCADE;
FOREIGN KEY (application_id) REFERENCES applications(id) ON DELETE CASCADE;
NOT NULL application_id;
FOREIGN KEY (context_version_id) REFERENCES runtime_context_projections(id) ON DELETE RESTRICT;
NOT NULL context_version_id;
NOT NULL created_at;
FOREIGN KEY (flow_run_id) REFERENCES flow_runs(id) ON DELETE CASCADE;
NOT NULL flow_run_id;
FOREIGN KEY (invocation_span_id) REFERENCES runtime_spans(id) ON DELETE CASCADE;
NOT NULL invocation_span_id;
PRIMARY KEY (invocation_span_id);
FOREIGN KEY (scope_id) REFERENCES workspaces(id) ON DELETE CASCADE;
NOT NULL scope_id;
```

### 索引

```sql
CREATE UNIQUE INDEX runtime_invocation_context_bindings_pkey ON public.runtime_invocation_context_bindings USING btree (invocation_span_id);
CREATE INDEX runtime_invocation_context_bindings_scope_run_created_idx ON public.runtime_invocation_context_bindings USING btree (scope_id, application_id, flow_run_id, created_at, invocation_span_id);
```
