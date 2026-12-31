# Sunday 的项目

用 Vue 3、Vite、JavaScript 和 Less 搭建的个人作品集。

## 本地开发

使用 Node.js 22.12 或更高的 22.x 版本。

```sh
npm ci
npm run dev
```

运行 `npm run build` 生成 `dist/`，使用 `npm run preview` 在本地预览生产构建。

## GitHub Pages

在仓库的 **Settings → Pages → Build and deployment** 中将 **Source** 设为 **GitHub Actions**。推送到 `master` 后，部署工作流会构建首页并发布 `dist/`。也可以在 **Actions** 中手动运行该工作流。
