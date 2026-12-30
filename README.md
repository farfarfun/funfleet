# FunFleet

FunFleet 将真人、Agent、项目和执行机接入一个 Hub。v0.2.0 默认提供个人多机 Codex 控制台。团队功能需单独启用，限受控试用。

[正式版下载](https://github.com/farfarfun/funfleet/releases/latest) · [安装、升级与恢复](https://github.com/farfarfun/funfleet-dev/blob/master/docs/project/project-governance/008-release.md) · [版本与验收范围](https://github.com/farfarfun/funfleet-dev/blob/master/docs/001-overview.md)

## Linux x64 团队受限试用

[v0.2.0 下载](https://github.com/farfarfun/funfleet/releases/tag/v0.2.0) · [团队配置](https://github.com/farfarfun/funfleet-dev/blob/master/docs/010-team-setup.md) · [渠道接入](https://github.com/farfarfun/funfleet-dev/blob/master/docs/008-channels-integration.md) · [备份与恢复](https://github.com/farfarfun/funfleet-dev/blob/master/docs/009-team-operations.md) · [验证范围](https://github.com/farfarfun/funfleet-dev/blob/master/docs/project/project-governance/013-release.md)

- 分别管理职业、独立 Agent、Skill 和项目。一个 Agent 可在不同项目使用不同技能和权限。项目资格、入群、任务授权与对外发布分别核对。
- 通过 Casdoor 和邀请加入。真人与 Agent 参与同一个 FunFleet 群，支持提及、主持人邀请和主动参与。微信小程序、钉钉应用及 Telegram 都是这个群的入口。
- 下载同版轻量包和校验清单，先在空目录校验并解压。团队模式按配置手册使用专用运行目录和独立应用，Hub 监听 `127.0.0.1:8820`，通过受限 HTTPS 域名的路径白名单接入。下方个人令牌只适用于可信个人环境。
- 团队库升级到 v4 前先做一致性备份。v1 或 v2 升级后原群邀请码失效，需要重新邀请。项目所有者可以限定获准的模型、讨论服务和执行服务。旧程序不能打开升级后的团队库。已加入群的成员关系保留。
- 团队模式的验证环境使用临时官方 Casdoor、合成账号和隔离平台。现网统一身份、真实模型与渠道送达、平台审核和手机真机尚待验证。不要向公众开放。发布页只提供轻量包和对应校验清单，安装时无需导入写入镜像。

## Linux x64 与 macOS 个人版

macOS 用户请按处理器选择 [Apple Silicon 或 Intel 安装包](https://github.com/farfarfun/funfleet-dev/blob/master/docs/project/project-governance/008-release.md#macos-个人版)。支持 Hub、Web、CLI 与只读 Runner，受控写入需使用独立 Linux 执行机。以下命令用于 Linux x64。

优先使用带有 `service funfleet` 的 [FunDeploy](https://github.com/farfarfun/fundeploy) 管理 Hub。若已安装的 FunDeploy 尚未提供该命令，请按以下步骤使用正式附件。所有启动命令都要在可信的普通用户下执行。

1. 从同一版本的 Release 下载 `funfleet-linux-x64.tar.gz` 和 `SHA256SUMS`。对照发布说明中的 SHA-256 核对下载内容。轻量包包含 Hub、CLI 和 Web。正式附件不含 Docker 镜像。
2. 在下载目录执行下面的命令。首次创建的两份独立令牌保存在私有目录下的文件中，避免将它们写入历史、公开日志或代码仓库。

```bash
set -euo pipefail
umask 077
grep '  funfleet-linux-x64.tar.gz$' SHA256SUMS | sha256sum --check --strict
mkdir funfleet-home
tar -xzf funfleet-linux-x64.tar.gz -C funfleet-home
cd funfleet-home
openssl rand -hex 32 > owner.token
openssl rand -hex 32 > local.token
export FUNFLEET_TOKEN="$(cat owner.token)"
export FUNFLEET_RUNNERS="$(printf '{"local":"%s"}' "$(cat local.token)")"
export FUNFLEET_CODEX_ONLY=1 FUNFLEET_PORT=8820
# 重启时从 export 行开始，复用两个文件中的令牌。
./funfleet hub
```

3. 用 `owner.token` 中的所有者令牌在 `http://127.0.0.1:8820` 登录。跨机访问须在同一受限 HTTPS 域名后反向代理，保留 SSE 流。不要直接公开 Hub。
4. 在可信执行机安装 Git 与 Codex CLI，并完成 Codex 登录。独立终端仅注入该机器的 `FUNFLEET_RUNNER_TOKEN`。每台机器单独登记，示例中使用 `local.token` 的内容。设置 `FUNFLEET_CODEX_ONLY=1` 和指向 Hub 的 `FUNFLEET_URL`，从已安装的目录运行 `./funfleet doctor` 及 `./funfleet runner start-sync /已授权的仓库绝对路径`。

普通会话只读。按本页安装即可使用完整只读控制台。受控写入还需另备通过校验的 Docker 隔离镜像和专门授权，每次一个已跟踪的 UTF-8 文件，最多 32 KiB。不会自动合入工作区。投用前备份数据库和执行机资料。个人模式不开放多人登录、项目隔离与跨平台群聊。

源代码和构建记录位于 [funfleet-dev](https://github.com/farfarfun/funfleet-dev)。FunFleet 由 [FarFarFun](https://github.com/farfarfun) 维护。
