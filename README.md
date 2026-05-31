# Airplane Detection Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![YOLOv11](https://img.shields.io/badge/YOLO-v11-green.svg)](https://github.com/ultralytics/ultralytics)

An AI-powered airplane and runway detection system built on YOLOv11, featuring automated training workflows, weather synthesis augmentation, and a real-time web interface for image/video detection.

一个基于 YOLOv11 的飞机与跑道目标检测项目，支持天气合成数据增强、自动化训练实验迭代，以及实时 Web 检测界面。

---

## Features

- **Real-time Detection** - Detect airplanes and runways in images and videos via a Flask web app
- **Weather Synthesis** - Automated data augmentation with weather effects (rain, fog, snow)
- **Multiple Training Experiments** - Baseline, CBAM, CIoU, Transformer, and custom architectures
- **Agent Workflow** - Automated experiment execution, evaluation, and strategy iteration
- **Video Stream Detection** - Real-time MJPEG streaming with progress overlay
- **Batch Processing** - Multi-file upload with parallel detection

## Project Structure

```
airplane/
├── app.py                          # Flask web application
├── train_baseline_yolo11.py        # Baseline YOLOv11 training
├── train_exp2_cbam.py              # CBAM attention experiment
├── train_exp3_ciou.py              # CIoU loss experiment
├── train_exp4_transformer.py       # Transformer experiment
├── train_exp5.py                   # Experiment 5
├── train_exp6_5.py                 # Experiment 6.5
├── step1_convert_labels.py         # Label conversion utility
├── step2_original_images.py        # Original image processing
├── step2_weather_synthesis.py      # Weather augmentation
├── step3_make_yaml.py              # Dataset YAML generator
├── tools_compute_anchors_exp6.py   # Anchor computation tool
├── evaluate_weather_and_test.py    # Weather evaluation & testing
├── evaluation_results.json         # Evaluation metrics
├── requirements.txt                # Python dependencies
├── LICENSE                         # MIT License
└── CONTRIBUTING.md                 # Contribution guidelines
```

## Quick Start

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/Wangbuxie1/airplane.git
cd airplane

# Create virtual environment
python -m venv .venv
.\.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run the Web App

```bash
python app.py
```

Access the detection interface at `http://localhost:5000`

### Training

```bash
# Baseline training
python train_baseline_yolo11.py

# CBAM attention experiment
python train_exp2_cbam.py

# CIoU loss experiment
python train_exp3_ciou.py
```

### Weather Augmentation

```bash
# Step 1: Convert labels
python step1_convert_labels.py

# Step 2: Apply weather synthesis
python step2_weather_synthesis.py

# Step 3: Generate dataset YAML
python step3_make_yaml.py
```

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Web interface |
| `/detect` | POST | Batch image/video detection |
| `/video_feed/<id>` | GET | Real-time video stream |
| `/detect_video_stream` | POST | Upload & stream video detection |
| `/detect_camera_stream` | POST | Camera RTSP stream detection |
| `/history` | GET | Detection history |
| `/stats` | GET | Processing statistics |
| `/reset` | POST | Clear uploaded files |

## Tech Stack

- **Detection**: YOLOv11 (Ultralytics)
- **Web Framework**: Flask
- **Image Processing**: OpenCV, Pillow
- **Data Augmentation**: Custom weather synthesis pipeline

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Roadmap

- [ ] Automated experiment report export (parameter-metrics comparison)
- [ ] Failed experiment auto-diagnosis
- [ ] Multi-model comparison dashboard (YOLOv11n/s/m/l)
- [ ] Docker containerization
- [ ] REST API documentation with Swagger
