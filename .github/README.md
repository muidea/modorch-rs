# GitHub Actions

三个工作流均接受push、PR及手动触发，固定Ubuntu24.04、Rust1.94.0和Python3.12，Action依赖固定发布commit。同一工作流/分支的新运行取消旧运行，运行输出存CI artifact；历史验证目录不改写。

| 工作流 | 验证范围 |
|---|---|
| [CI](workflows/ci.yml) | fmt/check/test/Clippy、Feature组合、Rustdoc、示例、仓库外消费者及有界负载；独立Rust1.85.0 MSRV job；长时stability仅手动执行 |
| [Documentation and Contracts](workflows/docs.yml) | 真实Rust/Python测试输出对应的契约映射、链接/能力/漂移、doctest/Rustdoc与影响范围 |
| [Skills and Templates](workflows/skills.yml) | 托管快照同步、工具负向测试、干净目录安装/模板回放；回放不等于实际Agent评估 |

Skills工作流手动输入`release_report`时，才额外运行独立的发布证据检查。该输入必须指向当前checkout内的实际报告；未提供时不做发布判定。门禁继续核对当前框架与交付指纹、真实命令输出、P0 Agent执行及独立评审，缺失/失败/NotRun返回非零并保留Candidate，不读取固定旧版本报告作为当前批准。

工作流文件和本地actionlint检查不能证明远端执行通过。修改CI不自动提交、推送或发布，也不扩展跨平台、生产容量或Agent宿主支持声明。
