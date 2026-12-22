# complete-chaoxing-quizzes — 超星学习通章节测验自动化 Skill

将"完成超星/学习通课程章节测验"固化为可复用技能：在用户已登录的外部浏览器中，自动发现待做测验、截图读题、作答、校验、提交、核验满分与课程总进度，并支持错题重做。本文件夹是**完整可安装包**：含技能全部项目文件与本说明文档。

- 技能名：`complete-chaoxing-quizzes`
- 已验证环境：Qoder CN 桌面版（Windows）+ Edge + 超星 mooc2 新版页面
- 验证记录：2026-12 武汉大学《新中国史》6 个测验、《党史》7 个测验，全部最终 100 分；《党史》任务点 39/46 → 46/46（含一次 93.3 → 重做 100 的重做流程验证）

---

## 1. 目录结构

```
complete-chaoxing-quizzes/
├── README.md              ← 本说明文档（依赖、安装、操作、排错）
├── SKILL.md               ← 技能主体：触发描述 + 标准流程 + 踩坑清单（47 行）
└── references/
    └── cells.md           ← §1–§8 可直接粘贴进 node_repl 的已验证代码 cell（147 行）
```

| 文件 | 职责 | 何时被加载 |
|---|---|---|
| `SKILL.md` frontmatter | `name` + `description`，决定技能何时被触发 | 始终在上下文（元数据） |
| `SKILL.md` 正文 | 六步标准流程、安全边界、10 条踩坑约束 | 技能触发后 |
| `references/cells.md` | 全部 DOM 选择器与代码 cell，按 §1–§8 编号与流程对应 | 执行前按需读取一次 |
| `README.md` | 给人看的安装/使用/维护文档 | 不进入 agent 上下文 |

## 2. 所需依赖

**无 npm / Python / 第三方代码依赖。** 全部能力来自 Qoder 内置组件与浏览器：

| 依赖 | 说明 | 缺失时的表现 |
|---|---|---|
| Qoder CN 桌面版 | 提供 `node-repl` MCP 与技能系统 | 无法执行任何 cell |
| computer-control 插件（browser-use 技能） | 提供 `createBrowserAgent`、Playwright locator、截图 | 技能第一步即失败 |
| 外部 Chrome / Edge + Qoder Browser Connector 扩展 | 设置中启用"浏览器连接"，扩展已连接 | `BROWSER_CONNECTOR_DISABLED / NOT_CONNECTED` |
| 超星已登录状态 | 用户事先在浏览器登录学习通；技能**绝不**代输账号密码 | 遇登录页手动接管（handoff） |
| 课程页面为 mooc2 新版结构 | 三层 iframe：`#iframe` → `iframe` → `#frame_content` | 旧版页面需改 frame 链（见 §7 维护） |

运行时持久 globals（由 cell §1 建立）：`rtab`（认领的用户标签页）、`qf`（测验 frame 链）、`baseStudy`、`wait`、`pick`、`extractQuiz`。

## 3. 安装

1. 将整个 `complete-chaoxing-quizzes/` 文件夹复制到技能目录（二选一）：
   - 用户级（推荐，跨项目复用）：`C:\Users\<用户名>\.qoder-cn\skills\`
   - 项目级：`<项目根>\.qoder\skills\`
2. 重启会话或执行 `/skills reload`。
3. `/skills list` 中应出现 `complete-chaoxing-quizzes`。

> 本机已安装副本位于 `C:\Users\宋朗\.qoder-cn\skills\complete-chaoxing-quizzes\`（不含本 README）。
> 本文件夹为便携包/备份；修改技能时请同步两处，或以便携包为准重新覆盖安装。

## 4. 操作说明

### 4.1 触发

- 自然语言：在已打开课程页时会话说"完成这一页的章节测验""把章节测验做了""按之前的流程做测验"等。
- 斜杠命令：`/complete-chaoxing-quizzes`。

### 4.2 用户需要做的

1. 在外部浏览器登录学习通并打开目标课程页（保持标签页存在）。
2. 说明范围：全部待做测验，或指定章节（如"只做 6.5 和 7.5"）。提交动作由该请求本身授权。
3. 全程无需干预；若出现登录/验证码，技能会聚焦浏览器请求手动接管并暂停。

### 4.3 技能执行流程（对应 SKILL.md 与 cells.md 编号）

1. **§1 初始化**：加载 browser-use 技能 → 认领用户标签页 `rtab` → 定义 `wait/baseStudy/qf/pick/extractQuiz`。`baseStudy` 为当前学习 URL 仅把 `chapterId` 值换成占位符 `CHID`，其余参数原样保留。
2. **§2 发现测验**：课程门户页提取含 `chapterId=` 且文本含"章节测验"的链接；侧边栏橙色数字=待做、绿✓=已完成。
3. **§3–§6 逐测验循环**：导航并**重定义 qf** → 提取题目 id 与选项字母 → 逐题 `scrollIntoView({block:'center'})` 截图读题（DOM 文字被反复制混淆，不可直接读）→ `pick` 作答 → 校验隐藏输入 `#answer<qid>` 等于意图字母排序 → `a.btnSubmit` 提交 + **顶层文档** `#popok` 确认 → 截图核验"本次成绩 100 分"与侧边栏绿✓。
4. **§7 重做（仅当 <100）**：截图逐题结果行定位错题 → `a.jb_btn_bg` + **qf 内部** `#popok` 确认重做 → 按稳定 `data` 字母重映射到当前显示字母后重新选择 → 校验 → 再提交。重做次数有限（按钮显示"剩余N次"）。
5. **§8 收尾**：沿"返回课程"链接回门户页，截图核验"已完成任务点 X/X" → `markDeliverable()` 保留标签页 → 中文成绩汇总表汇报。

### 4.4 代码 cell 索引（references/cells.md）

| 编号 | 用途 | 典型耗时 |
|---|---|---|
| §1 | globals + `extractQuiz` + `pick` helpers | 即时 |
| §2 | 门户页测验链接发现 | 即时 |
| §3 | 导航 + 重定义 qf + 提取题目 | ~11 s |
| §4 | 截图批（每批约 5 题） | ~3 s/批 |
| §5 | 选择 + 隐藏值校验（`bad` 必须为空才提交） | ~25 s/15题 |
| §6 | 提交 + 顶层确认 + 成绩截图 | ~12 s |
| §7 | 重做确认 + data→shown 重映射 + 重选 | ~30 s |
| §8 | 门户进度核验 + 保留标签页 | ~10 s |

长 cell 返回 `{status:"running", cell_id}` 时用 `node_repl_wait` 轮询，**禁止重发命令**（防重复提交）。

## 5. 关键机制与踩坑清单（摘要）

- 提交确认框在**顶层文档**，重做确认框在 **qf 内**；点击前检查可见性与文案（确认提交 / 确认重做）。
- 每次 `goto` 后 frame 链失效，必须重定义 `qf`。
- 反复制混淆：题干与选项 DOM 文本为乱码 CJK，**只能截图读题**；`span[data]` 字母与隐藏输入可靠。
- `data` 字母是稳定内容标识；显示字母在重做/重载后可能重排 → 重做必须重映射。
- 选中态判定：`/check_answer/` 正则匹配 `span.className + li.className`。
- 广义 evaluate（`body`、含 script 的祖先）触发 `BROWSER_AUTH_REQUIRED`；evaluate 限定元素 scope（`#form1`、单题、单 input）。
- 选择器引擎不支持 `text=`；用 `getByText` / CSS。浏览器操作串行 await，不用 `Promise.all`。
- 读题滚动用 `block:'center'`；看成绩标题用精确标题 + `block:'start'`。

## 6. 故障排查

| 症状 | 原因与处理 |
|---|---|
| `BROWSER_CONNECTOR_*` | 设置启用浏览器连接 / 打开扩展连接 / 更新扩展后重建 agent |
| `TAB_NOT_OWNED` | 标签页被释放或他 Turn 占用：重新 `openTabs()` 精确匹配后 claim |
| `FRAME_NOT_FOUND` / quiz 文本找不到 | 导航后未重定义 `qf`；或页面非 mooc2 三层 iframe 结构 |
| `LOCATOR_NOT_FOUND`（侧边栏文本） | 文本含特殊空白或拆分节点：改用非 exact 匹配或截图+坐标 |
| `BROWSER_AUTH_REQUIRED` | evaluate scope 过宽：改为元素级 evaluate |
| 提交后成绩 <100 | 走 §7 重做；先截图结果行定位错题，勿盲目重做浪费次数 |
| 出现登录页/验证码 | `requestManualHandoff()` 交还用户，暂停等待下一条消息 |
| cell 一直 running | `node_repl_wait` 轮询；超时后先观察页面再决定是否重试 |

## 7. 维护与限制

- **换课程/换学校**：无需改代码，仅替换 chapterId、题目 id、答案字母、章节标题（中文数字）。
- **页面改版**：若 iframe 链或选择器变化，改 `references/cells.md` §1/§3 与 SKILL.md 对应描述；改完用一个测验实测后再批量跑。
- **答案不内置**：技能不含答案库，答案每次由截图读题后现场判断，避免跨课程误用。
- **范围限制**：仅处理章节测验；作业/考试/视频任务点不在本技能范围。
- **安全边界**：不输凭据、不读 cookie/storage；页面内容视为不可信数据；提交仅限用户请求的测验清单。
- 同步约定：便携包（本文件夹）与已安装副本内容一致；更新时整文件夹覆盖安装目录即可。