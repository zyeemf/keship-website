# KeShip 镜像发放目录（download/）

## 用途

存放镜像下载与安装指南页（`index.html`）与线路配置（`mirror-status.json`）。**镜像本体托管在 ModelScope，不在本目录**（6.47 GB 超出站点托管限额，且外部托管跨域无法 HEAD 探测，故用配置清单方案）。

## 当前分发架构（2026-11-11 口径）

| 线路 | 渠道 | 说明 |
|---|---|---|
| 国内 | ModelScope 仓库 `zyeemf/KeShip-WSL-Image` | 阿里 CDN、免登录、单文件约 6.47 GB 直下；**版本选择器里选 `v0.2.3`** |
| 国际 | **同上**（统一托管） | ModelScope 全球可访问，国际/国内同源，不做双源分发 |
| 备用 | 阿里云盘 | `mirror-status.json` 的 `backup.url`/`backup.code` 就绪后自动显示 |
| 应急 | GitHub Release 分卷（4×1.9GB） | **预案**：仅当 ModelScope 故障时启动——上传发布资产库 `v<版本>/parts/` 中的现成分卷，把 `intl.url` 改回 Release tag 页即可 |

> 旧仓库 `zyeemf/KeShip-V010-WSL-Image` 只保留 v0.1.0 历史版本，**不得再作为下载入口**。

## 唯一数字源

`mirror-status.json` 的 `version` / `releaseDate` / `sizeGB` / `sha256` / 两条 `url` 是全站数字的**唯一来源**；
页面用 `data-cfg` 占位由 `main.js` 填充，改版只改这一处。`verify_site.py` 从该清单读版本号、不硬编码。

## 如何更新版本（维护者）

1. 构建新镜像（基准在 `E:\WSL\images\`）→ 导出 tar + 算 SHA256；
2. `ms_upload.sh <新tar> "说明" v0.x.x` 上传 ModelScope（自动打版本 tag）；
3. 本目录 `mirror-status.json`：更新 4 个字段与两条 url，确认两条线路 `ready:true`；
4. （可选）阿里云盘备用：填 `backup.url` + `backup.code`；
5. 静态文案（不含 `data-cfg` 的句子）逐处同步；
6. 跑 `verify_site.py` + `verify_layout.cjs`，再 `deploy_site.py push github`（**L3，需明确授权**）。

> ⚠ ModelScope 机审严格：仓库内**严禁上传图片/截图**（2026-10-18 曾有 GUI 截图被整体 revert）。README 与 .bat 为纯文本，安全。
> ⚠ `.bat` 必须 CRLF；上传通道的 git 会把 LF 归一，仓库 `.gitattributes` 已加 `*.bat -text`（2026-11-11 实测修复）。

## 镜像规范（发放时核对）

- 内容：Ubuntu 24.04 LTS + ROS 2 Jazzy + Gazebo Harmonic 8.15.0 + Qt 5.15 + KeShip 及全部依赖（已编译就绪）+ 中文字体；
- 当前 **v0.2.3**：镜像 `6,474,567,680` 字节（约 6.47 GB / 6.03 GiB），导入后约 7 GB，SHA256 `18f3ee19e76424937dea7a6a37d9775b1f2fec88bf67bc9c251fea178e68954c`；
- v0.2.3 是**补丁版**，镜像与 v0.2.0 / v0.2.1 是同一个文件，代码更新（外部通信网关等）由随包更新器下发；
- 学生安装：**双击 `KeShip-Install.bat`**（选镜像 → 选位置 → 起名字 → 自动校验与导入），启动双击 `KeShip-Start.bat`；名字写入 `keship.cfg`，启动器 / 更新器按此读取；
- 手工 `wsl --import` 仅作备用，不写进主流程；
- 导入失败最常见原因：`.tar` 不完整——安装器会自动比对 SHA256。

## 历史说明（已废弃，保留留档）

- v0.1.0（2026-10-26 重建版）：约 6.2 GB、SHA256 `0c747646…`、旧仓库 `KeShip-V010-WSL-Image`，已停止作为入口；
- 2026-10-17 前：镜像放本目录 + HEAD 探测就绪——已废弃（CORS 拦跨域探测 + 体积超托管限额），改配置清单方案；
- 旧版网站曾提供 `KeShip-v1.0.0.zip` 入口（2025-08-09），从未发布且内容已远落后，已移除。
