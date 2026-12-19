# VPS 运维与代理脚本

用于 NAT / VPS 服务器的端口转发与代理管理脚本集合。

## 脚本列表

### 1. EZrealm.sh
- **修改自**：[qqrrooty/EZrealm](https://github.com/qqrrooty/EZrealm)
- **修改说明**：
  - 新增 Alpine Linux 环境自检测与自举支持，并兼容 OpenRC / systemd 双服务管理系统；
  - 新增对 Musl libc 与 GNU libc 识别，扩展多 CPU 架构支持（x86_64、aarch64、armv7 等）；
  - 优化 TOML 配置解析，采用 awk 精确匹配 `[[endpoints]]` 块，支持备注并修复规则展示与删除索引错位问题；
  - 改进定时任务管理（兼容 `/etc/crontab` 与用户级 crontab）与交互菜单。
- **功能说明**：基于 Realm 的端口转发管理脚本，支持快速添加、修改及查看端口转发规则。
- **运行命令**：
```bash
wget -N https://raw.githubusercontent.com/llxo/plugins/refs/heads/main/VPS/EZrealm.sh && chmod +x EZrealm.sh && ./EZrealm.sh
```

### 2. vless-enc.sh
- **修改自**：[yahuisme/vless-encryption](https://github.com/yahuisme/vless-encryption)
- **修改说明**：
  - 新增 Alpine Linux 环境自检测与 apk 依赖自举支持；
  - 自动适配 OpenRC (`/etc/init.d/xray`) 与 systemd 双 Init 服务管理系统；
  - 完善 Xray 核心下载校验、服务生命周期管理、快照备份与回滚机制；
  - 适配 Alpine/OpenRC 下的日志查看与服务状态展示。
- **功能说明**：Xray VLESS Encryption 极简一键安装与管理脚本，支持 VLESS Encryption 及 VLESS Encryption + REALITY（XTLS Vision 流控与 ML-KEM-768 后量子认证），提供交互式菜单与非交互命令行参数。
- **运行命令**：
```bash
wget -N https://raw.githubusercontent.com/llxo/plugins/refs/heads/main/VPS/vless-enc.sh && chmod +x vless-enc.sh && ./vless-enc.sh
```

### 3. singbox-anytls.sh
- **功能说明**：sing-box AnyTLS / SS2022 节点统一部署与管理脚本 v2.1（兼容 systemd / OpenRC / direct，支持自签证书指纹、节点简易中转与解除回滚、可选 IPv6，安装后可直接通过 `sb` 命令管理）。
- **IPv6 支持**：命令行加 `-v6`（任意位置，也支持 `-v4`）强制对应 IP 版本获取公网地址，失败直接中止不回退，如 `sb -auto -v6`、`sb -ss2022 -v6`、`sb info -v6`；交互创建节点时回车用 IPv4、输入 `6` / `v6` 用 IPv6，也可直接输入自定义 IP 或域名。IPv6 节点会在 `metadata.json` 记录 `ip_version: 6`，查看节点时自动输出对应链接，老节点默认按 IPv4。
- **常用子命令**：
  - `sb`：进入交互式管理菜单
  - `sb info` / `sb url [筛选]`：查看节点信息与分享链接（支持按序号、端口或名称筛选）
  - `sb status` / `start` / `stop` / `restart`：服务状态与启停控制
  - `sb log [-f] [行数]`：查看运行日志（`-f` 实时跟踪）
  - `sb fix`：校验并修复 `config.json`、`metadata.json`、缺失证书及服务配置
  - `sb update` / `sb self-update` / `sb help`：更新 sing-box 核心 / 更新管理脚本 / 查看帮助
  - `sb -auto [-v6] [port] [sni] [password]`：一键部署 AnyTLS 节点
  - `sb -ss2022 [-v6] [port] [password] [name]`：一键部署 SS2022 节点
- **运行命令**：
  - 交互式菜单：
    ```bash
    wget -q https://raw.githubusercontent.com/llxo/plugins/refs/heads/main/VPS/singbox-anytls.sh -O /usr/local/bin/sb && chmod +x /usr/local/bin/sb && sb
    ```
  - 一键自动部署 AnyTLS 节点（可选参数：`[port] [sni] [password]`）：
    ```bash
    wget -q https://raw.githubusercontent.com/llxo/plugins/refs/heads/main/VPS/singbox-anytls.sh -O /usr/local/bin/sb && chmod +x /usr/local/bin/sb && sb -auto
    ```
  - 一键自动部署 SS2022 节点（可选参数：`[port] [password] [name]`）：
    ```bash
    wget -q https://raw.githubusercontent.com/llxo/plugins/refs/heads/main/VPS/singbox-anytls.sh -O /usr/local/bin/sb && chmod +x /usr/local/bin/sb && sb -ss2022
    ```


