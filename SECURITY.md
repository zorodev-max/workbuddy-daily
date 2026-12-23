# 安全模型

本版基于 [Yazhou-Li/workbuddy-daily-credit](https://github.com/Yazhou-Li/workbuddy-daily-credit) 改造，原 MIT 许可保留。当前安全边界针对 macOS 版 WorkBuddy AI；Windows / Linux 尚未完成新版真机验证。

## 文件与网络访问

| 检查项 | 本版行为 |
|---|---|
| accessToken / Cookie / 密码 | 不读取、不解密、不保存；鉴权由 WorkBuddy 主进程完成 |
| IPC 端点 | 仅读取 `~/.workbuddy-ai/wbipc/endpoint.json`，不递归搜索其他目录 |
| 网络 | 脚本通过本机 Unix Socket 请求 WorkBuddy 代发两个签到相关接口；无自动更新、无 GitHub 请求 |
| 运行数据 | 仅工具目录下的 `state.json`、`history.jsonl`、`logs/` |
| 定时配置 | 用户显式安装后，注册 `~/Library/LaunchAgents/cn.workbuddy.daily-credit.plist` |
| 权限提升 | 无 sudo / UAC 需求 |
| 第三方依赖 | 无，Python 标准库 |

## IPC 凭据边界

`endpoint.json` 含有本机握手 ticket。脚本使用它建立本机 IPC 会话，但不打印、上传或将其写入签到日志。它不是 WorkBuddy accessToken。

`doctor()` 仅输出脱敏端点类型，不返回 ticket。任何有权限读取相同文件的本机进程理论上也能使用这条 IPC 通道，因此仍需保护用户目录权限。

## 固定源码，无自动更新

本版删除了 `scripts/updater.py`、manifest 生成器及自动更新工作流。`claim.py` 不导入更新器，`--update` 会拒绝执行并返回退出码 2；`--no-self-update` 仅为兼容旧定时命令保留。

如要升级，请人工审查新版本后显式拉取或复制源码，不要恢复无人值守的远程代码下载。

## 业务边界

脚本只请求：

- `POST /v2/billing/meter/checkin-activity-status`
- `POST /v2/billing/meter/daily-checkin`

网络鉴权、用户身份头和设备签名由 WorkBuddy 客户端添加。脚本没有通用的外网请求功能，不读取登录文件，也不处理其他账号任务。

## 报告安全问题

不要附带 `endpoint.json`、登录文件、ticket、Token 或签到历史。请仅提供 `--doctor` 的脱敏输出和可复现步骤。
