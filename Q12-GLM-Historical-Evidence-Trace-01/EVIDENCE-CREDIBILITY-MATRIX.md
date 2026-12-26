# 历史证据可信度分类（任务 C；A=有原始证据/B=仅声明/C=仅汇总数字/D=矛盾/E=无法确认）

| 声明 | 级 | 依据 |
| --- | --- | --- |
| 18 部件证明文档架构闭环（-02） | B | 报告声明+DAG 重审（R3 125 节点无环）支撑文档一致性，但"严格 iff 完成"被 R3 否定 |
| R2-SECOND 六复杂部件原型 all_ok | A | results JSON（本 GLM 为执行方，GPT 可复跑脚本核验） |
| R2-SECOND 144/144 研究验证 VERIFIED | **C→B**（部分） | runner+evidence JSON 真实；但仅覆盖该字段，T-09 其余口径未清 |
| R3 T-09（硬编码/288 失配/计数错位） | A | research-evidence-authenticity-audit/ 16/16 + 具体数据 |
| R3 TORSO 3 假阳性反例 | A | independent_torso_ref.py（零 R2 导入）+ 两个 JSON |
| R3 22 类反例库 108/108、比较器 tie36/agg363/20mutants | A | 两次字节一致声明+数据文件 |
| -03 正式测试 30 PASS | A | execution-record.json |
| TV-NEAR-01 near_boundary=false 已生效 | **D** | -03 execution-record vs R3 A-04 |
| G_REAL_BODY_AUDIT NOT-RUN | A | 三轮一致 |
| 生产证书/正式测试 0/144 | A | 三轮一致 |
| r1.2 冻结 ZIP/42 向量/hash.js SHA | A | 三轮交叉一致 |
| -03 HAND palm QE 未实现 | A | -03 U-05/06 与 R3 T-02 一致 |
| 18 部件第四轮任务要求 | E | 第四轮任务书未在指定资料中 |

**严格区分**（本审计维持）：数学证明成立 ≠ 研究原型运行成功 ≠ 研究测试通过 ≠ 证书准备完成 ≠ 生产证书完成 ≠ 正式测试通过。任何单项不得自动推导至相邻层级。
