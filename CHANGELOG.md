# SAI Create 更新日志

## v1.0.340 (Build 340) — 2026-12-09

### 重点变更
- **外置 AI 插件独立分离（Android / iPad / Windows）**：将 `NAI4 · NovelAI`（`ext.sai.nai4`）与 `Stable Diffusion WebUI`（`ext.sai.webui`）彻底移出主程序安装包，主程序不再内置 AI 插件与 `artists.json` 画师词库。
- **凭码下载与认证加密包（`.saiext`）**：插件中心新增外置扩展凭码下载流程（现代模式「外置扩展」页与经典模式列表底部均支持）。扩展包采用 `PBKDF2-HMAC-SHA256 + SHA-256-CTR + HMAC-SHA256` 认证加密，客户端无硬编码下载码；下载后自动校验 SHA-256、解密并释放画师词库，卸载时自动清理关联资源。
- **入口与旧配置清理**：移除主菜单与简约模式工具栏中的默认静态 NAI4 入口；旧版本遗留的内置 AI 插件配置升级后自动忽略，不引发报错。

### 平台说明
- **Android (`arm64-v8a`)**：已通过 16KB 页对齐校验，安装包内 0 个 `nai4` 资源残留；支持应用内检查更新与 SHA-256 校验覆盖安装。
- **iPad (`arm64`)**：已剔除 Android 预测模型与外置 NAI4 资源（18.27 MB），支持 SideStore / AltStore 更新源自动识别。

---

## v1.0.339 (Build 339) — 2026-12-09
- 新增 Android 应用内自动检查更新（设置 → 备份与恢复 → 应用更新），支持静默启动检测、镜像回退下载、SHA-256 校验与一键唤起系统覆盖安装。

## v1.0.338 (Build 338) — 2026-12-09
- 新增 400ms 方案 B 开屏动效与 Android 12+ / iPad 深浅色自适应启动底图。
- 发布 iPad AltStore / SideStore v2 更新源（`source.json`）。

## v1.0.337 (Build 337) — 2026-12-09
- 修复 Android 11+ / HyperOS 冷启动阶段在 `DecorView` 未就绪时调用全屏 `WindowInsetsController` 导致的空指针闪退。

## v1.0.336 (Build 336) — 2026-12-08
- 修复 iPad 端 Apple Pencil 压感、默认全屏模式与专业模式左右侧栏丢失问题。
- 简约模式左侧栏与顶部栏工具库新增「水平翻转」「垂直翻转」。
