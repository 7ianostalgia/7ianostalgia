<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/7ianostalgia/7ianostalgia/main/assets/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/7ianostalgia/7ianostalgia/main/assets/hero-light.svg" width="100%" alt="7ianostalgia · 谢濡谦 — 让智能，走进真实世界。人形机器人运动控制、视觉导航与多模态智能体。">
</picture>

<br>

<p align="center"><strong>谢濡谦 / Ruqian Xie</strong><br>人形机器人运动控制 · 视觉导航 · 多模态智能体</p>

<p align="center">
  <a href="https://ruqian-xie.buzzy-brook-1687.chatgpt.site">个人网站</a>&nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="#user-content-selected-work">项目实践</a>&nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="https://github.com/7ianostalgia/PoetryEduAgent">PoetryEduAgent</a>&nbsp;&nbsp;/&nbsp;&nbsp;
  <a href="mailto:ra1nbow0330@icloud.com">联系我</a>
</p>

<br>

### 从一段动作，到一个真正运行的系统。

我在**北京信息科技大学**学习新能源科学与工程，围绕机器人运动与感知、多模态智能体开展项目实践。我的工作包括动作重定向、策略训练、建图导航、模型编排和系统联调：让机器人跟随节奏，让感知连接行动，让模型能力成为可以使用的产品。

<br>

## Selected work

#### 01 / MOTION INTELLIGENCE

### 让动作，有自己的节奏。

**全身动作模仿与舞蹈复现 · 天工 Omni**

从人体动捕数据处理与动作重定向出发，开展全身动作跟踪训练。在 Isaac Lab、mjlab 中调整奖励和控制参数，结合动力学随机化与实机调试推进舞蹈部署；使用 SuperMimic 开展可微世界模型控制实验。

`GMR` `BeyondMimic` `SuperMimic` `Isaac Lab` `mjlab`

<details>
  <summary>查看动作仿真记录</summary>
  <br>
  <img src="https://raw.githubusercontent.com/7ianostalgia/7ianostalgia/main/assets/humanoid-motion-contact-sheet.png" width="100%" alt="Omni 人形机器人全身动作序列的仿真记录，非实机画面">
  <p><sub>本地项目中的仿真画面，用于展示动作序列；与实机部署、比赛结果分别记录。</sub></p>
</details>

<br>

#### 02 / PERCEPTION TO ACTION

### 看见目标，然后行动。

**视觉定位、导航与机器人投篮 · 宇树 G1-EDU2**

用 YOLO 与 Qwen-VL 获取投篮目标信息，完成场地建图、机器人定位与任务点导航。用 UMR 生成投篮参考动作，围绕出手位置、速度与球体运动设计奖励，并联调视觉、导航和动作控制。

`YOLO` `Qwen-VL` `UMR` `Mapping & Navigation`

<br>

#### 03 / TERRAIN-AWARE LOCOMOTION

### 路不平，也向前。

**复杂地形建图、导航与越障 · 荣耀「元气仔」**

围绕楼梯、坡道与复杂地形，开展深度图行走、高程图越障与落足控制训练，并在实景中联调导航与运控。基于 AMP_mjlab 探索抗扰动、平衡恢复与倒地起身统一策略。

`AMP` `InstinctLab` `BeamDojo` `AMP_mjlab`

<br>

#### 04 / MULTIMODAL AGENTS

### 让一首诗，成为一堂课。

**诗境智课 · [PoetryEduAgent](https://github.com/7ianostalgia/PoetryEduAgent) · 团队领队**

以学生画像与诗词知识检索为起点，用 Qwen 生成分层教学资源与测评题，用 Kolors 生成意境图，再通过独立的文字、视觉审核完成纠偏。用 FastAPI、SSE、SQLite 串联任务进度、历史恢复、单 GPU 模型调度与**出题判题**。

`Qwen` `Qwen-VL` `Kolors` `RAG` `FastAPI` `SQLite` `SSE`

[查看项目源码 ↗](https://github.com/7ianostalgia/PoetryEduAgent) · [相关视觉项目 ↗](https://github.com/7ianostalgia/PoetryVision)

<details>
  <summary>查看产品界面与 Agent 工作流</summary>
  <br>
  <img src="https://raw.githubusercontent.com/7ianostalgia/7ianostalgia/main/assets/poetry-teacher-workspace.png" width="100%" alt="PoetryEduAgent 教师工作台，用于创建个性化古诗教学资源">
  <br><br>
  <img src="https://raw.githubusercontent.com/7ianostalgia/7ianostalgia/main/assets/poetry-agent-pipeline.png" width="100%" alt="PoetryEduAgent 多 Agent 协同大盘，展示图文支路、执行过程与独立审核">
</details>

<br>

---

## How I build

**01 · 把动作变成参考**<br>
裁剪、重采样、坐标转换与轨迹检查，先确认输入与接口约定。

**02 · 在仿真里追问细节**<br>
从奖励设计到控制参数，观察跟踪、平衡与任务表现，用结果检验想法。

**03 · 把模块连成系统**<br>
对接感知、导航、运控与业务流程，在现场联调中检查接口与协作。

<br>

## Out in the field

**2026.11** · 首届 CMG 世界机器人登泰山大赛 — **第六名**<br>
**2026.10** · 北京信息科技大学第二届智能体创新大赛 — **二等奖**<br>
**2026.10** · 北京信息科技大学大学生创新大赛 · 智灌农行 — **三等奖**<br>
**2026.09** · 全球数字贸易创新大赛 · 具身智能机器人挑战赛 · 定点投篮 — **三等奖**<br>
**2026.08** · 第二届世界人形机器人运动会 · 街舞 — **第十三名**

<br>

## Working areas

**运动与仿真**<br>
GMR / UMR / AMP / BeyondMimic / SuperMimic / Isaac Lab / mjlab

**视觉与智能体**<br>
YOLO / Qwen-VL / Qwen / Kolors / RAG / FastAPI / SQLite / SSE

<details>
  <summary>更多工程与校园实践</summary>
  <br>

- **智能新能源车网系统**：移动充电桩小车软件开发负责人。梳理需求、划分模块、明确接口，协调业务软件与设备端联调。
- **智灌农行**：参与基于视觉识别的农田智能灌溉施肥系统，完成视觉信息与设备动作的联调测试。
- **院学生会文艺部部长**：参与新生达人秀、新年联欢会与「星野鹿鸣」草地音乐节筹备，负责现场控台、节目衔接与部门协调。

</details>

<br>

---

### 下一个想法，一起让它发生。

欢迎交流机器人、智能体与工程开发，也欢迎聊聊那些值得动手的新问题。

[ra1nbow0330@icloud.com](mailto:ra1nbow0330@icloud.com) · [个人网站 ↗](https://ruqian-xie.buzzy-brook-1687.chatgpt.site)

