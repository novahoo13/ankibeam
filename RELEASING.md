# 发布与维护手册

> 记不清的时候只看这一页。

## 仓库分工

| 仓库 | 可见性 | 放什么 |
|---|---|---|
| `novahoo13/ankibeam`（本仓库） | 公开 | 扩展代码 + 官网 `website/`，**唯一的代码主仓库** |
| `novahoo13/ankibeam-internal` | 私有 | 产品规划、方案、开发记录、归档代码。**没有任何 CI，和本仓库没有自动关联** |

本地把私有文档仓库克隆到 `internal/`（已在 `.gitignore` 中，不会被提交）：

```bash
git clone https://github.com/novahoo13/ankibeam-internal.git internal
```

之后 `internal/` 里照常 `git add / commit / push`，提交的是私有仓库。

## 日常开发

- 在 `main` 上开发，或开个分支再合并回 `main`。
- 扩展改了样式类名后：`npm run css:build`（`styles/tailwind.min.css` 需要提交）。
- 测试：`npm test`

## 改官网

1. 修改 `website/` 下的文件，提交并推送到 `main`。
2. 结束。Cloudflare Pages 会自动部署（只在 `website/` 有变化时才构建）。

本地预览：`cd website && npm install && npm run dev`

## 发布扩展新版本

1. 同时修改两处版本号为新版本（例如 `1.0.3`）：
   - `manifest.json` → `"version"`
   - `package.json` → `"version"`
2. 提交并推送到 `main`。
3. 打标签并推送：

   ```bash
   git tag v1.0.3
   git push origin v1.0.3
   ```

4. GitHub Actions（`release.yml`）会自动：核对版本号 → 跑测试 → 构建 CSS → 打包 → 创建 GitHub Release 并附上 `ankibeam-v1.0.3.zip`。
   版本号不一致时会直接失败，改好后删掉标签重打即可：

   ```bash
   git tag -d v1.0.3
   git push origin :refs/tags/v1.0.3
   ```

5. 从 Release 页面下载 zip，上传到 [Chrome Web Store 开发者后台](https://chrome.google.com/webstore/devconsole) → 提交审核。

本地打包（不发版，只想要个 zip）：`npm run package`，产物在 `dist/`。

## 不要做的事

- 不要在别处保留代码副本再“同步”过来，本仓库就是唯一来源。
- 不要把规划文档、密钥、`.env` 放进本仓库；文档放 `internal/`。
