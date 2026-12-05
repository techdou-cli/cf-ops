# cf-ops (Cloudflare cf CLI 操作指南)

<!-- techdou-show:begin -->

[English](README.en.md)

![Cloudflare cf CLI 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

用 Cloudflare 的 `cf` 命令管理域名解析、Workers 部署、防火墙规则、Access 和 R2、D1、KV 等云资源。这个 Agent 技能把命令查找、参数核对和变更预览串成一套流程。完整说明见 [SKILL.md](SKILL.md)。

## 安装与更新

先按 [Cloudflare 官方文档](https://developers.cloudflare.com/cf/) 准备 `cf` CLI。仓库根目录就是技能目录，选择宿主支持的其中一个安装位置。

```bash
# 多宿主共享路径
git clone https://github.com/techdou/cf-ops.git ~/.agents/skills/cf-ops

# 或安装到 Claude Code 路径
git clone https://github.com/techdou/cf-ops.git ~/.claude/skills/cf-ops
```

更新已有检出时，在技能目录运行 `git pull --ff-only`。分支有分叉时，先处理本地改动和分支差异。

## 使用

首次使用某条命令时，先查找操作和完整参数，再预览。确认目标和变更范围并获得授权后执行。

```bash
cf cli search "任务描述"   # 免登录，返回最多 5 条 JSON 结果
cf schema <command>        # 查完整参数
cf <command> --dry-run     # 预览 API 调用，不修改云资源
cf <command>               # 确认后执行
```

- 认证由 `cf` 管理。交互登录由账号持有人运行 `cf auth login` 完成浏览器 OAuth，可用 `cf auth whoami` 查询登录状态。
- 自动化任务可从环境读取 `CLOUDFLARE_API_TOKEN`，它的优先级高于已保存的登录信息。多项目可用 `cf auth create <name>` 创建配置，并用 `cf auth activate <name> [dir]` 绑定目录。
- 查询域名解析可用 `cf dns records list -z example.com`。默认输出为 JSON，可用 `jq` 筛选，或用 `--quiet` 减少非必要输出。

## 变更注意事项

1. 在非交互会话中，一些破坏性命令可能输出 `Aborted.` 后以状态码 0 结束。检查命令输出，并验证目标资源的实际状态。
2. 某些子命令的 `--force` 本身是 API 参数。先通过 `cf schema` 和 `--help` 查清含义。
3. 现有 Wrangler 项目可以继续用 Wrangler。如果考虑用 `cf` 构建或部署，而项目尚无 `cloudflare.config.ts`，先用 `cf migrate --dry-run` 查看迁移内容。

## 与兄弟工具的分工

| 工具 | 适用范围 |
|---|---|
| `cf` | Cloudflare 平台管理，包括 DNS、域名区域、账号资源、Workers 和 Web 应用防火墙（WAF） |
| `wrangler` | 已使用 Wrangler 的 Workers 项目 |
| `cloudflared` | 运行 Tunnel 连接器，将本地服务接入 Cloudflare。云端 Tunnel 配置可先看 `cf tunnel --help` |

## 维护与来源

`cf` 处于 beta 阶段。命令和参数按当前 CLI 的 `cf cli search`、`cf schema`、`--help` 和 [Cloudflare 官方文档](https://developers.cloudflare.com/cf/) 核对。

本项目采用 [MIT 许可证](LICENSE)。
