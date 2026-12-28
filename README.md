# funfleet

FunFleet 产品入口，提供多机智能体控制台的安装说明和版本下载指引。该组件随 FunFleet 联合工作区固定版本，当前属于早期开发预览。

## 使用

请从 [funfleet-dev](https://github.com/farfarfun/funfleet-dev) 递归检出所有组件，按照主仓库说明使用 GitHub Actions 构建的同一版本控制台和执行程序。开发机需预先安装并登录 Codex 或 Claude Code，控制台和执行端分别使用独立凭据。请仅接入可信机器和项目，避免将密钥写入仓库。

## 关于组织

FunFleet 由 FarFarFun 维护。项目列表见 https://github.com/farfarfun 。

## 下载开发预览

在 [集成工作流](https://github.com/farfarfun/funfleet-dev/actions/workflows/ci.yml) 选择成功的运行记录，下载页面底部的 Linux 和 Web 构件。解压到同一目录，赋予 funfleet 执行权限。支持在原执行机续聊、排队、定时发送和取消。真实厂商适配仍在验证，不建议用于生产。详见[验收表](https://github.com/farfarfun/funfleet-dev/blob/master/docs/001-overview.md)。
