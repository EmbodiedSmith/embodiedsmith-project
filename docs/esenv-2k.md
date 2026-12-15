# ESEnv-2k

Built with the EmbodiedSmith environment generation pipeline, **ESEnv-2k** provides simulation environments for training and evaluating general-purpose embodied agents. The current release includes **200 USDZ variants across 20 indoor environments**, with **2,000 scene variants** planned for the full release. It spans homes, offices, classrooms, commercial spaces, warehouses, and industrial workplaces, including environments for deformable-object manipulation and fluid interaction.

The collection supports fixed-base single-arm robots, dual-arm robots, and mobile manipulators across skills such as pick-and-place, object organization, tool use, deformable-object manipulation, and liquid handling. Variation in scenes, assets, layouts, robot configurations, and physical interactions supports large-scale post-training and evaluation on unseen scenes, object combinations, and task conditions.

<p align="center">
  <a href="https://github.com/EmbodiedSmith/embodiedsmith-project/releases/tag/demos-v1"><img alt="Watch scene demos" src="https://img.shields.io/badge/Watch-Scene%20Demos-334155?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#scene-walkthroughs"><img src="https://raw.githubusercontent.com/EmbodiedSmith/embodiedsmith-project/media/scene-walkthroughs.jpg" width="900" alt="Isaac Sim previews of a home, retail store, café, restaurant, office and library, and kitchen"></a>
</p>

## Data Access

The variants are available as standalone USDZ packages and were checked for gravity stability in Isaac Sim 6.0.1. The dataset requires access from the ES-Lab organization.

[Project Page](https://embodiedsmith.github.io/esenv-2k/) · [Browse the dataset](https://huggingface.co/datasets/ES-Lab/ESEnv-2k/tree/main)

## Release Roadmap

**200 / 2,000 scene variants released (10%)**

<img src="https://raw.githubusercontent.com/EmbodiedSmith/embodiedsmith-project/media/release-progress-200-of-2000.png" width="560" height="11" alt="Release progress: 200 of 2,000 scene variants (10%)">

- [x] **Initial release.** Make 200 USDZ variants across 20 environments available on Hugging Face. **December 15, 2026**
- [ ] **Full release.** Make all 2,000 scene variants available. **January 19, 2027**

## Scene Walkthroughs

| Environment | Route | Video |
| --- | --- | --- |
| Home | Living room to study | [MP4 · 15 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/home_living_to_study.mp4) |
| Retail | Sales floor to packing area | [MP4 · 19 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/retail_sales_to_packing.mp4) |
| Café | Bar to seating area | [MP4 · 15 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/cafe_bar_to_seating.mp4) |
| Restaurant | Dining area to kitchen | [MP4 · 17 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/restaurant_dining_to_kitchen.mp4) |
| Office and library | Reading area to archive | [MP4 · 17 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/office_reading_to_archive.mp4) |
| Kitchen | Preparation counter to sink | [MP4 · 14 s](https://github.com/EmbodiedSmith/embodiedsmith-project/releases/download/demos-v1/kitchen_counter_and_sink.mp4) |

## Usage

Open a USDZ file in Isaac Sim 6.0.1. Use the scene as a starting point for your evaluation tasks.
