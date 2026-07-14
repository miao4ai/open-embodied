# Open-Embodied

> **The Runtime for Embodied Foundation Models**

Build embodied AI applications by connecting any foundation model to reusable robot skills through a unified runtime.

Open-Embodied is a lightweight Python library that standardizes how language models, vision-language models, robot policies, robotics frameworks, and simulators work together.

Instead of replacing existing robotics ecosystems, Open-Embodied sits between them.

It provides a common execution layer where planning, reasoning, perception, memory, and low-level control become modular components.

---

## 🚀 Why Open-Embodied?

The embodied AI ecosystem is evolving rapidly.

Today developers already have excellent building blocks:

- 🧠 Foundation Models (GPT, Claude, Gemini, Qwen, Llama...)
- 👁️ Vision-Language Models
- 🤖 Robot Policies (ACT, Diffusion Policy, OpenVLA...)
- ⚙️ Robotics Frameworks (LeRobot, ROS2...)
- 🌍 Simulators (Isaac Lab, MuJoCo, Webots...)

However, these systems rarely share a common execution interface.

Every robotics project ends up implementing its own planner, skill manager, runtime, and orchestration logic.

**Open-Embodied provides the missing runtime layer.**

Instead of replacing existing ecosystems, it connects them.

---

## 🏗 Architecture

```text
                    Human Goal
                         │
                         ▼
            Foundation Model (LLM / VLM)
                         │
                         ▼
            Open-Embodied Runtime
      Planning • Memory • Skills • Feedback
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      LeRobot         ROS2 APIs     Python APIs
          ▼              ▼              ▼
      Robot A        Robot B       Simulator
```

---

# ✨ Design Philosophy

Open-Embodied is built around four simple principles.

## 1. Foundation Model Agnostic

Choose the model that best fits your application.

Supported providers include:

- OpenAI
- Anthropic
- Ollama
- Gemini
- Qwen
- Llama

No vendor lock-in.

---

## 2. Robot Agnostic

Open-Embodied never assumes a specific robot platform.

Supported execution backends may include:

- LeRobot
- ROS2
- OpenVLA
- Isaac Lab
- MuJoCo
- Custom Robots

Every backend exposes the same Skill interface.

---

## 3. Skill-Centric

Everything is a Skill.

```python
PickObject()

Navigate()

OpenDoor()

AskHuman()

LeRobotPolicy()

PythonFunction()

ROSAction()
```

The planner only reasons about Skills.

It never depends on the implementation details underneath.

---

## 4. Modular by Default

Every component can be replaced independently.

```text
Planner

Memory

Perception

Execution

Feedback

Policy
```

Mix and match the components that best fit your robot.

---

# 📦 Installation

```bash
pip install open-embodied
```

---

# ⚡ Quick Start

```python
from open_embodied import Agent
from open_embodied.skills import Skill

agent = Agent()

agent.register(
    Skill(
        name="pick_up_trash",
        description="Pick up trash and throw it into the trash can."
    )
)

agent.chat(
    "Please clean the desk."
)
```

---

# 🔧 Example: Register a LeRobot Policy

```python
from open_embodied import Agent
from open_embodied.skills import LeRobotSkill

clean_skill = LeRobotSkill(
    name="clean_table",
    pretrained_path="your_policy",
)

agent = Agent(
    skills=[clean_skill]
)

agent.chat("Clean my desk.")
```

The planner doesn't know whether the skill comes from LeRobot, ROS2, or a custom Python function.

It simply executes Skills.

---

# 🧩 Runtime Architecture

```text
                   User Instruction
                          │
                          ▼
                 Foundation Model
                          │
                          ▼
               Open-Embodied Runtime
        ┌────────────┬──────────────┐
        ▼            ▼              ▼
    Planner      Memory       Skill Manager
                          │
                          ▼
                Unified Skill Interface
       ┌───────────┬──────────┬───────────┐
       ▼           ▼          ▼
   LeRobot      ROS2      Python API
       ▼           ▼          ▼
    Hardware   Simulator   External Tools
```

---

# 📁 Project Structure

```text
open-embodied/

├── open_embodied/
│
├── runtime/
│   ├── planner/
│   ├── execution/
│   ├── memory/
│   └── feedback/
│
├── skills/
│   ├── base.py
│   ├── python.py
│   ├── lerobot.py
│   ├── ros2.py
│   └── openvla.py
│
├── adapters/
│   ├── openai/
│   ├── anthropic/
│   ├── ollama/
│   └── gemini/
│
├── perception/
│
├── utils/
│
├── examples/
│
├── tests/
│
├── pyproject.toml
│
└── README.md
```

---

# 🔌 Unified Skill Interface

Every capability in Open-Embodied is represented as a Skill.

```python
class Skill:

    def execute(self, context):
        ...
```

Whether the implementation comes from:

- a LeRobot Policy
- a ROS2 Action
- a Python Function
- an HTTP API
- a Simulation

the planner always sees the exact same interface.

---

# 🎯 Core Components

| Module | Responsibility |
|---------|----------------|
| Runtime | Coordinates the complete execution pipeline |
| Planner | Converts natural language into executable tasks |
| Memory | Stores long-term and short-term context |
| Skill Manager | Registers and dispatches executable Skills |
| Perception | Processes camera, vision, and sensor inputs |
| Feedback Loop | Enables closed-loop reasoning during execution |
| Adapters | Connects LLMs, robot frameworks, and simulators |

---

# 🌱 Roadmap

## Phase 1 — Runtime Foundation

- [ ] Unified Skill Interface
- [ ] Python Skills
- [ ] LeRobot Adapter
- [ ] Local Tool Calling

---

## Phase 2 — Intelligent Runtime

- [ ] Memory System
- [ ] Multi-step Planning
- [ ] Closed-loop Feedback
- [ ] Multi-modal Context

---

## Phase 3 — Robotics Ecosystem

- [ ] ROS2 Adapter
- [ ] OpenVLA Adapter
- [ ] Isaac Lab Integration
- [ ] MuJoCo Integration

---

## Phase 4 — Distributed Embodied AI

- [ ] Multi-agent Collaboration
- [ ] Fleet Management
- [ ] Edge Deployment
- [ ] Cloud Runtime
- [ ] Distributed Skill Scheduling

---

# 🤝 Contributing

We welcome contributions from researchers, roboticists, and open-source developers.

Whether you're building:

- Robot Policies
- Skills
- Runtime Components
- Robot Adapters
- Foundation Model Connectors

we'd love to work together.

Feel free to:

- ⭐ Star the repository
- 🐛 Submit Issues
- 🔥 Open Pull Requests
- 💡 Share Ideas

---

# 📖 Vision

Open-Embodied does **not** compete with:

- robot frameworks
- robot policies
- foundation models
- simulators

Instead, it provides the runtime that allows them to work together through a unified Skill interface.

Our long-term vision is simple:

> **Build once. Run anywhere. Think with any model. Act through any robot.**

---

# 📜 License

Apache License 2.0

See the [LICENSE](LICENSE) file for details.
