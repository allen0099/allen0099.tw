# allen0099.tw

Source of <https://allen0099.tw>, built with [Astro](https://astro.build).

- 內容：`src/pages/index.md`、`src/pages/resume.md`
- 本機預覽：`npm install && npm run dev`
- 部署：push 到 `main` 由 GitHub Actions 自動 build 並發布

## 在沒有 AVX 的 CPU（例如 QEMU VM）上本機預覽

Astro 的 native compiler 在這類 CPU 上會 `Illegal instruction`，改用 WASI binding：

```sh
npm install --no-save --force @astrojs/compiler-binding-wasm32-wasi @rolldown/binding-wasm32-wasi @bruits/satteri-wasm32-wasi
NAPI_RS_NATIVE_LIBRARY_PATH=/nonexistent npm run dev
```

GitHub Actions 不受影響。
