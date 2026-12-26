# 历史缺陷追踪矩阵（任务 A）

轮次代码：R2A = -02 包（PROOF-COMPLETION-AND-G2-READINESS-02，下称 -02）；R2B = -03（SECOND-ROUND-FULL-PROOF-ATTACK，本轮任务书称第二轮）；R3 = -04（THIRD-ROUND-PROOF-DEFECT-ELIMINATION-AND-G2-READINESS-04）。第四轮任务书未在指定公开资料中提供，fourth_round_requirement 统一标注 E。

| issue_id | 主题 | first_seen | historical_description | R2B(-03) 状态 | R3(-04) 状态 | repair_claim / evidence | regression_risk | current_confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HET-HEAD-01 | HEAD 次数界与消元 | -02（H-2） | 36 次结式次数上界 | 原型独立推导，未依赖 | **精确复算修正**：Piece I 5×5 Sylvester 36 紧、deg R_sf=33；Piece II=6；轨道 2 消 r 8×8/消 w 14×14 得 128/32；修正 R2 deg_τ E_θ≤2 为一般 4（Δz=0≤3） | R3 修复声明 + HEAD-resultant-degree-proof/data；R2B 原型不受累 | 低 | A |
| HET-HEAD-02 | HEAD §4 轴线/对称面缺陷 | R2B（D-01/D-02） | rx/rz 颠倒、凹凸性反号、漏顶点截断 | 已上报（失败矩阵 A 组） | 快照未见 R3 处置记录 | 无（待 Owner 修订申请 R-01） | 中（文档层） | B |
| HET-CLAV-01 | CLAV 集合包含公式 | -02（CL-1..） | ∂(A∪B) 分解与 I₀ 使用 | -03 原型未直接依赖该公式 | **R3 重写**：\I₀ 唯一位置；半平面反例证不可省；q₀=(0,577/1000,107/2000) 证伪 R2 伪蕴含；t=0 公共圆周点证伪"公共圆周一律∂Ω" | R3 CLAV-boundary-set-proof/data（机器核验）；-03 是否继承正确版本未验证 | **中** | A（R3 数据）/E（-03 继承面） |
| HET-TORSO-01 | TORSO 认证假阳性 | R3 | 3 个 status='OK'/near=True/cmp=-1 vs 独立 Fraction 区间参考 near=False/cmp=+1（fix28 δ=0.02 + fix26 δ=0.012 三点复现） | **-03 torso 电池 14 用例未覆盖这些反例点**；S1/S2 用例点不同 | R3 以 independent_torso_ref.py（零 R2 导入）证伪；勘误原 JSON 字节不动+独立勘误 JSON | R3 证据充分；-03 未复现亦未反证 | **中高**（-03 allpass 不覆盖此面） | A（R3 反例）/B（-03 无关性） |
| HET-TORSO-02 | phantom 接缝与崩溃 | R3 | phantom 接缝 Rs=28/125 vs yseam=0.18 真值 17/100；point_roots AST Store=2/Load=0；2 次 denominator-zero 未捕获 AssertionError（torso_exact L1238） | -03 未涉及 | R3 T-01 记录 | R3 T-01 关闭条件=构造算法实现 | **高**（torso 生产路径） | A |
| HET-TORSO-03 | 对称面/范围外短路 | R2B（D-04）+ R3（T-01） | x=0 对称面 UNRESOLVED 分支；valid=None→True→UNRESOLVED_CUT 顺序（torso_exact L1398-1416） | -03 组合层以包围盒预短路规避；部件层保留上报 | R3 记录直接调用方风险 | 两轮互补记录；部件层未修 | 中 | A |
| HET-HAND-01 | palm 精确 QE 与候选族 | -02 HL-3/HL-5 + R3（T-02） | HL-5 带内 UNRESOLVED_PALM_TIE；palm QE/交线/折痕候选未实现 | -03 实现遮挡剔除+合成环验证+palm KQE 内部判定；**palm QE 与交线 KKT 仍 fail-closed**（U-05/06） | R3 快照先于 -03 记录缺口 | -03 部分响应（遮挡/环）；palm QE 未动 | 中 | A |
| HET-CROSS-01 | 跨部件组合语义 | R3（T-06 7 方面）+ R2B（组合电池） | 并集归属/遮挡/边界复检 | -03 组合电池 9 用例（WRIST∩FOREARM 实证；边界短路全部件复检） | R3 快照列 7 方面（细节需对表） | -03 部分响应 | 中 | B |
| HET-CMP-01 | 严格 iff 比较器 | -02 CL-5 + R2B + R3 | 统一规范与 oracle 对照 | -03：71 危险点三方一致 + 反例面 | R3：统一比较器 tie36=36/agg363=363/20 mutants rejected | 两套独立验证方向一致；规格文本未统一 | 低 | A |
| HET-CERT-01 | 144 状态口径与真实性 | -02（60/84）+ R2B（v2 144/144）+ R3（T-09） | 见 PROOF-CONSISTENCY-AUDIT §2 | -03 v2 真实运行回填 144/144；**未处理 T-09 指出的硬编码字段与易变 SHA 绑定模式**（时序上 -03 早于 -04） | R3 T-09：硬编码 RESEARCH_VAL 5/7、boundary==degenerate 144/144、fresh 288 SHA 失配（elapsed_s 易变绑定）、kfield 19 vs 20/20、frusta 9 vs 444 | -03 未引用 T-09（早于）；v3 需按 T-09 清单全字段重审 | **高** | A（R3 审计数据） |
| HET-FORMAL-01 | 正式测试/P3-B/TV-NEAR | -02 → R2B → R3（T-08/A-04） | P3-B 形态②与新基线 | -03 已实施基线 v2 并 30 PASS/0 FAIL/12 SKIP（TV-NEAR-01 near_boundary=false 已生效于新 runner） | R3 快照称"未实施/未生效"（656/656 仅旧语义） | **冲突**：若 R3 执行晚于 -03 则其陈述过时；若早于则 -03 是首次实施——时序待 Owner 确认 | 中 | **D（冲突）** |
| HET-GATE-01 | G-P2F-PROOF 门禁体系 | R3（14 项）+ R2B（G1-G11） | 门禁项集合与状态 | -03 用 G1-G11 体系（NOT PASS 结论一致） | R3：14 项 {1 PASS,6 NOT PASS,3 NOT PROVEN,1 NOT RUN,3 BLOCKED}，仅基线完整性 PASS | **两套编号体系未统一**；G7(G_REAL_BODY_AUDIT) 两轮一致 NOT-RUN | 中 | A |
| HET-AUTH-01 | 授权边界 | -02/-03/-04 全程 | D-20/GATE-THR/D-15/G1 签批 | -03 遵守（零生产改动） | R3 A-01..A-08 | 三轮一致：未授权项未动 | 低 | A |
| HET-INTG-01 | 冻结资产完整性 | -02/-03/-04 | r1.2 ZIP 4f06165a…、42 向量 b796fa53…、hash.js 8e5d1365…、HEAD e0171d8d… | -03 复核全部一致 | R3 实测一致 | 三轮交叉一致 | 低 | A |
