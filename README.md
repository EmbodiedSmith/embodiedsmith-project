<h1 align="center">EmbodiedSmith</h1>

<p align="center">
  Yikai Qin<sup>∗</sup>, Yifei Deng<sup>∗</sup>, Mingjian Liang<sup>∗</sup>, Wenxuan Song<sup>†,∗</sup>, Zepeng Lin<sup>∗</sup>, Zhiyi Jiang<sup>∗</sup>, Jiajun Fu, Qiao Sun, Huashuo Lei, Xicheng Gong, Jiayi Chen, Han Zhao, Shuanghao Bai, Pengxiang Ding, Pengwei Wang, and Haoang Li<sup>‡</sup>
</p>

<p align="center">
  <sup>∗</sup> Equal Contribution · <sup>†</sup> Project Lead · <sup>‡</sup> Corresponding Author
</p>

<p align="center">
  <img alt="Project Page" src="https://img.shields.io/badge/Project_Page-EmbodiedSmith-276749?logo=githubpages&amp;logoColor=white">
  <a href="https://arxiv.org/abs/2610.07969v1"><img alt="arXiv: 2610.07969v1" src="https://img.shields.io/badge/arXiv-2610.07969v1-B31B1B?logo=arxiv&amp;logoColor=white"></a>
  <a href="https://github.com/EmbodiedSmith/embodiedsmith-project"><img alt="GitHub: EmbodiedSmith" src="https://img.shields.io/badge/GitHub-EmbodiedSmith-181717?logo=github&amp;logoColor=white"></a>
  <a href="https://huggingface.co/datasets/ES-Lab/ESEnv-2k"><img alt="Hugging Face: ES-Env 2k" src="https://img.shields.io/badge/Hugging_Face-ES--Env_2k-FFD21E?logo=huggingface&amp;logoColor=white"></a>
  <img alt="License: To be announced" src="https://img.shields.io/badge/License-To_be_announced-356C82">
</p>

## News

- 🚀 **December 9, 2026:** The initial [ESEnv-2k release](https://huggingface.co/datasets/ES-Lab/ESEnv-2k) is available on Hugging Face with **210 USDZ scene variants**.

## About

EmbodiedSmith takes a task description and a robot configuration and builds a simulation scene around what the robot needs to do. It lays out work areas, retrieves or generates objects, and checks whether the robot can reach them. Scenes can include articulated furniture, deformable objects, and fluids.

EmbodiedSmith then plans and runs the task in simulation. In one evaluated task, a mobile robot opens a drawer, puts a notebook inside, closes the drawer, then moves to a tray and sets down a book. If a run fails, the system uses simulator feedback to revise the scene or the robot’s plan and try again. The success criteria stay the same across retries, and trajectories that pass the checks are saved as training demonstrations.

## Code

The public release of the EmbodiedSmith environment generation pipeline is planned. This repository will be the entry point for the code, documentation, and examples.

## Projects

| Project | Description | Links |
| --- | --- | --- |
| ESEnv-2k | 2,000 indoor simulation environments for training and evaluation | [Overview](#esenv-2k) · [Hugging Face](https://huggingface.co/datasets/ES-Lab/ESEnv-2k) |
| RoboMemArena v2 | Embodied-memory benchmark datasets and task configurations | [ModelScope tasks](https://www.modelscope.cn/datasets/oplisty/Robomemarena_v2/tree/master/tasks) |

## ESEnv-2k

Built with the EmbodiedSmith environment generation pipeline, **ESEnv-2k** is a collection of **2,000 simulation environments** for training and evaluating general-purpose embodied agents. It spans homes, offices, classrooms, commercial spaces, warehouses, and industrial workplaces, including environments for deformable-object manipulation and fluid interaction.

The collection supports fixed-base single-arm robots, dual-arm robots, and mobile manipulators across skills such as pick-and-place, object organization, tool use, deformable-object manipulation, and liquid handling. Variation in scenes, assets, layouts, robot configurations, and physical interactions supports large-scale post-training and evaluation on unseen scenes, object combinations, and task conditions.

<p align="center">
  <a href="https://github.com/EmbodiedSmith/embodiedsmith-project/releases/tag/demos-v1"><img alt="Watch scene demos" src="https://img.shields.io/badge/Watch-Scene%20Demos-334155?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#scene-walkthroughs"><img src="https://raw.githubusercontent.com/EmbodiedSmith/embodiedsmith-project/media/scene-walkthroughs.jpg" width="900" alt="Isaac Sim previews of a home, retail store, café, restaurant, office and library, and kitchen"></a>
</p>

### Data Access

The current Hugging Face release contains **210 USDZ scene variants**. Evaluation task YAML files and related configuration are available for **110 variants**, which were reloaded and checked under gravity in Isaac Sim 6.0.1. The dataset requires access from the ES-Lab organization.

[Browse the dataset](https://huggingface.co/datasets/ES-Lab/ESEnv-2k/tree/main)

### Release Roadmap

**210 / 2,000 environments released (10.5%)**

<img src="https://raw.githubusercontent.com/EmbodiedSmith/embodiedsmith-project/media/release-progress-210-of-2000.png" width="560" height="11" alt="Release progress: 210 of 2,000 environments (10.5%)">

- [x] **Initial release.** Make 210 USDZ scene variants available on Hugging Face.
- [ ] **Full release.** Make all 2,000 environments available.

### Scene Walkthroughs

| Environment | Route | Video |
| --- | --- | --- |
| Home | Living room to study | [MP4 · 15 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/home_living_to_study.mp4) |
| Retail | Sales floor to packing area | [MP4 · 19 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/retail_sales_to_packing.mp4) |
| Café | Bar to seating area | [MP4 · 15 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/cafe_bar_to_seating.mp4) |
| Restaurant | Dining area to kitchen | [MP4 · 17 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/restaurant_dining_to_kitchen.mp4) |
| Office and library | Reading area to archive | [MP4 · 17 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/office_reading_to_archive.mp4) |
| Kitchen | Preparation counter to sink | [MP4 · 14 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/kitchen_counter_and_sink.mp4) |

### Usage

Open a USDZ file in Isaac Sim 6.0.1. For evaluation, select the matching task YAML and use the accompanying evaluation runtime.
