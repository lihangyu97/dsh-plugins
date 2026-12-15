# 新会话默认开启智能体团队协作

DSH 里的「智能体团队协作」（Agent Team）是**按会话**保存的开关：入口在输入框的
**模型与推理等级**菜单 →「智能体团队协作」→「开启智能体团队协作」。每个新会话默认是关的，
每次都要手动开一遍。

这个插件把新会话的默认值改成**开**。

## 原理

`@deepseek-ai/dsh-agent-team` 自己就有 `defaultEnabled` 配置项（默认 `false`），只是设置界面
没有暴露全局默认入口。这个 bundle 只是一层 patch，按 id 覆盖 `dsh-base` 里的 `agent-team` 行：

```yaml
- id: agent-team
  name: '@deepseek-ai/dsh-agent-team'
  config:
    maxTasks: 256
    defaultEnabled: true
```

打开后，新会话在第一次模型请求之前就会写入 `team/mode = { enabled: true }`，
任务板和团队协调指令随即可用。

## 生效范围

- **只影响新建会话**（`agent/created` 且来源是 `startup` 的根会话）。
- 恢复会话、compact、clear 不会改写已有选择；已经保存过选择的会话以保存值为准。
- 模型菜单里的开关仍然有效：可以单独关掉某个会话（关掉时会弹确认框）。
- 子 agent 跟随所属根会话的模式。

## 关闭方式

- 单个会话：模型与推理等级菜单 →「智能体团队协作」→ 关掉开关。
- 整体停用：**插件**里把这个 bundle 关掉/移除，行为回到 DSH 默认（新会话关）。

注意：按 id 覆盖 patch 的 `config` 是**整份替换**不是深合并，所以 `maxTasks: 256` 必须原样带上。
