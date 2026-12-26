Q12-P2.1-Second-Round-Full-Proof-Attack — GPT 审查入口（READ FIRST）

审查对象：本轮交付包 Q12-P2.1-Second-Round-Full-Proof-Attack/（与 -02 包
Q12-P2.1-PROOF-COMPLETION-AND-G2-READINESS/ 配套，-02 只读）。

先读三件（按序）：

1. RESUME-STATE.md —— 进度总览、21 条技术发现（§二）、后续排程（§三）、环境要点（§四）。
2. 10-counterexamples-and-boundary-cases/失败与反例矩阵-v2.md —— 对 -02 的 4 项缺陷上报
（D-01 HEAD §4 rx/rz 颠倒、D-02 对称面凹凸性、D-03 I_0 叙述、D-04 torso_near 范围外短路）、
本轮 10 项内部失败与修复（全部如实）、10 个数学反例。
3. 10-counterexamples-and-boundary-cases/未解决问题总表-v2.md —— U-01..U-17 未闭环项
（全部 NOT PASS 如实）与 R-01..R-04 Owner 待决项。

核心证据文件（全部为真实运行输出，可复跑验证）：

- research/results/{clav-gamma,torso-frac-tie,head-kkt,hand-prototype}-results.json
—— 六复杂部件原型（CLAV 587.5s / torso 33s / HEAD 21s / HAND 16.5s，全 all_ok）
- research/results/combo-battery-results.json —— 跨部件组合电池（18 部件聚合协议）
- 04-144-software-certificates/sc-runners/evidence/sc7-run-results.json
—— 7 类 SC 真实运行（SC-04/06/07/08/09/10/12 × 12 简单部件，7/7 all_ok）
- 04-144-software-certificates/certificates-144-v2.json —— 144/144 研究验证 VERIFIED（SHA 回填）
- 09-formal-test-results/execution-record.json —— 正式测试 runner 真实执行（30 PASS/0 FAIL/12 SKIP）
- 05-strict-iff-comparator-proof/results/comparator-suite-results.json —— 71 危险点三方一致

审查要点提示：

- 所有"真实运行"结论可由 research/ 与 04/09 目录的脚本复跑（见 reproducibility 段）；
- 状态词汇严格分层：RUN-PASSED ≠ PROVEN ≠ 生产证书；未闭环项 NOT PASS 如实列阻断；
- D-20 授权边界：本轮未做任何 G2 实现/Phase 2/3/5/S1.6/生产代码变更；
冻结包（SHA b796fa53…）与 Jarvis 仓库 HEAD（e0171d8d…）未动。

# Q12-P2.1-Second-Round-Full-Proof-Attack — 交付包 README

任务书：`Q12-P2.1-SECOND-ROUND-FULL-PROOF-ATTACK-03`（最高优先级，第二轮）。Owner 裁定基线不变（P2-1 路线、18 部件严格 iff、禁 P2-2 回退、禁 epsilon/tie 规则、TV-NEAR-01 新基线 near_boundary=false、r1.2 冻结包原字节、G-P2F-PROOF 硬门、生产白名单四文件、hash.js 永不改）。授权边界：只许数学研究/原型/独立验证工具/证书设计与证据/测试设计与执行/G2 准备材料；G2 实现、Phase 2/3/5、S1.6、未授权生产代码变更一律未做。

## 快速入口

| 交付物 | 位置 |
| --- | --- |
| 断点续传状态（进度/发现/环境） | `RESUME-STATE.md` |
| 六复杂部件原型与组合电池 | `research/`（clav_gamma / torso_frac_tie / head_kkt / hand_prototype / combo_battery + results/*.json） |
| 144 软件证书 v2（真实运行回填） | `04-144-software-certificates/`（certificates-144-v2.json、sc-runners/、追踪矩阵 v2） |
| 正式测试 runner 执行记录 | `09-formal-test-results/`（formal-runner-v2.mjs、baseline v2、execution-record.json、EXECUTION-SUMMARY.md） |
| 严格 iff 比较器专项 | `05-strict-iff-comparator-proof/` |
| 根隔离与分支完备性 | `06-root-isolation-and-branch-completeness/` |
| binary64 与超越函数误差证明 | `07-binary64-and-transcendental-error-proof/` |
| 失败与反例矩阵 / 未解决问题总表 | `10-counterexamples-and-boundary-cases/` |
| 工程总报告 | `FINAL-ENGINEERING-REPORT.md` |
| G-P2F-PROOF 准入审计 | `G-P2F-PROOF-GATE-AUDIT.md` |
| 完整性清单 | `SHA256SUMS.txt`、`manifest.json` |

## 一句话状态

六复杂部件原型全部闭环（RUN-PASSED 层）+ 跨部件组合电池全绿 + 144 证书研究验证层 144/144 真实运行回填 + 正式测试 runner 30 PASS/0 FAIL/12 SKIP（如实）；生产实现/生产证书/正式生产测试/G_REAL_BODY_AUDIT 全部因 D-20 未授权保持 PENDING/NOT-RUN；未闭环项全部 NOT PASS 并列阻断（见未解决问题总表）。

# Q12-P2.1 · 第二轮全量攻坚 最终工程报告

任务书：`Q12-P2.1-SECOND-ROUND-FULL-PROOF-ATTACK-03`。执行窗口：2026-12-25～26。全程简体中文。Owner 裁定基线逐项遵守，未重开任何已裁定事项。

## 一、交付总览（对应任务书五项攻坚）

1. 六复杂部件原型逐项清零 ✅

- CLAV（GAP-CPLX-03/04）：`research/clav_gamma_prototype.py`，587.5s，all_battery_ok+all_cross_ok。
- TORSO 分式段（GAP-CPLX-05/06）：`torso_frac_tie_prototype.py`，33s，allpass=True（S1/S2 自检 4/4、模素数度数证书 6/6 命中、电池 14/14）。
- HEAD（GAP-CPLX-01/02）：`head_kkt_prototype.py`，21s，all 双 true（极点电池 6/6 + 交叉验证 6/6）。
- HAND_L/R（GAP-CPLX-08/09）：`hand_prototype.py` v5，16.5s，13 用例电池 + 交叉验证 3/3 全过（指尖精确 tie/近tie±2⁻⁴⁰/内部近点见证认证 ×L/R、palm 内部残余 fail-closed 实测、合成环单元 tie/near/far）。

1. 跨部件组合电池 ✅：`combo_battery.py`（18 部件聚合协议，9 用例 + v2 对照 4 条零矛盾；发现 WRIST_L∩FOREARM_L 真实重叠、跨部件见证复检通过、-02 torso_near 范围外短路缺陷上报）。
2. 144 项软件证书真实闭环 ✅（研究验证层）：7 类 SC runner 真实运行 7/7 全绿 → `certificates-144-v2.json` 144/144 RESEARCH_VALIDATION_VERIFIED（84 份 PARTIAL 全部真实运行回填，证据 SHA 校验；scope_limitations 3 条如实；formal_test/production 字段未动）。
3. 正式测试真实运行 ✅（可跑子集）：新建 runner（冻结 runner 未动），基线 v2（仅 TV-NEAR-01 near_boundary→false，Owner 基线#5；冻结 SHA 校验通过）→ 30 PASS / 0 FAIL / 12 SKIP（skip 逐条如实）。TV-NEAR-01 的 false 有严格算术依据（d−δ_F64=+3/2^57>0，非 tie 规则）。G_REAL_BODY_AUDIT 保持 NOT-RUN+阻断记录。
4. G-P2F-PROOF 准入审计 ✅（完成审计本身）：结论 NOT PASS——阻断项为 D-20 授权边界所致（G_REAL_BODY_AUDIT/生产实现/生产证书/GATE-THR），技术侧已就绪（见 `G-P2F-PROOF-GATE-AUDIT.md`）。

## 二、技术发现与修复

21 条技术发现全文见 `RESUME-STATE.md` §二（1-11 条为此前会话，12-21 条为本轮 HAND/组合/证书/测试阶段新增）。核心六条：

1. 外部点线段夹逼引理：p∉Ω 时 d(p,∂Ω)=min_k d(p,∂P_k) 精确（线段必穿 ∂Ω）——外部 near/tie 无需见证；过度保守方案（v3）会误判 UNRESOLVED，已恢复并附证明。
2. 手部无真实球-球交环：20 球两两 lens 对=0 ⟹ 环层恒空集；环 machinery 由 Pythagorean 合成对 (5,4,3)/1000 覆盖（tie 为解析恒等式 X²=4h²s）。
3. frustum δ-邻域有理构造数学上不可得：⊥d 有理单位向量不存在（|d×e|² 非平方）；曾误判 -02 判定错误，对质后确认全部为我方构造错误（frustum=平端截锥，端盖为垂直圆盘）。
4. torso 历史超时根因：浮点界+线性递减修正 → 精确整数 p 次根+二分（>170s→0.09s，通用）。
5. 候选存在性证书：区间牛顿只证唯一性，无根框可伪候选 → 端点异号证书补齐（torso/HEAD）。
6. -02 §4 实质性缺陷（如实上报）：HEAD 轴线 rx/rz 颠倒（ab）、对称面凹凸性反号+漏顶点截断、I_0 两块半盘、torso_near 范围外短路缺失——全部列入失败矩阵 D-01..D-04，-02 原型结果不受累。

## 三、诚实状态分层（按 -02 STATUS-LEGEND）

- RUN-PASSED（真实运行）：本报告全部 ✅ 项。
- PROVEN：以 -02 各部件最终证明文档为准（18/18 继承）；本轮未新增 PROVEN 断言。
- 生产证书/正式生产测试：144/144 PENDING / NOT-RUN（D-20 未授权）；G-P2F-PROOF 整体 NOT PASS（阻断项为授权，非技术）。
- fail-closed 计数：HAND 残余族（palm-胶囊交线/palm 见证/环部分弧/圆台交线）、torso 分式段内点 tie、组合层内部重叠——UNRESOLVED 是合法判定结果，如实计数不伪造。

## 四、复现指南（摘要）

环境：Windows + Python 3.12（E:\9\Python3.12）+ Node v24.24.0。统一运行口径：`PYTHONIOENCODING=utf-8 PYTHONUNBUFFERED=1`；脚本内 `sys.set_int_max_str_digits(0)`；含中文源码一律用文件而非 heredoc。

```
cd research && python torso_frac_tie_prototype.py      # ~33s
cd research && python head_kkt_prototype.py            # ~21s
cd research && python hand_prototype.py                # ~17s
cd research && python combo_battery.py                 # ~860s
cd research && python clav_gamma_prototype.py          # ~590s
cd 04-144-software-certificates/sc-runners && python sc7_runner.py          # ~3s
cd 04-144-software-certificates && python backfill_certificates_v2.py       # 自校验
cd 09-formal-test-results && node formal-runner-v2.mjs baseline-q12-test-vectors-v2.json execution-record.json  # ~9s
cd 05-strict-iff-comparator-proof && python comparator_suite.py             # ~14s

```

依赖：-02 包（路径 `../Q12-P2.1-PROOF-COMPLETION-AND-G2-READINESS/10-RESEARCH-VALIDATION`，只读）；Jarvis 仓库 HEAD 锁 `e0171d8d45b189ed1034cab2a69570ecee786b44`（只新增 untracked 交付目录，tracked 文件/冻结 runner/冻结基线/hash.js/四生产模块未动——SHA 复核见 SHA256SUMS 核验输出）。

## 五、交接

- GPT 独立审查入口：`GPT-READ-FIRST.txt`。
- Owner 签署建议顺序：失败与反例矩阵 D-01..D-04（-02 修订申请 R-01）→ 基线 v2 追认（R-02）→ P3-B SKIP 处置（R-03）→ G2 架构决策（R-04）→ G-P2F-PROOF 解除阻断的授权（D-20 范围）。
- 断点续传：`RESUME-STATE.md` §三 5-9 项（本轮已完成 5/6/7 与 9 的包内部分；文档 20 项交付物以本包现有文件+两份矩阵+审计为准）。

# Q12-P2.1 · G-P2F-PROOF 准入审计（第二轮末）

任务：`Q12-P2.1-SECOND-ROUND-FULL-PROOF-ATTACK-03`。G-P2F-PROOF 为 G2 硬门。本审计如实列出当前准入状态；任何一项不满足即整体 NOT PASS。

## 1. 准入项状态

| # | 准入项 | 状态 | 说明 |
| --- | --- | --- | --- |
| G1 | 18 部件数学证明（L2） | PROVEN（继承 -02） | 18/18 PROVEN；C-α-01 待 Owner/G1 绑定（不阻断架构） |
| G2 | 六复杂部件研究原型闭环 | RUN-PASSED ✅（本轮） | CLAV/torso/HEAD/HAND_L/R 全 all_ok + 跨部件组合电池全绿 |
| G3 | 144 软件证书研究验证 | 144/144 VERIFIED（本轮真实运行回填） | 证据 SHA 已回填；scope_limitations 3 条如实 |
| G4 | 严格 iff 比较器专项 | 全绿（本轮） | 71 危险点三方一致、反例面实证 |
| G5 | 根隔离完备性与 binary64 误差证明 | 文档+证据固化（本轮） | 06/07 目录；SC-04/06/07/08/09 真实运行 |
| G6 | 正式测试（P3-B runner，基线 v2） | 30 PASS/0 FAIL/12 SKIP（本轮真实执行） | 期望读基线 JSON；G_REAL_BODY_AUDIT 除外 |
| G7 | G_REAL_BODY_AUDIT | NOT-RUN | D-20 未授权——阻断项 |
| G8 | 生产实现（四生产模块扩展） | PENDING | D-20 未授权——阻断项 |
| G9 | 144 生产证书 | PENDING（144/144） | 同上 |
| G10 | GATE-THR 逐对批准 | PENDING | Owner 未逐对批准——保持 |
| G11 | 全包完整性（SHA256SUMS/manifest 一致） | 见 SHA256SUMS.txt/manifest.json | 本轮生成并核验 |

## 2. 结论

G-P2F-PROOF 当前整体状态：NOT PASS（阻断项：G7/G8/G9/G10，均为 D-20 授权边界所致，非技术缺陷）。

- 技术侧（G1-G6、G11）本轮已就绪：六复杂部件原型全清 + 组合协议验证 + 144 研究验证真实闭环 + 比较器/根隔离/binary64 专项固化 + 新 runner 真实执行零失败。
- 解除阻断需要 Owner 授权（D-20 范围）与 GATE-THR 逐对批准；在此之前不得以文档完整度或研究证据冒充生产证书。
- 状态词汇：本审计中 ✅ 均指 RUN-PASSED/RESEARCH-VERIFIED 层，不是 PROVEN 或生产证书。

# Q12-P2.1-Second-Round-Full-Proof-Attack — 断点续传状态（2026-12-25 暂停点）

任务书：`Q12-P2.1-SECOND-ROUND-FULL-PROOF-ATTACK-03`（最高优先级）。Owner 裁定基线不变：
P2-1 路线、18 部件严格 iff、禁 P2-2 回退/近似/CONDITIONAL、禁 epsilon/tie 规则、
TV-NEAR-01 新基线 near_boundary=false、r1.2 冻结包原字节、G-P2F-PROOF 硬门、
生产白名单仅 q12/{ruleVersion,regions,denseGrid,hash}.js、hash.js 永不改。
授权边界：只许数学研究/原型/独立验证工具/证书设计与证据/测试设计与执行/G2 准备材料；
不许 G2 实现、Phase 2/3/5、S1.6、未授权生产代码变更、覆盖冻结基线、PENDING→PASS。

## 一、当前进度总览（六复杂部件原型全部闭环 ✅）

| 部件 | 文件 | 结果 | 运行 |
| --- | --- | --- | --- |
| CLAV (GAP-CPLX-03/04) | `research/clav_gamma_prototype.py` | all_battery_ok=true, all_cross_ok=true | 587.5s 全量重跑 ✅ |
| TORSO 分式段 (GAP-CPLX-05/06) | `research/torso_frac_tie_prototype.py` | allpass=True（S1/S2 自检 4/4、模素数证书 6/6 命中 -02 记录、电池 14/14） | 33s ✅ |
| HEAD (GAP-CPLX-01/02) | `research/head_kkt_prototype.py` | all_battery_ok=true, all_cross_ok=true（极点电池 6/6 + -02 交叉验证 6/6 全 agree） | ~21s ✅ |
| HAND_L/R (GAP-CPLX-08/09) | `research/hand_prototype.py` | all_battery_ok=true, all_cross_ok=true（13 用例电池：指尖精确 tie/近tie±η/内部近点 ×L/R、palm 内部残余 fail-closed ×L/R、合成环单元 tie/near/far；+ -02 交叉验证 3/3 agree） | 16.5s ✅ |
| 跨部件组合电池 | `research/combo_battery.py` | all_ok=true, all_xcheck_consistent=true（18 部件聚合协议 9 用例 + HEAD/CLAV/HAND v2 对照 4 条零矛盾；含跨部件重叠实证） | 857s ✅ |

结果 JSON（均已写入）：

- `research/results/clav-gamma-prototype-results.json`
- `research/results/torso-frac-tie-results.json`
- `research/results/head-kkt-prototype-results.json`
- `research/results/hand-prototype-results.json`

## 二、本轮关键技术决定与发现（必须写入交付物文档）

1. torso 闭式语义修正（v2）：初版自检误把 Nd/Dd 当"θ-极小闭式"在任意 t 与 θ-扫描对比。
真相：θ-极小化乘子满足四次方程无有理闭式；Nd/Dd 是"κ=N/A 驻点值"，仅在 E1(t)=0 处
等于真实距离。已废弃 E1_curve 路线；S1 自检改为"E1 根处闭式 ≡ 直接三维重构足点"
（rel ~1e-15、椭圆残差 ~1e-15）。-02 的 E1/闭式/内壳缩放全部验证无误（独立推导证明
-02 的 r0→c·r0 缩放约定与统一式 E1_c=c²px²A²(c²D2A−N)²+... 零集相同、足点逐项相等）。
2. 历史超时真凶（重大工程发现）：`u_bounds_for_S` 浮点估计后线性递减修正，k≥26 位时
修正量 ~10^(k−16)，每候选框触发小时级循环。改精确整数 p 次根+二分后细分
>170s → 0.09s（117 框）。此修复对未来所有分段/代数根工作通用。
3. ivfast.py（新共享库）：128-bit dyadic、逐运算向外舍入的可靠包封区间算术
（非 epsilon 启发式：每次舍入向外，包封严格成立）。torso 使用；CLAV 已定稿不动 xcore。
4. 候选存在性证书（可靠性修复）：区间牛顿 N⊂框 只证唯一性不证存在性；无根框可被
伪记为候选（p 在水平椭圆内时可产生假 NEAR）。torso/HEAD 均已加端点异号(2D:Krawczyk)
存在性证书；HEAD tiny-box 无证书路径改 fail-closed。
5. HEAD 中心偏置修正（v2）：G = (x−c_x)²/rx²+(z−c_z)²/rz²+(jy²−1)J²（v1 遗漏偏置，
与极点 G=