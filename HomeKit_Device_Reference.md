# HomeKit 设备参考文档

## 概述

本文档整理了 ESP-HomeKit 库中支持的所有 HomeKit 服务、特征和参数。每个设备类型都包含必需和可选的特征参数。

## 服务分类

### 1. 基础服务

#### 1.1 配件信息服务 (Accessory Information)
- **服务 UUID**: `3E`
- **描述**: 定义配件的基本信息，包括识别配件的操作
- **必需特征**:
  - IDENTIFY - 识别配件
  - MANUFACTURER - 制造商
  - MODEL - 型号
  - NAME - 名称
  - SERIAL_NUMBER - 序列号
  - FIRMWARE_REVISION - 固件版本
- **可选特征**:
  - HARDWARE_REVISION - 硬件版本
  - ACCESSORY_FLAGS - 配件标志

### 2. 照明设备

#### 2.1 灯泡 (Lightbulb)
- **服务 UUID**: `43`
- **描述**: 控制灯泡设备
- **必需特征**:
  - ON - 开关状态 (布尔值)
- **可选特征**:
  - NAME - 名称
  - BRIGHTNESS - 亮度 (0-100%)
  - HUE - 色调 (0-360度)
  - SATURATION - 饱和度 (0-100%)
  - COLOR_TEMPERATURE - 色温 (50-400 Mired)

### 3. 风扇设备

#### 3.1 风扇 (Fan)
- **服务 UUID**: `40`
- **描述**: 基础风扇控制
- **必需特征**:
  - ON - 开关状态
- **可选特征**:
  - NAME - 名称
  - ROTATION_DIRECTION - 旋转方向 (0=顺时针, 1=逆时针)
  - ROTATION_SPEED - 旋转速度 (0-100%)

#### 3.2 风扇 v2 (Fan2)
- **服务 UUID**: `B7`
- **描述**: 增强版风扇控制
- **必需特征**:
  - ACTIVE - 激活状态 (0=非激活, 1=激活)
- **可选特征**:
  - NAME - 名称
  - CURRENT_FAN_STATE - 当前风扇状态 (0=非激活, 1=空闲, 2=吹风)
  - TARGET_FAN_STATE - 目标风扇状态 (0=手动, 1=自动)
  - LOCK_PHYSICAL_CONTROLS - 锁定物理控制
  - ROTATION_DIRECTION - 旋转方向
  - ROTATION_SPEED - 旋转速度
  - SWING_MODE - 摆动模式 (0=禁用, 1=启用)

### 4. 开关和插座

#### 4.1 开关 (Switch)
- **服务 UUID**: `49`
- **必需特征**:
  - ON - 开关状态
- **可选特征**:
  - NAME - 名称

#### 4.2 插座 (Outlet)
- **服务 UUID**: `47`
- **必需特征**:
  - ON - 开关状态
  - OUTLET_IN_USE - 插座使用状态
- **可选特征**:
  - NAME - 名称

#### 4.3 可编程开关 (Stateless Programmable Switch)
- **服务 UUID**: `89`
- **描述**: 无状态按钮
- **必需特征**:
  - PROGRAMMABLE_SWITCH_EVENT - 可编程开关事件 (0=单击, 1=双击, 2=长按)
- **可选特征**:
  - NAME - 名称
  - SERVICE_LABEL_INDEX - 服务标签索引

### 5. 温控设备

#### 5.1 恒温器 (Thermostat)
- **服务 UUID**: `4A`
- **必需特征**:
  - CURRENT_HEATING_COOLING_STATE - 当前加热冷却状态 (0=关闭, 1=加热, 2=冷却)
  - TARGET_HEATING_COOLING_STATE - 目标加热冷却状态 (0=关闭, 1=加热, 2=冷却, 3=自动)
  - CURRENT_TEMPERATURE - 当前温度 (摄氏度)
  - TARGET_TEMPERATURE - 目标温度 (10-38°C)
  - TEMPERATURE_DISPLAY_UNITS - 温度显示单位 (0=摄氏度, 1=华氏度)
- **可选特征**:
  - NAME - 名称
  - CURRENT_RELATIVE_HUMIDITY - 当前相对湿度
  - TARGET_RELATIVE_HUMIDITY - 目标相对湿度
  - COOLING_THRESHOLD_TEMPERATURE - 冷却阈值温度 (10-35°C)
  - HEATING_THRESHOLD_TEMPERATURE - 加热阈值温度 (0-25°C)

#### 5.2 加热器/冷却器 (Heater Cooler)
- **服务 UUID**: `BC`
- **配件类别**: 20 (加热器), 21 (空调)
- **必需特征**:
  - ACTIVE - 激活状态
  - CURRENT_TEMPERATURE - 当前温度
  - CURRENT_HEATER_COOLER_STATE - 当前加热冷却状态 (0=非激活, 1=空闲, 2=加热, 3=冷却)
  - TARGET_HEATER_COOLER_STATE - 目标加热冷却状态 (0=自动, 1=加热, 2=冷却)
- **可选特征**:
  - NAME - 名称
  - ROTATION_SPEED - 旋转速度
  - TEMPERATURE_DISPLAY_UNITS - 温度显示单位
  - SWING_MODE - 摆动模式
  - COOLING_THRESHOLD_TEMPERATURE - 冷却阈值温度
  - HEATING_THRESHOLD_TEMPERATURE - 加热阈值温度
  - LOCK_PHYSICAL_CONTROLS - 锁定物理控制

#### 5.3 加湿器/除湿器 (Humidifier Dehumidifier)
- **服务 UUID**: `BD`
- **配件类别**: 22 (加湿器), 23 (除湿器)
- **必需特征**:
  - ACTIVE - 激活状态
  - CURRENT_RELATIVE_HUMIDITY - 当前相对湿度
  - CURRENT_HUMIDIFIER_DEHUMIDIFIER_STATE - 当前状态 (0=非激活, 1=空闲, 2=加湿, 3=除湿)
  - TARGET_HUMIDIFIER_DEHUMIDIFIER_STATE - 目标状态 (0=自动, 1=加湿, 2=除湿)
- **可选特征**:
  - NAME - 名称
  - RELATIVE_HUMIDITY_DEHUMIDIFIER_THRESHOLD - 除湿湿度阈值
  - RELATIVE_HUMIDITY_HUMIDIFIER_THRESHOLD - 加湿湿度阈值
  - ROTATION_SPEED - 旋转速度
  - SWING_MODE - 摆动模式
  - WATER_LEVEL - 水位 (0-100%)
  - LOCK_PHYSICAL_CONTROLS - 锁定物理控制

### 6. 空气质量设备

#### 6.1 空气质量传感器 (Air Quality Sensor)
- **服务 UUID**: `8D`
- **必需特征**:
  - AIR_QUALITY - 空气质量 (0=未知, 1=优秀, 2=良好, 3=一般, 4=较差, 5=差)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_TAMPERED - 篡改状态
  - STATUS_LOW_BATTERY - 低电量状态
  - OZONE_DENSITY - 臭氧密度 (0-1000)
  - NITROGEN_DIOXIDE_DENSITY - 二氧化氮密度 (0-1000)
  - SULPHUR_DIOXIDE_DENSITY - 二氧化硫密度 (0-1000)
  - PM25_DENSITY - PM2.5密度 (0-1000)
  - PM10_DENSITY - PM10密度 (0-1000)
  - VOC_DENSITY - VOC密度 (0-1000)
  - CARBON_MONOXIDE_LEVEL - 一氧化碳浓度
  - CARBON_DIOXIDE_LEVEL - 二氧化碳浓度

#### 6.2 空气净化器 (Air Purifier)
- **服务 UUID**: `BB`
- **必需特征**:
  - ACTIVE - 激活状态
  - CURRENT_AIR_PURIFIER_STATE - 当前空气净化器状态 (0=非激活, 1=空闲, 2=净化空气)
  - TARGET_AIR_PURIFIER_STATE - 目标空气净化器状态 (0=手动, 1=自动)
- **可选特征**:
  - NAME - 名称
  - SWING_MODE - 摆动模式
  - LOCK_PHYSICAL_CONTROLS - 锁定物理控制
  - ROTATION_SPEED - 旋转速度

### 7. 传感器设备

#### 7.1 温度传感器 (Temperature Sensor)
- **服务 UUID**: `8A`
- **必需特征**:
  - CURRENT_TEMPERATURE - 当前温度 (0-100°C)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_TAMPERED - 篡改状态
  - STATUS_LOW_BATTERY - 低电量状态

#### 7.2 湿度传感器 (Humidity Sensor)
- **服务 UUID**: `82`
- **必需特征**:
  - CURRENT_RELATIVE_HUMIDITY - 当前相对湿度 (0-100%)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_TAMPERED - 篡改状态
  - STATUS_LOW_BATTERY - 低电量状态

#### 7.3 光线传感器 (Light Sensor)
- **服务 UUID**: `84`
- **必需特征**:
  - CURRENT_AMBIENT_LIGHT_LEVEL - 当前环境光照度 (0.0001-100000 lux)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态

#### 7.4 运动传感器 (Motion Sensor)
- **服务 UUID**: `85`
- **必需特征**:
  - MOTION_DETECTED - 检测到运动 (布尔值)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态

#### 7.5 占用传感器 (Occupancy Sensor)
- **服务 UUID**: `86`
- **必需特征**:
  - OCCUPANCY_DETECTED - 检测到占用 (0=未检测到, 1=检测到)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态

#### 7.6 接触传感器 (Contact Sensor)
- **服务 UUID**: `80`
- **必需特征**:
  - CONTACT_SENSOR_STATE - 接触传感器状态 (0=接触, 1=分离)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_TAMPERED - 篡改状态
  - STATUS_LOW_BATTERY - 低电量状态

#### 7.7 泄漏传感器 (Leak Sensor)
- **服务 UUID**: `83`
- **必需特征**:
  - LEAK_DETECTED - 检测到泄漏 (0=未检测到, 1=检测到)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态

#### 7.8 烟雾传感器 (Smoke Sensor)
- **服务 UUID**: `87`
- **必需特征**:
  - SMOKE_DETECTED - 检测到烟雾 (0=未检测到, 1=检测到)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态

#### 7.9 一氧化碳传感器 (Carbon Monoxide Sensor)
- **服务 UUID**: `7F`
- **必需特征**:
  - CARBON_MONOXIDE_DETECTED - 检测到一氧化碳 (0=正常, 1=异常)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态
  - CARBON_MONOXIDE_LEVEL - 一氧化碳浓度 (0-100)
  - CARBON_MONOXIDE_PEAK_LEVEL - 一氧化碳峰值浓度 (0-100)

#### 7.10 二氧化碳传感器 (Carbon Dioxide Sensor)
- **服务 UUID**: `97`
- **必需特征**:
  - CARBON_DIOXIDE_DETECTED - 检测到二氧化碳 (0=正常, 1=异常)
- **可选特征**:
  - NAME - 名称
  - STATUS_ACTIVE - 激活状态
  - STATUS_FAULT - 故障状态
  - STATUS_LOW_BATTERY - 低电量状态
  - STATUS_TAMPERED - 篡改状态
  - CARBON_DIOXIDE_LEVEL - 二氧化碳浓度 (0-100000)
  - CARBON_DIOXIDE_PEAK_LEVEL - 二氧化碳峰值浓度 (0-100000)

### 8. 安全设备

#### 8.1 安全系统 (Security System)
- **服务 UUID**: `7E`
- **必需特征**:
  - SECURITY_SYSTEM_CURRENT_STATE - 当前状态 (0=撤防, 1=在家布防, 2=离家布防, 3=夜间布防, 4=触发)
  - SECURITY_SYSTEM_TARGET_STATE - 目标状态 (0=撤防, 1=在家布防, 2=离家布防, 3=夜间布防)
- **可选特征**:
  - NAME - 名称
  - STATUS_FAULT - 故障状态
  - STATUS_TAMPERED - 篡改状态
  - SECURITY_SYSTEM_ALARM_TYPE - 报警类型

### 9. 门窗设备

#### 9.1 车库门开启器 (Garage Door Opener)
- **服务 UUID**: `41`
- **必需特征**:
  - CURRENT_DOOR_STATE - 当前门状态 (0=开启, 1=关闭, 2=正在开启, 3=正在关闭, 4=停止)
  - TARGET_DOOR_STATE - 目标门状态 (0=开启, 1=关闭)
  - OBSTRUCTION_DETECTED - 检测到障碍物
- **可选特征**:
  - NAME - 名称
  - LOCK_CURRENT_STATE - 当前锁状态
  - LOCK_TARGET_STATE - 目标锁状态

#### 9.2 门 (Door)
- **服务 UUID**: `81`
- **必需特征**:
  - CURRENT_POSITION - 当前位置 (0-100%)
  - TARGET_POSITION - 目标位置 (0-100%)
  - POSITION_STATE - 位置状态 (0=关闭中, 1=开启中, 2=停止)
- **可选特征**:
  - NAME - 名称
  - HOLD_POSITION - 保持位置
  - OBSTRUCTION_DETECTED - 检测到障碍物

#### 9.3 窗户 (Window)
- **服务 UUID**: `8B`
- **必需特征**:
  - CURRENT_POSITION - 当前位置 (0-100%)
  - TARGET_POSITION - 目标位置 (0-100%)
  - POSITION_STATE - 位置状态 (0=关闭中, 1=开启中, 2=停止)
- **可选特征**:
  - NAME - 名称
  - HOLD_POSITION - 保持位置
  - OBSTRUCTION_DETECTED - 检测到障碍物

#### 9.4 窗帘 (Window Covering)
- **服务 UUID**: `8C`
- **必需特征**:
  - CURRENT_POSITION - 当前位置 (0-100%)
  - TARGET_POSITION - 目标位置 (0-100%)
  - POSITION_STATE - 位置状态 (0=关闭中, 1=开启中, 2=停止)
- **可选特征**:
  - NAME - 名称
  - HOLD_POSITION - 保持位置
  - TARGET_HORIZONTAL_TILT_ANGLE - 目标水平倾斜角度 (-90 到 90度)
  - TARGET_VERTICAL_TILT_ANGLE - 目标垂直倾斜角度 (-90 到 90度)
  - CURRENT_HORIZONTAL_TILT_ANGLE - 当前水平倾斜角度 (-90 到 90度)
  - CURRENT_VERTICAL_TILT_ANGLE - 当前垂直倾斜角度 (-90 到 90度)
  - OBSTRUCTION_DETECTED - 检测到障碍物

#### 9.5 百叶窗 (Slat)
- **服务 UUID**: `B9`
- **必需特征**:
  - SLAT_TYPE - 百叶窗类型 (0=水平, 1=垂直)
  - CURRENT_SLAT_STATE - 当前百叶窗状态 (0=固定, 1=摆动, 2=不可用)
- **可选特征**:
  - NAME - 名称
  - CURRENT_TILT_ANGLE - 当前倾斜角度 (-90 到 90度)
  - TARGET_TILT_ANGLE - 目标倾斜角度 (-90 到 90度)
  - SWING_MODE - 摆动模式

### 10. 锁具设备

#### 10.1 锁机制 (Lock Mechanism)
- **服务 UUID**: `45`
- **必需特征**:
  - LOCK_CURRENT_STATE - 当前锁状态 (0=未加锁, 1=已加锁, 2=未知, 3=卡住)
  - LOCK_TARGET_STATE - 目标锁状态 (0=未加锁, 1=已加锁)
- **可选特征**:
  - NAME - 名称

#### 10.2 锁管理 (Lock Management)
- **服务 UUID**: `44`
- **必需特征**:
  - LOCK_CONTROL_POINT - 锁控制点 (TLV)
  - VERSION - 版本
- **可选特征**:
  - NAME - 名称
  - LOGS - 日志 (TLV)
  - AUDIO_FEEDBACK - 音频反馈
  - LOCK_MANAGEMENT_AUTO_SECURITY_TIMEOUT - 自动安全超时
  - ADMINISTRATOR_ONLY_ACCESS - 仅管理员访问
  - LOCK_LAST_KNOWN_ACTION - 最后已知操作
  - CURRENT_DOOR_STATE - 当前门状态
  - MOTION_DETECTED - 检测到运动

### 11. 电池服务

#### 11.1 电池服务 (Battery Service)
- **服务 UUID**: `96`
- **必需特征**:
  - BATTERY_LEVEL - 电池电量 (0-100%)
  - CHARGING_STATE - 充电状态 (0=未充电, 1=正在充电, 2=不可充电)
  - STATUS_LOW_BATTERY - 低电量状态
- **可选特征**:
  - NAME - 名称

### 12. 多媒体设备

#### 12.1 电视 (Television)
- **服务 UUID**: `D8`
- **必需特征**:
  - ACTIVE - 激活状态
  - ACTIVE_IDENTIFIER - 激活标识符
  - CONFIGURED_NAME - 配置名称
  - SLEEP_DISCOVERY_MODE - 睡眠发现模式 (0=不可发现, 1=始终可发现)
- **可选特征**:
  - BRIGHTNESS - 亮度
  - CLOSED_CAPTIONS - 字幕 (0=禁用, 1=启用)
  - DISPLAY_ORDER - 显示顺序
  - CURRENT_MEDIA_STATE - 当前媒体状态
  - TARGET_MEDIA_STATE - 目标媒体状态 (0=播放, 1=暂停, 2=停止)
  - PICTURE_MODE - 图像模式
  - POWER_MODE_SELECTION - 电源模式选择
  - REMOTE_KEY - 遥控键

#### 12.2 输入源 (Input Source)
- **服务 UUID**: `D9`
- **必需特征**:
  - NAME - 名称
  - CONFIGURED_NAME - 配置名称
  - INPUT_SOURCE_TYPE - 输入源类型
  - IS_CONFIGURED - 是否已配置
  - CURRENT_VISIBILITY_STATE - 当前可见状态
- **可选特征**:
  - IDENTIFIER - 标识符
  - INPUT_DEVICE_TYPE - 输入设备类型
  - TARGET_VISIBILITY_STATE - 目标可见状态

#### 12.3 电视扬声器 (Television Speaker)
- **服务 UUID**: `113`
- **必需特征**:
  - MUTE - 静音
- **可选特征**:
  - ACTIVE - 激活状态
  - VOLUME - 音量 (0-100%)
  - VOLUME_CONTROL_TYPE - 音量控制类型
  - VOLUME_SELECTOR - 音量选择器
  - NAME - 名称

#### 12.4 摄像头 RTP 流管理 (Camera RTP Stream Management)
- **服务 UUID**: `110`
- **必需特征**:
  - SUPPORTED_VIDEO_STREAM_CONFIGURATION - 支持的视频流配置
  - SUPPORTED_AUDIO_STREAM_CONFIGURATION - 支持的音频流配置
  - SUPPORTED_RTP_CONFIGURATION - 支持的 RTP 配置
  - SELECTED_RTP_STREAM_CONFIGURATION - 选定的 RTP 流配置
  - STREAMING_STATUS - 流状态
  - SETUP_ENDPOINTS - 设置端点
- **可选特征**:
  - NAME - 名称
  - VOLUME - 音量

#### 12.5 麦克风 (Microphone)
- **服务 UUID**: `112`
- **必需特征**:
  - MUTE - 静音
- **可选特征**:
  - NAME - 名称
  - VOLUME - 音量

#### 12.6 扬声器 (Speaker)
- **服务 UUID**: `113`
- **必需特征**:
  - MUTE - 静音
- **可选特征**:
  - NAME - 名称
  - VOLUME - 音量

#### 12.7 门铃 (Doorbell)
- **服务 UUID**: `121`
- **必需特征**:
  - PROGRAMMABLE_SWITCH_EVENT - 可编程开关事件
- **可选特征**:
  - NAME - 名称
  - BRIGHTNESS - 亮度
  - VOLUME - 音量

### 13. 水系统设备

#### 13.1 水龙头 (Faucet)
- **服务 UUID**: `D7`
- **必需特征**:
  - ACTIVE - 激活状态
- **可选特征**:
  - NAME - 名称
  - STATUS_FAULT - 故障状态

#### 13.2 灌溉系统 (Irrigation System)
- **服务 UUID**: `CF`
- **必需特征**:
  - ACTIVE - 激活状态
  - PROGRAM_MODE - 程序模式 (0=无程序, 1=程序计划, 2=手动模式)
  - IN_USE - 使用中
- **可选特征**:
  - NAME - 名称
  - REMAINING_DURATION - 剩余持续时间 (0-3600秒)
  - STATUS_FAULT - 故障状态

#### 13.3 阀门 (Valve)
- **服务 UUID**: `D0`
- **必需特征**:
  - ACTIVE - 激活状态
  - IN_USE - 使用中
  - VALVE_TYPE - 阀门类型 (0=通用阀门, 1=灌溉, 2=淋浴头, 3=水龙头)
- **可选特征**:
  - NAME - 名称
  - SET_DURATION - 设置持续时间 (0-3600秒)
  - REMAINING_DURATION - 剩余持续时间 (0-3600秒)
  - IS_CONFIGURED - 是否已配置
  - SERVICE_LABEL_INDEX - 服务标签索引
  - STATUS_FAULT - 故障状态

### 14. 过滤和维护

#### 14.1 过滤器维护 (Filter Maintenance)
- **服务 UUID**: `BA`
- **必需特征**:
  - FILTER_CHANGE_INDICATION - 过滤器更换指示 (0=正常, 1=需要更换)
- **可选特征**:
  - NAME - 名称
  - FILTER_LIFE_LEVEL - 过滤器寿命等级 (0-100%)
  - RESET_FILTER_INDICATION - 重置过滤器指示

### 15. 服务标签

#### 15.1 服务标签 (Service Label)
- **服务 UUID**: `CC`
- **必需特征**:
  - ACTIVE - 激活状态
  - SERVICE_LABEL_NAMESPACE - 服务标签命名空间 (0=点, 1=数字)
- **可选特征**:
  - NAME - 名称

## 特征参数详细说明

### 数据类型
- **布尔值 (bool)**: true/false
- **整数 (int)**: 整数值
- **浮点数 (float)**: 小数值
- **字符串 (string)**: 文本值
- **TLV**: 类型-长度-值编码数据
- **uint8**: 8位无符号整数 (0-255)
- **uint16**: 16位无符号整数 (0-65535)
- **uint32**: 32位无符号整数

### 权限类型
- **paired_read**: 配对读取
- **paired_write**: 配对写入
- **notify**: 通知
- **write**: 写入

### 单位类型
- **percentage**: 百分比 (%)
- **celsius**: 摄氏度 (°C)
- **arcdegrees**: 角度 (°)
- **lux**: 勒克斯 (照度单位)
- **seconds**: 秒 (s)

## 使用示例

### 基本灯泡配置
```c
homekit_characteristic_t lightbulb_on = HOMEKIT_CHARACTERISTIC_(ON, false);
homekit_characteristic_t lightbulb_brightness = HOMEKIT_CHARACTERISTIC_(BRIGHTNESS, 50);
```

### 温度传感器配置
```c
homekit_characteristic_t temperature = HOMEKIT_CHARACTERISTIC_(CURRENT_TEMPERATURE, 20.0);
```

### 开关配置
```c
homekit_characteristic_t switch_on = HOMEKIT_CHARACTERISTIC_(ON, false);
```

## 注意事项

1. 每个配件都必须包含配件信息服务
2. 必需特征必须包含在服务中
3. 特征值需要符合指定的范围和类型
4. 某些特征具有预定义的有效值集合
5. TLV 特征需要特殊处理
6. 摄像头和多媒体服务可能需要额外的流处理能力

本文档基于 ESP-HomeKit 库的特征定义，可用于开发 HomeKit 兼容设备。
