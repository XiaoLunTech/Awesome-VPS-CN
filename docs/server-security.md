
# 买了服务器后，第一件事应该做什么？

很多人拿到服务器之后，第一件事就是安装面板、
搭建网站或者部署自己的项目。

其实在正式使用之前，
建议先花一点时间做好基础安全设置。

这里整理几个比较实用的操作，
主要以 Ubuntu / Debian 系统为例。

## 1. 修改初始密码

如果服务商提供了初始登录密码，
建议拿到服务器后及时修改。

```bash
passwd
```

尽量不要使用生日、手机号码或者简单的数字组合。

建议使用密码管理器生成并保存强密码。

## 2. 更新系统

新开通的服务器，系统镜像不一定是最新的。

```bash
sudo apt update
sudo apt upgrade
```

更新之前建议先查看需要更新的软件包。

如果服务器已经运行重要业务，
建议先备份，并选择合适的维护时间。

## 3. 创建普通用户

不建议日常所有操作都使用 root 账号。

```bash
sudo adduser adminuser
sudo usermod -aG sudo adminuser
```

创建完成后，可以使用普通用户登录，
需要管理员权限时再使用 sudo。

记得先确认新用户能够正常登录和使用 sudo。

## 4. 使用 SSH 密钥登录

相比单纯使用密码登录，
SSH 密钥可以有效降低密码被暴力破解的风险。

在自己的电脑上生成密钥：

```bash
ssh-keygen -t ed25519
```

Linux / macOS 可以使用以下命令上传公钥：

```bash
ssh-copy-id adminuser@服务器IP
```

确认密钥能够正常登录后，
再考虑关闭 SSH 密码登录和 root 远程登录。

修改 SSH 配置之前，
建议保留当前连接，并确认有其他恢复登录的方式，
避免把自己锁在服务器外面。

注意：私钥不要发送给任何人。

## 5. 开启防火墙

Ubuntu 可以使用 UFW 管理防火墙。

```bash
sudo apt install ufw
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status
```

这里假设 SSH 使用默认的 22 端口。

如果使用其他 SSH 端口，
一定要先放行实际端口，再开启防火墙。

如果需要搭建网站，可以放行：

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

不需要使用的端口，尽量不要对公网开放。

如果使用阿里云、腾讯云或华为云，
也记得检查云平台的安全组设置。

## 6. 安装 Fail2Ban

Fail2Ban 可以根据日志识别频繁登录失败的行为，
并对相关 IP 进行临时封禁。

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
```

安装后需要根据系统日志和实际服务配置保护规则。

可以检查 SSH 保护是否已经启用：

```bash
sudo fail2ban-client status sshd
```

如果提示找不到 sshd jail，
说明还需要配置对应的保护规则。

## 7. 检查开放端口

```bash
sudo ss -tulnp
```

这个命令可以查看服务器正在监听的端口，
以及对应的程序。

如果发现不认识的端口，
建议先查清楚是什么服务，不要直接关闭。

## 8. 定期备份

这个很重要，但也是很多人容易忽略的地方。

建议定期备份：

- 网站文件
- 数据库
- 应用配置
- 重要业务数据

备份尽量保存在另一台服务器或独立存储空间。

不要等到服务器出问题了，
才发现所有备份都在同一台机器里面。

有条件的话，也可以定期测试备份能不能正常恢复。

## 服务器安全检查清单

- [ ] 修改初始密码
- [ ] 更新系统
- [ ] 创建普通用户
- [ ] 配置 SSH 密钥
- [ ] 设置防火墙
- [ ] 检查云平台安全组
- [ ] 配置 Fail2Ban
- [ ] 检查开放端口
- [ ] 建立定期备份

## 最后

服务器安全不是安装几个软件就结束了。

平时保持系统更新、减少不必要的端口开放、
定期检查日志和备份，都是比较重要的习惯。

很多问题其实可以提前避免，
只是平时没有注意到。

如果大家还有其他实用的安全设置，
欢迎通过 Issues 一起补充。

---

## 相关阅读

- [如何判断一个 IP 的纯净度？](ip-purity.md)
- [如何判断服务器是否超售？](vps-overselling.md)
- [Linux 新手必学的 20 个命令](linux-commands.md)
- [如何测试服务器的网络延迟？](network-latency.md)

## 技术交流

- [Telegram 技术频道](https://t.me/fuwuqicheeseee)
- [服务器相关咨询](https://t.me/fuwuqixiaolun)
- [免费 IP 检测机器人](https://t.me/XiaoLunIP_bot)
