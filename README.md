# LibreTV 固定入口与云端维护手册

**固定入口（手机/PC 通用，永久不变）：** https://xiaoyuer8.github.io/libretv-entry/

**本仓库作用：**

1. `gh-pages` 分支的 `index.html` = 跳转页，GitHub Pages 已启用，这就是那个固定地址的实体；线路一换只改里面的 `var TARGET`。
2. 本文件 = 全部部署信息与维护手册的云端备份（含云主机端口、点播源清单、Cloudflare Worker 参数、失效后的三步恢复流程）。

**当前状态（2026-12-09）：**

- 固定入口：200（自家网络不走代理实测 2.4 秒）
- 链路：云主机 21981 免密入口 → pinggy 免费隧道（单次约 60 分钟，过期需重拉后改跳转目标）
- 点播源：8 个在线，均无真 4K，1080P 实测达标率 40%~50%
- 备注：`workers.dev` 在国内网络直连不可用（DNS 被污染），Cloudflare Worker 保留作“以后有域名时”的备选

**敏感信息说明：** 完整手册里含 Cloudflare API Token、SET_KEY 与后端密码，仅限自用，不要外传。
