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

## 二、构建方法

### 方法 A：GitHub Actions（推荐，你原来就是这么构建 nand 版的）

提交推送后，在仓库 Actions 页手动触发：

1. **FIP Build** workflow：
   - `MODEL` = `huasifei_wh3000-emmc`
   - `FIP_VERSION` = **SP1**（推荐；SP1 = TF-A 20240117，与救砖时成功初始化内存的 RAM BL2 同代码代次）
   - `VARIANT` = default，`FSTHEME` = bootstrap，其余默认
2. **BL2 Build** workflow：
   - `ATF_VERSION` = **SP1**（同样先出 SP1；SP2 可后补）
   - `ATF_OC` = false（超频档，先不要）
3. 下载 Release/Artifacts：
   - `bl2-mt7981_huasifei_wh3000-emmc_SP1_*.img`（写入 boot0，含 EMMC_BOOT 头）
   - `fip-mt7981_huasifei_wh3000-emmc_SP1-*.bin`（写入 fip 分区）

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

1. 电脑接 USB-TTL（COM3, 115200），路由器断电。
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
