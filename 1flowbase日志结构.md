<html>
<body>
<!--StartFragment--><html><head></head><body><p>已按<strong>当前开发库实际结构</strong>整理，共 <strong>11 张核心表 + 4 张上下文辅助表</strong>。</p><p>完整文档包含 <strong>317 个字段的类型、非空约束、默认值、生成列、主外键和索引</strong>：<span data-prompt-link-label="查看表结构文档" data-prompt-link-href="/home/taichuy/git/1flowbase/tmp/log-structure/log-tables.md">[查看表结构文档](/home/taichuy/git/1flowbase/tmp/log-structure/log-tables.md)</span>。</p><p>下面是核心结构。</p><div><div><div>
层次 | 物理表 | 一行代表什么 | 关键字段
-- | -- | -- | --
会话身份 | application_conversations | 一个日志会话 | id、client_protocol、client_thread_id
第一层：任务列表 | application_run_log_tasks | 一个任务的汇总投影 | id、member_run_ids、parent_task_run_id、status、outcome、各类统计
单次运行摘要 | application_run_log_summaries | 一次运行的摘要投影 | flow_run_id、log_task_run_id、call_kind、各类统计
第二层：消息 | application_run_conversation_message_items | 一条消息投影 | flow_run_id、role、content、native_message、display_sequence、detail_run_id
第三层：节点树 | application_run_trace_nodes | 一个展示节点或分组 | trace_node_id、parent_trace_node_id、node_kind、来源引用
第三层：节点内容 | application_run_trace_node_contents | 一个节点的内容 | trace_node_id、content_kind、payload、source_refs
投影维护 | application_run_trace_projection_statuses | 一个运行、一个版本的投影构建状态 | flow_run_id、projection_version、status、source_watermark
原始运行 | flow_runs | 一次工作流运行 | id、input_payload、output_payload、status、log_context
原始节点执行 | node_runs | 一次节点执行 | id、flow_run_id、node_id、输入输出、metrics_payload、debug_payload
回调任务 | flow_run_callback_tasks | 一次运行时回调任务 | flow_run_id、node_run_id、callback_kind、请求、响应
原始事件 | flow_run_events | 一条运行事件 | flow_run_id、node_run_id、sequence、event_type、payload

</div></div></div><p>关联关系可以这样看，箭头表示业务关联或投影来源：</p><pre dir="ltr"><code>日志会话 application_conversations
  └─ 任务 application_run_log_tasks
      ├─ 子任务：parent_task_run_id → 父任务起始运行
      └─ 成员运行：member_run_ids[]
          └─ flow_runs
              ├─ node_runs
              │   └─ flow_run_callback_tasks
              ├─ flow_run_events
              ├─ application_run_log_summaries
              ├─ application_run_conversation_message_items
              └─ application_run_trace_nodes
                  ├─ parent_trace_node_id → 展示树父节点
                  └─ application_run_trace_node_contents</code></pre><p>有几个架构细节需要明确：</p><ul><li><strong>任务没有独立生成一套任务 ID</strong>：<code dir="ltr">application_run_log_tasks.id</code> 复用任务起始运行的 ID。</li><li><strong>任务成员没有独立关系表</strong>：保存在 <code dir="ltr">member_run_ids uuid[]</code>；数组元素没有逐个外键约束。</li><li><strong>第二层不是固定读取消息表</strong>：多次调用任务直接使用任务表的 <code dir="ltr">user_input</code>、<code dir="ltr">final_output</code>、<code dir="ltr">final_output_run_id</code>；单次调用才走消息投影。</li><li><strong>trace 节点不等于执行节点</strong>：<code dir="ltr">Tools / Rounds / Agents</code> 都是展示树节点；真正的节点执行保存在 <code dir="ltr">node_runs</code>。</li><li><strong>subagent 归属与树展示分开保存</strong>：<code dir="ltr">parent_task_run_id</code> 表达任务归属，<code dir="ltr">parent_trace_node_id</code> 表达展示位置，<code dir="ltr">source_flow_run_id</code> 表达内容来自哪个运行。</li><li><strong>状态有三种语义</strong>：任务 <code dir="ltr">status</code> 是执行状态，<code dir="ltr">outcome</code> 是最终回答观察结果，投影表 <code dir="ltr">status</code> 是投影构建状态。</li></ul><p>另外 4 张辅助表是 <code dir="ltr">runtime_spans</code>、<code dir="ltr">runtime_context_projections</code>、<code dir="ltr">runtime_canonical_contents</code>、<code dir="ltr">runtime_invocation_context_bindings</code>，负责具体调用、上下文版本、去重内容及调用与上下文的绑定，也已收入文档。</p><p>本轮只读核对数据库，未修改表结构或业务数据。</p></body></html><!--EndFragment-->
</body>
</html>