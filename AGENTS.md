<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

---

## 双远程推送 / Dual-push (GitHub + GitLab)

自 2026-10-16 起本仓库镜像到自建 GitLab。提交后请同时推送：

| Remote | URL |
|---|---|
| `origin` (GitHub) | `https://github.com/Uniseem/ow-activity-site.git` |
| `gitlab` | `https://gitlab.anylocate.cc/anylocate/ow-activity-site.git` |

```bash
git push origin HEAD && git push gitlab HEAD
```

Fleet / SSH / Mesh / Runner 规则见 **Uniseem/machine-management**（`anylocate/machine-management`）。仓库清单见 machine-management 的 `服务/gitlab/镜像清单.md`。

## Uniseem 发版约定

- **macOS** 在维护者自己的 Mac 上本地构建、打包，按需在本机签名和公证。macOS 发版全程不走 CI/CD。
- **其他平台** 由[自建 GitLab 项目](https://gitlab.anylocate.cc/anylocate/ow-activity-site) 的 GitLab CI/CD 构建并打包。发版前核对流水线和标签触发条件，避免旧工作流重复构建。
- **GitHub Releases** 只分发成品。从 GitLab 下载对应版本的发布产物，连同本地生成的 macOS 包，核对提交、版本和架构后原样上传。不要在 GitHub Actions 上重新构建或重新打包。
