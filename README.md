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

- [ ] Release the EmbodiedSmith environment generation code, documentation, and examples. **Release soon.**

## Datasets and Benchmark

| Project | Description | Links |
| --- | --- | --- |
| ESEnv-2k | 2,000 simulation environments for training and evaluation | [Project overview](docs/esenv-2k.md) |
| RoboMemArena v2 | Embodied memory benchmark datasets and task configurations | [Project overview](docs/robomemarena-v2.md) |
