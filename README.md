# esp-homekit
Apple HomeKit accessory server library for
[ESP-OPEN-RTOS](https://github.com/SuperHouse/esp-open-rtos).

See [esp-homekit-demo](https://github.com/maximkulkin/esp-homekit-demo) for examples.

## Building for ESP-IDF >= 4.0

In ESP-IDF >= 4.0 there is a SPI flash write protection that checks if area written
to is inside writable parition. Haven't figured out yet how esp-homekit can modify
parition table automatically, so for the time being you need to disable that check in
menuconfig: go to Component config -> SPI Flash driver -> Write to dangerous flash
regions and set it to "Allowed".

## QR code pairing

You can use a QR code to pair with accessories. To enable that feature, you need to
configure accessory to use static password and set some setup ID:

```c
homekit_server_config_t config = {
    .accessories = accessories,
    .password = "123-45-678",
    .setupId="1QJ8",
};
```

The last piece of information you need is accessory category code. You can find it in
mDNS announcement in accessory logs
```
mDNS announcement: Name=Sample LED-1692md=MyLEDpv=1.0id=16:92:CE:D4:EE:7Ac#=1s#=1ff=0sf=1ci=5 Port=5556 TTL=4500
```
(notice "**ci=5**" <- this is accessory category code)

Or just find value of category enum you set in main accessory:
```c
  HOMEKIT_ACCESSORY(.id=1, .category=homekit_accessory_category_lightbulb, .services=(homekit_service_t*[]){
```
(notice "**homekit_accessory_category_lightbulb**" <- this is accessory category code)

Then you need to generate QR code using supplied script:

### 安装依赖

首先安装所需的Python依赖：
```bash
cd tools
pip install -r requirements.txt
```

### 基本用法

```bash
python tools/gen_qrcode [--transparent] <category> <password> <setup_id> <output_image>
```

### 参数说明

- **category** (数字): HomeKit 设备分类
  - `1` = 其他
  - `2` = 桥接器  
  - `3` = 风扇
  - `4` = 车库门开启器
  - `5` = 照明
  - `6` = 锁
  - `7` = 插座
  - `8` = 开关
  - `9` = 恒温器
  - `10` = 传感器
  - `11` = 安全系统
  - `14` = 门
  - `15` = 窗户
  - `16` = 窗户覆盖物

- **password**: HomeKit 配对密码 (格式: XXX-XX-XXX)
- **setup_id**: 4位大写字母或数字的设置ID (格式: XXXX)
- **output_image**: 输出的二维码图片文件路径
- **--transparent** (可选): 生成透明背景的二维码

> **新功能**: 生成的二维码图片现在会在二维码下方显示两行额外信息：
> - 第一行：完整的 Setup URI
> - 第二行：配对密码和 Setup ID

### 使用示例

```bash
# 生成智能灯泡的二维码
python tools/gen_qrcode 5 123-45-678 1QJ8 lightbulb_qr.png

# 生成智能开关的二维码  
python tools/gen_qrcode 8 987-65-432 XY34 switch_qr.png

# 生成透明背景的传感器二维码
python tools/gen_qrcode --transparent 10 456-78-901 QR56 sensor_qr.png

# 生成插座的二维码
python tools/gen_qrcode 7 111-22-333 MN78 outlet_qr.png
```

### 格式要求

- **密码格式**: 必须是 `XXX-XX-XXX` 格式（8位数字，用短横线分隔）
- **Setup ID格式**: 必须是4位大写字母或数字

![QR code example](qrcode-example.png)
