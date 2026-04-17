# 基础设施画像

## 1. 样本时间

本仓库记录的是在 `2026-04-17` 观察到的活体状态。

## 2. 域名与角色

### `lanrenboy[.]com`

- 子域样本：`jul[.]lanrenboy[.]com`
- 角色：跳板域
- 注册时间：`2024-08-09`
- 注册商：`Gname.com Pte. Ltd.`
- 注册人国家字段：`CN`
- 主要 NS：`A8.SHARE-DNS.COM` / `B8.SHARE-DNS.NET`

### `dongybt[.]com`

- 子域样本：`rk[.]dongybt[.]com`
- 角色：真实载荷域
- 注册时间：`2025-07-01`
- 注册商：`Name SRS AB`
- WHOIS 隐私保护：`Shield Whois`
- 主要 NS：`A3.SHARE-DNS.COM` / `B3.SHARE-DNS.NET`

## 3. 解析

通过外部 DoH 复核，在观察时：

- `jul[.]lanrenboy[.]com -> 38.175.196.215`
- `rk[.]dongybt[.]com -> 38.175.196.215`

这说明：

- 跳板域和载荷域落在同一宿主
- 页面层面的跳转关系和基础设施关系是一致的

## 4. 宿主 IP

### 样本站宿主

- IP：`38.175.196.215`
- ipinfo 标签：`Hong Kong`
- 组织标签：`AS979 NetLab Global`
- rwhois 子网信息：`38.175.192.0/19`, `Org-Name: NetLab`

### 访问时暴露的代理出口

通过 Surge 运行时确认，本次研究访问活体样本时命中的策略是：

- `🐟 漏网之鱼 -> 🚀 节点选择 -> 🇺🇸LAX-DMIT-SS2022`

对应代理出口 IP：

- `154.17.18.111`
- 组织：`AS906 DMIT Cloud Services`
- 地理标签：`Los Angeles, California, US`

### 本机直连出口

- `223.73.114.14`
- 组织：`China Mobile`

因此需要严格区分：

- `38.175.196.215`：诈骗站宿主
- `154.17.18.111`：对方看到的访问源
- `223.73.114.14`：本机直连公网出口

## 5. 证书

### `jul[.]lanrenboy[.]com`

- 证书主题：`lanrenboy[.]com`
- SAN：`*.lanrenboy[.]com`, `lanrenboy[.]com`
- 颁发者：`Let's Encrypt R12`
- 生效：`2026-04-14 06:02:38 GMT`
- 到期：`2026-07-13 06:02:37 GMT`

### `rk[.]dongybt[.]com`

- 证书主题：`dongybt[.]com`
- SAN：`*.dongybt[.]com`, `dongybt[.]com`
- 颁发者：`Let's Encrypt R12`
- 生效：`2026-04-14 06:00:04 GMT`
- 到期：`2026-07-13 06:00:03 GMT`

## 6. CT 日志侧观察

`lanrenboy[.]com` 在 CT 日志中可以看到更早的滚动签发记录，至少可追到 `2025-10`。

这意味着：

- `lanrenboy[.]com` 并非仅为本次样本临时注册
- 更像是持续运营中的母域或轮换域

相比之下，`dongybt[.]com` 的公开 CT 痕迹在本次观察中更少，更像阶段性载荷域。

## 7. HTTP 服务特征

样本页面大量返回：

- `Server: nginx`
- `Strict-Transport-Security: max-age=31536000`
- `Alt-Svc: h3=...`

部分关键资源可见：

- `step_in/`：`Last-Modified: Fri, 26 Sep 2025 09:40:46 GMT`
- `app/data.js`：`Last-Modified: Fri, 26 Sep 2025 15:03:46 GMT`
- `step_load/`：`Last-Modified: Fri, 06 May 2022 16:36:12 GMT`

时间戳组合说明这不是同一天新写的新站，更像旧套件长期维护与复用。
