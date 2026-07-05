# 搬瓦工 LNMP 完整安装教程：从选套餐到跑通 Nginx+MySQL+PHP，怎么选机器不踩坑？部署过程哪步最容易出错？（附各套餐配置对比）

第一次在搬瓦工上装 LNMP 的时候，我卡在了一个很蠢的地方——内存太小，MySQL 启动直接 OOM 挂掉，然后花了半小时排查才发现是套餐的问题，不是配置的问题。

所以这篇文章从选机器开始说，一直说到 LNMP 跑起来，顺带把常见报错的处理方式也写进去了。

---

## 什么是搬瓦工 LNMP 环境，适合哪些人

LNMP 是 Linux + Nginx + MySQL + PHP 的组合缩写。用这套架构，你可以在搬瓦工 VPS 上跑 WordPress、Typecho、zblogPHP，或者任何需要 PHP 运行环境的程序。

搬瓦工本身不自带建站环境，买完 VPS 拿到的是一台干净的 Linux 机器，需要自己装。好在 LNMP 一键安装包把整个编译流程都打包好了，运行一行命令，等个半小时就能全部装完，不用手动一个一个装组件。

适合搬瓦工 LNMP 这套方案的几类人：

- 想搭个个人博客或轻量级网站，不需要付费控制面板
- 有基础 Linux 操作经验，能用 SSH 登录机器
- 想在 VPS 上学习 Nginx 配置、PHP 调优、MySQL 管理
- 需要低成本独立服务器，但不想用共享主机

不太适合的：完全没有命令行基础、希望有图形界面管理的，建议用宝塔面板，更直观一些。

---

## 先选对套餐：内存不够 MySQL 起不来

这是最容易踩的坑，放在最前面说。

LNMP 对内存有一定要求。Nginx 本身很轻，PHP-FPM 占用取决于并发，但 **MySQL 至少需要 512MB 以上才能稳定运行**，实际生产建议 1GB 起步。

搬瓦工目前在售的套餐分三个系列，配置和价格差距挺大：

| 套餐系列 | 内存 | 存储 | 月流量 | 带宽 | 价格 | 机房 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 20G | 1GB | 20GB SSD | 1TB | 1Gbps | $49.99/年 | 洛杉矶等8个 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=57) |
| KVM 40G | 1GB | 40GB SSD | 2TB | 1Gbps | $99.99/年 | 洛杉矶等8个 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=58) |
| CN2 GIA-E 20G | 1GB | 20GB SSD | 1TB | 2.5Gbps | $169.99/年（$49.99/季） | 12个机房可迁移 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=87) |
| CN2 GIA-E 40G | 2GB | 40GB SSD | 2TB | 2.5Gbps | $299.99/年（$89.99/季） | 12个机房可迁移 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=88) |
| 香港 CN2 GIA 500G | 2GB | 40GB SSD | 500GB | 1Gbps | $899.99/年（$89.99/月） | 香港HKHK_8 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=94) |
| 香港 CN2 GIA 1TB | 4GB | 80GB SSD | 1TB | 1Gbps | $1559.99/年（$155.99/月） | 香港HKHK_8 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80238&pid=95) |

**建站跑 LNMP 的选法很简单**：

预算有限，个人博客、低流量站点 → KVM 20G，$49.99/年，1GB 内存够用，记得装完 MySQL 调一下 `innodb_buffer_pool_size`。

国内访问速度有要求 → CN2 GIA-E 20G，线路走电信 CN2 GIA，延迟比 KVM 套餐明显低。季付灵活，不想一次性锁两年。

对延迟极其敏感、有实际业务需求 → 香港套餐，到广东部分地区延迟 20ms 以内，但价格也上去了。

👉 [查看搬瓦工全部套餐与当前价格](https://bit.ly/BanWaGon)

---

## 搬瓦工装好后，SSH 怎么连

买完之后搬瓦工会发邮件，里面有 VPS 的 IP、SSH 端口（不是默认的 22）、root 密码。

也可以去 KiwiVM 控制面板查：登录账户 → Services → 找到你的 VPS → More → 点进去就能看到 IP 和端口。

连接命令：

bash
ssh root@你的IP地址 -p 端口号


如果是 Mac/Linux 直接在终端跑，Windows 用 PuTTY 或者 Windows Terminal 都行。

连进去之后建议先更新系统：

bash
# Debian/Ubuntu
apt-get update && apt-get upgrade -y

# CentOS/Rocky Linux
yum update -y


---

## 安装 LNMP：一行命令跑完

LNMP 官方提供的安装方式很直接。先开一个 screen 窗口，防止 SSH 断开导致安装中断：

bash
screen -S lnmp


然后下载并运行安装脚本：

bash
wget http://soft.vpser.net/lnmp/lnmp2.0.tar.gz -cO lnmp2.0.tar.gz \
  && tar zxf lnmp2.0.tar.gz \
  && cd lnmp2.0 \
  && ./install.sh lnmp


版本号根据 LNMP 官网最新版本调整，目前主力版本是 2.0，支持 PHP 8.x 和最新的 MySQL/MariaDB。

**安装过程中的交互选项**：

1. **MySQL root 密码**：自己设一个，别留空，别用 `root`
2. **MySQL 版本**：没有特殊需求选 MySQL 8.0，MariaDB 10.x 也可以
3. **PHP 版本**：建议 PHP 8.1 或 8.2，WordPress 对这两个版本支持很好
4. **内存优化**：小内存机器可以选 Jemalloc，跑起来更稳

选完之后按回车，安装就自动跑了。大概 30-40 分钟，期间不需要盯着。

安装完成后看到下面这几行就是成功了：


Nginx: OK
MySQL: OK
PHP: OK


---

## 验证安装是否成功

浏览器直接访问你的 VPS IP，如果看到 LNMP 的欢迎页面，Nginx 就跑起来了。

如果看不到，检查几个地方：

**Nginx、MySQL、PHP 服务状态**：

bash
lnmp status


三个都应该是 `running`。

**防火墙**：部分系统装完 LNMP 防火墙还开着，80 端口没放行：

bash
# Debian/Ubuntu
ufw allow 80
ufw allow 443

# CentOS/Rocky
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload


**搬瓦工本身没有额外防火墙设置**，如果服务都在跑但网页打不开，先检查本地防火墙。

---

## LNMP 安装后的目录结构

知道文件放在哪，后面配置网站、改 PHP 设置才不会找半天：

| 组件 | 安装目录 | 配置文件 |
|---|---|---|
| Nginx | `/usr/local/nginx/` | `/usr/local/nginx/conf/nginx.conf` |
| MySQL | `/usr/local/mysql/` | `/etc/my.cnf` |
| PHP | `/usr/local/php/` | `/usr/local/php/etc/php.ini` |
| 默认网站根目录 | `/home/wwwroot/default/` | — |
| Nginx 日志 | `/home/wwwlogs/` | — |
| 虚拟主机配置 | `/usr/local/nginx/conf/vhost/域名.conf` | — |

---

## 添加虚拟主机（绑定域名建站）

LNMP 提供了 `lnmp vhost add` 命令，交互式添加站点，比手动写 Nginx 配置简单：

bash
lnmp vhost add


按提示输入：

1. 域名（比如 `yourdomain.com`）
2. 是否绑定 www 子域名
3. 网站根目录（默认放在 `/home/wwwroot/域名/`）
4. 是否配置 PHP（建站选是）
5. 是否配置数据库（可以一起建）
6. 是否申请 SSL 证书（支持 Let's Encrypt，建议选是）

跑完之后 Nginx 自动重载，直接访问你的域名就能看到站点了。

---

## 小内存机器的 MySQL 调优

1GB 内存的机器装完 LNMP，MySQL 默认配置有时候吃内存比较猛。用下来容易出现 MySQL 内存占用过高、偶发崩溃的情况。

编辑 `/etc/my.cnf`，在 `[mysqld]` 段加入或修改：

ini
innodb_buffer_pool_size = 128M
innodb_log_file_size = 32M
max_connections = 50
query_cache_size = 16M


改完重启 MySQL：

bash
lnmp mysql restart


这个配置在 1GB 内存机器上稳定性好很多，跑轻量级博客没什么压力。

---

## 常见问题

**Q：搬瓦工哪个套餐最适合跑 LNMP 建站？**

A：预算有限选 KVM 20G（$49.99/年），1GB 内存够跑 WordPress 这类轻量站点；对国内访问速度有要求就选 CN2 GIA-E，线路走 CN2 GIA，晚高峰也不掉链子。

**Q：LNMP 和宝塔面板哪个更适合搬瓦工？**

A：纯命令行的话 LNMP 更轻，没有额外开销，适合对 Linux 有一定了解的人。宝塔有图形界面，适合不想记命令的用户，但额外占用一些内存和 CPU。小内存机器（1GB）跑宝塔相对吃力，跑 LNMP 更稳。

**Q：安装过程 SSH 断了怎么办？**

A：重新连上之后执行 `screen -r lnmp` 恢复安装窗口，安装进程还在后台跑着，不会中断。

**Q：装完 LNMP 访问 IP 没有页面？**

A：先跑 `lnmp status` 确认三个服务都是 running，再检查防火墙有没有放行 80 端口，最后检查 Nginx 默认配置的 `server_name` 是否匹配。

**Q：搬瓦工支持支付宝付款吗？**

A：支持。结账时选支付宝（Alipay）或者银联（UnionPay），对国内用户很方便。购买完成后不满意有 30 天退款保证，直接提工单走全额退款流程。

---

## 总结一下

把搬瓦工 LNMP 这套跑通，核心就三件事：套餐内存选够（1GB 起步）、screen 窗口开好防止断线、MySQL 配置根据内存做调整。

照着这个流程走一遍，大概一个小时能从零搭到一个可以跑 WordPress 的环境。

👉 [前往搬瓦工选择适合建站的 VPS 套餐](https://bit.ly/BanWaGon)
