# Duncan App

机器人远程控制 Web 应用：React/TypeScript 前端 + Python FastAPI 后端，通过 WebSocket 实现聊天、遥控、摄像头画面与 SLAM 地图显示。

## 功能

- **聊天室**：输入消息、消息列表与气泡展示，后端自动回复。
- **机器人遥控**：虚拟摇杆 + 键盘控制（车轮 `W/A/S/D`、云台 `I/J/K/L`），带控制权管理与状态灯。
- **视觉信息**：实时 JPEG 摄像头画面、SLAM 地图叠层与雷达小地图，可点击地图发送目标点。
- **三种模式**：后端终端按 Enter 在 `0 → 1 → 2 → 0` 之间循环，前端实时同步当前模式与控制者。
- **可靠性**：WebSocket 心跳（25 秒 ping、3 次未响应重连）、指数退避自动重连、断线后重新同步状态。
- **响应式界面**：横屏要求提示页、不同尺寸适配。

## 技术栈

- 前端：React 19、TypeScript、Vite 8、React Router、Ant Design、CSS Modules、Oxlint
- 后端：Python 3.12+、FastAPI、uvicorn、websockets、OpenCV、pyserial、uv
- 通信：WebSocket（JSON 文本帧 + 二进制 JPEG 帧）

## 环境准备

- Node.js + npm
- Python ≥ 3.12 + [uv](https://docs.astral.sh/uv/)
- 可选：USB 摄像头；可选：RP2040/Pico 串口设备（115200 baud）。没有 Pico 时后端以 camera-only 模式运行。

## 启动

### 1. 配置前端环境变量

在项目根目录创建 `.env`（该文件已被 `.gitignore` 忽略，不会上传）：

```env
VITE_WS_URL=ws://localhost:8080/ws
```

未设置时代码默认使用 `ws://localhost:8080/ws`。

### 2. 启动后端

```bash
cd backend
uv sync
uv run backend          # 启动 API：http://localhost:8080，WebSocket：ws://localhost:8080/ws
```

- 健康检查：`http://localhost:8080/health`
- 后端启动后，在运行它的终端按 Enter 可切换模式。
- 独立串口控制脚本：`uv run mcu`
- 重新生成结构文档：`uv run docs-structure`（或前端执行 `npm run docs:structure`）

> 后端默认只允许来自 `http://localhost:5703` 的跨域请求，配置在 `backend/src/backend/core/config.py`。

### 3. 启动前端

```bash
npm install
npm run dev             # http://localhost:5703
```

生产构建与检查：

```bash
npm run build           # tsc -b && vite build，输出到 dist/
npm run preview
npm run lint
```

## WebSocket 协议

客户端 → 服务端（JSON）：

| `type` | 字段 | 说明 |
| --- | --- | --- |
| `ping` | — | 心跳，服务端回 `pong` |
| `joystick` | `wheels`（`W`/`A`/`S`/`D`/`""`）、`gimbal`（`I`/`J`/`K`/`L`/`""`） | 遥控指令，仅控制者有效 |
| `chat` | `text` | 聊天消息 |
| `slamClick` | `x`, `y` | 地图目标点 |
| `cycleMode` | — | 切换模式 |

服务端 → 客户端（JSON）：`clientIdentity`、`chat`、`controlState`、`mode`、`slamMap`、`slamPose`、`slamClickAck`、`pong`；摄像头画面以二进制 JPEG 帧推送。

## 项目结构

```text
.
├── src/
│   ├── api/                 # WebSocket 客户端、Provider、类型、权限 Hook
│   ├── app/                 # 入口、路由、布局与横屏检测
│   ├── features/
│   │   ├── chat/            # 聊天组件与 Hook
│   │   └── robot-control/   # 摇杆、摄像头、SLAM、状态灯
│   ├── pages/               # 首页、聊天、遥控、方向提示、404
│   └── index.css
├── backend/
│   ├── src/backend/
│   │   ├── api/websocket.py     # WebSocket 端点与消息分发
│   │   ├── core/                # 配置、连接管理、协议模型、map.png
│   │   ├── services/            # 摄像头、聊天、机器人、SLAM
│   │   ├── mcu_control.py       # 独立串口控制脚本
│   │   └── web_server.py        # FastAPI 入口
│   └── pyproject.toml
├── docs/                    # 结构文档
├── scripts/                 # 结构生成脚本
├── index.html
├── vite.config.ts           # 开发服务器端口 5703
└── package.json
```

## 注意事项

- `.env`、`node_modules/`、`dist/`、`.DS_Store` 均已加入 `.gitignore`，不会被提交。
- 后端摄像头默认使用索引 0，分辨率 640×480、10 FPS；SLAM 地图来自 `backend/src/backend/core/map.png`。
- `backend/docs/STRUCTURE.md` 为自动生成文件，请勿手动编辑。
- 遥控指令只有取得控制权的客户端（`controllerClientId`）才会被后端执行。
