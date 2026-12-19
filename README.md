# Hi, I'm RvyLiu

聚焦 **数据分析工程、轻量 BI 工具、本地优先桌面效率软件与 AI Agent 安全网关** 的个人项目集合。所有项目均坚持「轻量落地、可验证、严控安全与数据边界」原则。

---

## 项目总览（共 7 个）

| 分类 | 项目 | 定位一句话 | 核心技术栈 | 最新版本 | 仓库状态 |
|---|---|---|---|---|---|
| **BI 与数据看板** | **经营日报看板**（`bi-report`） | 多维经营日报、多段对比、ROI 贡献拆解 + 独立运维与数据自巡检 | FastAPI · Vue 3 · MySQL · 分层混合架构 | `v1.0.0` | 私有 |
| **BI 与数据看板** | **轻透视 LightPivot**（`bi-pivot`） | 快速验收原始明细/日志数据，直接统计产出支撑运营决策的本地透视报表 | Vue 3 · TypeScript · DuckDB-WASM · Node | `v1.0.0` | 私有 |
| **数据治理与 AI 安全** | **数仓只读 MCP 网关**（`mc-mcp`） | 面向 MaxCompute 的只读安全 MCP 服务，四层 SQL 护栏 + 审计运维台 | FastAPI · Official MCP SDK · SQL AST · PyODPS | `v1.0.0` | 私有 |
| **数据治理与 AI 安全** | **Bot 流量自巡检方案**（`bot-patrol`） | 15 日滚动更新排 Bot 规则，实现规则自迭代并持续保障流量口径健康 | MaxCompute SQL · Python · Agent Skill | `v1.0.0` | 私有 |
| **个人桌面效率** | **个人 AI 知识库**（`ai-wiki`） | 本地优先智能资料管理、混合检索问答、原格式富预览与双密码远程访问 | Python · PySide6 (Qt6) · SQLite FTS5 · BGE ONNX | `v2.5.0` | 私有 |
| **个人桌面效率** | **跨设备文件同步助手**（`file-sync`） | 多台 PC 之间实时点对点加密文件同步桌面软件，内网秒连 + 零残留卸载 | Python · tkinter · Syncthing 内核 | `v1.3.0` | 私有 |
| **网络工具** | **PureNode 节点体检**（`node-pick`） | 轻量级 Windows / macOS 双端节点优选与测速筛选桌面工具 | Go · WebView2 · macOS Cocoa (`purego`) | `v1.9.0` | 私有 |

---

## 核心项目图文简介

### 1. 经营日报看板（`bi-report`）
基于 FastAPI + Vue 3 的多维经营日报与运维一体化系统：
- **看数侧**：支持日报、渠道、Campaign、小时报、支付日报、广告花费、ROI 贡献共 7 个页签，支持 A–F 多时段对比、自定义计算公式与内置 90 天模拟数据演示模式。
- **运维与安全**：独立 4 页签 `/ops` 运维台（同步任务管理 / 每日定时健康自巡检 / 在线会话与设备管理 / 钉钉通知），验证码白名单登录 + 公网 `/ops` 全网 403 隔离。
- **性能优化**：设计「小表前端全量缓存 + 大表后端 `GROUP BY` 预热 + `data_version` 自动失效」的分层混合架构与分阶段演进策略。

![日报看板主界面](docs/images/bi-report.png)
![ROI 贡献拆解](docs/images/bi-report-roi.png)
![运维后台同步任务](docs/images/bi-report-ops.png)

---

### 2. 轻透视 LightPivot（`bi-pivot`）
面向数据分析与运营的**快速数据验收与本地透视工具**——拿到原始明细或日志数据后，无需写 SQL，直接在本机快速清洗、校验口径并统计成支撑运营决策的透视报表（数据不离开本机）：
- **日志直出决策表**：支持 CSV/Parquet 导入、JSON 拆解、枚举转 0/1 标记列、无归因/无会话开关与行级修正；
- **防失真透视 + 模板复用**：`GROUPING SETS` 按去重键重算总计、聚合后转化率公式与热力着色；浏览器 DuckDB-WASM 离线即用，可选本机服务共享模板。

![轻透视 LightPivot 主界面](docs/images/bi-pivot.png)

---

### 3. 数仓只读 MCP 查询网关（`mc-mcp`）
让 AI Agent 安全查询数仓的轻量级只读 MCP（Streamable HTTP）网关：
- 提供 `list_tables` / `describe_table` / `get_metric_rules` / `run_readonly_sql` 4 个标准 MCP 工具；
- 内置四层 SQL 安全护栏（只读 AST 校验、表白名单与项目隔离、按表分级分区跨度上限、自动 LIMIT 与并发超时）；
- 支持 7 天保活个人口令（SHA-256 哈希存储）、按 IP 401 防爆破封禁、仅限 `127.0.0.1` 访问的本地运维台与按日审计日志。

![MCP 只读网关本地运维台](docs/images/mc-mcp-ops.png)

---

### 4. Bot 流量自巡检方案（`bot-patrol`）
解决传统排 Bot 规则「写死后过时、漏拦新爬虫或误杀真用户」的痛点——通过 **15 日周期只读滚动巡检 + `report / watch / off` 分级治理**，实现排 Bot 规则持续自迭代、长期保障流量与转化口径健康（全程只读、人工复核后重建，实战 0 误杀真实订单）。

**钉钉巡检推送样本（脱敏模拟数据）：**
```markdown
#### 非真实用户规则巡检报告（2025-01-01 至 2025-01-15，近 15 日）
> 规则表：dim_bot_rule_list（共 60 条：生效 45 / 观察 12 / 停用 3）
1. 已有规则体检：0 条命中真实订单；2 条观察词 WAF 已全拦可转 report；8 条近 15 日无流量建议评估停用
2. 新增可入表爬虫（默认 watch 不影响报表）：example-crawler（420 次 / 2 IP）、demo-scanner（135 次 / 4 IP）
3. WAF 封禁建议：明确外链采集/扫描 IP `198.51.100.24`（12,800 次）、`203.0.113.45`（135 次）；另检出散 IP 代理池建议按「无 Cookie + 异常路径」托管质询
```

**核心 SQL 样本（13 列规则表重建 + 下游零发散 `MAPJOIN` 过滤）：**
```sql
-- 1. 全量倒序重建 13 列统一规则表（人工审核后执行）
INSERT OVERWRITE TABLE dw_dev.dim_bot_rule_list
SELECT match_field, rule_value, rule_name, rule_type, status
      ,CAST(hit_cnt AS BIGINT), CAST(ip_cnt AS BIGINT)
      ,cf_hit, biz_hit, advice, source, update_dt, remark
FROM VALUES
    ('ua',      'gptbot',          'OpenAI 官方爬虫', 'AI爬虫', 'report', 45200, 320, '已全拦', '无', '保留生效', '官方文档',     '2025-01-16', '-')
   ,('real_ip', '192.0.2.10',      '内部 ERP 同步',   '内部IP', 'report',  6400,   1, '未拦',   '无', '保留生效', '内部IP清单',   '2025-01-16', 'WAF 禁封白名单')
   ,('ua',      'example-crawler', '未知采集爬虫',    '扒取',   'watch',    420,   2, '未拦',   '无', '观察',     '2025-01-16排查','2025-01-16', 'TopIP: 198.51.100.31')
AS t(match_field, rule_value, rule_name, rule_type, status, hit_cnt, ip_cnt, cf_hit, biz_hit, advice, source, update_dt, remark);

-- 2. 下游单行压平 + MAPJOIN（1 行进 1 行出，零数据发散）
WITH bot_rules AS (
    SELECT CONCAT_WS('|', COLLECT_SET(CASE WHEN match_field = 'ua'      THEN rule_value END)) AS ua_regex
          ,CONCAT_WS(',', COLLECT_SET(CASE WHEN match_field = 'real_ip' THEN rule_value END)) AS ip_list
    FROM dw_dev.dim_bot_rule_list
    WHERE status = 'report'
)
SELECT /*+ MAPJOIN(r) */ l.*
      ,CASE WHEN LOWER(l.ua) RLIKE r.ua_regex OR FIND_IN_SET(l.real_ip, r.ip_list) > 0 THEN 1 ELSE 0 END AS is_bot
FROM dw_dev.dwd_demo_access_log l CROSS JOIN bot_rules r
WHERE l.dt BETWEEN '${st}' AND '${ed}';
```

---

### 5. 个人 AI 知识库（`ai-wiki`）
本地优先的智能资料整理与混合检索桌面软件（Windows 原生安装包，零浏览器套壳依赖）：
- `PySide6`（Qt6）原生三栏工作台，支持多级文件夹拖拽打散分类、三层去重（字节 + 感知哈希 + 正文指纹）与 `FTS5 + BGE ONNX` 混合检索；
- 支持 Word / Excel 多工作表 / 图片 / `.zip` 清单全局原格式预览、管理员/访客双密码远程网页访问及保护用户原文件的三入口干净卸载。

![个人 AI 知识库工作台](docs/images/ai-wiki.png)

---

### 6. 跨设备文件同步助手（`file-sync`）
基于原版 `Syncthing` 点对点加密内核封装的纯原生 Windows 桌面同步软件：
- 纯 Python `tkinter` 界面，零浏览器内核依赖、高分屏弹窗自适应、Win32 单实例置顶唤醒；
- 支持内网秒连快连码、手动【立即配对 / 立即推送】主动呼叫、安全更换目录防误删及零残留干净卸载。

![跨设备文件同步助手主界面](docs/images/file-sync.png)

---

### 7. PureNode 节点体检（`node-pick`）
基于 Go 深度精简改造的 Windows / macOS 双端独立桌面节点优选工具：
- Windows（WebView2 约 9 MB 单文件）与 macOS（纯 Go `purego` 原生 Cocoa 窗口 `.app`），支持 GitHub Actions 自动交叉编译发版；
- 支持本地导入、内置优选源、URL 拉取与官方 IPv4 扫描，内置 Clash TUN 虚拟网卡防失真提醒、按需并发测速与自定义格式复制节点。

![PureNode 节点体检主界面](docs/images/node-pick.png)

---

## 技术版图

- **桌面端**：Go（WebView2 / `purego` Cocoa）、Python（PySide6 / tkinter）、Inno Setup 6
- **前端与可视化**：Vue 3、TypeScript、Vite、Pinia、DuckDB-WASM
- **后端与 AI 工程**：FastAPI、Official MCP SDK、SQLite FTS5、BGE ONNX、GitHub Actions
- **数据治理与数仓**：MaxCompute、MySQL、SQL AST 安全护栏、分层混合缓存架构
