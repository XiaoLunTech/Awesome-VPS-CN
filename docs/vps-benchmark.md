
# 如何一键测试服务器性能？几个实用的 VPS 跑分工具

买了一台新的服务器，到底值不值这个价格？

光看配置表其实很难判断。

同样是4核8G的服务器，不同的CPU、磁盘和网络线路，
实际性能可能会有很大的差别。

这里整理几个比较实用的服务器测试方法，
有兴趣的朋友可以自己跑一下。

## 1. 查看服务器基本配置

先看看自己买到的服务器是什么配置。

查看 CPU：

```bash
lscpu
```

查看内存：

```bash
free -h
```

查看磁盘：

```bash
lsblk
```

查看磁盘剩余空间：

```bash
df -h
```

这些都是比较基础的命令，
不需要额外安装跑分软件。

## 2. YABS 一键性能测试

YABS（Yet Another Bench Script）是一个开源的服务器测试脚本。

GitHub 项目：

https://github.com/masonr/yet-another-bench-script

可以测试：

- CPU 基本信息
- 内存配置
- 磁盘读写性能
- 网络上传及下载速度
- Geekbench CPU 跑分

下载脚本：

```bash
curl -L https://yabs.sh -o yabs.sh
```

建议先检查脚本内容：

```bash
less yabs.sh
```

确认来源和内容没有问题后，再执行：

```bash
bash yabs.sh
```

测试可能需要几分钟甚至更长时间，
也会消耗一定的服务器资源和网络流量。

建议在空闲的测试服务器上运行。

## 3. 使用 Sysbench 测试 CPU

如果只是想单独测试 CPU，
可以使用 Sysbench。

Ubuntu / Debian 安装方法：

```bash
sudo apt update
sudo apt install sysbench -y
```

单线程测试：

```bash
sysbench cpu --threads=1 --time=10 run
```

多线程测试：

```bash
sysbench cpu --threads=4 --time=10 run
```

其中 threads 可以根据自己的 CPU 核心数量调整。

主要关注 events per second。

在相同测试条件下，这个数值越高，
通常代表 CPU 处理能力越强。

不同版本和参数的测试结果不建议直接比较。

## 4. 使用 FIO 测试磁盘性能

FIO 是一个比较常见的磁盘性能测试工具。

安装方法：

```bash
sudo apt install fio -y
```

随机读写测试：

```bash
fio --name=test \
--filename=./fio-testfile \
--size=256M \
--rw=randrw \
--bs=4k \
--iodepth=16 \
--ioengine=libaio \
--direct=1 \
--runtime=30 \
--time_based \
--group_reporting
```

主要关注以下指标：

- IOPS：每秒输入输出操作次数
- Bandwidth：读写吞吐量
- Latency：读写延迟

测试完成后，可以删除生成的测试文件：

```bash
rm -i ./fio-testfile
```

注意：

请在有足够剩余空间的测试目录执行，
不要将测试文件路径设置为系统磁盘设备或重要文件。

磁盘测试可能影响正常业务。

## 5. 使用 iPerf3 测试网络带宽

安装方法：

```bash
sudo apt install iperf3 -y
```

在另一台自己管理的测试服务器上运行：

```bash
iperf3 -s
```

在需要测试的服务器上运行：

```bash
iperf3 -c 测试服务器IP
```

反向传输测试：

```bash
iperf3 -c 测试服务器IP -R
```

这样可以分别观察两个方向的网络吞吐量。

默认使用 TCP 5201 端口，
记得检查防火墙和云平台安全组。

建议只允许自己的测试 IP 访问，
测试完成后关闭服务和临时放行规则。

## 6. 推荐的开源测试工具

| 工具 | 主要用途 |
| --- | --- |
| YABS | 综合性能测试 |
| Sysbench | CPU及其他性能测试 |
| FIO | 磁盘性能测试 |
| iPerf3 | 网络带宽测试 |
| MTR | 网络延迟及丢包检测 |
| Geekbench | CPU性能跑分 |

项目地址：

- YABS：https://github.com/masonr/yet-another-bench-script
- Sysbench：https://github.com/akopytov/sysbench
- FIO：https://github.com/axboe/fio
- iPerf3：https://github.com/esnet/iperf
- MTR：https://github.com/traviscross/mtr

## 7. 跑分越高，服务器就越好吗？

其实不一定。

跑分只能反映特定测试条件下的性能，
不能完全代表实际使用体验。

除了跑分，还建议关注：

- 长时间运行的稳定性
- 高峰期性能表现
- 网络延迟及丢包
- CPU 持续负载限制
- 磁盘读写延迟
- 售后及技术支持

建议在不同时间段进行测试，
不要只看一次跑分结果。

## 最后

服务器跑分并不是为了追求一个漂亮的数字，
而是为了了解自己买到的机器到底表现怎么样。

如果有多台服务器，
可以使用相同的工具和参数进行对比。

找到适合自己业务的机器，
比单纯追求高跑分更重要。

之后有机会也会整理不同云服务器的实际测试数据，
欢迎大家通过 Issues 分享自己的测试结果。

---

## 相关阅读

- [如何判断一个 IP 的纯净度？](ip-purity.md)
- [如何判断服务器是否超售？](vps-overselling.md)
- [Linux 新手必学的 20 个命令](linux-commands.md)
- [如何测试服务器的网络延迟？](network-latency.md)
- [买了服务器后，第一件事应该做什么？](server-security.md)
- [如何选择适合自己的 VPS？](vps-guide.md)

## 技术交流

- [Telegram 技术频道](https://t.me/fuwuqicheeseee)
- [服务器相关咨询](https://t.me/fuwuqixiaolun)
- [免费 IP 检测工具](https://t.me/XiaoLunIP_bot)
- [小伦服务器商城](https://www.xlserver.online/)
