# node-subhub

每日筛选的可用节点订阅（Mihomo / Clash 内核，YAML 格式），自动更新。

| 文件 | 说明 |
|---|---|
| `latest.yaml` | 电脑版（♻️ 自动选择每 60s 测速） |
| `latest-mobile.yaml` | 手机 / 平板版（♻️ 自动选择每 300s 测速、lazy 按需测速，省电） |
| `history/YYYY-MM-DD.yaml` | 每日存档，可回滚到旧版本 |

## 订阅地址（国内直连，任选其一）

- 主地址：`https://gh-proxy.com/https://raw.githubusercontent.com/LMCome/node-subhub/main/latest-mobile.yaml`
- 备用 1：`https://ghproxy.net/https://raw.githubusercontent.com/LMCome/node-subhub/main/latest-mobile.yaml`
- 备用 2：`https://testingcf.jsdelivr.net/gh/LMCome/node-subhub@main/latest-mobile.yaml`（分支缓存最长 12 小时）
- 备用 3：`https://gcore.jsdelivr.net/gh/LMCome/node-subhub@main/latest-mobile.yaml`

电脑版把 `latest-mobile.yaml` 换成 `latest.yaml`。

## 客户端用法

- **Clash Verge**：订阅 → 导入 URL；或使用 `clash://install-config?url=...` 一键导入。
- **Clash Meta for Android（CMFA）**：配置 → + → 从 URL 导入 → 自动更新填 `1440` 分钟（每天一次）。