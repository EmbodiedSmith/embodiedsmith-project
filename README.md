# ESEnv-2k

[Hugging Face Dataset](https://huggingface.co/datasets/ES-Lab/ESEnv-2k) · [Scene Walkthroughs](https://github.com/EmbodiedSmith/ESEnv-2k/releases/tag/demos-v1)

## About

Built with the EmbodiedSmith environment generation pipeline, **ESEnv-2k** is a collection of **2,000 simulation environments** for training and evaluating general-purpose embodied agents. It spans homes, offices, classrooms, commercial spaces, warehouses, and industrial workplaces, including environments for deformable-object manipulation and fluid interaction.

The collection supports fixed-base single-arm robots, dual-arm robots, and mobile manipulators across skills such as pick-and-place, object organization, tool use, deformable-object manipulation, and liquid handling. Variation in scenes, assets, layouts, robot configurations, and physical interactions supports large-scale post-training and evaluation on unseen scenes, object combinations, and task conditions.

## Data Access

The current Hugging Face release contains **210 USDZ scene variants**. Evaluation task YAML files and related configuration are available for **110 variants**, which were reloaded and checked under gravity in Isaac Sim 6.0.1. The dataset requires access from the ES-Lab organization.

[Browse the dataset](https://huggingface.co/datasets/ES-Lab/ESEnv-2k/tree/main) · [Evaluation configurations](https://huggingface.co/datasets/ES-Lab/ESEnv-2k/tree/main/scene_usdz_variants/tasks) · [Validation reports](https://huggingface.co/datasets/ES-Lab/ESEnv-2k/tree/main/scene_usdz_variants/reports/isaac)

## Scene Walkthroughs

| Environment | Route | Video |
| --- | --- | --- |
| Home | Living room to study | [MP4 · 15 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/home_living_to_study.mp4) |
| Retail | Sales floor to packing area | [MP4 · 19 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/retail_sales_to_packing.mp4) |
| Café | Bar to seating area | [MP4 · 15 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/cafe_bar_to_seating.mp4) |
| Restaurant | Dining area to kitchen | [MP4 · 17 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/restaurant_dining_to_kitchen.mp4) |
| Office and library | Reading area to archive | [MP4 · 17 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/office_reading_to_archive.mp4) |
| Kitchen | Preparation counter to sink | [MP4 · 14 s](https://github.com/EmbodiedSmith/ESEnv-2k/releases/download/demos-v1/kitchen_counter_and_sink.mp4) |

## Usage

Open a USDZ file in Isaac Sim 6.0.1. For evaluation, select the matching task YAML and use the accompanying evaluation runtime.
