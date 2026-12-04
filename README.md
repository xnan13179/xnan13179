<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="xnan · 娄浩楠" />
</p>

[项目仓库](https://github.com/xnan13179?tab=repositories) · [我的收藏](https://github.com/xnan13179?tab=stars)

<br />

## 🧑‍💻 / About me

你好，我是 **娄浩楠 / xnan**，广州大学计算机技术硕士在读。

我关注 **C++ 系统开发、音视频与流媒体、机器人中间件**，喜欢把底层原理串成完整的工程链路：从网络 I/O、媒体编解码，到客户端渲染与机器人节点通信。

- 🎓 **广州大学** · 计算机技术硕士，2025 — 2028；本科毕业于 **上海第二工业大学**。
- 🎬 曾在 **快手 · 快影** 参与客户端开发，接触跨端共享逻辑、媒体处理与 AI 视觉效果接入。
- 🤖 曾在 **广州银犀科技** 参与机器人中间件开发，实践 ROS 2、底盘通信与视觉联动。
- 🧭 在这里记录项目实践、技术笔记，以及从问题到实现的过程。

<br />

## ⚡ / Tech radar

<p>
  <img src="./assets/tech-cpp.svg" alt="C / C++" />
  <img src="./assets/tech-qt.svg" alt="Qt" />
  <img src="./assets/tech-ffmpeg.svg" alt="FFmpeg" />
  <img src="./assets/tech-opengl.svg" alt="OpenGL" />
  <img src="./assets/tech-ros2.svg" alt="ROS 2" />
  <img src="./assets/tech-linux.svg" alt="Linux" />
  <img src="./assets/tech-cmake.svg" alt="CMake" />
  <img src="./assets/tech-git.svg" alt="Git" />
</p>

| 方向 | 实践与关注 |
| :--- | :--- |
| **C++ / 系统** | STL、智能指针、内存管理、多线程、进程间通信、CMake / GDB |
| **网络 / 服务端** | TCP / UDP / HTTP、epoll、Reactor、缓冲区与连接管理 |
| **音视频 / 渲染** | FFmpeg、H.264 / H.265、RTMP / RTSP、Qt / OpenGL、音视频同步 |
| **机器人 / 视觉** | ROS 2 / rclcpp、DDS / QoS、TF2、OpenCV、Gazebo / URDF |

<br />

## 🚀 / Project spotlight

### 面向移动巡检终端的多路流媒体服务平台

> 将实时监控、多路预览、视觉检测和历史回放串成一条完整链路。

<p>
  <img src="./assets/pipeline.svg" width="100%" alt="媒体接入 → FFmpeg 编解码 → RTMP 流分发 → Qt / OpenGL 客户端；旁路连接视觉检测与录像回放" />
</p>

- **网络底座**：C++11 主从多 Reactor，遵循 one loop per thread，处理连接、事件和应用层缓冲。
- **流媒体链路**：RTMP 握手、Chunk / AMF、发布播放、GOP 缓存与多客户端分发。
- **媒体处理**：FFmpeg 编解码、缩放、重采样；结合 ONNX Runtime 实现异步视觉检测。
- **播放与回看**：Qt / OpenGL 多画面渲染、音视频同步、fMP4 分段录像及时间轴回放。
- **稳定性设计**：多进程 Worker、超时与退避重连、有界队列、过期帧丢弃和慢连接隔离。

<details>
<summary><b>展开查看我关注的工程问题</b></summary>

- 网络波动时，怎样限制队列积压，避免端到端延迟持续增长？
- 多路流如何隔离处理，并在异常后恢复？
- 视觉推理如何与媒体处理解耦，减少推理对播放链路的阻塞？
- 如何利用关键帧索引与分段存储，让回放定位更直接？

</details>

<br />

## 🛰️ / Experience log

| 时间 | 经历 | 关键词 |
| :--- | :--- | :--- |
| **2026.07 — 2026.10** | **快手 · 快影 / 客户端开发实习** | KMP 共享层、媒体缓存、草稿恢复、AI 染发与打光 |
| **2025.12 — 2026.04** | **广州银犀科技 / 中间件开发实习** | ROS 2 组件、底盘运控、串口 / CAN、里程计与视觉联动 |

<br />

## 🏅 / Milestones

**本科国家奖学金** · **上海市优秀毕业生** · **上海市奖学金**<br />
全国高校计算机能力挑战赛一等奖 · 蓝桥杯上海赛区二等奖 · 软件设计师（中级）

<br />

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="Stay curious. Build things that work." />
</p>
