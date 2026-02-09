# 🕳️ Pothole Detection System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white&style=for-the-badge)
![YOLOv12s](https://img.shields.io/badge/YOLOv12s-Detection-red?logo=pytorch&style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-WebUI-green?logo=streamlit&style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**🚀 An intelligent deep learning system for automatic pothole detection in road infrastructure**

[🎯 Features](#-features) • [📦 Installation](#-installation) • [🎬 Usage](#-usage-guide) • [🤖 Model Info](#-model-information) • [🤝 Contributing](#-contributing)

</div>

---

## 🎯 Overview

This project implements a state-of-the-art **YOLOv12s-based pothole detection system** with a sleek **Streamlit web interface** for real-time inspection of road conditions. Perfect for municipalities, road maintenance departments, and infrastructure management organizations seeking automated damage assessment and maintenance planning.

**Key Highlights:**
- ⚡ **10x+ faster** with GPU acceleration
- 🎯 **High accuracy** with YOLOv12s model
- 🖼️ **Image & Video support** with real-time processing
- 🎛️ **Customizable settings** for precision/recall tuning
- 🌐 **User-friendly web interface** with Streamlit

---

## 📋 Table of Contents

- [🎯 Features](#-features)
- [🛠 Tech Stack](#-tech-stack)
- [📁 Project Structure](#-project-structure)
- [📦 Requirements](#-requirements)
- [🚀 Installation](#-installation)
- [⚡ GPU Setup (Optional)](#-gpu-setup-optional)
- [🚀 Quick Start](#-quick-start)
- [📖 Usage Guide](#-usage-guide)
- [🤖 Model Information](#-model-information)
- [🏋️ Model Training](#-model-training)
- [🔧 Troubleshooting](#-troubleshooting)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🖼️ Image Detection
✅ Upload images for instant pothole detection  
✅ Bounding box visualization  
✅ Confidence score display  
✅ Batch processing support  
✅ Multiple format support (JPG, PNG, BMP)

</td>
<td width="50%">

### 🎬 Video Detection  
✅ Real-time frame-by-frame analysis  
✅ Progress monitoring  
✅ Adjustable frame limits  
✅ Downloadable output video  
✅ Performance metrics & statistics

</td>
</tr>
<tr>
<td width="50%">

### ⚡ GPU Acceleration
✅ CUDA support for 10x+ speedup  
✅ CPU fallback support  
✅ FP16 precision mode  
✅ Device auto-detection  
✅ Memory optimization

</td>
<td width="50%">

### 🎛️ Advanced Controls
✅ Confidence threshold (0.01-1.0)  
✅ IoU threshold customization  
✅ Dynamic model selection  
✅ Device switching (CPU/GPU)  
✅ Real-time adjustments

</td>
</tr>
</table>

---

## 🛠 Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Model** | YOLOv12s | Latest |
| **Framework** | Ultralytics | >= 8.4.8 |
| **Deep Learning** | PyTorch | >= 2.0.0 |
| **Web Interface** | Streamlit | >= 1.53.1 |
| **Image Processing** | OpenCV & Pillow | Latest |
| **GPU Support** | CUDA & cuDNN | 11.8+ |
| **Language** | Python | 3.10+ |

---

## 📁 Project Structure

```
pothole-detection-system/
├── 📄 app.py                      # Streamlit web application (main UI)
├── 🚀 main.py                     # Application launcher
├── 🤖 best.pt                     # Pre-trained YOLOv12s weights (~50MB)
├── 📓 Pothole_Detection.ipynb     # Jupyter notebook (training & analysis)
├── 📖 process.md                  # Detailed training documentation
├── 📋 requirements.txt            # Python dependencies
├── 🔧 pyproject.toml              # Project configuration
├── 📊 README.md                   # This file
├── .gitignore                     # Git ignore rules
├── .python-version                # Python version specification
├── uv.lock                        # Dependency lock file
└── 📁 report and slide/           # Research reports & presentations
```

---

## 📦 Requirements

### System Requirements
- **Python**: 3.10 or higher
- **OS**: Windows 10+, macOS 10.14+, or Linux
- **RAM**: 4GB minimum (8GB+ recommended for videos)
- **Storage**: 500MB+ for model weights
- **GPU** (Optional): NVIDIA GPU with CUDA compute capability 3.5+

### Python Dependencies
```
ultralytics>=8.4.8      # YOLO implementation
streamlit>=1.53.1       # Web interface
opencv-python>=4.13.0.90 # Image/video processing
numpy>=2.2.6            # Numerical operations
pillow>=12.1.0          # Image manipulation
torch>=2.0.0            # Deep learning framework
torchvision>=0.15.0     # Vision utilities
torchaudio>=2.0.0       # Audio processing
matplotlib>=3.7.0       # Visualization
pandas>=2.0.0           # Data processing
scipy>=1.10.0           # Scientific computing
jupyter>=1.0.0          # Notebook support (optional)
```

---

## 🚀 Installation

### ✅ Step 1: Clone the Repository

```bash
git clone git@github.com:Seakty/Pothole-Detection-System.git
cd pothole-detection-system
```

### ✅ Step 2: Create Virtual Environment

#### Windows (PowerShell):
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

#### Windows (CMD):
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

#### macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### ✅ Step 3: Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install all requirements
pip install -r requirements.txt
```

### ✅ Step 4: Verify Installation

```python
python -c "import torch; import streamlit; import ultralytics; print('✅ All packages installed successfully!')"
```

**🎉 Installation complete!** You're ready to use the application.

---

## ⚡ GPU Setup (Optional)

### Why GPU? 🚀
- **10-50x faster** inference than CPU
- Real-time video processing capability
- Smooth experience with high-resolution images
- Production-ready performance

### Prerequisites
- NVIDIA GPU (RTX/GTX/Tesla series)
- NVIDIA drivers updated
- Display driver support

### 🔍 Check GPU Compatibility

```bash
nvidia-smi
```

Should show your GPU information. If not available, see [troubleshooting](#nvidia-smi-command-not-found).

### 📥 Installation Steps

#### Step 1: Download NVIDIA Drivers
- Visit: https://www.nvidia.com/Download/index.aspx
- Select your GPU model and OS
- Install latest drivers
- **Restart your computer**

#### Step 2: Install CUDA Toolkit

**Windows:**
1. Visit: https://developer.nvidia.com/cuda-downloads
2. Select: Windows, Windows 10/11, x86_64, exe(network) or exe(local)
3. Download and run installer
4. Choose "Express Installation"
5. Restart computer

**Linux:**
```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb
sudo dpkg -i cuda-keyring_1.0-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit
```

**macOS:**
```bash
brew install cuda
```

#### Step 3: Install PyTorch with CUDA

**For CUDA 11.8:**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

**For CUDA 12.1:**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

#### Step 4: Verify GPU Setup

```python
import torch
print(f"✅ CUDA Available: {torch.cuda.is_available()}")
print(f"✅ CUDA Version: {torch.version.cuda}")
print(f"✅ GPU Device: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None'}")
```

Expected output:
```
✅ CUDA Available: True
✅ CUDA Version: 11.8
✅ GPU Device: NVIDIA GeForce RTX 3060
```

---

## 🚀 Quick Start

### Launch the Application

**Option 1: Using main.py**
```bash
python main.py
```

**Option 2: Direct Streamlit**
```bash
streamlit run app.py
```

**Option 3: Custom Port**
```bash
streamlit run app.py --server.port=8502
```

🌐 **Opens at:** `http://localhost:8501`

---

## 📖 Usage Guide

### 🖼️ Image Detection Workflow

1. **Activate Virtual Environment** (if not already)
   ```bash
   # Windows
   .\venv\Scripts\Activate.ps1
   
   # Linux/macOS
   source venv/bin/activate
   ```

2. **Start Application**
   ```bash
   python main.py
   ```

3. **Upload Image**
   - Click "Browse files" button in main area
   - Select JPG, PNG, or BMP image
   - Image should be 640×640 or larger for best results

4. **Adjust Settings** (Optional)
   - **Confidence**: 0.01-1.0 (default: 0.25)
   - **IoU**: 0.01-1.0 (default: 0.45)
   - **FP16**: Toggle for faster inference
   - **Device**: auto/cpu/cuda:0

5. **View Results**
   - Bounding boxes show detected potholes
   - Confidence scores displayed
   - Download annotated image

### 🎬 Video Detection Workflow

1. **Upload Video**
   - Supported formats: MP4, AVI, MOV
   - Recommended: 720p or higher resolution
   - 30 FPS or higher recommended

2. **Configure**
   - Set max frames (0 = process all)
   - Adjust confidence threshold
   - Select device (GPU recommended)

3. **Process**
   - Progress bar shows processing status
   - Real-time detection visualization
   - Processing time varies by resolution and frames

4. **Download**
   - Annotated video available for download
   - Contains bounding boxes and labels

### 🎛️ Advanced Settings Guide

| Setting | Range | Default | Effect |
|---------|-------|---------|--------|
| **Confidence** | 0.01 - 1.0 | 0.25 | Lower = more detections, more false positives |
| **IoU** | 0.01 - 1.0 | 0.45 | Higher = stricter duplicate filtering |
| **FP16** | On/Off | On | Faster inference, slight accuracy loss |
| **Device** | auto/cpu/cuda | auto | GPU for speed, CPU for compatibility |
| **Max Frames** | 0-∞ | 0 | Video frame limit (0 = unlimited) |

**📊 Recommended Settings:**
- **High Accuracy**: Confidence 0.5, IoU 0.5, FP16 off
- **Balanced**: Confidence 0.25, IoU 0.45, FP16 on
- **Fast Processing**: Confidence 0.1, IoU 0.3, FP16 on, Max frames 100

---

## 🤖 Model Information

### Architecture Details
| Aspect | Details |
|--------|---------|
| **Model Name** | YOLOv12s (Small) |
| **Input Shape** | 640×640 pixels |
| **Classes** | 1 (Pothole) |
| **Framework** | PyTorch 2.0+ |
| **Model Size** | ~45-50 MB |
| **Inference Speed** | ~2.5ms (GPU), ~50ms (CPU) |

### Training Configuration
| Parameter | Value |
|-----------|-------|
| **Epochs** | 60 |
| **Batch Size** | 16 |
| **Learning Rate** | 0.001 |
| **Optimizer** | AdamW |
| **Early Stopping** | 15 epochs patience |
| **Augmentation** | Mosaic, mixup, rotation |

### Model Performance
- **mAP@0.5**: High precision detection
- **Inference**: Real-time on GPU, near-realtime on CPU
- **Device Memory**: 2-4GB (GPU), minimal (CPU)

---

## 🏋️ Model Training

### Dataset Preparation

1. **Organize Dataset Structure:**
```
dataset/
├── train/
│   ├── images/    # Training images
│   └── labels/    # YOLO format annotations
├── val/
│   ├── images/    # Validation images
│   └── labels/    # YOLO format annotations
└── test/
    ├── images/    # Test images
    └── labels/    # YOLO format annotations
```

2. **Create dataset.yaml:**
```yaml
path: /absolute/path/to/dataset
train: train/images
val: val/images
test: test/images

nc: 1
names: ['Pothole']
```

3. **Training Code:**
```python
from ultralytics import YOLO

# Load pretrained model
model = YOLO('yolov12s.pt')

# Train
results = model.train(
    data='dataset.yaml',
    epochs=60,
    imgsz=640,
    batch=16,
    patience=15,
    device=0,  # GPU device
    project='runs/detect',
    name='pothole_detector'
)

# Validate
metrics = model.val()

# Predict
results = model.predict(
    source='test_image.jpg',
    conf=0.25,
    iou=0.45
)
```

📚 **detailed training guide:** See [process.md](process.md) and [Pothole_Detection.ipynb](Pothole_Detection.ipynb)

---

## 🔧 Troubleshooting

### ❌ ModuleNotFoundError: No module named 'streamlit'

**Solution:**
```bash
# Ensure virtual environment is activated
.\venv\Scripts\Activate.ps1  # Windows
source venv/bin/activate      # Linux/macOS

# Install requirements
pip install streamlit -r requirements.txt
```

### ❌ CUDA out of memory (OOM)

**Solutions:**
1. Lower confidence/IoU values
2. Enable FP16 precision in sidebar
3. Set max frames limit for videos
4. Reduce input image resolution
5. Use CPU device instead

```python
# Monitor CUDA memory
import torch
torch.cuda.empty_cache()
print(torch.cuda.memory_allocated() / 1024**2, "MB")
```

### ❌ best.pt not found

**Solution:**
```bash
# Verify file exists
ls -la best.pt  # Linux/macOS
dir best.pt     # Windows PowerShell

# Check path in sidebar matches actual location
# Should be in same directory as app.py
```

### ❌ Port 8501 already in use

**Solution:**
```bash
# Use different port
streamlit run app.py --server.port=8502

# Or kill existing process
# Windows: Use Task Manager or:
Get-Process | Where-Object {$_.ProcessName -eq "python"} | Stop-Process
```

### ❌ Slow performance

**Solutions:**
```
1. ✅ Enable GPU acceleration (switch to "cuda:0")
2. ✅ Enable FP16 precision
3. ✅ Reduce video frame count (Max frames setting)
4. ✅ Lower image resolution
5. ✅ Close other applications
6. ✅ Check CUDA availability
```

### ❌ NVIDIA drivers not found / nvidia-smi command not found

**Solutions:**
1. **Windows:**
   - Download from: https://www.nvidia.com/Download/index.aspx
   - Restart computer after installation

2. **Linux:**
   ```bash
   sudo apt install nvidia-driver-525  # or latest version
   sudo reboot
   ```

3. **Verify installation:**
   ```bash
   nvidia-smi  # Should show GPU info
   ```

### ❌ torch.cuda.is_available() returns False

**Troubleshooting:**
```python
# Check PyTorch build
import torch
print(torch.__version__)
print(torch.cuda.is_available())
print(torch.backends.cudnn.enabled)

# Reinstall PyTorch with CUDA
pip uninstall torch torchvision torchaudio
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### ❌ Video export fails

**Solutions:**
```bash
# Install ffmpeg
# Windows:
choco install ffmpeg

# Linux:
sudo apt-get install ffmpeg

# macOS:
brew install ffmpeg
```

---

## 💡 Performance Tips

| Scenario | Recommendation |
|----------|----------------|
| **Real-time Processing** | Use GPU, enable FP16, lower resolution |
| **High Accuracy** | High confidence threshold, disable FP16 |
| **Batch Processing** | Limit max frames, use GPU |
| **Limited VRAM** | Use CPU, enable FP16, lower batch size |
| **Production** | GPU + FP16 + confidence > 0.3 |

---

## 📊 Statistics & Metrics

<div align="center">

| Metric | Value |
|--------|-------|
| **Model Type** | YOLOv12s |
| **Classes** | 1 (Pothole) |
| **Input Resolution** | 640×640 |
| **Model Size** | ~50MB |
| **Framework** | PyTorch 2.0+ |
| **Python Version** | 3.10+ |
| **GPU Speedup** | 10-50x |
| **CPU Inference** | ~50ms |
| **GPU Inference** | ~2.5ms |

</div>

---

## 🤝 Contributing

We welcome contributions! Here's how to help:

### 🔄 Contribution Steps

1. **Fork the Repository**
   ```bash
   # Click "Fork" on GitHub
   ```

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Pothole-Detection-System.git
   cd Pothole-Detection-System
   ```

3. **Create Feature Branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

4. **Make Changes**
   - Improve code quality
   - Add features
   - Fix bugs

5. **Commit Changes**
   ```bash
   git commit -m 'Add amazing feature ✨'
   ```

6. **Push to Branch**
   ```bash
   git push origin feature/amazing-feature
   ```

7. **Open Pull Request**
   - Describe changes clearly
   - Reference related issues

### 🎯 Areas for Contribution
- 🎯 Improve model accuracy
- 🚀 Optimize performance
- 🐛 Bug fixes & error handling
- 📝 Documentation improvements
- 🎨 UI/UX enhancements
- 🧪 Unit tests
- 📊 Analysis tools

### 📋 Contribution Guidelines
- Write clean, documented code
- Follow PEP 8 style guide
- Add comments for complex logic
- Test thoroughly
- Update README if needed

---

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Seakty

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions...
```

---

## 🙏 Acknowledgments

We extend our gratitude to:

- **Ultralytics** - For the amazing YOLOv12s framework
- **Streamlit** - For the intuitive web framework
- **PyTorch** - For deep learning capabilities
- **OpenCV** - For computer vision tools
- **Community** - For feedback and contributions
- **Team Member** - For being a part for this project to get the result

---

## 📞 Support & Contact

### 🐛 Report Issues
- **GitHub Issues:** [Create an issue](https://github.com/Seakty/Pothole-Detection-System/issues)
- Include error messages, screenshots, and steps to reproduce

### 💬 Discussions
- **GitHub Discussions:** [Join the discussion](https://github.com/Seakty/Pothole-Detection-System/discussions)
- Ask questions, share ideas, showcase projects

### 📧 Direct Contact
- Report critical bugs or security issues privately
- Feature requests and suggestions welcome

---

## 📈 Roadmap

- [ ] Multi-class detection (pothole severity classification)
- [ ] Mobile app deployment
- [ ] Real-time dashboard for municipality management
- [ ] API endpoint for integration
- [ ] Advanced analytics & reporting
- [ ] Android/iOS app
- [ ] Cloud deployment guides

---

## 🎓 Citation

If you use this project in research, please cite:

```bibtex
@software{pothole_detection_2026,
  author = {Seakty},
  title = {Pothole Detection System using YOLOv12s},
  year = {2026},
  url = {https://github.com/Seakty/Pothole-Detection-System}
}
```

---

<div align="center">

## ⭐ Show Your Support

If this project helped you, please consider giving it a **star**! ⭐

Your support motivates further development and improvements.

---

### 🔗 Links

[GitHub Repository](https://github.com/Seakty/Pothole-Detection-System) • [Issues](https://github.com/Seakty/Pothole-Detection-System/issues) • [Discussions](https://github.com/Seakty/Pothole-Detection-System/discussions)

---

### 📝 Last Updated
**February 9, 2026** | Made with ❤️ for road infrastructure management

[⬆ Back to Top](#-pothole-detection-system)

</div>
