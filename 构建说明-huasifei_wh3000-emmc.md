# WH3000 eMMC 板型构建说明（huasifei_wh3000-emmc，DDR4 + eMMC）

> 为 Yuzhii0718/bl-mt798x-dhcpd 新增的板型。目标设备：Huasifei WH3000 eMMC 8G
> （MT7981A + **DDR4 1GB** + eMMC 8G）。**上次变砖根因就是用了 DDR3 配置的 BL2，
> 本次所有配置均已按 DDR4 + EMMC 校正。**

## 一、新增的 4 个文件（需提交到仓库）

| 文件 | 内容 |
|---|---|
| `atf-20240117-bacca82a8/configs/mt7981_huasifei_wh3000-emmc_defconfig` | ATF：`_DRAM_DDR4=y` + `_BOOT_DEVICE_EMMC=y`（三个 ATF 版本树的 configs 是符号链接，一处添加全版本生效） |
| `uboot-mtk-20250711/configs/mt7981_huasifei_wh3000-emmc_defconfig` | U-Boot：eMMC 版（MMC_MTK + HS200 + ENV_IS_IN_MMC@0x400000 + **MTK_DHCPD** + WebUI failsafe） |
| `uboot-mtk-20250711/arch/arm/dts/mt7981-huasifei-wh3000-emmc.dts` | 设备树：LED red=pio11/green=pio10、按键 reset=pio1/mode=pio0、2.5G PHY RTL8221B（reset pio39 低有效）、eMMC emmc_45 引脚、内存 1GB |
| `uboot-mtk-20250711/defenvs/huasifei_wh3000-emmc_env` | 默认环境（构建脚本不消费，供 OpenWrt 打包参考；已修正 factory 分区保护） |

关键修正点（相对 NAND 版）：

1. **DDR3 → DDR4**（设备实测 `EMI: Using DDR4 settings / Detected DRAM size: 1024MB`）
2. **SPINAND → EMMC**（boot 介质）
3. LED GPIO 不同：WH3000R 是 red=pio9/green=pio10/blue=pio11，**WH3000 eMMC 是 red=pio11/green=pio10**（来源：lede 官方 `mt7981b-huasifei-wh3000-emmc.dts`）
4. PHY reset 极性按官方 Linux DTS 用 **ACTIVE_LOW**（RTL8221B 的 RESET_N 低有效）
5. U-Boot 代码 `dual_boot.h` 的 eMMC 分区名 `kernel`/`rootfs` 与本机 GPT（p5 kernel / p6 rootfs）完全一致，无需额外适配
6. 参考模板 `rax3000m-emmc` 的 `emmc_write_fip` 会擦除 0x2000 起的 1MB——**在本机那里是 factory 校准分区，绝不能擦**，defenv 已去掉该操作
7. **以太网必须走 phy-handle，不能用 `mediatek,switch = "auto"`**（见第五节，2026-12-06 修复）

### reset 键进 Web failsafe（DTS `/config/environment`）

在 DTS 的 `config { environment { ... }; };` 节点固化以下属性（`CONFIG_ENV_IMPORT_FDT=y` 会把它们导入为环境变量，不依赖 u-boot-env 分区 CRC）：

```dts
config {
    bootcmd = "mtkboardboot";
    blink_led = "red:status";
    system_led = "green:status";
    environment {
        glbtn_gpio = "pio 1";        /* reset=pio1, active_low */
        glbtn_key = "none";
        button_cmd_0_name = "reset";
        button_cmd_0 = "httpd";
    };
};
```

**注意**：即使 reset 检测成功、串口打出 `Web failsafe UI started / URL: http://192.168.1.1/`，
如果以太网没起来（见第五节），网页依然打不开。按键检测和 httpd 是两件事。

另：OpenWrt **系统级 failsafe**（按 reset 进的那个，preinit 阶段）IP 是硬编码 **192.168.1.1**，
不读 `/etc/config/network`。正常系统网关已改 192.168.20.1 以区分；访问 192.168.1.1 即代表某种恢复模式。

## 二、构建方法

### 方法 A：GitHub Actions（推荐，你原来就是这么构建 nand 版的）

提交推送后，在仓库 Actions 页手动触发：

1. **FIP Build** workflow（参数已预设为默认值，直接 Run 即可，勿手改）：
   - `MODEL` = `huasifei_wh3000-emmc`
   - `FIP_VERSION` = **2025**（⚠️ 必须 2025！SP1/SP2 老 ATF 树（`atf-20240117`）没有 Kconfig，`olddefconfig` 会失败编不出）
   - `REPO_URL` = `https://github.com/kylstwang/huasifei-wh3000-dhcpd`，`REPO_BRANCH` = `main`（填 auto 会变 master 克隆失败）
   - `EXTRA_OPTION` = single_layout，`VARIANT` = default，`FSTHEME` = bootstrap，其余默认
2. **BL2 Build** workflow（同样已预设，直接 Run）：
   - `ATF_VERSION` = **2025**（BL2 用 `atf-20250711` 树）
   - `ATF_OC` = false（超频档，先不要）
3. 下载 Release/Artifacts：
   - `bl2-mt7981_huasifei_wh3000-emmc_2025_*.img`（写入 boot0，含 EMMC_BOOT 头）
   - `fip-mt7981_huasifei_wh3000-emmc_2025-*.bin`（写入 fip 分区）

### 方法 B：本地 Linux/Mac（Docker）

```bash
git clone https://github.com/Yuzhii0718/bl-mt798x-dhcpd && cd bl-mt798x-dhcpd
# 依赖: gcc-aarch64-linux-gnu build-essential flex bison libssl-dev device-tree-compiler nodejs npm
cd uboot-mtk-20250711/failsafe/embedded && npm install && cd ../../..
BOARD=huasifei_wh3000-emmc VERSION=SP1 ./build.sh
# 产物在 output/
```

## 三、⚠️ 刷写前强制验证（上次变砖的教训，必须执行）

**新 BL2 没通过串口 RAM 引导测试前，绝对不要写 boot0/fip！**

1. 电脑接 USB-TTL（实际是 **COM5**，115200；COM 号以设备管理器/扫描为准），路由器断电。
2. 从新 `bl2-*.img` 中提取代码体（EMMC_BOOT 头 2304 字节 + 2KB 引导区，BL2 代码体起始于文件偏移 **0xb00**）：
   ```python
   d=open('bl2-xxx.img','rb').read(); open('bl2-body.bin','wb').write(d[0xb00:])
   ```
   （如果偏移不同，用 Python 搜 `f4 03 00 aa f5 03 01 aa` 向量序列的位置）
3. RAM 测试（路由器此时是砖也没关系，BootROM 循环重启会自动握手）：
   ```bat
   mtk_uartboot.exe -s COM3 -p bl2-body.bin -a -f 新fip.bin --brom-load-baudrate 115200 --bl2-load-baudrate 115200
   ```
4. **通过标准**（串口必须依次出现）：
   ```
   NOTICE:  EMI: Using DDR4 settings
   NOTICE:  EMI: Detected DRAM size: 1024MB
   NOTICE:  EMI: complex R/W mem test passed
   ```
   若出现 `DDR3 settings` 或 `System halt!` → 配置仍有错，禁止刷写。
5. RAM 测试通过后，UART 会继续把新 FIP 灌进内存并启动 U-Boot → 引导 kernel 分区的系统。此时系统活了，SSH 进去把新 BL2/FIP 正式写回闪存：
   ```sh
   # 先上传 bl2 img 和 fip bin 到 /tmp
   echo 0 > /sys/block/mmcblk0boot0/force_ro
   dd if=/tmp/bl2-xxx.img of=/dev/mmcblk0boot0 bs=1M conv=notrunc,fsync
   echo 1 > /sys/block/mmcblk0boot0/force_ro
   dd if=/tmp/fip-xxx.bin of=/dev/mmcblk0p3 bs=512 conv=notrunc,fsync
   sync
   ```
   （bl2 img ≤512KB；本机 boot0 4MB，写不满没关系。写完回读逐字节校验——用 Python 对比，**不要信 busybox md5sum 读块设备的结果**。）

## 四、兜底

- 原厂备份：`D:\huasifei-wh3000\backup\old-router\`（boot0/fip/boot1 + 整片，全部校验通过）
- UART 救砖包：`D:\WorkBuddy\2026-12-05-11-28-14\debrick\`（mtk_uartboot.exe、bl2-ram-ddr4.bin、原厂 FIP）
- 任意一次变砖：UART 加载 `bl2-ram-ddr4.bin + factory-fip.bin`（约 7 分钟）→ SSH 写回原厂分区，8 分钟内可救。

## 五、U-Boot Web failsafe 网页打不开 —— 以太网修复（2026-12-06）

### 现象
新 BL2/FIP 刷入后，按 reset + 上电，串口能看到按键检测成功（`glbtn: checking reset` → `Web failsafe UI started / URL: http://192.168.1.1/`），
但浏览器打开 `http://192.168.1.1/` 打不开。U-Boot 阶段串口报：

```
Net:   Error: unable to detect switch
No ethernet found.
mdio_register: non unique device name 'ethernet@15100000'   (反复)
```

注意：机器 autoboot 后 Linux 侧以太网完全正常（`RTL8221B-VB-CG 2.5Gbps PHY` → `Link is Up`），
且系统级 failsafe（reset 触发 preinit）也能进——所以问题**只在 U-Boot 的 eth 驱动**。

### 根因（读源码定位，drivers/net/mtk_eth/mtk_eth.c）
- `mtk_eth.c:1263`：`if (!priv->swname) return mtk_phy_probe(dev);` 否则 `return mtk_switch_init(priv);`
- `mtk_eth.c:1442`：`priv->swname = dev_read_string(dev, "mediatek,switch");`
- `mtk_eth.c:386-400`：走 switch 路径时若无任何 switch 的 detect 成功 → 打 `unable to detect switch` → 返回 `-ENODEV` → 整个 eth probe 失败 → `No ethernet found`。

原 DTS 写了 `mediatek,switch = "auto"`，强制探测 MT7531/AN8855。
但 WH3000 **eMMC 版 MDIO 总线上只有两个 PHY**：`mdio-bus:00`=内置 PHY(0x03a29461)、`mdio-bus:01`=RTL8221B(C45)，
**根本没有 MT7531/AN8855 switch**（可在系统里 `ls /sys/bus/mdio_bus/devices/` 确认）。所以探测必失败。

⚠️ 不要照抄 WH3000R **NAND** 版的 `switch = "mt7531"`——那是 NAND 板，硬件有 switch；eMMC 版没有。

### 修复（commit a57cc204）
DTS `uboot-mtk-20250711/arch/arm/dts/mt7981-huasifei-wh3000-emmc.dts` 的 `&eth`：
- 删除 `mediatek,switch = "auto"` 和 `fixed-link`
- 改为 `phy-handle = <&phy1>` + mdio 子节点（C45 PHY, reg=1, reset pio39 ACTIVE_LOW）

```dts
&eth {
    status = "okay";
    mediatek,gmac-id = <0>;
    phy-mode = "2500base-x";
    phy-handle = <&phy1>;
    mdio {
        phy1: ethernet-phy@1 {
            compatible = "ethernet-phy-ieee802.3-c45";
            reg = <1>;
            reset-assert-us = <100000>;
            reset-deassert-us = <100000>;
            reset-gpios = <&pio 39 GPIO_ACTIVE_LOW>;
        };
    };
};
```

defconfig `mt7981_huasifei_wh3000-emmc_defconfig`：
- 增加 `CONFIG_PHY_REALTEK=y`（启用 RTL8221B 驱动 uid `0x1cc849`，`drivers/net/phy/realtek.c`；
  其 `startup()` 强制 SPEED_2500 全双工，`config()` 用 MMD 写寄存器，与 2500base-x 匹配）

硬件依据来自 Linux 侧 `lede-sparse/target/linux/mediatek/dts/mt7981b-huasifei-wh3000-emmc.dts`：
gmac0 `2500base-x` + `phy-handle=<&phy1>`，phy1=`ethernet-phy@1`(C45, reg=1, reset pio39 ACTIVE_LOW)。

### 复用要点
- 判断一块 MT7981 板该走 switch 还是 phy-handle：进系统 `ls /sys/bus/mdio_bus/devices/` + 看 Linux DTS 有没有 `&switch` 节点。
  有 MT7531/AN8855 → 用 `mediatek,switch = "mt7531"/"an8855"` + fixed-link；只有 PHY → 用 phy-handle + `CONFIG_PHY_<厂商>`。
- U-Boot 里 RTL8221B 必须开 `CONFIG_PHY_REALTEK=y`，否则 phy-handle 探测不到。

### ✅ 验证结果（2026-12-06 通过）
修复版 FIP `fip-..._md5-607aead9af05e710cafcea3748a1389d_20261206-134236.bin`（803036 字节）刷入 p3 后，
断电 + 按住 reset + 上电 10 秒，串口确认：

```
Net:
Warning: ethernet@15100000 (eth0) using random MAC address - xx:xx:...
eth0: ethernet@15100000                    ← 网卡 OK（修复前是 No ethernet found）
glbtn: checking reset → reset pressed 0~3 second(s)
Telnet server started on port 23
Web failsafe UI started / URL: http://192.168.1.1/
dnsd: started, resolving 'failsafe.lan' -> 192.168.1.1
BL31: v2.13.0(release):a57cc204            ← 确认跑的是修复版
```

浏览器访问 `http://192.168.1.1/` 成功进入 Web failsafe。问题解决。
（注：正常系统网关已改 192.168.20.1；192.168.1.1 专用于恢复模式。）
