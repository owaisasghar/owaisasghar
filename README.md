# Hi, I'm Awais Asghar

AI engineer working on **computer vision, edge AI and LLM applications**. I build real-time perception systems that run on small hardware (NVIDIA Jetson, Raspberry Pi 5 + Hailo-8), and I publish open-source projects with reproducible, benchmarked results.

[Portfolio](https://owaisasghar.github.io) · [LinkedIn](https://www.linkedin.com/in/awais-asghar-9b9b27175/) · [Hugging Face](https://huggingface.co/uwaisasghar)

## Selected projects

| Project | What it does | Result |
|---|---|---|
| [Language-guided multi-camera perception](https://github.com/owaisasghar/language-guided-edge-perception) | Search a camera network in plain language ("find all white SUVs"): open-vocabulary detection, per-camera tracking, cross-camera identity linking | 8 × 1080p streams at 10 FPS on one 8 GB laptop GPU; cross-camera IDF1 0.141 → 0.240 |
| [Edge detector benchmark](https://github.com/owaisasghar/edge-detector-benchmark) | Latency, power and accuracy of the RF-DETR aerial detector across ONNX Runtime and TensorRT, CPU to GPU | TensorRT FP16: 3.3 ms / 298 FPS on a laptop GPU, 3.7× faster than CUDA FP32 |
| [Aerial vehicle detection, tracking and speed](https://github.com/owaisasghar/aerial-vehicle-detection-rfdetr) | RF-DETR fine-tuned on 28k drone images, sliced inference, ByteTrack, calibrated km/h | mAP@50 91.8% on a held-out test set |
| [UAV crowd counting and tracking](https://github.com/owaisasghar/uav-crowd-counting) | P2PNet vs UAV-Dot under the official DroneCrowd protocol, with multi-person tracking | 3.9× faster at equal F1; unique-person count error 32% → 10% |
| [SparseSwin reproduction](https://github.com/owaisasghar/SparseSwin) | Sparse vision transformer (Neurocomputing 2024) reproduced in PyTorch, extended to COCO | 96.3% CIFAR-10 (paper 97.4%) |
| [Tool-using agent framework](https://github.com/owaisasghar/smart-llm-agents) | Async LLM agents with planning, memory and tools | Python |

## What I work with

- **Computer vision:** detection, multi-object tracking, Re-ID, segmentation, crowd counting, OCR (YOLO, RF-DETR, Grounding DINO, SegFormer, CLIP, OpenCV)
- **Edge deployment:** TensorRT, ONNX, CUDA, FP16, Jetson Orin/Nano, Raspberry Pi 5 + Hailo-8, Edge Impulse
- **LLMs and agents:** LangChain, LangGraph, RAG, tool-using agents, OCR + LLM automation
- **Robotics and drones:** PX4, ROS 2, Gazebo
- **Languages and tools:** Python, C++, SQL, PyTorch, FastAPI, Docker, Git, Linux

## Background

B.S. Electrical Engineering, NUST (Islamabad). Three years of defense-technology R&D at Blitzkrieg Defense Solutions (drones, remote weapon stations, surveillance), plus freelance computer vision work. Details of that work are limited by NDA.

I'm open to AI, computer vision and edge AI roles. The best way to reach me is through LinkedIn.
