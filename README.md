# Clash Meta for Android（Mihomo）低延迟链式代理通用模板

适用于 **Clash Meta for Android (CMFA)**、**FlClash**、**Clash Verge Rev** 等基于 **Mihomo（原 Clash.Meta）** 内核的客户端，通过原生 `dialer-proxy` 实现「**机场节点作为前置中转 + 干净 SOCKS5 住宅/静态 IP 作为最终落地**」的链式代理方案。

```text
手机 / 设备  ──▶  机场前置节点（过墙、提速）  ──▶  干净 SOCKS5 落地 IP（最终出口）  ──▶  目标网站
```

---

## 为什么做这份模板？

在安卓端直接使用普通链式配置常见两大坑：

1. **前置机场只显示 `COMPATIBLE`，看不到可选节点**：
   - 原因是 `proxy-providers` 拉取订阅失败（缺少 `proxy: DIRECT` 造成死循环、缺少 `User-Agent` 被机场拒绝、手动指定相对 `path` 踩安卓沙盒坑、或强行开启 `geodata-mode: true` 卡在下载 `geosite.dat`）。
2. **延迟偏高、打开网页慢**：
   - 纯 `GEOIP,CN,DIRECT` 规则会导致访问海外网站前先走一遍国内 DNS 查询；移动端使用 DoH 也会增加反复握手延迟。

本模板针对以上问题做了开箱即用的修复与低延迟优化：
- `proxy-providers` 显式配置 `proxy: DIRECT` 与 `User-Agent: ClashMetaForAndroid/2.11.5`，省略 `path` 由内核自动托管；
- 不依赖外部下载 `geosite.dat`，内置常见海外与国内域名 0ms 直达分流，跳过慢速 GEOIP 查询；
- DNS 改用低延迟直连 UDP（`223.5.5.5` / `119.29.29.29`），开启 `tcp-concurrent: true`、`unified-delay: true`，关闭 `ipv6: false` 避免卡顿。

---

## 使用步骤

### 1. 复制模板并填写自己的信息

将 [`cmfa-chain.template.yaml`](./cmfa-chain.template.yaml) 复制一份重命名为 `my-chain.local.yaml`（已被 `.gitignore` 忽略，避免误提交个人隐私），修改以下 3 处：

1. **机场订阅链接**（第 36 行）：
   ```yaml
   url: "这里替换为你的机场Clash订阅链接"
   ```
2. **干净 SOCKS5 落地信息**（第 51–54 行）：
   ```yaml
   server: 1.2.3.4          # 替换为你的 SOCKS5 IP 或域名
   port: 1080               # 替换为端口（纯数字）
   username: "你的账号"      # 无账密则删除 username 和 password 两行
   password: "你的密码"
   ```
3. **订阅域名直连防循环**（第 75 行）：
   ```yaml
   - DOMAIN,your-airport-domain.example.com,DIRECT
   ```
   将 `your-airport-domain.example.com` 替换为你的机场订阅链接里的域名。

---

### 2. 导入 Clash Meta for Android

1. 将填好的 `my-chain.local.yaml` 传到手机。
2. 打开 **Clash Meta for Android** → **配置** → 点击右上角 **`+`** → **从文件导入** → 保存并选中该配置。
3. 回到首页点击启动开关。
4. **关键一步**：点击首页 **「外部资源 (Providers)」** → 点击 `airport` 右侧的 **刷新图标**，等待拉取完成。
5. 点击 **「代理」**：
   - 在 **`节点选择`** 中选中 **`干净IP落地`**；
   - 在 **`机场前置`** 中选择一个可用节点（优先选择 SS / Trojan / VMess / VLESS 等常规 TCP 节点，避免选到“剩余流量/到期时间”等提示项）。
6. 打开浏览器访问 `https://ping0.cc` 或 `https://ipinfo.io`，确认显示的出口 IP 为你的干净落地 IP。

---

## 进一步降低延迟的小技巧

链式代理总延迟由三段相加：`本地 → 机场前置 → 干净落地 IP → 目标网站`。

- **就近选择前置节点**：尽量在 `机场前置` 中选择**地理位置靠近你干净 IP 所在地**的机场节点（例如欧洲落地 IP 优先试欧洲 / 香港 / 新加坡前置节点；美国落地 IP 优先试美国 / 日本 / 香港前置节点），避免流量跨洲绕路。
- **对比测速**：每切换一个 `机场前置` 节点，就点一次 **`节点选择` 里的 `干净IP落地`** 进行测速，挑综合延迟最低的组合固定使用。

---

## 常见问题排查

- **「机场前置」依然显示 `COMPATIBLE`？**
  1. 先去「外部资源 (Providers)」手动点一次刷新；
  2. 用手机浏览器直接打开你的机场订阅链接，确认在国内网络下能否正常访问、以及返回内容是否为 Clash YAML 格式；
  3. 打开 CMFA 首页「日志」查看具体报错信息。

---

## 安全提示

请勿将包含真实机场订阅链接、SOCKS5 账号密码的配置文件推送到公开仓库。本仓库 `.gitignore` 已默认忽略 `*.local.yaml` 与 `cmfa-chain.yaml`。
