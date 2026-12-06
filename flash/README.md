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
