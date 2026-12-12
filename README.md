# Table to Chart Pro

Turn tables into polished charts — a cross-platform desktop charting tool built with **Tauri 2 + Rust + Vue 3 + ECharts**.

Paste or import tabular data, pick a chart type, fine-tune series, axes and styles in a property-panel workspace, and export publication-ready images or PDF. Projects, templates and settings persist locally; everything runs offline on your machine.

## Features

- **Data workspace** — table editor with parsing, validation and built-in statistics
- **Chart editing** — series, axis, style and behavior editors with live canvas preview
- **Templates** — built-in template library plus your own saved templates
- **Export** — PNG / SVG / PDF export for reports and slides
- **Cross-platform** — Windows installer and iOS build from one codebase (Tauri 2)
- **Quality gates** — typecheck, lint, unit tests (Vitest) and E2E tests (Playwright) in CI

## Tech stack

| Layer | Technology |
|---|---|
| Shell | Tauri 2 (Rust) |
| UI | Vue 3 + TypeScript + Vite |
| Charts | ECharts 6 |
| Export | jsPDF, SVG renderer |
| Tests | Vitest, Playwright |
| CI | GitHub Actions (Windows NSIS, iOS unsigned IPA, tagged releases) |

## Run locally

```bash
npm install
npm run tauri dev
```

## CI & releases

- `Windows Build` — builds the Windows NSIS installer on push to `main`
- `iOS IPA Build` — builds an unsigned IPA on push to `main` or manual trigger
- `Release` — pushing a `v*` tag creates a GitHub Release with the Windows installer, portable build, SHA-256 checksums, privacy notes and third-party licenses

To release: bump `version` in `package.json` (synced to `tauri.conf.json` at build time), update `CHANGELOG.md`, then tag, e.g. `git tag v1.0.0 && git push origin v1.0.0`.

Windows code signing and iOS device signing require certificates and GitHub Secrets, which are not configured yet; the unsigned IPA is for build verification or later signing.

---

# 表格转图表 Pro

基于 Tauri 2 + Rust + Vue 3 + ECharts 的跨平台桌面图表工具：导入表格数据，选择图表类型，在属性面板工作区里调整系列、坐标轴与样式，导出 PNG / SVG / PDF。项目、模板与设置全部本地保存，离线可用。

本地运行：`npm install && npm run tauri dev`
