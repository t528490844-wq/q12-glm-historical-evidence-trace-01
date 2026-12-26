# 证明材料一致性审计（任务 B）

## 1. 数学定义/命题一致性
- **已确认一致**：near ⟺ cmp≤0（tie 归 near）在 -03 与 R3 统一比较器行为一致；闭集边界含于成员（≤）三方一致。
- **术语混用点**：-02/-03 用 RUN-PASSED/PROVEN/PENDING/NOT PASS（STATUS-LEGEND）；R3 用五层级 L1..L5 与 NOT-PROVEN/NOT-RUN 字段词。两套词表无官方映射表（影响：跨轮阅读需人工翻译；risk=状态误读）。
- **signExact/sign(distance)**：R3 记录 R2 G2 准备包与 DOC-11 存在 6 类接口冲突（(partId,p) vs (p,delta)、3 键返回、E_UNRESOLVED_FAIL_CLOSED、signExact(min_k dist2)）——【已确认冲突】，需 Owner 裁定唯一接口契约。

## 2. 证明完成度口径冲突（最大不一致）
- -03 GATE-AUDIT G1："18 部件数学证明 PROVEN（继承 -02）"。
- R3："18/18 严格 iff 数学证明未完成；G-P2F-PROOF 第 1/2 项 NOT PASS"；18 部件重审 DAG 125 节点/198 边无环，但 P2 最终包 16 部件 PROVEN/PROVEN-IV、2 CONDITIONAL、6 复杂部件精确 SDF NOT-PROVEN。
- 【冲突】两轮对"数学证明"的语义不同（文档架构闭环 vs 生产级精确 iff）。**建议 Owner 发布官方映射**：PROVEN(文档) ≠ PROVEN(生产级 iff)。

## 3. 研究验证计数三方演进
- -02：60 VERIFIED/84 PARTIAL（T-09 指其含硬编码 RESEARCH_VAL 5/7 与 boundary==degenerate 同值 144/144）。
- -03 v2：以 7 类 SC 真实运行把 84 份升级为 VERIFIED（证据 SHA 回填）——**该回填仅覆盖 research_validation 字段**；-02 证书中 T-09 指出的其余口径缺陷（math_proof=PROVEN 语义、boundary==degenerate 同值字段、易变 elapsed_s 绑定模式）**未清除**；且 -03 v2 的 evidence_sha256 同样绑定含 elapsed 的运行 JSON（**同一缺陷模式延续**，重跑必失配）。
- R3：L2 研究验证（研究口径）60/144；L4/L5 0/144。
- 【冲突】三方数字不可直接相加比较；需按 R3 五层级口径重建统一台账。

## 4. 门禁体系
- -03 GATE-AUDIT 11 项（G1..G11）；R3 14 项（JSON：c8f35445…32KB）。两套并存的集合差异未解释。G7/G_REAL_BODY_AUDIT 与"基线完整性 PASS"两轮一致。

## 5. TV-NEAR-01 生效状态
- r1.2 冻结：true；Owner 基线#5：false；-03 已按 v2 实施（30 PASS）；R3 快照称"尚未生效、A-04 新基线重制授权缺失"。【冲突·时序待定】

## 6. 部件定义/part_id
- 两轮均为 P-01..P-18/16-17=HAND_L/R，未见命名漂移。【一致】

## 7. 历史失败是否消失
- -03 失败矩阵 F-01..10 与 R3 保留的 34 条失败/超时记录（含 R2_check_certificates_144 exit=1 fail_count=288）方向一致；R3 更完整（含 wrapper run_single_logged.py 恒 exit=0、须读 meta.json 的注意事项）。【一致】

## 8. G2 准备 vs 实施授权
- R3 明确"Do NOT treat G2 prep pack as G2 authorization"；-03 未写任何 G2 实施声明。【一致】

## 9. 审计局限
- r2/GPT-REPORT-ALL.md、r3/manifest.json、r3/SHA256SUMS 抓取受 ~10KB（字符数）截断，快照仅代表公开可见前缀。
- 与本地第二轮交付原件（Owner 授权历史材料，第一手 SHA 基准）比对：5/7 件 BYTE-EQUAL（FINAL-ENGINEERING-REPORT.md、G-P2F-PROOF-GATE-AUDIT.md、GPT-READ-FIRST.txt、失败与反例矩阵-v2.md、未解决问题总表-v2.md）；**2 件未获等同性确认**：GPT-REPORT-ALL.md（快照 15782B vs 本地 66329B，截断件且自第 0 字节即分歧——疑似渲染提取/公开版注记差异）、RESUME-STATE.md（快照 14035B vs 本地 14536B，首个分歧在 1053 字节处，非截断特征，原因无法从指定资料确证）。此两件不得用作与本地原件的等同性证明，其引用内容以"公开快照文本"名义单独成立。
- r3 快照无本地原件对照（第三轮本地交付目录未获授权读取，仅用公开快照）。
- 以上全部标注于 evidence-index.json。
