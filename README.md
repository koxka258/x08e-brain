# Redmi 小爱触屏音箱 Pro 8（X08E）刷机教程

把闲置的 X08E（MT8167，Android 9，A/B 双槽）解锁、开 root，
改造成自己的终端。本文是实机全过程：每一步怎么做、踩了哪些坑、
失败了怎么退回来。照着做的人先读完「踩坑清单」再动手。

> 状态（2026-12-25 已完成）：BROM 已通、seccfg 已 unlock（开机 Orange State）、
> para 回滚后正常进桌面；Magisk v27.0 patch boot_a 写入成功，正常开机进桌面，
> `su` 返回 uid=0，持久 ADB 已开（USB 直连免弹窗、无水印，另开 5555）。
> 后续装应用、改系统走 adb 即可，BROM 只留作救砖后手。完整过程见实录。

## 准备

- 一台 X08E（固件 2.30.108 实测；弹 OTA 升级先取消并断 WiFi，防自动升）
- 一根**能传数据**的 Micro-USB 线（见踩坑 1）
- 圆口电源适配器（只靠 USB 供电带不动开机）
- 一台 Linux 电脑装 mtkclient（Windows 驱动会被内存完整性 HVCI 拦，见踩坑 2）
- 电量充到 40% 以上再写入

## 第一步：进 BROM，读分区表（只读，零风险）

mtkclient 选项必须放在子命令**后面**，放前面不生效：

```bash
cd mtkclient
sudo venv/bin/python mtk.py printgpt --preloader x08e-preloader.bin --noreconnect
```

触发手法：脚本先启动进 `Waiting for PreLoader VCOM`，再三键
（音量上+音量下+电源）按死、插圆口电源，长按到 DA Extensions 成功后松手。
先插线再启动脚本，Python+DA 加载会吃掉约 4.7 秒的 DA 窗口，必报 Wrong magic。

X08E 关键分区偏移（25 分区）：

| 分区 | 偏移 | 大小 |
|---|---|---|
| seccfg | 0x3880000 | 256KB |
| boot_a | 0x39C0000 | 16MB |
| boot_b | 0x49C0000 | 16MB |
| para | 0x59C0000 | boot_control 在 +0x800 扇区 |
| system_a/b | — | 各 1.5GB |
| userdata | 0xe6f80000 | — |

无 vbmeta，有 dtbo_a/b。preloader 可用 mtkclient 从设备扒出留档。

## 第二步：备份小分区（写入前必做）

全量备份太慢可以放弃，但 boot_a、boot_b、seccfg、lk、para 原图必须先存底。
`ro` 读、`wo` 写，偏移都是 flash 绝对字节偏移，支持十六进制：

```bash
sudo venv/bin/python mtk.py ro 0x3880000 0x40000 seccfg.bin --preloader x08e-preloader.bin --noreconnect
```

高速重连 DA extensions 必报 Wrong magic，只能 `--noreconnect` 低速（约 700KB/s）。
DA 窗口固定约 4.7 秒：每会话最多写 2 个 512KB 块，读 1.5MB 左右。
大分区拆 512KB 小块多会话续跑，逐块哈希留档，缺块续读不重读。

## 第三步：seccfg unlock

```bash
sudo venv/bin/python mtk.py da seccfg unlock --preloader x08e-preloader.bin --noreconnect
```

成功判据日志原句：`DaHandler - Successfully wrote seccfg.`
读回 diff 应只有 lock_state 1→3 和 hash 区重算（约 33 字节）。
开机出现 Orange State「device has been unlocked」即 lk 认了解锁。

**退出码不可信**：wo 失败退出码仍是 0，ro/unlock 失败只报错继续。
每一步看日志原句判成败：wo 成功是
`Wrote <file> to offset <hex> with length <hex>.`

## 第四步：改 boot 开 root（已完成，2026-12-25）

我们先试了改 boot_b 的 prop.default 两行
（ro.debuggable=1、ro.adb.secure=0）+ para 翻 B 槽优先，**失败**：
B 槽是旧版固件残留（build 557），A 槽才是现行版（build 596），
旧内核配新 system 起不来，黑屏卡 preloader，自动回落 A 槽。

教训：
- 改哪槽，先读哪槽原图对比 build 版本，别假设双槽同版
- boot 镜像真实长度之后有 DER 证书签名尾，改图不能无视
- para 的 boot_control 在 para+0x800，翻优先级要重算 CRC32；
  lk 不会帮你改回，回落不是永久的，不回滚每次开机都先试坏槽

最终方案：Magisk patch boot_a 原图（596 版），512KB 小块写回 boot_a，
para 保持 A 优先，原图块作回滚。两个版本栽过跟头才通：
Magisk v31.1 两版（RECOVERYMODE true/false 都试过）开机卡 Orange State、
约一分多钟黑屏闪一次循环重启，根因是 v31.1 新版 magiskinit 的
SELinux FIFO 死锁；降到 Magisk v27.0 经典版、原厂内核零改动，
24 块写入读回全对，正常开机进桌面。

原厂系统没有 ADB（只有 MTP、设置里无 USB 调试、5555 全关），
靠 Magisk overlay.d 的 init 脚本开机开 adb：纯 adb 单接口 +
预置主机公钥到 `/data/misc/adb/adb_keys` 免授权弹窗 + 开 5555。
注意别设 ro.secure=0 / ro.debuggable=1，会触发满屏序列号水印；
mtp,adb 双接口会让主机抓错口、授权弹窗还被 SystemUI 屏蔽。

验收实数：USB 枚举 0e8d:201c，adb 显示 device，Magisk 27.0，
`adb shell su -c id` 返回 uid=0(root)。持久 root 通过（正常开机就有，
不是 recovery 限定）。细节见 2026-12-24 实录深夜一节。

para 回滚写法（救砖用）：

```bash
sudo venv/bin/python mtk.py wo 0x59C0800 0x200 para-bootcontrol.rollback.bin --preloader x08e-preloader.bin --noreconnect
```

## 踩坑清单

1. **数据线**：只能充电不传数据的线会让所有握手失败，看起来像固件堵死 BROM。我们栽了多轮，换新线一次通。先换线，再怀疑固件。
2. **Windows 驱动**：usb2ser.sys 被内存完整性（HVCI）拦。走 Linux 原生跑 mtkclient，别关 Windows 安全设置硬扛。
3. **选项位置**：mtkclient 的 `--preloader/--noreconnect` 必须放子命令后；`multi` 的选项放 multi 前、内层每条自带，分号后不能有空格。
4. **DA 窗口 4.7 秒**：与写入量无关。1.5MB 整段写必断连；512KB 小块、每会话 2 块是安全节奏。脚本必须预启动进 Waiting 再插线。
5. **供电**：设备带电池，拔圆口关不了机；只靠 USB 供电会 0003/2000 循环重启。圆口+USB 都插，三键强制重启触发。
6. **双槽不同版**：B 槽可能是旧固件残留。动手前双槽 boot 都读出来比 build 号。
7. **退出码说谎**：成败看日志原句，不看退出码。
8. **expdb 没现场**：崩溃日志分区只有旧 kernel oops，没有 lk 拒启原因，别指望它。
9. **OTA**：开机弹升级点取消、断 WiFi，刷机期间别让它自动升级换掉分区。
10. **电量**：待机一夜能耗光，写入前充到 40% 以上。
11. **Magisk 版本**：v31.1 在这台 MT8167 / Android 9 上 magiskinit
    SELinux FIFO 死锁，启动循环；用 v27.0 经典版一次通。新不等于对，
    老设备先查已知兼容版本再写入。

## 安全边界

- 只操作自有设备；序列号、MAC、账号、密钥不进仓库。
- 备份镜像、固件、userdata 永不公开。
- 每一步写入前先有可回滚原件与哈希；不确定就停。

## 实录

- [2026-12-23 突破夜：坏线、BROM、写入](docs/log-2026-12-23.md)
- [2026-12-24 para 回滚与只读排查](docs/log-2026-12-24.md)
- [2026-12-18 开工记录](docs/log-2026-12-18.md)

### ADB access precautions

Keep ADB access limited to a trusted test host or isolated local network; do not expose TCP 5555 to the public internet. Never commit ADB key material, personal identifiers, real service credentials, or raw device backups. Revoke temporary authorizations and disable network ADB when testing is finished.
