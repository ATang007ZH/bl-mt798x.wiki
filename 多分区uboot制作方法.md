刷多分区uboot前需 完全备份原分区！！！
切换分区后，需要将此分区需要的分区，重新写回去。才能正常使用。



1. uboot-mtk-20230718-09eda825\configs 目录下，新建多分区配置文件（后缀  _multi_layout_defconfig）

建议直接复制固定分区用的文件，比如 
mt7981_360t7_defconfig，
复制后改名为
mt7981_360t7_multi_layout_defconfig

复制得来的_multi_layout_defconfig文件，需要改动3处：
a、22行【CONFIG_MTK_UPGRADE_BL2_VERIFY=y】前面，插入一行
CONFIG_MEDIATEK_MULTI_MTD_LAYOUT=y
b、删除52行，53行：
CONFIG_MTDIDS_DEFAULT="nmbm0=nmbm0"
CONFIG_MTDPARTS_DEFAULT="nmbm0:1024k(bl2),512k(u-boot-env),2048k(factory),2048k(fip),108M(ubi),1M(stock-config),512k(stock-factory),4M(stock-log)"


【注意】
新增机型时，要保证机型名称改正确（大概第11行），如下
CONFIG_DEFAULT_DEVICE_TREE="mt7981-360t7"



2. uboot-mtk-20230718-09eda825/arch/arm/dts/目录下

编辑文件 mt7981-360t7.dts，

在config设置项（如下）后面，增加多分区定义
	config {
		bootcmd = "mtkboardboot";
		blink_led = "red:run";
		system_led = "green:system";
	};



增加的多分区定义：


	mtd-layout {
		layout@0 {
			label = "default-36M";
			// mtd layout for 360T7 stock ubi or openwrt-stock/immortalwrt-stock firmware
			mtdids = "nmbm0=nmbm0";
			mtdparts = "nmbm0:1024k(bl2),512k(u-boot-env),2048k(Factory),2048k(fip),36M(ubi),36M(firmware-1),36M(plugin),1024k(zrsave),1024k(config),512k(factory),7M(log)";
		};

		layout@1 {
			label = "immortalwrt-108M";
			// mtd layout for immortalwrt/openwrt 108M / JIKEAP (360t7-108m) ubi firmware
			mtdids = "nmbm0=nmbm0";
			mtdparts = "nmbm0:1024k(bl2),512k(u-boot-env),2048k(factory),2048k(fip),108M(ubi),1M(stock-config),512k(stock-factory),4M(stock-log)";
		};

		layout@2 {
			label = "qwrt-110M";
			// mtd layout for lean qwrt
			mtdids = "nmbm0=nmbm0";
			mtdparts = "nmbm0:1024k(bl2),512k(u-boot-env),2048k(Factory),2048k(fip),1024k(rsv0),110M(ubi)";
		};
	};



【注意】
新增机型时，要保证机型名称改好，大概第10行，如下
model = "mt7981-360-t7";