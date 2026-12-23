# CONTRIBUTING

当前重点是维护 macOS 新版 WorkBuddy AI 的 IPC 兼容性，以及验证 Windows / Linux 的对应端点。

## 环境准备

```bash
git clone https://github.com/zorodev-max/workbuddy-daily.git
cd workbuddy-daily
python3 tests/test_core.py
```

需要 Python 3.8+，无第三方依赖。

## 约束

- `SKILL.md`、`scripts/`、`VERSION` 保持在仓库根目录。
- 平台差异放在 `scripts/wbplatform.py`，业务逻辑保持平台无关。
- 只读 `~/.workbuddy-ai/wbipc/endpoint.json`，不要添加递归搜索或全盘扫描。
- 不得读取、解密或构造 WorkBuddy accessToken / authorization 请求头。
- 本版无自动更新；不要重新引入远程代码下载和无人值守执行。
- 提交前运行 `python3 -m unittest discover -s tests -v`。
- 不提交 `state.json`、`history.jsonl`、`logs/`、endpoint.json、Token 或本机绝对路径。

## 问题反馈

请附 `python3 scripts/claim.py --doctor` 的脱敏输出，不要提交 endpoint.json、登录文件或签到历史。
