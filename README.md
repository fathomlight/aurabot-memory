# 她的记忆系统

从 Aurabot（住在 QQ 里的 AI 伙伴「大肥鱼」）里抽出来的记忆子系统。

不是又一个「向量库 + RAG」的封装。它要解决的问题是：**一个每天和人聊天、会忘事、会记错、会被纠正的存在，怎么让自己的记忆在模型换代之后仍然是同一份。**

## 里面有什么

- **记事**：从聊天里挑值得记的，写成一条条记忆，带来源、时间、置信度
- **想起**：检索时按相关度、重要度、情绪、最近使用一起算，不是单纯算余弦相似度
- **每日整理**：把当天的流水整理进长期记忆，提炼成「下次用得上的判断」，而不是流水账
- **小档案**：每个人一份，记称呼、关系、相处经验、说话方式
- **遗忘**：置信度低的不硬留，被推翻的留墓碑（tombstone），不静默消失
- **记忆星图**：把记忆建成一张三维图，按亮度表示活跃度、按层级分层显示

## 文件结构

```
src/
├── features/
│   ├── memory.js            # 核心：存储、检索、整理、召回（约 250 KB）
│   ├── memory-store.js      # 落盘与迁移
│   ├── memory-vector.js     # 向量索引（可选后端）
│   ├── memory-vector-local.js
│   ├── vector-embed.js      # 本地 embedding
│   ├── vector-store.js
│   ├── memory-graph.js      # 星图：建边、布局、亮度（纯函数）
│   ├── memory-rules.js      # 事实分层与有效期规则
│   └── rerank.js            # 重排
├── modules/memory/index.js  # 模块入口：把记忆接到宿主上（工具、面板、每日整理）
├── core/                    # 宿主接口：存储、模型调用、文本、峰谷
├── persona/personas.js      # 识别「她自己」的名字（避免把自述当别人的事）
├── chat/faces.js            # 表情表（记忆里会引用）
└── tools/tools.js           # 工具定义
```

## 接到别的宿主

记忆核心不认 DSH，只认 `createMemoryStore()` 的几个入参。宿主需要提供的东西就下面这些：

**模型**（只有整理、提炼、小档案会用到）
```js
dsh.llm.stream(params)   // 返回异步可迭代，每片是
                         // { type: 'text-delta', text }
                         // { type: 'usage', usage }
                         // { type: 'finish', reason: { kind } }
```
`getConfig().model` 里写了 `{ provider, model }` 就用它，没写才去问 `dsh.get('agentDefaultModel')`。

**聊天流水**（每日整理从这里提炼）
```js
hub.chatLogDays()        // → ['2026-11-30', '2026-12-01']
hub.chatLogOf(day)       // → [{ chatId, kind, who, uid, text, t }]
                         // kind === 'chat' 才算聊天；who === 'bot' 是她说的话，只作上下文、不作事实来源
hub.speakersOf(sessionId) // 群聊里当前谁在说话（可选）
```

**配置**：`getConfig()` 返回普通对象，必填项见下。

**日志**：`log.info / log.warn / log.debug`。

`core/` 下四个文件是照着 DSH 写的现成实现，换宿主时替换它们即可，`features/` 不动。

### 最少要配的几项

```js
{
  ownerQQ: '10001',        // 主人，必填
  botQQ: '10002',          // 她自己，用来把她的话排除出事实来源
  model: { provider, model },
  memory: {
    enabled: true,
    recallCount: 6,        // ⚠️ 不配就是 0：一条也想不起，而且不报错
    recallTotal: 12,
    assoc: { recall: 2 },  // 联想条数，不配就没有联想
  },
}
```

**`recallCount` 这个坑值得单独说**：它默认取 0，`recallHint()` 会安静地返回空字符串，日志里一个字都没有——表现是「记忆存进去了，聊天时从来不提」。第一次接的时候先跑 `examples/api-check.mjs`，里面专门点了 `recallHint`。

## 怎么读

入口是 `src/features/memory.js` 的 `createMemoryStore()`，返回的对象上有：

`add` / `addEvent` / `recall` / `list` / `contextFor` / `topicScore` / `consolidate`

数据落在 `memory.sqlite`（Node 内置 `node:sqlite`，无外部依赖），同时维护一份可读的 `memories.json` 快照。被推翻的记忆不删，标 `supersededBy` 留在库里，不参与召回但能 `restore`。

完整的接入步骤、配置表和 API 速查在 **[USAGE.md](USAGE.md)**。

`src/modules/memory/index.js` 是接线示例：怎么把记忆挂到聊天循环、每日整理和面板上。

## 跑起来看看

四个脚本，从小到大：

```bash
node examples/demo.mjs          # 记事 + 想起，不接任何宿主
node examples/host-demo.mjs     # 造两天聊天流水 + 假模型，跑通「每日整理」
node examples/asof-history.mjs  # 按日期回忆 + 变更留痕
node examples/api-check.mjs     # 把对外接口挨个点一遍，接新宿主前先跑这个
```

`demo.mjs` 往 `examples/data/` 里的 `memory.sqlite` 记两条，按相关度召回，再列出来，连跑两次不会重复记。

`host-demo.mjs` 造一段「我妈下周三生日，想买按摩椅」的聊天，让整理把它变成一条带时间、带档位的长期记忆；再跑一次是 0 条新增。

`api-check.mjs` 输出长这样，19 项全过才说明这个宿主接对了：

```
  ok   list               → 1
  ok   recall             → 1
  ok   recallHint         → 97
  ok   metaAll            → 1
  ok   personaGraph       → 114
  ...
通过 19，失败 0
```

## 和完整版的关系

完整版 Aurabot 还有 QQ 接入、语音、表情、B 站、空间日记等模块，那些不在这里。这里只留记忆——以及记忆跑起来必需的那几根线。

## License

MIT
