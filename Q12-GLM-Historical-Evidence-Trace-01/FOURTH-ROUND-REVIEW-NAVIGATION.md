# 第四轮审查导航（任务 D；不替 GPT/Owner 下技术结论）

## 最高风险（建议 GPT 优先）
1. **HET-CERT-01/T-09**：144 证书口径三方不一致 + 硬编码/易变 SHA 绑定模式（含 -03 v2 的同模式延续）。需 GPT 直接核验：certificates-144-v2.json 的全部字段语义（不止 research_validation）。
2. **HET-TORSO-01/02**：3 个认证假阳性 + phantom 接缝 + 分母零崩溃——生产路径级风险。-03 的 torso allpass 未覆盖这些点。
3. **HET-HEAD-01**：次数界修正（36→33/128/32）——核对 -03 HEAD 原型是否隐式依赖旧上界（结论：未依赖，但需 GPT 复核）。
4. **HET-CLAV-01**：集合包含公式重写——核对 -03 CLAV 原型的遮挡聚合是否基于正确公式。
5. **HET-FORMAL-01/TV-NEAR 时序**：两轮陈述冲突，需 Owner 确认轮次执行时序后定位"首次实施"。

## 已被覆盖/待覆盖
- -03 已部分响应：HAND 遮挡/环（T-02 部分）、跨部件组合（T-06 部分）、P3-B 形态②与基线 v2（T-08/A-04 部分——若 -03 在后）。
- 未见第四轮覆盖确认：TORSO 构造算法（T-01）、palm QE（T-02 余项）、144+72 格证书（T-05）、G1 规格锁签批（A-02）、DOC-11 接口冲突裁定（A-05/OD-01..12）。

## 阻断分类
- 技术阻断：T-01/02/03/04/05/09（需独立数学证明或真实软件验证，非文档可解）。
- 授权阻断：A-01..A-08（D-20、G1 签批、新基线重制、接口裁定、D-15/GATE-THR）。
- Owner 裁定：轮次时序、18/18 PROVEN 语义映射、TV-NEAR 生效点、R-01..R-04（-03 提出）。
- 不能靠改文档解决：一切生产级 iff、144+72 证书、正式测试（须真实实现+真实运行）。

## 建议 GPT 直接核验的原始证据
- R3：G-P2F-PROOF-final-audit.json（32KB，c8f35445…）、research-evidence-authenticity-audit/test-execution-records.json（248KB，c546f644…）、TORSO 两个反例 JSON、18-part-reaudit。
- R2B：research/results/*.json、sc7-run-results.json、execution-record.json、certificates-144-v2.json。
