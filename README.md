<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Ruqian Xie — AI Systems, Multi-Agent Intelligence, and Humanoid Motion Learning" />
</div>

<div align="center">
  <a href="https://github.com/7ianostalgia/PoetryEduAgent"><img src="https://img.shields.io/badge/Featured-PoetryEduAgent-7C5CFC?style=for-the-badge" alt="PoetryEduAgent" /></a>
  <img src="https://img.shields.io/badge/Focus-Multi--Agent_Systems-2F81F7?style=for-the-badge" alt="Multi-Agent Systems" />
  <img src="https://img.shields.io/badge/Focus-Humanoid_Robotics-20C997?style=for-the-badge" alt="Humanoid Robotics" />
</div>

<br />

## Hello, I'm Ruqian 👋

I am an AI and robotics developer at **Beijing Information Science and Technology University (BISTU)**. I build verifiable intelligent systems that connect **multi-agent orchestration**, **generative AI**, and **embodied intelligence**.

My work spans two complementary directions: reliable AI applications that can generate, review, and improve their own outputs, and humanoid motion systems that turn human movement into validated robot trajectories and learned control policies.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🧠 Multi-Agent Systems</h3>
      Role-aware agents, model routing, event-driven orchestration, review gates, traceable decisions, and bounded self-correction.
    </td>
    <td width="33%" valign="top">
      <h3>🎨 Generative AI for Education</h3>
      Personalized learning resources, classical Chinese poetry understanding, text-to-image generation, and multimodal quality control.
    </td>
    <td width="33%" valign="top">
      <h3>🤖 Humanoid Motion Intelligence</h3>
      Motion retargeting, full-body imitation learning, simulation-first validation, PPO training, and policy delivery.
    </td>
  </tr>
</table>

---

## Featured Work

### PoetryEduAgent · AI-Powered Classical Poetry Learning

> A multi-agent personalized learning-resource system for classical Chinese poetry, built around observable orchestration, multimodal generation, dual review gates, and student assessment.

<div align="center">
  <a href="https://github.com/7ianostalgia/PoetryEduAgent">
    <img src="https://img.shields.io/badge/Explore_the_repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Explore PoetryEduAgent" />
  </a>
  <a href="https://github.com/7ianostalgia/PoetryVision">
    <img src="https://img.shields.io/badge/Companion_project-PoetryVision-5865F2?style=for-the-badge" alt="PoetryVision" />
  </a>
</div>

<br />

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/7ianostalgia/PoetryEduAgent/main/assets/screenshots/teacher-workspace.png" width="100%" alt="PoetryEduAgent teacher workspace" />
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/7ianostalgia/PoetryEduAgent/main/assets/screenshots/agent-pipeline.png" width="100%" alt="PoetryEduAgent multi-agent pipeline dashboard" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub><b>Role-aware teacher workspace</b></sub></td>
    <td align="center"><sub><b>Real-time multi-agent execution dashboard</b></sub></td>
  </tr>
</table>

#### What makes it different

- **Personalized learning:** adapts explanations, activities, and assessments to grade level, learning goals, and student weaknesses.
- **Two coordinated branches:** produces structured teaching resources and poetry-inspired imagery in parallel.
- **Independent quality control:** reviews educational content and generated images separately before a final dual-gate decision.
- **Visible and correctable execution:** records agent events, review results, revision attempts, teacher feedback, and student reports.
- **Teacher and student experiences:** supports lesson preparation, self-study cards, four-question assessments, rubric-based scoring, and targeted feedback.

```mermaid
flowchart LR
    A[Poem + Learner Profile] --> B[Knowledge Retrieval]
    B --> C[Poem Analysis]
    C --> D1[Imagery Agent]
    D1 --> E1[Prompt Compiler]
    E1 --> F1[Kolors Generation]
    F1 --> G1[Vision Review]
    C --> D2[Learning Resource Agent]
    D2 --> E2[Text Review]
    G1 --> H{Dual Review Gate}
    E2 --> H
    H --> I1[Teacher Resource Pack]
    H --> I2[Student Learning Space]
    I2 --> J[Assessment + Learning Report]
```

<div align="center">
  <img src="https://img.shields.io/badge/Qwen_2.5-111827?style=flat-square" alt="Qwen 2.5" />
  <img src="https://img.shields.io/badge/Qwen--VL-111827?style=flat-square" alt="Qwen-VL" />
  <img src="https://img.shields.io/badge/DeepSeek-4D6BFF?style=flat-square" alt="DeepSeek" />
  <img src="https://img.shields.io/badge/Kolors-8B5CF6?style=flat-square" alt="Kolors" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/RAG-0EA5E9?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/SSE-10B981?style=flat-square" alt="Server-Sent Events" />
</div>

<br />

### Humanoid Motion Intelligence Pipeline

> An end-to-end, simulation-first workflow that transforms human motion into validated humanoid trajectories and motion-imitation policies.

<div align="center">
  <img src="./assets/robotics-pipeline.svg" width="100%" alt="Humanoid motion intelligence pipeline" />
</div>

The work is organized as one continuous engineering pipeline rather than a collection of isolated robotics experiments:

- parse human skeletons, frame rates, coordinate systems, root motion, and quaternion conventions;
- retarget full-body motion through **GMR / inverse kinematics** to an **Omni 29-DoF humanoid**;
- verify joint order, limits, continuity, contacts, root semantics, and visual fidelity in **MuJoCo** and **Blender**;
- package validated motion data for **Isaac Lab** and **UniLab**;
- train motion-imitation policies with **PPO / DeepMimic-style objectives**;
- validate checkpoints, observation contracts, ONNX exports, and Sim2Sim boundaries before deployment.

<div align="center">
  <img src="https://img.shields.io/badge/Omni-29_DoF-20C997?style=flat-square" alt="Omni 29 DoF" />
  <img src="https://img.shields.io/badge/MuJoCo-111827?style=flat-square" alt="MuJoCo" />
  <img src="https://img.shields.io/badge/Isaac_Lab-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Lab" />
  <img src="https://img.shields.io/badge/UniLab-0EA5E9?style=flat-square" alt="UniLab" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/PPO-7C5CFC?style=flat-square" alt="PPO" />
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX" />
</div>

---

## Competitions

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏆 “Youth Innovation Beijing” 2026 “Challenge Cup”</h3>
      <p><b>Capital College Students Entrepreneurship Plan Competition</b></p>
      <p><code>Participant · 2026</code></p>
      <p>Developed <b>PoetryEduAgent</b> as a competition-oriented AI education system combining multi-agent collaboration, generative imagery, independent content review, visual review, and learning assessment.</p>
      <a href="https://www.bjyouth.gov.cn/news/workDynamics/815476140257349.html">Official event page →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 2026 World Humanoid Robot Games</h3>
      <p><b>Second Edition · Beijing</b></p>
      <p><code>Participant · 2026</code></p>
      <p>Worked on humanoid motion intelligence, including full-body motion retargeting, visual acceptance, trajectory preparation, and motion-imitation research for robot performance.</p>
      <a href="https://www.whrgoc.com/">Official event website →</a>
    </td>
  </tr>
</table>

---

## Technology Map

| Area | Tools & Methods |
| --- | --- |
| **AI & Agents** | Python · Qwen · DeepSeek · RAG · multi-agent orchestration · prompt engineering · multimodal review |
| **Generative AI** | Kolors · SDXL · LoRA · structured prompting · image generation · visual quality control |
| **Robotics & RL** | GMR · inverse kinematics · MuJoCo · Isaac Lab · UniLab · PPO · RSL-RL · motion imitation |
| **Backend & Data** | FastAPI · Pydantic · SQLite · REST APIs · SSE · event persistence |
| **Engineering & Visualization** | PyTorch · ONNX · Blender · Linux · Docker · Git · FFmpeg |

## Current Focus

```text
01  Reliable multi-agent workflows with explicit review and correction boundaries
02  Generative AI for personalized, evidence-aware learning experiences
03  Long-horizon and multi-character humanoid motion imitation
04  Simulation-first validation from motion data to deployable robot policies
```

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Building intelligence that can be generated, reviewed, simulated, and verified" />
</div>
