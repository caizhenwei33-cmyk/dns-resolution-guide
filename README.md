# 📡 DNS 解析原理与配置教程

> **中文** | [English](#-dns-resolution-principles--configuration-guide)

DNS（Domain Name System，域名系统）是互联网的电话簿，它将人类可读的域名（如 `example.com`）转换为机器可读的 IP 地址（如 `192.0.2.1`）。本教程将从原理到实战，带你全面掌握 DNS。

---

## 📋 目录 / Table of Contents

- [原理讲解 / How DNS Works](#-原理讲解--how-dns-works)
- [DNS 记录类型 / DNS Record Types](#-dns-记录类型--dns-record-types)
- [部署方式一：Docker 部署（CoreDNS）](#-部署方式一docker-部署coredns)
- [部署方式二：原生安装（BIND9）](#-部署方式二原生安装bind9)
- [配置示例 / Configuration Examples](#-配置示例--configuration-examples)
- [常用命令 / Common Commands](#-常用命令--common-commands)
- [常见问题 / FAQ](#-常见问题--faq)
- [安全建议 / Security Best Practices](#-安全建议--security-best-practices)
- [进阶用法 / Advanced Usage](#-进阶用法--advanced-usage)
- [☕ 支持 / Support](#-支持--support)

---

## 🔧 原理讲解 / How DNS Works

### 中文

#### DNS 查询流程

当你在浏览器中输入 `www.example.com` 时，背后发生了一系列 DNS 查询：

```
浏览器 → 本地 DNS 缓存 → 递归 DNS 解析器 → 根域名服务器
    → 顶级域服务器 (.com) → 权威域名服务器 (example.com) → 返回 IP
```

**详细步骤：**

| 步骤 | 说明 | 服务器 |
|------|------|--------|
| 1 | 浏览器检查本地缓存 | 本地内存 |
| 2 | 检查操作系统 hosts 文件 | `/etc/hosts` |
| 3 | 向本地 DNS 解析器查询 | ISP/公共 DNS (如 8.8.8.8) |
| 4 | 递归解析器查询根服务器 | 根域名服务器 (13 组) |
| 5 | 根服务器返回 .com NS 记录 | TLD 服务器 |
| 6 | 查询 .com TLD 服务器 | 顶级域服务器 |
| 7 | TLD 返回 example.com NS 记录 | 权威域名服务器 |
| 8 | 查询权威域名服务器 | 域名 DNS 服务器 |
| 9 | 权威服务器返回 A/AAAA 记录 | 最终 IP 地址 |
| 10 | 浏览器缓存结果 | 本地 (TTL 控制) |

#### DNS 解析模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| **递归查询** | DNS 服务器帮你查到底 | 客户端配置的公共 DNS |
| **迭代查询** | DNS 服务器告诉你下一步去哪查 | 服务器之间的查询 |
| **反向查询** | 根据 IP 查域名 | 日志分析、反垃圾邮件 |

### English

#### DNS Query Flow

When you type `www.example.com` in your browser, the following DNS resolution chain occurs:

```
Browser → Local DNS Cache → Recursive Resolver → Root Server
    → TLD Server (.com) → Authoritative Nameserver (example.com) → IP Address
```

**Step-by-Step Breakdown:**

| Step | Description | Server |
|------|-------------|--------|
| 1 | Browser checks local cache | Local memory |
| 2 | Check OS hosts file | `/etc/hosts` |
| 3 | Query local resolver | ISP/Public DNS (8.8.8.8) |
| 4 | Recursive resolver queries root | Root servers (13 clusters) |
| 5 | Root returns .com NS records | TLD servers |
| 6 | Query .com TLD server | Top-Level Domain servers |
| 7 | TLD returns example.com NS records | Authoritative nameservers |
| 8 | Query authoritative nameserver | Domain DNS server |
| 9 | Authority returns A/AAAA records | Final IP address |
| 10 | Browser caches result | Local (TTL-controlled) |

#### Resolution Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| **Recursive** | Resolver finds the answer completely | Client-side public DNS |
| **Iterative** | Server tells you where to ask next | Inter-server queries |
| **Reverse** | Look up domain by IP | Log analysis, anti-spam |

---

## 📝 DNS 记录类型 / DNS Record Types

### 中文

| 记录类型 | 说明 | 示例 |
|----------|------|------|
| **A** | 将域名指向 IPv4 地址 | `example.com → 192.0.2.1` |
| **AAAA** | 将域名指向 IPv6 地址 | `example.com → 2001:db8::1` |
| **CNAME** | 域名别名（指向另一个域名） | `www → example.com` |
| **MX** | 邮件交换记录 | `@ → mail.example.com (优先级 10)` |
| **TXT** | 文本记录（验证、SPF、DKIM） | `SPF: v=spf1 include:_spf.google.com ~all` |
| **NS** | 指定域名由哪个 DNS 服务器解析 | `example.com → ns1.dns.com` |
| **SOA** | 起始授权记录（域管理信息） | 包含刷新、重试、过期时间 |
| **SRV** | 服务定位记录 | `_sip._tcp.example.com → 5060 server.com` |
| **PTR** | 反向解析（IP → 域名） | `1.2.0.192.in-addr.arpa → server.com` |
| **CAA** | CA 授权记录（限定 SSL 证书颁发者） | `0 issue "letsencrypt.org"` |
| **DNSKEY** | DNSSEC 公钥记录 | DNS 安全扩展 |
| **DS** | DNSSEC 委托签名记录 | 子区域 DNSSEC |

### English

| Record Type | Description | Example |
|-------------|-------------|---------|
| **A** | Maps domain to IPv4 | `example.com → 192.0.2.1` |
| **AAAA** | Maps domain to IPv6 | `example.com → 2001:db8::1` |
| **CNAME** | Domain alias | `www → example.com` |
| **MX** | Mail exchange | `@ → mail.example.com (priority 10)` |
| **TXT** | Text record (SPF, DKIM) | `SPF: v=spf1 include:_spf.google.com ~all` |
| **NS** | Authoritative name server | `example.com → ns1.dns.com` |
| **SOA** | Start of Authority | Contains refresh/retry/expire times |
| **SRV** | Service locator | `_sip._tcp.example.com → 5060 server.com` |
| **PTR** | Reverse DNS (IP → domain) | Reverse zone mapping |
| **CAA** | CA authorization | `0 issue "letsencrypt.org"` |
| **DNSKEY** | DNSSEC public key | DNS security extension |
| **DS** | DNSSEC delegation signer | Subzone DNSSEC |

---

## 🐳 部署方式一：Docker 部署（CoreDNS）

### 中文

CoreDNS 是 CNCF（云原生计算基金会）的毕业项目，是 Kubernetes 的默认 DNS 组件，轻量、插件丰富。

#### 1. 安装 Docker

```bash
curl -fsSL https://get.docker.com | bash
sudo systemctl enable docker
sudo systemctl start docker
```

#### 2. 创建 CoreDNS 配置文件

```bash
mkdir -p /opt/coredns
cat > /opt/coredns/Corefile << 'EOF'
.:53 {
    # 转发到公共 DNS
    forward . 8.8.8.8 1.1.1.1 {
        policy round_robin
    }
    
    # 记录日志
    log
    errors
    
    # 缓存
    cache 30
    
    # 健康检查
    health :8080
    
    # 指标
    prometheus :9153
}

# 本地域名解析
example.local:53 {
    file /etc/coredns/example.local.zone
    
    log
    errors
    cache 30
}
EOF
```

#### 3. 创建区域文件

```bash
cat > /opt/coredns/example.local.zone << 'EOF'
$ORIGIN example.local.
$TTL 60

@       IN  SOA     ns1.example.local. admin.example.local. (
                    2024061301  ; Serial
                    7200        ; Refresh
                    3600        ; Retry
                    1209600     ; Expire
                    3600 )      ; Minimum TTL

@       IN  NS      ns1.example.local.
@       IN  NS      ns2.example.local.

ns1     IN  A       192.168.1.10
ns2     IN  A       192.168.1.11

www     IN  A       192.168.1.100
api     IN  A       192.168.1.101
mail    IN  A       192.168.1.102

@       IN  MX 10   mail.example.local.
EOF
```

#### 4. 启动 CoreDNS

```bash
docker run -d --name coredns \
    --restart unless-stopped \
    -v /opt/coredns:/etc/coredns \
    -p 53:53/udp \
    -p 53:53/tcp \
    -p 8080:8080 \
    coredns/coredns:latest \
    -conf /etc/coredns/Corefile

# 或使用 Docker Compose
cat > /opt/coredns/docker-compose.yml << 'EOF'
version: '3.8'

services:
  coredns:
    image: coredns/coredns:latest
    container_name: coredns
    restart: unless-stopped
    ports:
      - "53:53/udp"
      - "53:53/tcp"
      - "8080:8080"
    volumes:
      - ./Corefile:/etc/coredns/Corefile
      - ./example.local.zone:/etc/coredns/example.local.zone
    command: -conf /etc/coredns/Corefile
EOF

cd /opt/coredns && docker-compose up -d
```

#### 5. 测试

```bash
# 使用本地 DNS
dig @127.0.0.1 www.example.local

# 使用 nslookup
nslookup www.example.local 127.0.0.1

# 外部查询
dig @127.0.0.1 google.com
```

### English

#### 1. Install Docker

```bash
curl -fsSL https://get.docker.com | bash
```

#### 2. Create CoreDNS Config

Create `/opt/coredns/Corefile` and zone file as shown above.

#### 3. Start CoreDNS

```bash
docker-compose up -d
```

#### 4. Test

```bash
dig @127.0.0.1 www.example.local
nslookup www.example.local 127.0.0.1
```

---

## 📦 部署方式二：原生安装（BIND9）

### 中文

BIND9 是最经典、功能最全面的 DNS 服务器软件。

#### 1. 安装 BIND9

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y bind9 bind9utils bind9-doc

# CentOS/RHEL
sudo yum install -y bind bind-utils

# 验证安装
named -v
```

#### 2. 配置 BIND9

```bash
# 主配置文件
sudo vim /etc/bind/named.conf

# 添加区域配置
cat >> /etc/bind/named.conf.local << 'EOF'
zone "example.local" {
    type master;
    file "/etc/bind/db.example.local";
    allow-update { none; };
    allow-transfer { 192.168.1.11; };
};

zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.1";
};
EOF
```

#### 3. 创建正向区域文件

```bash
sudo vim /etc/bind/db.example.local
```

内容：

```bind
$TTL    604800
@       IN      SOA     ns1.example.local. admin.example.local. (
                  2024061301      ; Serial
                  604800          ; Refresh
                  86400           ; Retry
                  2419200         ; Expire
                  604800 )        ; Negative Cache TTL

; 命名服务器
@       IN      NS      ns1.example.local.
@       IN      NS      ns2.example.local.

; A 记录
@       IN      A       192.168.1.10
ns1     IN      A       192.168.1.10
ns2     IN      A       192.168.1.11
www     IN      A       192.168.1.100
api     IN      A       192.168.1.101
mail    IN      A       192.168.1.102

; CNAME 记录
ftp     IN      CNAME   www
blog    IN      CNAME   www

; MX 记录
@       IN      MX 10   mail.example.local.

; TXT 记录
@       IN      TXT     "v=spf1 mx -all"
```

#### 4. 创建反向区域文件

```bash
sudo vim /etc/bind/db.192.168.1
```

```bind
$TTL    604800
@       IN      SOA     ns1.example.local. admin.example.local. (
                  2024061301      ; Serial
                  604800          ; Refresh
                  86400           ; Retry
                  2419200         ; Expire
                  604800 )        ; Negative Cache TTL

@       IN      NS      ns1.example.local.
@       IN      NS      ns2.example.local.

10      IN      PTR     ns1.example.local.
11      IN      PTR     ns2.example.local.
100     IN      PTR     www.example.local.
101     IN      PTR     api.example.local.
102     IN      PTR     mail.example.local.
```

#### 5. 配置 BIND9 选项

```bash
sudo vim /etc/bind/named.conf.options
```

```bind
options {
    directory "/var/cache/bind";
    
    # 允许哪些地址查询
    allow-query { any; };
    
    # 递归查询（开放给内网）
    allow-recursion { 192.168.0.0/16; 10.0.0.0/8; };
    
    # 转发器
    forwarders {
        8.8.8.8;
        1.1.1.1;
    };
    
    # 仅转发模式
    forward only;
    
    # DNSSEC
    dnssec-validation auto;
    
    listen-on { any; };
    listen-on-v6 { any; };
};
```

#### 6. 检查配置

```bash
# 检查 named 配置文件语法
sudo named-checkconf

# 检查区域文件
sudo named-checkzone example.local /etc/bind/db.example.local
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.192.168.1
```

#### 7. 启动 BIND9

```bash
# 启动
sudo systemctl start named

# 开机自启
sudo systemctl enable named

# 查看状态
sudo systemctl status named

# 重新加载配置
sudo rndc reload

# 重新加载指定区域
sudo rndc reload example.local
```

#### 8. 测试

```bash
# 本地测试
dig @localhost www.example.local

# 远程测试（从另一台机器）
dig @192.168.1.10 www.example.local

# 查询 MX 记录
dig @localhost example.local MX

# 反向查询
dig @localhost -x 192.168.1.100

# 使用 nslookup
nslookup www.example.local localhost
```

### English

#### 1. Install BIND9

```bash
sudo apt install -y bind9 bind9utils
```

#### 2. Configure BIND9

Edit `/etc/bind/named.conf.local` to add zones, create forward and reverse zone files.

#### 3. Verify & Start

```bash
sudo named-checkconf
sudo systemctl start named
sudo systemctl enable named
```

#### 4. Test

```bash
dig @localhost www.example.local
nslookup www.example.local localhost
```

---

## ⚙️ 配置示例 / Configuration Examples

### 中文

#### 场景 1：内网 DNS 解析（企业内网）

```bind
options {
    directory "/var/cache/bind";
    allow-query { 10.0.0.0/8; 172.16.0.0/12; 192.168.0.0/16; };
    allow-recursion { 10.0.0.0/8; 172.16.0.0/12; 192.168.0.0/16; };
    forwarders {
        8.8.8.8;
        1.1.1.1;
    };
    forward only;
    dnssec-validation auto;
    listen-on { 10.0.0.1; };
};
```

#### 场景 2：Split DNS（内外网不同解析）

利用 view 功能：

```bind
view "internal" {
    match-clients { 10.0.0.0/8; 192.168.0.0/16; };
    recursion yes;
    zone "example.com" {
        type master;
        file "/etc/bind/db.example.com.internal";
    };
};

view "external" {
    match-clients { any; };
    recursion no;
    zone "example.com" {
        type master;
        file "/etc/bind/db.example.com.external";
    };
};
```

内网解析到内网 IP，外网解析到公网 IP。

#### 场景 3：DNS 轮询负载均衡

```bind
www     IN      A       192.168.1.101
www     IN      A       192.168.1.102
www     IN      A       192.168.1.103
```

客户端每次查询会随机获得一个 IP。

#### 场景 4：DNSSEC 配置

```bash
# 生成密钥
sudo dnssec-keygen -a NSEC3RSASHA1 -b 2048 -n ZONE example.com
sudo dnssec-keygen -f KSK -a NSEC3RSASHA1 -b 4096 -n ZONE example.com

# 签名区域
sudo dnssec-signzone -A -o example.com -t db.example.com

# 修改区域文件指向签名文件
zone "example.com" {
    type master;
    file "/etc/bind/db.example.com.signed";
};
```

#### 场景 5：Unbound 递归解析器

```yaml
# unbound.yml - Docker Compose
version: '3.8'
services:
  unbound:
    image: mvance/unbound:latest
    container_name: unbound-dns
    restart: unless-stopped
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - ./unbound.conf:/opt/unbound/etc/unbound/unbound.conf
```

```bash
cat > unbound.conf << 'EOF'
server:
    interface: 0.0.0.0
    port: 53
    access-control: 0.0.0.0/0 allow
    do-ip4: yes
    do-ip6: yes
    do-udp: yes
    do-tcp: yes
    hide-identity: yes
    hide-version: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: yes
    cache-min-ttl: 3600
    cache-max-ttl: 86400
    prefetch: yes
    num-threads: 2
    msg-cache-slabs: 4
    rrset-cache-slabs: 4
    infra-cache-slabs: 4
    key-cache-slabs: 4
EOF
```

### English

#### Scenario 1: Internal DNS Resolution

Configure BIND9 to serve internal-only queries with forwarding to public DNS.

#### Scenario 2: Split DNS

Use BIND9 `view` feature to return different IPs for internal vs external clients.

#### Scenario 3: DNS Round-Robin

Multiple A records for load distribution.

#### Scenario 4: DNSSEC

Sign your zones with DNSSEC keys for security.

#### Scenario 5: Unbound Recursive Resolver

Use Unbound as a privacy-focused recursive resolver in Docker.

---

## 🔍 常用命令 / Common Commands

### 中文

| 命令 | 说明 |
|------|------|
| `dig example.com` | 查询 A 记录 |
| `dig example.com AAAA` | 查询 IPv6 记录 |
| `dig example.com MX` | 查询邮件交换记录 |
| `dig example.com NS` | 查询命名服务器 |
| `dig example.com ANY` | 查询所有记录类型 |
| `dig -x 8.8.8.8` | 反向 DNS 查询 |
| `dig @8.8.8.8 example.com` | 指定 DNS 服务器查询 |
| `dig +short example.com` | 简洁输出 |
| `dig +trace example.com` | 追踪 DNS 解析路径 |
| `nslookup example.com` | 交互式 DNS 查询 |
| `host example.com` | 简单 DNS 查询 |
| `host 8.8.8.8` | 反向查询 |
| `whois example.com` | Whois 域名信息查询 |
| `systemd-resolve --status` | 查看系统 DNS 配置 |
| `resolvectl status` | systemd-resolved 状态 |
| `python3 -c "import socket; print(socket.getaddrinfo('example.com', 80))"` | Python DNS 查询 |
| `rndc status` | BIND9 服务状态 |
| `rndc reload` | 重新加载 BIND9 配置 |
| `named-checkzone example.com db.example.com` | 检查区域文件 |
| `named-checkconf` | 检查 BIND9 配置 |

### English

| Command | Description |
|---------|-------------|
| `dig example.com` | Query A record |
| `dig example.com AAAA` | Query IPv6 record |
| `dig example.com MX` | Query MX record |
| `dig example.com NS` | Query NS record |
| `dig -x 8.8.8.8` | Reverse DNS lookup |
| `dig @8.8.8.8 example.com` | Query using specific DNS server |
| `dig +trace example.com` | Trace DNS resolution path |
| `nslookup example.com` | Interactive DNS query |
| `host example.com` | Simple DNS lookup |
| `rndc status` | BIND9 service status |
| `rndc reload` | Reload BIND9 config |

---

## ❓ 常见问题 / FAQ

### 中文

#### Q1: DNS 解析慢怎么办？

```bash
# 使用响应更快的 DNS 服务器
# 在 /etc/resolv.conf 中修改
nameserver 1.1.1.1
nameserver 8.8.8.8

# 或者搭建本地区 DNS 缓存
# 使用 dnsmasq 或 unbound
```

#### Q2: DNS 污染怎么解决？

- 使用 DNSCrypt 或 DNS over HTTPS (DoH)
- 使用可信的公共 DNS（Cloudflare 1.1.1.1、Quad9 9.9.9.9）
- 自建递归 DNS 服务器

```bash
# 使用 DoH
# 在 CoreDNS 中启用 doh 插件
.:53 {
    forward . https://1.1.1.1/dns-query {
        tls_servername cloudflare-dns.com
    }
}
```

#### Q3: TTL 是什么意思？

TTL（Time To Live）是 DNS 记录的缓存时间，单位秒。

| TTL 值 | 适用场景 |
|--------|----------|
| 30-60s | 故障切换、CDN 域名 |
| 300s (5min) | 负载均衡、动态服务 |
| 3600s (1h) | 普通 Web 服务 |
| 86400s (1d) | 稳定服务、MX 记录 |

#### Q4: SOA 记录中各参数的含义？

| 参数 | 说明 | 建议值 |
|------|------|--------|
| Serial | 区域文件版本号 (YYYYMMDDNN) | 每次修改递增 |
| Refresh | 从 DNS 刷新间隔 | 3600-7200s |
| Retry | 刷新失败重试间隔 | 600-3600s |
| Expire | 从 DNS 数据过期时间 | 86400-604800s |
| Minimum | 否定缓存 TTL | 300-3600s |

#### Q5: 如何检查 DNS 传播情况？

```bash
# 使用全球 DNS 检查工具
# 或从不同地区查询
dig @8.8.8.8 example.com      # Google DNS
dig @1.1.1.1 example.com      # Cloudflare DNS
dig @208.67.222.222 example.com  # OpenDNS
```

#### Q6: A 记录和 CNAME 记录的区别？

| | A 记录 | CNAME 记录 |
|--|--------|------------|
| 指向 | IP 地址 | 另一个域名 |
| 根域 | 支持 | 不支持（根域必须用 A） |
| 性能 | 一次查询 | 两次查询 |
| 灵活 | 需要改 IP 时需修改多条 | 改 IP 只需改 A 记录目标 |

#### Q7: 如何配置子域名委托？

在父区域中添加 NS 记录：
```bind
sub.example.com.  IN  NS  ns1.sub.example.com.
sub.example.com.  IN  NS  ns2.sub.example.com.
ns1.sub.example.com. IN A 192.168.2.10
ns2.sub.example.com. IN A 192.168.2.11
```

#### Q8: /etc/hosts 文件格式？

```bash
# 格式：IP地址 域名 [别名...]
127.0.0.1   localhost localhost.localdomain
192.168.1.100   dev-server dev
::1         localhost ip6-localhost ip6-loopback
```

### English

#### Q1: Slow DNS resolution?

Use faster resolvers (1.1.1.1, 8.8.8.8) or set up a local DNS cache with dnsmasq/unbound.

#### Q2: DNS pollution?

Use DNSCrypt, DoH, or trusted public resolvers.

#### Q3: What is TTL?

TTL (Time To Live) controls how long DNS records are cached. Lower values for fast failover.

#### Q4: SOA record parameters?

Serial (version number), Refresh, Retry, Expire, Minimum (negative cache TTL).

#### Q5: Check DNS propagation?

Query from multiple global DNS servers.

#### Q6: A vs CNAME?

A records point to IP, CNAME points to another domain. Root domain cannot use CNAME.

#### Q7: Subdomain delegation?

Add NS records in the parent zone pointing to authoritative servers for the subdomain.

#### Q8: /etc/hosts format?

`IP_address domain_name [aliases...]`

---

## 🛡️ 安全建议 / Security Best Practices

### 中文

1. **启用 DNSSEC**：防止 DNS 欺骗和缓存投毒
2. **限制区域传输**：`allow-transfer { trusted-slaves; };`
3. **禁止递归查询**（对外）：避免被用于 DDoS 放大攻击
4. **使用 DoH/DNS over TLS**：加密 DNS 查询
5. **限制查询来源**：`allow-query { trusted-networks; };`
6. **隐藏 BIND 版本**：`version "Not disclosed";`
7. **禁用 ANY 查询**：`allow-query-cache { none; };`
8. **速率限制**：`rate-limit { responses-per-second 5; };`
9. **日志审计**：定期检查 DNS 查询日志
10. **及时更新**：保持 BIND/CoreDNS 版本更新

### English

1. **Enable DNSSEC**: Prevent DNS spoofing and cache poisoning
2. **Restrict Zone Transfers**: `allow-transfer { trusted-slaves; };`
3. **Disallow Recursion** (external): Prevent DDoS amplification
4. **Use DoH/DNS over TLS**: Encrypt DNS queries
5. **Restrict Query Sources**: `allow-query { trusted-networks; };`
6. **Hide BIND Version**: `version "Not disclosed";`
7. **Disable ANY Queries**
8. **Rate Limiting**
9. **Log Auditing**
10. **Keep Updated**

---

## 🚀 进阶用法 / Advanced Usage

### 中文

#### 使用 Terraform 管理 DNS 记录

```hcl
provider "cloudflare" {
  email = var.cloudflare_email
  api_token = var.cloudflare_api_token
}

resource "cloudflare_record" "www" {
  zone_id = var.zone_id
  name    = "www"
  value   = "192.0.2.1"
  type    = "A"
  ttl     = 3600
}

resource "cloudflare_record" "mx" {
  zone_id  = var.zone_id
  name     = "@"
  value    = "mail.example.com"
  type     = "MX"
  priority = 10
  ttl      = 3600
}
```

#### DNS over HTTPS (DoH) 客户端配置

```bash
# 使用 curl 进行 DoH 查询
curl -H "accept: application/dns-json" \
  "https://cloudflare-dns.com/dns-query?name=example.com&type=A"

# 或使用 dog 工具
dog example.com --doh https://cloudflare-dns.com/dns-query
```

#### 自动化 DNS 更新脚本（DDNS）

```bash
#!/bin/bash
# 动态 DNS 更新脚本
DOMAIN="home.example.com"
API_TOKEN="your-cloudflare-api-token"
ZONE_ID="your-zone-id"
RECORD_ID="your-record-id"

# 获取当前公网 IP
CURRENT_IP=$(curl -s https://api.ipify.org)

# 更新 Cloudflare DNS 记录
curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"type\":\"A\",\"name\":\"$DOMAIN\",\"content\":\"$CURRENT_IP\",\"ttl\":120,\"proxied\":false}"
```

#### Python DNS 查询库

```python
#!/usr/bin/env python3
import dns.resolver
import dns.zone
import dns.query

# 基本查询
answers = dns.resolver.resolve('example.com', 'A')
for rdata in answers:
    print(f'IP: {rdata}')

# 自定义 DNS 服务器
resolver = dns.resolver.Resolver()
resolver.nameservers = ['8.8.8.8', '1.1.1.1']
answers = resolver.resolve('example.com', 'MX')
for rdata in answers:
    print(f'MX: {rdata.exchange} (priority {rdata.preference})')

# 区域传输
zone = dns.zone.from_xfr(dns.query.xfr('192.168.1.10', 'example.local'))
for name, node in zone.nodes.items():
    print(f'{name}: {node}')
```

### English

#### Terraform DNS Management

Manage DNS records as infrastructure as code with Terraform.

#### DoH Client Config

Use `curl` or `dog` for DNS over HTTPS queries.

#### DDNS Automation Script

Automate DNS record updates when your home IP changes.

#### Python DNS Library

Use `dnspython` for programmatic DNS operations.

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**
```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
