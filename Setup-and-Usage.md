## 安装与使用

1. 在 Home Assistant 按需配置 OpenWeatherMap、Proxmox VE、AdGuard Home、Clash、iKuai 和农历传感器；ESXi Stats 是可选项。先在开发者工具确认实体已有值，再对照固件的实体映射。
2. 从 `secrets.example.yaml` 创建本地 `secrets.yaml`，填入本机部署值。检查屏幕、触摸、背光引脚，再编译 `smart-pda-fixed.yaml`。
3. 首次烧录选择正确串口；已连接网络且配置支持 OTA 时，可指定你自己的设备地址。实际地址以路由器为准，README 中为示例。
4. 上电后逐页检查天气、应用菜单和各监控项；不需要的集成无需安装，相关显示可能为空。

[Wiki 首页](https://github.com/Jane84894/esp-smart-screen/wiki) · [项目 README](https://github.com/Jane84894/esp-smart-screen#readme)
