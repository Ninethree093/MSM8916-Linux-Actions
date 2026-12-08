# 首次刷机：解锁 fastboot

原厂 jz02v10 只有 9008（EDL），**没有 fastboot**。第一次刷机必须先做两件事：
全分区备份 → 刷入解锁版 aboot。做完这一步，之后所有刷机都能走 fastboot。

## 文件

| 文件 | 大小 | SHA256（前 16 位） | 用途 |
| --- | --- | --- | --- |
| `aboot-jz02v10.img` | 1 048 576 B | `0b0e3e31aa22742f` | 解锁 fastboot（社区流传的「芷荷 aboot」，1MB 分区镜像） |
| `aboot-modem-off-jz02v10.mbn` | 319 356 B | `b2d1bd0df4359923` | 屏蔽 modem、释放内存；4G 随之不可用 |

> 两个都是第三方修改过的引导程序，仅用于 jz02v10。原厂 aboot 不提供 fastboot 接口，
> 不换它就只能一直用 9008。二者写入同一分区（`aboot`），**只能选一个**。
> 换回另一个时同样在 9008 下用 Premium Tool 重写 `aboot` 分区即可，无需重新备份。

## 前置：9008 全分区备份（强烈建议，只做一次）

1. 装高通 USB 驱动（社区包里的 vivo 驱动即可）。
2. **按住复位键**，插 USB —— 设备管理器「端口」里出现 `9008`。
3. 用 miko（Loader.exe）+ Read → Partition Backup/Erase → Load Partition Structure →
   Read Full Image，把整块 eMMC 备份出来。

备份里这两个文件以后会用到：

| 文件 | 内容 |
| --- | --- |
| `0.modem.fat` | 基带固件（`image/` 目录下全部文件 → `/lib/firmware/`） |
| `23.persist.img` | `WCNSS_qcom_wlan_nv.bin`（本机 WiFi 校准数据） |

## 刷 aboot 解锁 fastboot

1. 按住复位键插 USB，进 9008。
2. 打开 **Qualcomm Premium Tool**（需自备，社区工具包里有；首次要生成并导入 key）。
3. `Qualcomm` → `partition` → `scan` → `Do Job` 读出分区表。
4. 选 `Write`，选中 `aboot`，`Do Job`，选择本目录的 `aboot-jz02v10.img`。
5. 左下角提示 `flash finished` 即完成。

刷完拔插一次，设备正常启动；**之后 `fastboot` 就能用了**。
回到仓库根目录 README 的「刷机」，按 fastboot 流程刷 `boot` + `rootfs`。

## 自建 bootloader（可选，推荐）

`aboot-jz02v10.img` 是别人签好的一份镜像。要自己编同一类东西，用工作流
**`Build_bootloader`**（Actions 页面手动触发）：

1. 克隆 `msm8916-mainline/lk2nd` 与 `qtestsign`；
2. 编 `lk1st-msm8916`（`USE_TARGET_HS200_CAPS=1`，内嵌 `msm8916-512mb-mtp.dtb`）
   和 `lk2nd-msm8916`；
3. `qtestsign aboot` 把 `emmc_appsboot.mbn` 签成 `aboot.bin`，再核对文件格式；
4. 产物在 run 页面的 artifact `msm8916-bootloader` 里（不进 Release —— 刷错只能 9008 救）。

拿到之后写 `aboot` 分区的方式与前面一样（9008 + Premium Tool，选 `aboot.bin`）。

为什么值得自己编：设备 `fastboot getvar product` 返回的就是 `LK1ST_MSM8916`，
说明它跑的是 lk1st；自己编可复现、可审计，将来想动 modem 相关行为也有源码。

## 分区与应急

| 分区 | 设备节点 | 内容 |
| --- | --- | --- |
| `boot` | `/dev/mmcblk0p12` | boot.img（内核 + dtb + initramfs + 命令行） |
| `rootfs` | `/dev/mmcblk0p14` | 根文件系统（ext4） |

**连 fastboot 都进不去时的最后一招**：把 boot 分区抹掉，lk1st 找不到可引导的镜像
就会停在 fastboot。

```sh
# 只在系统还能跑、且 reboot --reboot-argument=bootloader 无效时才用
sudo dd if=/dev/zero of=/dev/mmcblk0p12 bs=4M count=4 && sync && sudo reboot
```

抹完必须立刻进 fastboot 刷回 `boot.img`，否则设备只能靠 9008。

**不要在线用 dd 刷 rootfs**。OpenWrt 这么干是因为它的根是只读 squashfs；我们是
可读写的 ext4，往自己正挂载的块设备上写，页缓存和磁盘会不一致，重启后大概率损坏。
刷 rootfs 请走 fastboot，或先 `msm8916-backup` 再重刷。

## 想释放内存（可选）

刷 `aboot-modem-off-jz02v10.mbn`（319 KB）代替上面那个，同样走 9008 + Premium Tool
写 `aboot` 分区。

换来的：modem 不再被拉起，省下一段内存与一条 USB AT 通道。
代价：**4G 彻底不可用**（SimAdmin 的蜂窝、短信、eSIM 都是死的），WiFi 不受影响
（走另一个协处理器）。本仓库默认镜像不带基带固件，4G 本来也需要自备。

判断标准很简单：只当 WiFi 路由用就刷屏蔽版；要插 SIM 卡上网就刷解锁版。
本机目前处于「modem 被屏蔽」状态（所以 README「已知限制」里 4G 用不了）。

## 风险

- 刷 aboot 出错会导致**无法开机也无法进 fastboot**，只能靠 9008 恢复 ——
  所以上一步的全分区备份不是可选项。
- 这两个文件只针对 jz02v10。别的机型（ufi001c、uz801 等）aboot 不同，不要混用。
