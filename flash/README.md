# 首次刷机：解锁 fastboot

原厂 jz02v10 只有 9008（EDL），**没有 fastboot**。第一次刷机必须先做两件事：
全分区备份 → 刷入解锁版 aboot。做完这一步，之后所有刷机都能走 fastboot。

## 文件

| 文件 | 用途 |
| --- | --- |
| `aboot-jz02v10.img` | 解锁 fastboot 的 aboot（1MB 分区镜像，源自社区流传的「芷荷 aboot」） |

> 这是第三方修改过的引导程序，仅用于刷这台设备。原厂 aboot 不提供 fastboot 接口，
> 不换它就只能一直用 9008。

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

## 想释放内存（可选）

另有「屏蔽 modem 的 aboot」，刷了之后 4G 不可用、内存多一点。二者只能选一个，
按需替换 `aboot` 分区即可。本仓库默认镜像不带基带固件，4G 本来也需要自备。

## 风险

- 刷 aboot 出错会导致**无法开机也无法进 fastboot**，只能靠 9008 恢复 ——
  所以上一步的全分区备份不是可选项。
- 这个文件只针对 jz02v10。别的机型（ufi001c、uz801 等）aboot 不同，不要混用。
