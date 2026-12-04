<picture>
  <source media="(max-width: 640px)" srcset="./assets/neon-header-mobile.svg" />
  <img src="./assets/neon-header.svg" width="100%" alt="xnan · 娄浩楠，广州大学计算机技术硕士在读" />
</picture>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/neon-stack-mobile.svg" />
  <img src="./assets/neon-stack.svg" width="100%" alt="技术栈：C++ 与系统、网络与服务端、音视频与客户端、机器人与视觉" />
</picture>

<details>
<summary><b>展开查看：个人介绍、技术栈与开发工具</b></summary>

### 关于我

你好，我是 **娄浩楠**，也可以叫我 **xnan**。

目前在广州大学攻读计算机技术硕士，主要围绕 **C++ 开发、音视频与流媒体、机器人中间件** 做学习与项目实践。有视频剪辑客户端和仓储巡检机器人相关实习经历。

这里用来整理项目、学习笔记和开发过程中遇到的问题。

### 技术与工具

<table>
<tr>
<td width="50%" valign="top">
<b><img src="./assets/icon-system.svg" width="20" height="20" alt="" /> C++ 与系统基础</b><br />
<code>C / C++</code> <code>STL</code> <code>C++11</code> <code>Linux</code>
<ul>
<li><b>语言基础：</b>指针与内存管理、面向对象、智能指针。</li>
<li><b>数据结构：</b>数组、链表、栈、队列、二叉树及常用 STL 容器。</li>
<li><b>系统编程：</b>进程与线程、IPC、线程同步、内存与调度基础。</li>
</ul>
</td>
<td width="50%" valign="top">
<b><img src="./assets/icon-network.svg" width="20" height="20" alt="" /> 网络与服务端</b><br />
<code>TCP / UDP</code> <code>HTTP</code> <code>epoll</code> <code>Reactor</code>
<ul>
<li><b>网络基础：</b>连接建立与关闭、流量控制、拥塞控制。</li>
<li><b>事件驱动：</b>I/O 多路复用、事件循环、连接与会话管理。</li>
<li><b>数据处理：</b>读写缓冲区、协议解析、并发处理与慢连接隔离。</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b><img src="./assets/icon-media.svg" width="20" height="20" alt="" /> 音视频与客户端</b><br />
<code>FFmpeg</code> <code>Qt</code> <code>OpenGL</code> <code>RTMP / RTSP</code>
<ul>
<li><b>媒体处理：</b>H.264 / H.265、AAC、解复用、编解码与重采样。</li>
<li><b>播放渲染：</b>像素格式转换、OpenGL 绘制、音视频同步。</li>
<li><b>流媒体：</b>推拉流、多路预览、录像存储与历史回放。</li>
</ul>
</td>
<td width="50%" valign="top">
<b><img src="./assets/icon-robot.svg" width="20" height="20" alt="" /> 机器人与视觉</b><br />
<code>ROS 2</code> <code>OpenCV</code> <code>TF2</code> <code>Gazebo</code>
<ul>
<li><b>节点通信：</b>rclcpp、Topic / Service、DDS 与 QoS。</li>
<li><b>底盘与定位：</b>运控节点、串口 / CAN、里程计与坐标变换。</li>
<li><b>视觉与仿真：</b>图像预处理、YOLO 推理接入、URDF 建模与仿真验证。</li>
</ul>
</td>
</tr>
</table>

**开发工具** &nbsp; `Git` · `CMake` · `GDB` · `Vim`<br />
**辅助工具** &nbsp; `Codex` · `Claude Code`

</details>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/neon-project-mobile.svg" />
  <img src="./assets/neon-project.svg" width="100%" alt="项目实践：多路流媒体服务平台。媒体接入、FFmpeg 处理、RTMP 分发、Qt 与 OpenGL 播放，结合视觉检测、录像回放与链路治理" />
</picture>

<details>
<summary><b>展开查看：项目功能、核心实现与工程细节</b></summary>

### 多路流媒体服务平台

**科研横向项目 · 面向移动巡检终端**

面向室内移动巡检场景，提供实时监控、多路视频预览、视觉检测与历史回放。我参与了管理服务、流媒体服务和 Qt 客户端相关模块的设计与开发。

#### 功能概览

| 实时监控 | 视觉检测 | 录像回放 |
| :--- | :--- | :--- |
| 多路视频接入与预览<br />共享播放会话与多画面布局 | 异步推理与检测结果处理<br />减少推理对媒体链路的阻塞 | 分段录像与关键帧索引<br />时间轴定位、跨片段播放 |

#### 核心实现

| 模块 | 实现内容 |
| :--- | :--- |
| **网络架构** | C++11 主从多 Reactor，遵循 one loop per thread；维护事件循环、连接监听、会话与应用层读写缓冲。 |
| **RTMP 服务** | 实现握手、Chunk 解析与封装、AMF 编解码、发布播放及流会话管理；结合 GOP 缓存支持多客户端分发。 |
| **媒体处理** | 接入 FFmpeg，完成视频解码、缩放与 H.264 / H.265 编码，以及音频解码、重采样与 AAC 转码。 |
| **任务与检测** | 使用 Master–Worker 多进程处理多路视频；通过生产者—消费者模型与最新帧缓冲接入 ONNX Runtime 检测。 |
| **客户端播放** | 使用 Qt / FFmpeg / OpenGL 完成接流、解复用、解码与画面绘制，处理音视频同步和多画面播放。 |
| **录像与回放** | 编码包分段写入 fMP4，维护片段元数据与关键帧索引；结合 HTTP Range / sendfile 实现按需点播。 |
| **链路稳定性** | 设置超时中断、退避重连与有界队列；限制待发送数据量和排队时长，结合过期帧丢弃与慢连接隔离控制积压。 |


#### 更多实现细节

- **运行时参数调整**：通过 HTTP 与本地套接字下发分辨率、码率、帧率，利用版本号确认参数生效。
- **回放定位**：记录关键帧时间与文件偏移，支持时间轴拖动、跨片段连续播放、暂停及倍速播放。
- **任务隔离**：每路视频由独立 Worker 处理，管理进程负责通道管理与异常恢复。

</details>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/neon-experience-mobile.svg" />
  <img src="./assets/neon-experience.svg" width="100%" alt="实习经历：快手快影客户端开发实习生，2026.07 至 2026.10；广州银犀科技中间件开发实习生，2025.12 至 2026.04" />
</picture>

<details>
<summary><b>展开查看：实习工作与参与模块</b></summary>

### 快手 · 快影

**客户端开发实习生** &nbsp;｜&nbsp; 2026.07 — 2026.10

参与视频剪辑创作工具开发，主要围绕共享层、跨端交互与媒体效果接入展开。

| 方向 | 参与内容 |
| :--- | :--- |
| **素材与缓存** | 素材增量检测、串行任务调度、图片降采样与视频抽帧；本地磁盘缓存和上传凭证缓存。 |
| **跨端交互** | KMP 共享层快捷动作与菜单状态机；JSBridge 协议、草稿解析与恢复、页面导航衔接。 |
| **视觉效果** | 接入智能染发与 AI 打光，处理分割遮罩、渲染参数、帧采集与坐标变换。 |

### 广州银犀科技

**中间件开发实习生** &nbsp;｜&nbsp; 2025.12 — 2026.04

参与仓储巡检机器人底盘运控与视觉处理模块开发，覆盖节点封装、通信接入和仿真验证。

| 方向 | 参与内容 |
| :--- | :--- |
| **节点与运控** | 使用 rclcpp 封装 ROS 2 组件；实现运动学解算，对接轮速控制和编码器反馈。 |
| **通信与定位** | 串口 / CAN 协议解析、CRC 校验、粘包与断帧处理；轮式里程计、IMU 与 TF2 联调。 |
| **视觉与仿真** | OpenCV 图像预处理、YOLO 推理接入及检测结果坐标投影；视觉与底盘状态联动、URDF / Gazebo 验证。 |

</details>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/neon-background-mobile.svg" />
  <img src="./assets/neon-background.svg" width="100%" alt="教育与荣誉：广州大学硕士在读、上海第二工业大学本科；国家奖学金、上海市优秀毕业生及计算机竞赛奖项" />
</picture>

<details>
<summary><b>展开查看：教育经历、荣誉与证书</b></summary>

### 教育经历

| 学校 | 专业与学位 | 时间 |
| :--- | :--- | :--- |
| **广州大学** | 计算机技术 · 硕士在读 | 2025.09 — 2028.06（预计） |
| **上海第二工业大学** | 计算机科学与技术 · 本科 | 2021.09 — 2025.06 |

### 荣誉与证书

| 类别 | 内容 |
| :--- | :--- |
| **奖学金** | 本科国家奖学金、上海市奖学金、校特等奖学金、研究生新生一等奖学金 |
| **竞赛** | 第四 / 五届全国高校计算机能力挑战赛一等奖；蓝桥杯上海赛区二等奖 |
| **荣誉与证书** | 上海市优秀毕业生、优秀学生、软件设计师（中级） |
| **英语** | CET-4：568 · CET-6：534 |

</details>

<p align="center">
  <a href="https://github.com/xnan13179?tab=repositories">Repositories ↗</a> &nbsp;·&nbsp; <a href="https://github.com/xnan13179?tab=stars">Stars ↗</a>
</p>
