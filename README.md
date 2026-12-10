# Rei Desktop Pet | 绫波丽桌面宠物

**EVA Desktop Pets Series** · [Asuka](https://github.com/waynewayne893/asuka-desktop-pet) · [Rei](https://github.com/waynewayne893/rei-desktop-pet) · [DSH Desktop Pet](https://github.com/waynewayne893/DSH-Desktop-Pet)

**A multi-variant, unofficial EVA-inspired desktop pet engineering project for Codex Desktop Pets.**

面向 Codex Desktop Pets v2 的三形态桌宠工程实践，以角色美术一致性、标准化动画资产、跨平台构建和可追溯验收为核心。

> **Project status / 项目状态：** **绫波丽桌宠 V1.0 已结项并发布 Release [`rei-v1.0`](https://github.com/waynewayne893/rei-desktop-pet/releases/tag/rei-v1.0)（2026-11-28）。** 三套标准动作（171 帧）及 16 方向注视（48 帧）已人工美术验收；三套 v2 扩展图集已并入 main，并通过离线 QA 与本仓库校验器；Windows 实机验收由项目所有者自行完成（所有者自述，本流水线未独立观察）。公开展示与 Release 不等于开源或获得素材再分发授权，素材权利仍未核实。

## ✨ Featured: 三形态绫波丽 / Three-outfit Rei

<p align="center">
  <img src="07_QA验收/P4-B/comparison-gifs/running-right-three-form-light.gif" alt="running-right, three outfits" />
  <img src="07_QA验收/P4-B/comparison-gifs/jumping-three-form-light.gif" alt="jumping, three outfits" />
  <img src="previews/qa/look-sweep-three-form-light.gif" alt="16-direction gaze sweep, three outfits" />
</p>

Three independent Codex Desktop Pets of Rei Ayanami — school uniform (`rei-school`), white plugsuit 00 (`rei-white`), and black plugsuit 09 (`rei-black`) — each with 9 standard animation states and 16 pointer-following gaze directions (1536 × 2288 v2 atlas, 74 filled / 14 blank cells). Status: **complete and archived (2026-11-28)**; art accepted and runtime-accepted locally by the project owner (owner-reported).

三套独立的 Codex 桌面宠物：校服（`rei-school`）、白色战斗服 00（`rei-white`）、黑色战斗服 09（`rei-black`），各含 9 种标准动画与 16 个跟随鼠标的注视方向（1536 × 2288 v2 图集，74 格有效 / 14 格空）。状态：**已结项并归档（2026-11-28）**；美术已验收，由项目所有者在本机完成安装与运行验收（所有者自述）。

**Full atlas preview / 整张图集预览** (`rei-school`, v2 extended, 1536 × 2288, 8 × 11 cells of 192 × 208):

![rei-school extended atlas](07_QA验收/P4-D/contact-sheets/rei-school-extended-contact-light.png)

White and black v2 contact sheets: [白色战斗服](07_QA验收/P4-D/contact-sheets/rei-white-extended-contact-light.png) · [黑色战斗服](07_QA验收/P4-D/contact-sheets/rei-black-extended-contact-light.png). Standard (v1) contact sheets: [校服](03_校服绫波丽/P4-B/delivery/standard-contact-sheet.png) · [白色](04_白色战斗服/P4-B/delivery/standard-contact-sheet.png) · [黑色](05_黑色战斗服/P4-B/delivery/standard-contact-sheet.png).

### States / 动画状态

`idle` 6 · `running-right` 8 · `running-left` 8 · `waving` 4 · `jumping` 5 · `failed` 8 · `waiting` 6 · `running` (working/thinking pose) 6 · `review` 6 · gaze: 16 directions (000° up … 090° right … 180° down … 270° left, clockwise).

Per-state three-form GIFs already on `main`: [`07_QA验收/P4-B/comparison-gifs/`](07_QA验收/P4-B/comparison-gifs/). The gaze sweep is a new preview assembled 1:1 from accepted P4-C frames: [`previews/qa/`](previews/qa/).

### Current status / 当前状态

- **Art acceptance:** 171/171 standard frames and 48/48 gaze frames recorded as accepted.
- **Reproducibility:** Linux cloud reconstruction of the three standard atlases recorded as pixel-identical and PNG SHA-256 identical to the Windows baseline.
- **v2 packages:** three extended atlases (74 filled / 14 blank cells each, `R0C6` = accepted `idle` frame 0) merged into `main` from `fix/p4d-package-integrity` @ `58e9fe1`; 264/264 cells passed offline QA. Re-verified before release (2026-11-28): all 31 SHA-256 entries match, each ZIP contains exactly `<id>/pet.json` + `<id>/spritesheet.webp`, and this repo's validator (`validate_atlas_image`, `require_v2=True`) reports `ok: true`, 0 errors, 0 warnings for all three, with no one-solid-component flags.
- **Runtime:** installed and accepted locally on Windows by the project owner on 2026-11-28 (**owner-reported**; no independent recording by us).
- **Release:** [`rei-v1.0`](https://github.com/waynewayne893/rei-desktop-pet/releases/tag/rei-v1.0) published 2026-11-28.

### Install / 安装

1. Download the ZIP for the outfit you want from the [**rei-v1.0 Release**](https://github.com/waynewayne893/rei-desktop-pet/releases/tag/rei-v1.0): `rei-school-codex-pet-v2.zip`, `rei-white-codex-pet-v2.zip` or `rei-black-codex-pet-v2.zip` (check against `SHA256SUMS.txt`).
2. Unzip and put the `rei-school` / `rei-white` / `rei-black` folder (`pet.json` + `spritesheet.webp`) into `%USERPROFILE%\.codex\pets\<pet-id>\`.
3. In Codex Desktop open **Settings → Pets**, click **Refresh**, select the pet (绫波丽·校服 / 绫波丽·白色战斗服00 / 绫波丽·黑色战斗服09), then show it.

Use a different folder per pet id; do not overwrite other pets. 下载 Release 中对应的 zip，解压后把宠物文件夹放进上述目录，在 Codex 桌面版“设置 → Pets”刷新并选择即可。

Sister project: [asuka-desktop-pet](https://github.com/waynewayne893/asuka-desktop-pet) and its [asuka-summer-v1.0 Release](https://github.com/waynewayne893/asuka-desktop-pet/releases/tag/asuka-summer-v1.0). All three Rei outfits are also bundled as skins in the [DSH Desktop Pet](https://github.com/waynewayne893/DSH-Desktop-Pet) engine. 三套绫波丽也已作为皮肤内置于 DSH Desktop Pet 桌宠引擎。

> **Disclaimer / 声明：** Unofficial fan work. The character and franchise belong to their respective rights holders; this is not an official product and is not affiliated with or endorsed by them or OpenAI. The Release is provided as-is for personal, non-commercial use and is **not** a license or rights clearance. 非官方粉丝作品，角色及相关权利归其权利人所有；Release 仅供个人非商业使用，不构成授权。

### Credits and workflow / 制作流程

Frames were produced from frozen masters, then taken through parameterized RGBA normalization (scale and translate; no redrawing of accepted art), staged human review, atlas assembly, offline QA, and cloud reconstruction under a shared v2 atlas protocol (192 × 208 cells). The [Desktop Pet Developer skill](docs/DESKTOP_PET_DEVELOPER_SKILL.md) records the reusable pipeline.

## Character variants / 角色版本

| Pet ID | Display name | 角色形态 | Standard frames | Gaze frames | Recorded status |
| --- | --- | --- | ---: | ---: | --- |
| `rei-school` | 绫波丽·校服 | 校服 | 57 | 16 | V1.0 已发布；所有者本机验收（自述） |
| `rei-white` | 绫波丽·白色战斗服00 | 白色战斗服（00） | 57 | 16 | V1.0 已发布；所有者本机验收（自述） |
| `rei-black` | 绫波丽·黑色战斗服09 | 黑色战斗服（09） | 57 | 16 | V1.0 已发布；所有者本机验收（自述） |

Three independent pets; no runtime outfit switching. 三套独立宠物，不包含运行时形态热切换。

## Technical specifications / 技术规格

| Specification | Value |
| --- | --- |
| Frame canvas | 192 × 208 RGBA |
| Neutral character height | 188 px |
| Foot anchor | (96, 195) |
| Standard atlas | 1536 × 1872, 9 rows |
| Extended v2 atlas (released) | 1536 × 2288, 8 × 11 grid |
| Occupied cells per v2 atlas | 57 animation + 16 gaze + 1 neutral (`R0C6`) |
| Delivery format | Lossless WebP + pet.json |
| Processing | Python / Pillow |

## Engineering workflow / 工程流程

```mermaid
flowchart LR
    A[Frozen master] --> B[RGBA normalization]
    B --> C[Animation and gaze]
    C --> D[Human review]
    D --> E[Atlas assembly]
    E --> F[Offline QA]
    F --> G[Desktop validation]
```

## Documentation / 工程文档

| Resource | 内容 |
| --- | --- |
| [Project status](PROJECT_STATUS.md) | 阶段记录与证据（2026-11-28 已更新） |
| [Asuka reuse matrix](01_设计规范/ASUKA_REUSE_MATRIX.md) | 从明日香项目继承的工程能力 |
| [Reproducibility](REPRODUCIBILITY.md) | 资产完整性与标准图集重建 |
| [Cloud validation](CLOUD_REPRODUCIBILITY_REPORT.md) | 跨平台复算证据 |
| [Atlas tools](06_共用工具/rei_atlas_tools.py) | 跨平台图集工具 |
| [Desktop Pet Developer skill](docs/DESKTOP_PET_DEVELOPER_SKILL.md) | 通用桌宠开发流程（可移植技能说明） |
| [Compatibility notes](09_项目文档/CODEX_PETS_COMPATIBILITY.md) | 原生协议验证边界 |
| [P4-D QA report](07_QA验收/P4-D/P4D_QA_REPORT.md) · [Windows P5 guide](07_QA验收/P4-D/WINDOWS_P5_ACCEPTANCE_GUIDE.md) | P4-D 装配、264 格离线 QA 与 P5 指南 |
| [Asset rights](ASSET_RIGHTS.md) | 素材权利与发布范围 |
| [Agent guidelines](AGENTS.md) / [Handoff](HANDOFF.md) | 工程保护及接续入口 |

## Related project / 关联项目

The [Asuka Desktop Pet project](https://github.com/waynewayne893/asuka-desktop-pet) established the character-to-atlas workflow. Rei extends it with parameterized normalization, staged human review, cloud reconstruction and structured validation. Asuka’s latest published variant is **[明日香·黄裙夏日版 V1.0](https://github.com/waynewayne893/asuka-desktop-pet/releases/tag/asuka-summer-v1.0)**.

## Rights and release scope / 权利与发布范围

**Unofficial, fan-made, non-commercial.** Neon Genesis Evangelion characters, names, designs and trademarks belong to their respective rights holders (khara, Inc., GAINAX and other licensors). This project is not affiliated with, endorsed by or sponsored by them or OpenAI. Rights have **not** been cleared; nothing here is a license to the character material.

**非官方粉丝自制作品，非商业用途。** 《新世纪福音战士》角色、名称、设计及商标归其各自权利人所有（khara、GAINAX 及其他授权方）。本项目与上述权利人、OpenAI 均无关联，也未获其认可或赞助。素材权利**未经核实**，本仓库不授予任何角色素材的许可。

**Takedown / 下架：** If you are a rights holder and want any content removed, please [open an issue](https://github.com/waynewayne893/rei-desktop-pet/issues) or contact [@waynewayne893](https://github.com/waynewayne893) on GitHub — the owner will promptly remove the affected content upon receiving the notice. 权利人如需下架，请[提交 issue](https://github.com/waynewayne893/rei-desktop-pet/issues) 或通过 GitHub 联系 [@waynewayne893](https://github.com/waynewayne893)，收到下架通知后将及时下架相关内容。

当前仓库公开可见，但公开可见不等于已经完成授权审查、开源许可或公开发行。当前 main 未发现仓库级 LICENSE，不能据此推定工具或素材获准再分发；详见 [ASSET_RIGHTS.md](ASSET_RIGHTS.md)。其中 **绫波丽桌宠 V1.0** 的 [Release](https://github.com/waynewayne893/rei-desktop-pet/releases/tag/rei-v1.0) 是仓库所有者在知晓权利风险后于 2026-11-28 明确决定发布的，素材权利**仍未核实**，该 Release 不构成授权；相关素材存在被权利人要求下架的风险。

---

*Personal engineering portfolio · GitHub-first · Cross-platform asset pipeline · Human-in-the-loop QA*
