# 基于 ESP32-S3 的温湿度监控系统

ESP32-S3 采集温湿度 → 公网 MQTT → 云端 Flask 服务端 → 网页展示，并支持网页反向下发目标温度。

## 1. 系统架构

```mermaid
graph LR
    A["DHT11 / OLED"] --> B["ESP32-S3<br/>MicroPython"]
    B -->|"MQTT 发布"| C[("broker.emqx.io")]
    C -->|"MQTT 订阅"| D["Flask 服务端<br/>Render 部署"]
    D -->|"HTTP"| E["浏览器 / 手机"]
    E -->|"设置温度"| D
    D -->|"MQTT 发布"| C
    C -->|"MQTT 订阅"| B
```

| 模块 | 文件 | 职责 |
|---|---|---|
| 设备端 | `ESP32S3-DHT11_v2/main.py`、`ssd1306.py` | 联网、采集、显示、MQTT 收发 |
| 服务端 | `IoT_Dashboard_v2/app.py` | 路由、表单处理、页面渲染 |
| 通信层 | `IoT_Dashboard_v2/mqtt_client.py` | MQTT 连接、订阅、发布、数据缓存 |

## 2. 功能需求

| 编号 | 功能 | 说明 |
|---|---|---|
| FR1 | 温湿度采集 | 每 10 秒读取 DHT11 |
| FR2 | 本地显示 | OLED 显示温度/湿度/目标温度 |
| FR3 | 数据上报 | MQTT 发布到上报主题 |
| FR4 | 远程监控与设温 | 网页查看数据、下发目标温度 |

非功能需求：采集周期 10 秒；服务端可公网部署；浏览器操作、无需客户端；主题含房间与学号，便于扩展多设备。

## 3. 硬件与接线

| ESP32-S3 | 外设 | 说明 |
|---|---|---|
| GPIO4 | OLED SCL | I2C 时钟 |
| GPIO5 | OLED SDA | I2C 数据 |
| GPIO6 | DHT11 DATA | 单总线数据 |
| 3V3 / GND | VCC / GND | 供电与共地 |



## 4. 软件流程

**设备端**：上电 → 连 WiFi（2.4G）→ 连 MQTT 并订阅下发主题 → 每 10 秒 `check_msg()` 收下发、读 DHT11、刷新 OLED、`publish` 上报。

**服务端**：`loop_start()` 在后台线程收 MQTT 消息并缓存到全局变量；`GET /` 读取缓存渲染页面；`POST /set-temperature` 调用 `publish_set_temperature()` 下发后重定向回首页。

## 5. 接口定义

### 5.1 MQTT 主题

| 主题 | 方向 | 载荷 |
|---|---|---|
| `sc104/9024/get_temperature` | 设备 → 服务端 | `{"temperature": 26, "humidity": 55}` |
| `sc104/9024/set_temperature` | 服务端 → 设备 | `{"target_temperature": 26.0}` |

命名规则：`<房间号>/<学号后四位>/<功能>`。

### 5.2 HTTP 接口

| 路由 | 方法 | 参数 | 返回 |
|---|---|---|---|
| `/` | GET | 无 | 渲染页面，传入 temperature、humidity、target_temperature |
| `/set-temperature` | POST | 表单 `target_temperature` | 发布 MQTT 后 302 重定向到 `/` |

### 5.3 内部函数

| 函数 | 签名 | 说明 |
|---|---|---|
| `get_latest_data()` | `() -> (temp, hum)` | 返回最新缓存，未收到时为 None |
| `publish_set_temperature(temp)` | `(float) -> None` | 组包发布到下发主题 |
| `on_message(client, userdata, msg)` | 回调 | 解析 JSON 并更新缓存 |
| `sub_callback(topic, msg)` | 回调 | 设备端解析下发报文 |

字段名两端必须一致：设备端用 `"target_temperature"` 判断，服务端发错键名会被静默忽略。

## 6. 目录结构

```
project/
├── ESP32S3-DHT11_v2/     # 设备端：main.py / boot.py / ssd1306.py
├── IoT_Dashboard_v2/     # 服务端：app.py / mqtt_client.py / templates/
├── 项目汇报PPT.pptx
└── README.md
```

## 7. 运行与部署

**设备端**：Thonny 选 MicroPython (ESP32)，安装 `umqtt.simple`，改好 WiFi 名称与密码后上传文件并复位运行。

**服务端（本地）**：`pip install -r requirements.txt` → `python app.py` → 访问 `http://127.0.0.1:5000`。

**服务端（Render）**：Root Directory 设为 `IoT_Dashboard_v2`；Build Command `pip install -r requirements.txt`；Start Command `python app.py`。

## 8. 局限与改进

- 网页需手动刷新 → 前端定时轮询
- 无历史数据 → SQLite 持久化 + 历史曲线
- 全局变量未加锁 → 引入 `threading.Lock`
- 仅单设备 → 主题中加入设备 ID
- 公共 Broker 无鉴权 → 自建 Broker + TLS
