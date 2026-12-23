# WorkBuddy Daily · 每日积分自动领取

基于 [Yazhou-Li/workbuddy-daily-credit](https://github.com/Yazhou-Li/workbuddy-daily-credit) 改造的本地签到工具，原 MIT 许可继续保留。

适配 **macOS 版 WorkBuddy AI（已验证 5.12.5）**：使用新版 `~/.workbuddy-ai/wbipc/endpoint.json` 和 `/Applications/WorkBuddy AI.app`。通过客户端本机 IPC 代发请求，**不读取、解密或保存 accessToken**。

## 本版改动

- 支持新版 WorkBuddy AI 的应用路径和 IPC 端点。
- 端点只从固定文件读取，不递归扫描用户目录。
- 移除自动更新器及相关工作流；脚本不会从 GitHub 下载或执行代码。
- 每日签到接口由本机 WorkBuddy 主进程完成鉴权及签名。

## 支持范围

| 平台 | 状态 |
|---|---|
| macOS 26 arm64 + WorkBuddy AI 5.12.5 | ✅ 2026-12-23 真机验证：状态查询、领取、重复领取保护、定时注册 |
| Windows / Linux | ⚠️ 保留上游实现，当前新版端点适配未完成真机验证 |

本工具只处理每日签到，不包含成长中心的旅行、盲盒或其他任务。活动时间和奖励以官方返回为准；活动结束后需要确认新活动是否仍开放。

## 安装

需要 Python 3.8+，以及已安装并登录的 WorkBuddy AI。

```bash
git clone https://github.com/zorodev-max/workbuddy-daily.git \
  ~/.workbuddy/skills/workbuddy-daily-credit
python3 ~/.workbuddy/skills/workbuddy-daily-credit/scripts/install.py
```

安装器会注册 launchd 定时任务并立即尝试领取一次：

- 每天 **08:30、12:30、18:30、22:30** 运行；
- 登录时补跑一次；
- WorkBuddy 未运行时尝试在后台启动客户端；
- 已领取时直接跳过，服务端亦保证幂等。

电脑必须开机并处于已登录状态；本方案不在云端保存账号凭证，也不能在关机期间签到。

## 使用

```bash
SK=~/.workbuddy/skills/workbuddy-daily-credit

python3 $SK/scripts/claim.py --status --json    # 只查询，不领取
python3 $SK/scripts/claim.py --json             # 立即领取（幂等）
python3 $SK/scripts/claim.py --doctor           # 环境自检
python3 $SK/scripts/install.py --status         # 定时及最近领取记录
python3 $SK/scripts/install.py --uninstall      # 卸载定时任务
```

`--no-self-update` 仅为兼容旧命令保留。`--update` 会明确拒绝执行并返回退出码 2。

退出码：`0` 成功或已领取 · `1` 请求失败 · `2` 活动未开启/未登录 · `3` 主进程不可用。

## 隐私与文件访问

正常运行时：

- 读取 `~/.workbuddy-ai/wbipc/endpoint.json`，获取本机 socket 地址和握手票据；**不会输出票据**。
- 通过本机 IPC 请求 `/v2/billing/meter/checkin-activity-status` 和 `/v2/billing/meter/daily-checkin`。
- 只在工具目录写入 `state.json`、`history.jsonl` 和 `logs/`；这些运行数据已在 `.gitignore` 中排除。
- 注册或卸载 `~/Library/LaunchAgents/cn.workbuddy.daily-credit.plist`。
- **不读取 WorkBuddy 登录文件，不搜索全盘，不自动访问 GitHub。**

腾讯接口的网络请求由 WorkBuddy 客户端代发。脚本与客户端之间是本机通信，但本机其他有权限读取同一 IPC 票据的进程也可能使用该通道；请保护好用户目录权限。

## 测试

```bash
python3 -m unittest discover -s tests -v
```

测试不读取真实账号或 IPC 凭证，不需要登录 WorkBuddy。

## 上游与许可

- 上游作者：**Yazhou Li**
- 上游仓库：https://github.com/Yazhou-Li/workbuddy-daily-credit
- 本版仓库：https://github.com/zorodev-max/workbuddy-daily
- 许可：[MIT](LICENSE)，保留原版权声明。

本工具是非官方社区项目，与腾讯云或 WorkBuddy 没有隶属、合作或背书关系。请自行确认自动领取是否符合活动规则。

