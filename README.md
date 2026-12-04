# PaperFrame 下载

PaperFrame 是一款用拆机墨水屏制作的相框。微信小程序可裁图、预览和传照片，相框也可以显示日历。

[下载 v0.1.0 样机预览版](https://github.com/sfyjney21/paperframe-downloads/releases/tag/v0.1.0-preview.1) · [查看完整源码](https://github.com/sfyjney21/paperframe)

## 硬件

样机使用 ESP32-C3 SuperMini（4 MB Flash）与华为 nova 14 Pro 彩显屏手机壳拆出的 768×552 四色圆角屏。屏背丝印为 `SE0398NZ07-FNG-A0`。

| 屏幕驱动板 | ESP32-C3 SuperMini |
| --- | --- |
| 3V3 / GND | 3.3V / GND |
| CLK | GPIO4 |
| DIN | GPIO6 |
| CS | GPIO7 |
| DC | GPIO1 |
| RST | GPIO3 |
| BU | GPIO10 |

## 烧录和配对

1. 确认开发板、面板与接线，备份原有 Flash。下载并解压 `paperframe-firmware-esp32c3.zip`。整片写入合并镜像可能清除板上设置。
2. 安装 esptool。在镜像所在目录运行下面的命令，将 `PORT` 换成开发板串口。

   ```sh
   python3 -m esptool --chip esp32c3 --port PORT write-flash 0x0 paperframe-esp32c3.bin
   ```

3. 用 115200 打开 USB 串口。输入 `pattern` 检查四色和角标，输入 `pair` 打开配对窗口。系统要求输入配对码时，以串口日志显示的六位码为准。
4. 解压 `paperframe-miniprogram.zip`，用微信开发者工具导入含 `project.config.json` 的目录。填写自己的小程序 AppID，编译并生成真机预览。手机扫码后，在小程序里搜索 `PaperFrame`。

两个压缩包可用 `SHA256SUMS` 校验。默认固件支持照片和日历。天气需要配置 HTTPS 数据源并重新构建固件，Microsoft To Do 同步需要独立服务。

本版已通过固件构建、镜像校验和小程序自动测试，真机联调仍待验证。遇到问题可提交 [Issue](https://github.com/sfyjney21/paperframe-downloads/issues)。请先从截图中遮盖 Wi-Fi 密码、配对码和个人待办内容。

欢迎下载、安装和使用。项目自身的再分发和商用授权待定，第三方组件许可随各下载包提供。
