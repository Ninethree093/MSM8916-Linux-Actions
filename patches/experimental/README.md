# wcn36xx 补丁说明（2026-12-08 起已全部启用）

这里原本放两个「备查但没启用」的补丁。现在四个 wcn36xx 补丁都移到了上一级
`patches/`，随内核一起编译，目录只留这份说明。

| 本项目 | 上游来源 | 作用 |
| --- | --- | --- |
| `0002-wcn36xx-sessionized-concurrency-basics.patch` | `xuxin1955/Actions` 的 `995-` | STA+AP 并发时的多播过滤隔离、按真实会话数上报 `active_session_count` |
| `0003-wcn36xx-sta-ap-concurrency.patch` | 同上 `999-` | 声明同信道 STA+AP 接口组合（`max_interfaces=2`） |
| `0004-wcn36xx-ap-group-key-swcrypto.patch` | 同上 `997-`（早先叫 `92-`） | AP 组密钥不下发固件，返回 `-EOPNOTSUPP` 让 mac80211 走软加密 |
| `0005-wcn36xx-disable-ps-on-ap.patch` | 同上 `998-`（早先叫 `93-`） | 删掉 `ieee80211_hw_set(wcn->hw, SUPPORTS_PS)` |

四个补丁按 0002 → 0005 的顺序叠加，已在 6.18.67 的 `main.c` / `smd.c` 上验证
可干净应用（`--fuzz=3`）。`build-kernel.sh` 里另有两条行为断言：
`wcn36xx_count_active_sessions` 必须出现在 `smd.c`、`wcn36xx_iface_combinations`
必须出现在 `main.c` —— 只检查 patch 返回 0 不够，fuzz 打到别处也会返回 0。

## 为什么要一起启用

90/94（现在的 0002/0003）是 92/93（0004/0005）的前置：单个 phy 上同时有 STA 和 AP
两个会话时，多播过滤、会话计数、组密钥下发都必须按会话区分，否则容易出现
「热点能用但客户端拿不到 DHCP」这类怪现象。上游也是四个配套使用的。

## 已知风险（刷机后要重点验）

- **0004 组密钥走软加密**：若 wcn36xx 的 RX 路径把帧标记成 `RX_FLAG_DECRYPTED`
  （固件已解）而密钥又不在硬件里，客户端发来的广播帧（DHCP 请求正是广播）可能解不开，
  表现为「连上了拿不到地址」。验的时候务必用一台全新客户端试 DHCP。
- **0005 关掉 SUPPORTS_PS**：`iw dev wlan0 get power_save` 会变 `off`。USB 供电，
  功耗无所谓；要确认的是 `wifi-mode client` 连路由器时是否还正常。
- AP 侧的手机省电（U-APSD）仍由 hostapd 的 `uapsd_advertisement_enabled=0` 控制，
  和这个补丁是两件事，别把 `wlan-ap.conf` 里那行删了。

## 刷机后怎么验

```sh
iw dev wlan0 info                 # 是否出现 wlan0 + wlan1 两个接口的能力
iw list | grep -A5 "valid interface combinations"
dmesg | grep -i "advertising same-channel"   # 0003 的启动日志
iw dev wlan0 get power_save       # 期望 off（0005）
```

再跑一遍手机测速与 `wifi-mode client` 的上网对照，确认没有退化。
