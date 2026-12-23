
# Multimodal AI Agents for Embodied Intelligence

**Research Project | Harbin Institute of Technology, Shenzhen (HITSZ)**

**Supervisor:** Prof. Xiang Deng  
**Research Group:** iLearn  
**Researcher:** Yeasin Arafath

## Overview

This research explores how multimodal AI agents can help intelligent robotic systems understand their surroundings, interpret natural language instructions, plan tasks, and coordinate actions.

The proposed approach combines visual information and language-based instructions to help an agent understand a task and divide it into smaller steps. It also explores how multiple specialized agents can work together and how feedback from completed actions can be used to identify failures and update plans.

## Research Objectives

- Combine visual input and natural language instructions for scene and task understanding.
- Identify relevant objects, locations, and spatial relationships.
- Explore prompt-based and in-context learning for unfamiliar instructions.
- Break high-level tasks into smaller steps using hierarchical planning.
- Investigate communication and coordination between specialized agents.
- Use feedback to verify action outcomes and update plans when necessary.

## Proposed System Architecture

The proposed framework consists of five main stages:

1. **Multimodal Perception:** Understand images, sensor observations, and language instructions.
2. **Reasoning and Task Interpretation:** Interpret the user's goal and represent the task requirements.
3. **Hierarchical Planning and Coordination:** Divide tasks into subtasks and coordinate available agents.
4. **Robotic Execution:** Use available robotic skills and controllers to perform planned actions.
5. **Feedback and Verification:** Check action outcomes, detect failures, and update the plan.

## Research Methodology

The research will explore:

- Vision-language models for scene understanding and object grounding.
- Prompt-based and in-context learning strategies.
- Hierarchical task planning and mapping tasks to robotic skills.
- Single-agent and multi-agent coordination.
- Feedback-based action verification and recovery.
- Simulation-based experiments and comparative evaluation.

## Proposed Tools and Technologies

The proposal identifies the following tools and technologies for the planned research:

- Python
- PyTorch
- OpenCV
- ROS 2
- NVIDIA Isaac Sim or Gazebo
- Vision-language and vision-language-action models

*These are proposed tools; their actual use will depend on the research setup and available resources.*

## Current Progress

The initial research preparation includes:

- Identifying the research direction and formulating the problem statement.
- Preparing a preliminary modular system architecture.
- Identifying key research areas, including multimodal perception, task planning, and multi-agent collaboration.
- Reviewing relevant work, including RT-2 and OpenVLA.

The project is currently at the research preparation and preliminary design stage. Implementation, experimental evaluation, and real-world robot validation are planned future activities.

## Expected Outcomes

The project aims to develop and evaluate a modular multimodal embodied-agent framework. Its performance will be studied through task success, planning quality, adaptability, collaboration, efficiency, and failure recovery.

## Research Affiliation

**iLearn, Harbin Institute of Technology, Shenzhen**  
**Supervisor:** Prof. Xiang Deng

---

*This repository documents an ongoing research project. The proposed architecture and methodology may be refined as the research progresses.*
