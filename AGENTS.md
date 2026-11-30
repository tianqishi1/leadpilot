# AGENTS.md — leadpilot 仓库边界（对任何在此仓库工作的 AI agent 强制生效）

## 0. 使命与非目标

AI 营销获客系统 P0：双引擎（采集+背调）/门禁/证据/评测/控制台。
非目标：不做群发轰炸；不做无证据的线索结论；不绕过平台规则抓取。

## 1. 硬约束（不可协商）

1. 线索卡必须挂证据来源；背调结论不得臆造，缺失数据显式标注。
2. live 连接器选择器是脆弱面：页面改版必须被 eval 门禁拦截，禁止静默降级为"看起来能跑"。
3. 交付（digest）无 webhook 时 console 兜底；对外发送必须可审计。
4. dev 默认 sqlite + mock 零外部依赖；密钥不入库。
5. 唯一实现依据 = docs/tech-implementation-detailed-v0.1.md；偏离需先改文档（ADR）。

## 2. 风险分层（人参与边界）

| 层 | 变更类型 | 门禁 | 人 |
|---|---|---|---|
| L0 | 文档、话术、新增评测 | pytest 全绿 | 自动合并 |
| L1 | 连接器/引擎/门禁逻辑 | 全绿+chaos | 异步审证据 |
| L2 | 对外发送行为、抓取边界、**本文件** | — | 必须人审 |

## 2.5 Ask-first（先问人，再动手）

以下变更无论层级，必须先问人并获同意再动手：新增依赖（运行时/开发）；DB schema/迁移；
CI/发布配置；评测基线/阈值/judge 校准种子；新增外部写操作；放宽硬约束或修改本文件。
L2 变更还必须先填 `docs/specs/TEMPLATE.md`（一页纸规格，人写意图与验收，批准后才动代码）。

## 3. 变更流程（每次迭代必须走）

1. 读本文件。2. 检索 docs/decisions/ 相关 ADR + tests 失败案例。
3. 提案 = 代码 + 用例同一提交。4. 跑门禁（§6）。5. 按 §2 路由。
6. 回写：新决策→ADR；新坑→§5；失败→用例。

## 4. 沉淀地图

- `docs/decisions/`：架构决策；`docs/tech-implementation-detailed-v0.1.md`：实现依据（检索）。
- `tests/`（chaos/connectors/gates）：可执行边界。
- `docs/specs/`：一页纸需求规格（L2 强制；人写意图+验收，agent 写实现+回归）。
- `docs/badcases/`：人工纠正 → 候选评测用例回流（模板见 docs/badcases/TEMPLATE.md）。

## 5. 坑（已知误导点）

- 模块化单体 + worker 两进程是故意决策；不要拆微服务。
- 连接器 v1 选择器待校准：mock 全绿不代表 live 可用，报告必须标注 mode。
- pyproject 已配 pythonpath=src；测试不要手动 sys.path hack。
- 默认端口 8000 与 afterpilot 相同：两项目同跑时用 API_PORT 错开；残留旧服务会让对方误连
  （afterpilot dev.py 已加身份校验；本仓库起服务前确认端口空闲）。

## 6. 验证命令

```bash
pip install -r requirements.txt
python -m pytest -q                     # 16 项
python scripts/dev.py                   # 离线 mock 全链路
```
