配置文件

.config

编译

make -j$(nproc) CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 Image dtbs modules

设备树

sun55i-t527-avaota-a1.dts

BSP参考

/root/linux-5.15/bsp (/root/linux-5.15/arch/arm64/boot/dts/allwinner/sun55i-t527-avaota-a1.dts)

