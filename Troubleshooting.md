## 常见问题与排障

- **部分字段显示 `--`**：在 HA 开发者工具检查实体 ID 及当前值，再看 ESPHome API 是否连接。多个页面同时失去数据时先检查连接。
- **不亮或触摸异常**：分别检查显示驱动、初始化与背光 PWM；触摸需另检查 I²C、复位和中断引脚。不要因为屏幕有图像就排除触摸线路问题。
- **编译失败**：先读第一条报错，核对对应的 `!secret` 名称和配置。依赖缓存异常时可用 `esphome clean smart-pda-fixed.yaml` 后重新编译。

[Wiki 首页](https://github.com/Jane84894/esp-smart-screen/wiki) · [项目 README](https://github.com/Jane84894/esp-smart-screen#readme)
