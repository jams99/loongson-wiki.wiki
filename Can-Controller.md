# 龙芯CAN控制器使用说明
## 设备树
确认设备树添加了can节点配置，寄存器地址需要根据CPU型号确定。
```
can0: can@1fe00c00{
    compatible = "nxp,sja1000";
    reg = <0x1fe00c00 0xff>;
    nxp,external-clock-frequency = <125000000>;
    interrupt-parent = <&icu>;
    interrupts = <24>;
};
can1: can@1fe00d00{
    compatible = "nxp,sja1000";
    reg = <0x1fe00d00 0xff>;
    nxp,external-clock-frequency = <125000000>;
    interrupt-parent = <&icu>;
    interrupts = <25>;
};
```

## 内核配置
打开以下内核配置
CONFIG_CAN=y
CONFIG_CAN_RAW=y
CONFIG_CAN_BCM=y
CONFIG_CAN_GW=y

CONFIG_CAN_DEV=y
CONFIG_CAN_CALC_BITTIMING=y

CONFIG_CAN_SJA1000=y
CONFIG_CAN_SJA1000_PLATFORM=y
CONFIG_CAN_SJA1000_OF_PLATFORM=y

## 测试工具
linux canutils