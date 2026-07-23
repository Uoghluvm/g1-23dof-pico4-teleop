# G1 23DoF + 普通 PICO 4 遥操作：零基础复现教程

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Robot](https://img.shields.io/badge/Unitree-G1%2023DoF-222222)](https://www.unitree.com/cn/g1)
[![XR](https://img.shields.io/badge/XR-PICO%204-5C2D91)](https://www.picoxr.com/)

> 适用环境：Unitree G1 23DoF、G1 开发计算单元 PC2、普通 PICO 4（两个原装手柄）、Ubuntu 22.04 主机。
>
> 本文记录的是已经跑通的 `PICO 4 + vuer.ai + Ubuntu + ZMQ + G1 PC2 RealSense` 链路。第一次操作机器人前，请完整阅读“安全要求”和“首次启动”两节。

## 仓库定位

这是从 [Unitree 官方 xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) 派生的社区开源仓库，首页专门面向 **G1 23DoF + 普通 PICO 4**。仓库保留了上游完整代码、提交历史、子模块声明和 Apache-2.0 许可证；本分支主要重新组织中文部署与复现文档，不代表 Unitree 官方对普通 PICO 4 的兼容性承诺。

本仓库包含：

- `xr_teleoperate` 遥操作程序完整源代码；
- G1 23DoF + PICO 4 控制器输入的专用中文教程；
- Ubuntu、G1 PC2、Teleimager、RealSense、ZMQ 和 Vuer 的配置方法；
- 首次安全启动、每日启动、退出和故障排查流程。

本仓库不包含：

- G1 固件、离线升级包或厂商私有软件；
- 用户证书、SSH 密码、机器人数据集和运行日志；
- 普通 PICO 4 的官方兼容性保证；
- 无人值守操作或取消实体急停的方案。

阅读入口：

- 第一次安装：从“安全要求”和“准备清单”开始顺序阅读；
- 已经部署成功：直接跳到“部署完成后的每日启动流程”；
- 连接失败：先查看“故障排查”，按链路逐段定位；
- 上游完整说明：阅读 [官方中文 README](README_zh-CN.md) 和 [设备说明](Device_zh-CN.md)。

## 1. 先了解兼容性边界

Unitree 官方验证列表包含 PICO 4 Ultra/Ultra Enterprise，但没有把普通 PICO 4 列为正式验证设备。普通 PICO 4 可以依靠 PICO Browser 的 WebXR 和 6DoF 手柄输入工作，但它属于浏览器兼容方案：

- 使用两个 PICO 手柄控制 G1 双臂；
- 启动参数必须使用 `--input-mode controller`；
- 不依赖 PICO Streaming Assistant；
- 不使用 Ultra 独有的手势追踪或全身追踪；
- PICO 页面使用 `https://vuer.ai`，因此 PICO 必须可以访问互联网；
- 浏览器、Vuer 或系统升级后，兼容性可能变化。

如果你使用 PICO 4 Ultra、Quest 或 Apple Vision Pro，请优先阅读项目的 [中文 README](README_zh-CN.md) 和 [XR 设备说明](Device_zh-CN.md)。

## 2. 最终效果与数据链路

完成后可以做到：

- 在 PICO 4 中看到 G1 头部相机画面；
- 用左右手柄控制 G1 的左右手臂；
- 可选：加上 `--motion` 后，用摇杆控制 G1 行走和转向；
- 可选：G1 安装 Dex1-1 夹爪时，用手柄扳机控制夹爪。

实测网络结构如下：

```text
PICO 4
  Wi-Fi，例如 192.168.31.x
  打开 https://vuer.ai?ws=wss://Ubuntu的Wi-Fi地址:8012&grid=False
        │
        │ HTTPS / WSS，仅访问 Ubuntu
        ▼
Ubuntu 22.04 主机
  Wi-Fi：192.168.31.154（示例，用于连接 PICO）
  有线：192.168.123.222（用于连接 G1）
  运行 teleop_hand_and_arm.py
        │
        │ DDS 控制 + ZMQ 图像，走 G1 有线网络
        ▼
G1
  PC1：192.168.123.161
  PC2：192.168.123.164
  PC2 运行 teleimager-server --rs
```

PICO 不需要直接访问 PC2。PC2 通过 ZMQ 把相机图像发给 Ubuntu，Ubuntu 再通过 Vuer 会话把图像送到 PICO。这能避开 PICO Wi-Fi 与 G1 内网不能互通的问题。

## 3. 安全要求

G1 是高功率实体机器人。错误的网络、姿态或按键操作可能让手臂突然运动。

首次复现必须满足以下条件：

1. 使用吊架或可靠的防倾倒保护；
2. 机器人周围至少留出一整臂长度的空旷区域；
3. 除操作者外，安排一人手持实体遥控器负责急停；
4. 第一次只测试双臂，不添加 `--motion`；
5. 按 `r` 前，把两个 PICO 手柄放在身体两侧，尽量接近机器人当前双臂姿态；
6. 退出时先按 `q`，等待双臂返回初始位置，不要直接拔网线、断电或杀进程；
7. 软件里的“双摇杆同时按下”只能作为辅助阻尼操作，不能代替实体遥控器和现场保护。

## 4. 准备清单

### 4.1 硬件

| 设备 | 要求 |
| --- | --- |
| 机器人 | Unitree G1 23DoF，带开发计算单元 PC2 |
| XR 设备 | 普通 PICO 4，两个原装 6DoF 手柄 |
| Ubuntu 主机 | Ubuntu 22.04，建议 x86-64，同时具备有线网口和 Wi-Fi |
| 路由器或热点 | Ubuntu 与 PICO 接入同一 Wi-Fi，不能开启客户端/AP 隔离 |
| 网线 | Ubuntu 有线网口连接 G1 内部网络 |
| 安全设备 | 吊架或防倾倒保护、G1 实体遥控器 |

### 4.2 软件与账户

- Ubuntu 主机已安装 Git、Conda（Miniconda 或 Miniforge 均可）；
- 知道 G1 PC2 的 SSH 用户名和密码，本文以 `unitree` 为例；
- PICO Browser 能访问 `https://vuer.ai`；
- 安装过程中 Ubuntu 和 PC2 可以访问 GitHub 与 Python 软件源。

### 4.3 本文中的设备提示

每段命令前都会标注执行设备：

- **Ubuntu 主机**：连接 G1 和 PICO 的外部电脑；
- **G1 PC2**：机器人内部的开发计算单元，通过 SSH 操作；
- **PICO 4**：在头显里的 PICO Browser 操作。

不要把 PC2 命令误粘贴到 Ubuntu，也不要把 Ubuntu 的 Conda 环境装到 PC2。

## 5. 记录自己的网络参数

本文使用以下实测值作为示例：

| 项目 | 示例值 | 你的实际值 |
| --- | --- | --- |
| G1 PC1 | `192.168.123.161` | 通常不需要修改 |
| G1 PC2 | `192.168.123.164` | 通常不需要修改 |
| Ubuntu G1 有线地址 | `192.168.123.222` | 需要与 G1 同网段且不冲突 |
| Ubuntu G1 有线接口 | `enp1s0` | 必须实际查询 |
| Ubuntu G1 有线连接名 | `Wired connection 1` | 必须实际查询 |
| Ubuntu Wi-Fi 地址 | `192.168.31.154` | 每次换网络都可能变化 |
| PICO Wi-Fi 地址 | `192.168.31.x` | 由路由器分配 |

在 **Ubuntu 主机**执行：

```bash
ip -br addr
ip route
nmcli -f NAME,DEVICE,TYPE connection show --active
```

判断方法：

- 出现 `192.168.123.222/24` 的接口是 G1 有线接口；
- 出现 `192.168.31.x/24` 一类地址的接口通常是 Wi-Fi；
- `nmcli` 输出第一列是连接名，第二列是接口名；两者可能不同。

后续命令里的 `enp1s0`、`Wired connection 1` 和 `192.168.31.154` 都要按实际结果替换。

## 6. 配置 Ubuntu 到 G1 的有线网络

### 6.1 设置静态地址

在 **Ubuntu 主机**执行。下面假设连接名为 `Wired connection 1`：

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.123.222/24 \
  ipv4.gateway "" \
  ipv4.dns "" \
  ipv4.never-default yes

sudo nmcli connection up "Wired connection 1"
```

不要给 G1 有线连接配置默认网关。Ubuntu 的互联网应该继续走 Wi-Fi，否则安装依赖和打开 `vuer.ai` 时可能断网。

### 6.2 验证 PC1 和 PC2

```bash
ip -br addr
ip route
ping -c 3 192.168.123.161
ping -c 3 192.168.123.164
```

成功时，两个 `ping` 都应出现回复且丢包率接近 `0%`。然后测试 PC2 登录：

```bash
ssh unitree@192.168.123.164
```

首次连接会询问是否信任主机指纹，确认 IP 无误后输入 `yes`，再输入 PC2 密码。输入密码时终端不会显示星号，这是正常现象。

如果 PC1 或 PC2 不通，不要继续安装和启动遥操，先看“故障排查”。

## 7. 在 Ubuntu 主机安装 xr_teleoperate

已经成功部署过且环境仍可用时，可以跳到第 10 节。以下内容用于全新安装。

### 7.1 安装系统依赖

在 **Ubuntu 主机**执行：

```bash
sudo apt update
sudo apt install -y \
  git wget openssl build-essential \
  libgl1 libglib2.0-0 libusb-1.0-0-dev libturbojpeg-dev
```

### 7.2 创建 Python 环境

先检查 Conda：

```bash
conda --version
```

如果提示 `conda: command not found`，x86-64 Ubuntu 主机可以安装 Miniconda：

```bash
uname -m
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh \
  -O /tmp/miniconda-installer.sh
bash /tmp/miniconda-installer.sh
```

按安装器提示完成安装，关闭并重新打开终端。若 `uname -m` 不是 `x86_64`，不要使用上面的安装包，应到 [Miniconda 官方下载页](https://docs.anaconda.com/miniconda/) 选择对应架构。

然后创建项目环境：

```bash
conda create -n tv python=3.10 pinocchio=3.1.0 numpy=1.26.4 \
  -c conda-forge -y
conda activate tv
```

看到终端开头出现 `(tv)` 才表示环境已激活。以后每次新开终端，都要先运行：

```bash
conda activate tv
```

### 7.3 下载项目和子模块

```bash
cd ~
git clone https://github.com/Uoghluvm/g1-23dof-pico4-teleop.git ~/xr_teleoperate
cd ~/xr_teleoperate
git submodule update --init --recursive --depth 1
```

如果 `~/xr_teleoperate` 已存在，不要重复克隆；进入原目录并检查版本：

```bash
cd ~/xr_teleoperate
git status --short
git rev-parse HEAD
git submodule status
```

本仓库文档与代码所基于的上游提交是：

```text
7dc9aa1 [update] gate ee control with XR motion data ready signal
```

项目后续更新可能改变参数或依赖。要严格复现本教程发布时的代码，请使用专用仓库的发布标签：

```bash
cd ~/xr_teleoperate
git checkout v1.0.0-g1-pico4
git submodule update --init --recursive
```

上游基线为 `7dc9aa1`，本仓库在它之上增加了专用文档与发布配置。已经跑通的旧环境应先保留当前目录和提交，不要在演示前临时执行 `git pull`。

### 7.4 安装仓库内模块

```bash
conda activate tv

cd ~/xr_teleoperate/teleop/teleimager
pip install -e . --no-deps

cd ~/xr_teleoperate/teleop/televuer
pip install -e .

cd ~/xr_teleoperate/teleop/robot_control/dex-retargeting
pip install -e .

cd ~/xr_teleoperate
pip install -r requirements.txt
```

### 7.5 生成 HTTPS 证书

PICO 通过安全 WebSocket 连接 Ubuntu，因此 Ubuntu 必须提供证书。

```bash
conda activate tv
cd ~/xr_teleoperate/teleop/televuer

openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout key.pem \
  -out cert.pem
```

证书信息可以按回车使用默认值。然后复制到项目默认配置目录：

```bash
mkdir -p ~/.config/xr_teleoperate
cp cert.pem key.pem ~/.config/xr_teleoperate/
chmod 600 ~/.config/xr_teleoperate/key.pem

sudo ufw allow 8012/tcp
```

`key.pem` 是私钥，不要提交到 GitHub，也不要发给其他人。

### 7.6 安装 Unitree Python SDK

```bash
conda activate tv
cd ~
git clone https://github.com/unitreerobotics/unitree_sdk2_python.git
cd ~/unitree_sdk2_python
pip install -e .
```

如果目录已存在：

```bash
cd ~/unitree_sdk2_python
git status --short
pip install -e .
```

`xr_teleoperate >= v1.1` 要求 SDK 至少包含提交 `404fe44d76f705c002c97e773276f2a8fefb57e4` 之后的改动。

### 7.7 验证 Ubuntu Python 环境

```bash
conda activate tv
python - <<'PY'
import numpy
import pinocchio
import unitree_sdk2py
import cv2
import yaml
import zmq
import teleimager
import televuer

print("unitree_sdk2py: OK")
print("teleimager/televuer: OK")
print("numpy:", numpy.__version__)
print("pinocchio:", pinocchio.__version__)
PY
```

所有导入都没有报错才继续。如果缺少 Teleimager 的基础依赖，可以在 `tv` 环境补装：

```bash
pip install pyyaml pyzmq opencv-python logging-mp
```

## 8. 在 G1 PC2 安装并配置 Teleimager

PC2 负责读取 G1 内置 RealSense D435i，并通过 ZMQ 把 RGB 图像发给 Ubuntu。

### 8.1 登录 PC2

在 **Ubuntu 主机**执行：

```bash
ssh unitree@192.168.123.164
```

从这里到第 8.5 节都在 **G1 PC2** 内执行。

### 8.2 安装 Teleimager

先检查 PC2 是否已有 Conda：

```bash
sudo apt update
sudo apt install -y wget
conda --version
```

G1 PC2 通常是 ARM64 Jetson。如果提示 `conda: command not found`，先确认架构并安装对应的 ARM64 Miniconda：

```bash
uname -m
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh \
  -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
source ~/miniconda3/bin/activate
conda init bash
```

退出 SSH 并重新登录，然后继续：

```bash
sudo apt update
sudo apt install -y git libusb-1.0-0-dev libturbojpeg-dev v4l-utils

conda create -n teleimager python=3.10 -y
conda activate teleimager

cd ~
git clone https://github.com/unitreerobotics/teleimager.git
cd ~/teleimager
pip install -e ".[server]"
bash setup_uvc.sh
```

RealSense 模式还需要 `pyrealsense2`。先检查当前环境：

```bash
python -c 'import pyrealsense2; print("pyrealsense2: OK")'
```

如果提示模块不存在，可以先尝试：

```bash
pip install pyrealsense2
```

若 ARM64 PC2 提示没有可用安装包，需要按 PC2 的 JetPack/Ubuntu 版本安装 Intel RealSense SDK 和 Python 绑定；不要在 `pyrealsense2` 导入成功前继续使用 `--rs`。

如果 PC2 上已经存在可用的 `~/teleimager` 和 `teleimager` 环境，不要重复克隆，直接执行：

```bash
conda activate teleimager
cd ~/teleimager
teleimager-server --help
```

### 8.3 查找 RealSense 相机

```bash
conda activate teleimager
cd ~/teleimager
teleimager-server --cf --rs
```

记录输出中的 D435i 序列号。也可以辅助检查：

```bash
v4l2-ctl --list-devices
```

如果普通用户看不到设备，可以临时诊断：

```bash
sudo $(which teleimager-server) --cf --rs
```

如果 `sudo` 能看到而普通用户看不到，重新执行 `bash setup_uvc.sh`，退出 SSH 后重新登录，再检查权限。不要长期用 root 运行图像服务。

### 8.4 配置只启用头部相机和 ZMQ

先备份配置：

```bash
cd ~/teleimager
cp cam_config_server.yaml cam_config_server.yaml.bak
nano cam_config_server.yaml
```

在 `head_camera` 中核对或修改以下字段。`D435i序列号` 必须换成第 8.3 节查到的实际值：

```yaml
head_camera:
  enable_zmq: true
  zmq_port: 55555
  enable_webrtc: false
  webrtc_port: 60001
  type: realsense
  image_shape: [480, 640]
  binocular: false
  fps: 30
  video_id: null
  serial_number: "D435i序列号"
  physical_path: null
```

如果没有安装腕部相机，只把两个腕部相机的开关关闭，其他字段保留：

```yaml
left_wrist_camera:
  enable_zmq: false
  enable_webrtc: false

right_wrist_camera:
  enable_zmq: false
  enable_webrtc: false
```

注意：这只是需要修改的字段示意，不要删除 YAML 中同级的其他必需字段。YAML 使用空格缩进，不能使用 Tab。

保存 `nano`：按 `Ctrl+O`、回车，再按 `Ctrl+X`。

检查关键配置：

```bash
python - <<'PY'
import yaml

with open("cam_config_server.yaml", "r", encoding="utf-8") as f:
    cfg = yaml.safe_load(f)

for name in ("head_camera", "left_wrist_camera", "right_wrist_camera"):
    camera = cfg[name]
    print(name, {
        "enable_zmq": camera["enable_zmq"],
        "enable_webrtc": camera["enable_webrtc"],
        "type": camera.get("type"),
        "serial_number": camera.get("serial_number"),
    })
PY
```

预期：头部相机 `enable_zmq=True`、`enable_webrtc=False`；左右腕部相机两个开关都是 `False`。

### 8.5 启动 PC2 图像服务

```bash
conda activate teleimager
cd ~/teleimager
teleimager-server --rs
```

保持该 SSH 终端运行。成功时应看到头部相机启动和 ZMQ 端口 `55555` 相关日志，不应反复出现找不到设备或读取帧失败。

## 9. 在 Ubuntu 验证相机链路

新开一个 **Ubuntu 主机**终端，不要关闭 PC2 的图像服务：

```bash
conda activate tv
teleimager-client --host 192.168.123.164
```

如果命令不存在：

```bash
conda activate tv
cd ~/xr_teleoperate/teleop/teleimager
python -m teleimager.image_client --host 192.168.123.164
```

成功标准：Ubuntu 出现窗口，并持续显示 G1 头部 RGB 画面。关闭测试窗口或按 `Ctrl+C` 退出客户端，但保持 PC2 服务运行。

如果没有画面，不要启动机器人控制，先排查 PC2 相机配置、端口和网线。

## 10. 第一次启动：只控制双臂

### 10.1 启动 Ubuntu 遥操程序

再次确认 G1 有线接口名：

```bash
ip -br addr
```

下面以 `enp1s0` 为例；如果你的接口不同，必须替换。

```bash
conda activate tv
cd ~/xr_teleoperate/teleop

python teleop_hand_and_arm.py \
  --input-mode controller \
  --display-mode immersive \
  --arm G1_23 \
  --img-server-ip 192.168.123.164 \
  --network-interface enp1s0
```

参数含义：

| 参数 | 含义 |
| --- | --- |
| `--input-mode controller` | 普通 PICO 4 使用手柄输入 |
| `--display-mode immersive` | 在头显中显示机器人第一视角 |
| `--arm G1_23` | 机器人是 23DoF G1 |
| `--img-server-ip 192.168.123.164` | 图像来自 G1 PC2 |
| `--network-interface enp1s0` | DDS 强制使用连接 G1 的有线网卡 |

当前代码参数是 `--input-mode`，不要使用旧视频中的 `--xr-mode`。

没有夹爪或灵巧手时，不写 `--ee`。如果安装 Dex1-1 夹爪，可以在确认双臂稳定后加：

```text
--ee dex1
```

Dex3、Inspire FTP 和 Inspire DFX 当前不支持 `controller` 输入模式。

### 10.2 检查 Ubuntu 服务端口

遥操程序运行后，新开 Ubuntu 终端检查：

```bash
ss -lntp | rg ':8012' || ss -lntp | grep ':8012'
```

看到 `8012` 处于 `LISTEN` 状态才继续。

## 11. 连接 PICO 4

### 11.1 确认同一 Wi-Fi

让 Ubuntu 和 PICO 连接同一路由器或热点。不要使用访客网络，并关闭路由器的 AP 隔离、客户端隔离或无线终端隔离。

在 **Ubuntu 主机**查看 Wi-Fi 地址：

```bash
ip -4 -br addr
```

以下继续以 `192.168.31.154` 为例。你的地址不同就全部替换。

### 11.2 第一次接受自签名证书

在 **PICO 4** 中打开 PICO Browser，只访问一次：

```text
https://192.168.31.154:8012/
```

浏览器会警告证书不受信任。确认地址确实是自己的 Ubuntu 主机后，选择“高级”并继续访问。完成后关闭这个标签页。

这一步只用于让 PICO 接受证书。普通 PICO 4 在本地 `:8012` 页面点击 `Virtual Reality` 可能出现 `Websocket session is missing`，所以不要在该页面进入 VR。

### 11.3 使用 vuer.ai 进入 VR

关闭其他旧的 Vuer 和 `:8012` 标签页，只保留一个新标签页，访问：

```text
https://vuer.ai?ws=wss://192.168.31.154:8012&grid=False
```

逐项确认：

- 地址开头是 `https://vuer.ai`；
- `wss://` 后面是 Ubuntu 的 Wi-Fi 地址；
- 端口是 `8012`；
- 页面中点击 `Virtual Reality`；
- 允许 VR 和运动控制器权限。

Ubuntu 遥操终端应出现类似日志：

```text
websocket is connected. id:...
default socket worker is up, adding clientEvents
Uplink task running. id:...
```

并且不应立即出现：

```text
websocket is now disconnected
```

## 12. 首次让 G1 双臂跟随手柄

现在仍然不要急着按 `r`。逐项确认：

- [ ] G1 已在吊架或防倾倒保护下稳定站立；
- [ ] 现场安全员手持实体遥控器；
- [ ] PC1 `192.168.123.161` 和 PC2 `192.168.123.164` 都能 ping 通；
- [ ] PC2 的 `teleimager-server --rs` 持续运行；
- [ ] Ubuntu 已验证能收到头部相机画面；
- [ ] PICO 已进入 `Virtual Reality`；
- [ ] 头显画面稳定，左右手柄都被追踪；
- [ ] Ubuntu 没有出现 WebSocket 立即断开；
- [ ] 本次命令没有 `--motion`。

握住两个手柄，把手放在身体两侧、接近大腿外侧，使手柄姿态尽量接近 G1 当前双臂姿态。

在运行遥操程序的 **Ubuntu 主机终端**按一下：

```text
r
```

观察双臂是否缓慢进入跟随。如果方向、幅度或姿态明显异常，立即使用实体遥控器进入阻尼/急停，并停止测试。

正常退出时，在同一个 Ubuntu 终端按：

```text
q
```

等待程序控制双臂返回初始位置并完整退出。

## 13. 双臂稳定后再启用行走

只有双臂模式已经反复稳定运行，才使用 `--motion`。

先让 G1 进入 **Regular 普通运动模式**。不同固件的实体遥控器组合键可能不同，请以对应固件的 Unitree 文档为准。常见组合包括：

```text
L2 + B    进入阻尼状态
L2 + ↑    进入锁定站立
R1 + X    进入 Regular 普通运动模式
```

部分旧固件使用 `L1 + A`、`L1 + ↑`、`R1 + X`。不要在不确定固件模式时盲目尝试。`xr_teleoperate` 的 `--motion` 只支持 Regular 模式，不支持 Running 模式。

在 **Ubuntu 主机**启动：

```bash
conda activate tv
cd ~/xr_teleoperate/teleop

python teleop_hand_and_arm.py \
  --input-mode controller \
  --display-mode immersive \
  --arm G1_23 \
  --img-server-ip 192.168.123.164 \
  --network-interface enp1s0 \
  --motion
```

当前代码中的手柄功能：

| 操作 | 功能 |
| --- | --- |
| 左摇杆前后 | 前进、后退 |
| 左摇杆左右 | 横向移动 |
| 右摇杆左右 | 原地转向 |
| 右手 A 键 | 退出遥操作 |
| 同时按下左右摇杆 | 软件命令进入阻尼 |

移动和转向输入在代码中限制到约 `0.3` 的量级，但仍然必须保留安全员和实体遥控器。

## 14. 部署完成后的每日启动流程

以后重新启用时，不需要重复安装，只需按顺序打开三个终端和一个 PICO 页面。

### 终端 1：G1 PC2 图像服务

在 Ubuntu 登录 PC2：

```bash
ssh unitree@192.168.123.164
conda activate teleimager
cd ~/teleimager
teleimager-server --rs
```

保持终端运行。

### 终端 2：Ubuntu 遥操程序

先从无行走模式开始：

```bash
conda activate tv
cd ~/xr_teleoperate/teleop

python teleop_hand_and_arm.py \
  --input-mode controller \
  --display-mode immersive \
  --arm G1_23 \
  --img-server-ip 192.168.123.164 \
  --network-interface enp1s0
```

### PICO 4：证书与 VR 页面

如果 Ubuntu Wi-Fi 地址没有变化，直接访问：

```text
https://vuer.ai?ws=wss://192.168.31.154:8012&grid=False
```

如果证书过期、Wi-Fi 地址变化或浏览器清除了站点数据，先重新访问一次本地 `https://Ubuntu地址:8012/` 接受证书，再关闭本地页并打开 `vuer.ai`。

### 最后开始控制

确认图像、手柄、网络、姿态和现场安全后，回到终端 2 按 `r`。

推荐牢记这一顺序：

```text
连接并 ping PC1/PC2
→ PC2 启动 Teleimager
→ Ubuntu 验证图像
→ Ubuntu 启动遥操
→ PICO 打开 vuer.ai 并进入 VR
→ 手柄摆到安全初始姿态
→ 最后按 r
```

## 15. 正确停止顺序

1. 在 Ubuntu 遥操终端按 `q`；
2. 等待双臂返回初始位置且遥操程序退出；
3. 在 PICO 中退出 VR 并关闭页面；
4. 在 PC2 Teleimager 终端按 `Ctrl+C`；
5. 最后再退出 SSH、断开网络或关闭机器人。

如果程序还没进入控制就卡住，可以按 `Ctrl+C`。如果机器人已经在运动，优先使用实体遥控器进入安全状态，不要把杀 Python 进程当成急停。

## 16. 故障排查

先判断故障在哪一段，不要同时修改所有配置。

| 现象 | 优先检查 | 处理方法 |
| --- | --- | --- |
| PC1、PC2 都 ping 不通 | Ubuntu 有线地址和网线 | 确认有线口为 `192.168.123.222/24`，无默认网关，网线接入 G1 网络 |
| PC1 通、PC2 不通 | PC2 状态或地址 | 确认 PC2 已启动，地址仍为 `192.168.123.164` |
| Ubuntu 上不了互联网 | 默认路由走错 | `ip route` 检查默认路由；G1 有线连接设置 `ipv4.never-default yes` |
| DDS 初始化或控制超时 | 选错网卡 | `--network-interface` 必须是 G1 有线接口，不是 Wi-Fi、Docker 或 VPN |
| PC2 找不到 D435i | USB、权限或 RealSense 支持 | 用 `teleimager-server --cf --rs`；检查序列号和普通用户权限 |
| Teleimager 启动后无画面 | 相机 YAML 配置错误 | 核对 `type: realsense`、序列号、`enable_zmq: true` 和 `--rs` |
| Ubuntu 客户端收不到图像 | ZMQ 或地址错误 | PC2 开启端口 `55555`；客户端主机写 `192.168.123.164` |
| PICO 打不开 Ubuntu 本地页 | Wi-Fi 隔离、防火墙或地址错误 | 确认同一 Wi-Fi，放行 TCP 8012，使用 Ubuntu 的 Wi-Fi 地址 |
| 本地页能显示 grid，但进 VR 断开 | 普通 PICO 与本地前端兼容问题 | 本地页只接受证书；实际用 `https://vuer.ai?...` 进入 VR |
| `Websocket session is missing` | 使用了本地 `:8012` 前端 | 关闭本地页，只保留一个 `vuer.ai` 标签页 |
| `protocol.resume_writing() failed` 后断开 | 多标签页、错误前端或 PC2 WebRTC | 关闭旧页；确认 PC2 `enable_webrtc: false`；重开唯一的 `vuer.ai` 页面 |
| vuer.ai 打不开 | PICO 无互联网 | 检查 PICO Wi-Fi；该实测方案不能完全离线 |
| 头显有画面但手柄不动 | 没进 VR 或权限未允许 | 点击 `Virtual Reality`，允许控制器权限，确认两个手柄电量和追踪 |
| 按 `r` 没反应 | XR 数据未就绪 | 先确认 WebSocket、左右手柄和头显追踪均已稳定 |
| 手臂启动姿态跳变 | 手柄初始位置不对 | 退出并重新启动；按 `r` 前把手柄放到身体两侧 |
| `--xr-mode` 参数报错 | 使用了旧教程参数 | 改为 `--input-mode controller` |

### 16.1 Ubuntu 网络自检

```bash
ip -br addr
ip route
ping -c 3 192.168.123.161
ping -c 3 192.168.123.164
```

### 16.2 PC2 图像自检

在 PC2：

```bash
conda activate teleimager
cd ~/teleimager
teleimager-server --cf --rs
teleimager-server --rs
```

在 Ubuntu：

```bash
conda activate tv
teleimager-client --host 192.168.123.164
```

### 16.3 Ubuntu 8012 端口自检

```bash
sudo ufw status
ss -lntp | grep ':8012'
```

如果没有监听 `8012`，说明遥操程序没有正常启动或已经退出，先看终端最早出现的报错。

### 16.4 记录环境，便于求助

在 Ubuntu 项目目录执行：

```bash
cd ~/xr_teleoperate
git rev-parse HEAD
git submodule status
git status --short

conda activate tv
python --version
pip show vuer televuer teleimager unitree-sdk2py 2>/dev/null

ip -br addr
ip route
```

求助时同时提供：

- G1 是 23DoF 还是 29DoF；
- 是否安装夹爪/灵巧手；
- Ubuntu 有线接口名和 Wi-Fi 地址；
- PC2 Teleimager 从启动到报错的完整日志；
- Ubuntu 遥操程序从启动到报错的完整日志；
- PICO 实际打开的完整网址；
- 问题发生在“图像”“进入 VR”“按 `r`”还是“启用 `--motion`”阶段。

不要公开 SSH 密码、证书私钥或其他凭据。

## 17. 备选连接方式

### 17.1 USB + ADB 端口反向转发

当路由器隔离 PICO 与 Ubuntu 时，可以尝试 USB 调试：

```bash
adb devices
adb reverse tcp:8012 tcp:8012
```

然后在 PICO Browser 接受：

```text
https://localhost:8012/
```

此方式需要 PICO 开发者模式和 USB 调试。它只解决 PICO 到 Ubuntu 的 8012 端口问题，不能代替 Ubuntu 到 G1 的有线网络。

### 17.2 本地 `:8012` 页面

PICO Browser 理论上可以直接访问：

```text
https://Ubuntu的Wi-Fi地址:8012/?ws=wss://Ubuntu的Wi-Fi地址:8012
```

但本次普通 PICO 4 实测在进入 VR 后会断开，因此本文不把它作为主流程。PICO 4 Ultra 或其他浏览器版本的表现可能不同。

## 18. 已知限制

- 普通 PICO 4 不是 Unitree 官方正式验证设备；
- 主流程依赖 `vuer.ai` 托管前端，PICO 需要互联网；
- 自签名证书过期、Ubuntu Wi-Fi 地址变化后，需要重新接受证书并修改网址；
- 本文主流程只覆盖 G1 23DoF 和控制器输入；
- Dex3、Inspire FTP、Inspire DFX 不适用于这里的 `controller` 模式；
- 固件更新可能改变 G1 模式切换方式，必须以对应固件官方说明为准；
- 软件升级可能改变参数、依赖和浏览器兼容性，演示前不要随意升级已经跑通的环境。

## 19. 参考资料与上游项目

- [xr_teleoperate 中文 README](README_zh-CN.md)
- [xr_teleoperate XR 设备说明](Device_zh-CN.md)
- [Unitree 官方遥操作文档](https://support.unitree.com/home/zh/Teleoperation)
- [xr_teleoperate 网络说明](https://github.com/unitreerobotics/xr_teleoperate/wiki/Network)
- [xr_teleoperate XR Device Wiki](https://github.com/unitreerobotics/xr_teleoperate/wiki/XR_Device)
- [xr_teleoperate Motion Wiki](https://github.com/unitreerobotics/xr_teleoperate/wiki/Motion)
- [Unitree Teleimager](https://github.com/unitreerobotics/teleimager)
- [Unitree Python SDK](https://github.com/unitreerobotics/unitree_sdk2_python)
- [Vuer](https://github.com/vuer-ai/vuer)
- [普通 XR 浏览器本地 Vuer 会话问题参考](https://github.com/unitreerobotics/xr_teleoperate/issues/294)

本文是在 Unitree `xr_teleoperate`、`teleimager`、`unitree_sdk2_python` 和 Vuer 等上游项目基础上整理的复现记录。遇到版本差异时，以上游仓库同版本文档和源代码参数为准。
