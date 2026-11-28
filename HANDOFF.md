# HANDOFF.md｜跨 Agent 统一接续入口

本仓库已完成向 **GitHub-first + Cloud Execution** 迁移、Linux 云端独立恢复验证及 Windows 原生 v2 基础兼容性预验证；原 Windows 本地工作区已正式冻结为历史备份与未来 P5 安装测试环境。

**下一执行器（Antigravity Cloud）请直接阅读并按 [CLOUD_HANDOFF.md](CLOUD_HANDOFF.md) 与 [PROJECT_STATUS.md](PROJECT_STATUS.md) 接续执行。**

---

## 1. 核心基线快照

- **正式仓库**：`https://github.com/waynewayne893/rei-desktop-pet.git`（当前 `PUBLIC`，`main`）
- **已验证初始资产基线 Commit SHA**：`8e5f592d8f93fd6a0b5485462e3e2a7591b57fd8`（候选标签 `v0.4.0-p4b-candidate`）
- **兼容性预验证分支 Commit SHA**：`6dc14434c1fcaf82ed1a0f996a6a9142b4f5892d`（来自已保留分支 `cloud-bootstrap/p4-compat-preverify`）
- **原生兼容性主控裁定（`REI-P4-COMPAT-MAIN-REVIEW-02`）**：**`BASE_RUNTIME_COMPATIBILITY_PASS`** / **`DETAILED_RUNTIME_VERIFICATION_PARTIAL`**
  - 16 方向逐项映射、`R0C6` 中心死区实际显示行为、完全退出重启持久化与任务事件触发动画留待后续专项验证或 P5 终验，不得标记为已全部通过。
- **当前阶段**：**`REI_V1_0_RELEASED_PROJECT_COMPLETE`**（2026-11-28）。`fix/p4d-package-integrity`（`58e9fe1`）已并入 `main`；P5 实机验收为所有者自述（本流水线未独立观察）；Release `rei-v1.0` 已发布。`feat/p4d-final-assembly` 已被取代，未单独合并。[P4-D QA 报告](07_QA验收/P4-D/P4D_QA_REPORT.md) · [P4-D 交付清单](08_正式交付/P4-D-candidate/P4D_DELIVERY_MANIFEST.json) · [Release](https://github.com/waynewayne893/rei-desktop-pet/releases/tag/rei-v1.0)
- **云端核心环境**：`Ubuntu 24.04.5 LTS` / `Python 3.12.16` / 预装 `Pillow 13.0.0`（`libwebp 1.6.0`、`zlib 1.3`），无 PyPI 访问（无 NumPy/SciPy），详见 [CLOUD_RUNTIME_LOCK.txt](CLOUD_RUNTIME_LOCK.txt)
- **图像生成实测边界**：全部 219 帧美术生产与人工验收均已完成，P4-D 零生图调用
- **权利**：素材再分发权利仍未核实，见 [ASSET_RIGHTS.md](ASSET_RIGHTS.md)。

---

## 2. 接续顺序

项目已完成并归档，无待办阶段。变更或重新发布须另行取得所有者授权；权利方异议按 [ASSET_RIGHTS.md](ASSET_RIGHTS.md) 处理。

---

## 3. 核心交付文档索引

- 云端最终交接手册：[CLOUD_HANDOFF.md](CLOUD_HANDOFF.md)
- 云端恢复与环境锁：[CLOUD_REPRODUCIBILITY_REPORT.md](CLOUD_REPRODUCIBILITY_REPORT.md) · [CLOUD_RUNTIME_LOCK.txt](CLOUD_RUNTIME_LOCK.txt)
- Windows 原生兼容性实测证据：[WINDOWS_COMPAT_TEST_REPORT.md](07_QA验收/P4-COMPAT/WINDOWS_COMPAT_TEST_REPORT.md) · [WINDOWS_COMPAT_TEST_RESULT.json](07_QA验收/P4-COMPAT/WINDOWS_COMPAT_TEST_RESULT.json) · [WINDOWS_NATIVE_VALIDATION_V2.json](07_QA验收/P4-COMPAT/WINDOWS_NATIVE_VALIDATION_V2.json)
- 云端环境与复算指南：[CLOUD_ENVIRONMENT.md](CLOUD_ENVIRONMENT.md) · [REPRODUCIBILITY.md](REPRODUCIBILITY.md)
- 项目实时状态与执行红线：[PROJECT_STATUS.md](PROJECT_STATUS.md) · [AGENTS.md](AGENTS.md)
- P4-B 接管、QA 与矩阵：[AGY_TAKEOVER_REPORT.md](07_QA验收/AGY_TAKEOVER_REPORT.md) · [REI_P4B_QA_REPORT.md](07_QA验收/REI_P4B_QA_REPORT.md) · [REI_P4B_RESUME_MATRIX.json](07_QA验收/REI_P4B_RESUME_MATRIX.json) · [REI_P4B_ASSET_MANIFEST.json](07_QA验收/REI_P4B_ASSET_MANIFEST.json)
- 生图能力边界实测：[AGY_IMAGE_GEN_CAPABILITY_REPORT.md](07_QA验收/P4-B-FIX/capability-test/AGY_IMAGE_GEN_CAPABILITY_REPORT.md)
