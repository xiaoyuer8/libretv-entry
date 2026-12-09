# LibreTV 入口 · 云端维护手册（2026-12-09）

> 注：本文件为公开仓库备份，密码与 Token 已隐去域，完整敏感信息只存在云主机 `/home/user/libretv/setkey.txt` 与豆包会话记录中。

## 一、固定地址

`https://xiaoyuer8.github.io/libretv-entry/`

实测（自家网络不走代理）：入口页 200 / 2.5 秒；跳转目标接口 200 / 4.5 秒；8 个点播源在线。

## 二、链路

手机 → GitHub Pages 跳转页（固定）→ pinggy 隧道（会变）→ 云主机 21981 免密入口 → 21980 LibreTV 后端。影视数据直连隧道，不经 GitHub，不消耗 Pages 带宽。

## 三、云主机

| 项 | 值 |
| --- | --- |
| 程序目录 | `/home/user/libretv/app` |
| 后端端口 | 21980（127.0.0.1） |
| 免密入口 | 21981（0.0.0.0） |
| 启动 | `start-server.sh` + `node proxy.js` |
| 保活 | `keepalive.sh`（15 秒轮检） |
| 隧道 | `ssh -p 443 -R0:localhost:21981 free@a.pinggy.io` |
| 当前地址 | `/home/user/libretv/url.txt` |
| 密码 | 见云主机 `.env` / 豆包记录，不写入公开仓 |

## 四、本机 YU-办公室 192.168.2.139

| 项 | 值 |
| --- | --- |
| 程序目录 | `C:\LibreTV\app` |
| 端口 | 8080 后端 / 8081 免密入口 |
| 局域网 | `http://192.168.2.139:8081` |
| 启停 | 桌面 `LibreTV.lnk` / `Stop-LibreTV.vbs` |
| 配置 | `C:\LibreTV\app\.env`（备份 `.env.bak-20261209`） |

## 五、8 个点播源（按实测真实 1080P 达标率排序）

1. 豪华资源 `https://hhzyapi.com/api.php/provide/vod/`（4/8）
2. 金鹰资源 `http://jyzyapi.com/provide/vod/from/jinyingm3u8`（4/8）
3. 光速资源 `https://api.guangsuapi.com/api.php/provide/vod/`（4/8）
4. 红牛资源 `https://www.hongniuzy2.com/api.php/provide/vod/`（3/8）
5. 虎牙影视 `https://www.huyaapi.com/api.php/provide/vod/`（3/7）
6. 光速m3u8 `http://api.guangsuapi.com/api.php/provide/vod/from/gsm3u8`（3/7）
7. 红牛m3u8 `http://hongniuzy2.com/api.php/provide/vod/from/hnm3u8`（2/7）
8. 暴风资源 `https://bfzy2.tv/api.php/provide/vod/`（1/6）

结论：24 个公开采集源均无真 4K（无 3840 档位），标“4K”的都是假标签；1080P 达标率 40%~50%。真 4K 只能接私有库（Emby/Jellyfin/115/阿里云盘直链），LibreTV 不支持私有库。

## 六、GitHub 侧

- 账号 `xiaoyuer8`；仓库 `libretv-entry`（公开）
- Pages 源：`gh-pages` 分支 /(root)，已启用
- 跳转页 `gh-pages:index.html`，目标写在 `var TARGET`
- 2026-12-09 首版 commit `4123e7f15c153fe87dbabaf440098cc1d71aa20d`

## 七、Cloudflare 侧（备选，国内直连不可用）

| 项 | 值 |
| --- | --- |
| Account ID | `366b73a2c61f968a4eb3cc3993b05579` |
| workers.dev 子域 | `yutv` |
| Worker | `libretv` → `https://libretv.yutv.workers.dev` |
| KV 绑定 | `LINKS`（命名空间 `libretv-links`） |
| 更新接口 | `/set?key=<SET_KEY>&url=<目标>` |
| 健康检查 | `/_up` |
| API Token | 不入公开仓，存于云主机与豆包会话 |

不可用原因：`workers.dev` 在国内 DNS 被污染（解析到假 IP），连接超时/重置。有域名并托管 Cloudflare 后可直接启用。

## 八、线路失效后三步

1. 手机打开固定地址，跳过去显示打不开 → 隧道过期。
2. 云主机重拉：

```bash
cd /home/user/libretv
pkill -f "pinggy.io"; pkill -f "node proxy.js"; pkill -f "node server.js"
nohup ./start-server.sh > logs/server.log 2>&1 &
nohup node proxy.js > logs/proxy.log 2>&1 &
nohup ssh -o StrictHostKeyChecking=no -p 443 -R0:localhost:21981 free@a.pinggy.io > logs/pinggy.log 2>&1 &
sleep 12 && grep -oE 'https://[a-z0-9-]+\.(pinggy-free\.link|free\.pinggy\.net)' logs/pinggy.log | tail -1 | tee url.txt
```

3. 把新地址写进 `gh-pages` 的 `index.html`（`var TARGET` 与 `meta refresh`），提交即可，固定地址不动。

对豆包说“刷新一下 LibreTV 链接”即可自动完成上述 1~3。

## 九、已知限制

- pinggy 免费会话约 60 分钟，超时需重拉 + 改跳转目标
- 云主机重启后进程不保证自启（无 systemd）
- `github.com` 直连超时（进后台需代理），但 `github.io` 页面直连正常
- 免费没有真正“一次设置永不维护”的路径；要彻底稳定需域名（约 30 元/年）+ Cloudflare 命名隧道

## 十、文件索引

- `/home/user/libretv/`：云主机运行时（url.txt / setkey.txt / logs）
- `/home/user/Doubao/chats/38459253411996418/LibreTV点播源清晰度实测.csv`：108 条分辨率明细
- `/home/user/Doubao/chats/38459253411996418/libretv-fixed-url/`：Cloudflare Worker 源码
