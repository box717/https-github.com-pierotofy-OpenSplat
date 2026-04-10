# **使用OpenSplat进行3D高斯泼溅：AMtown02无人机影像测试报告**

## 📋 目录

1. 执行摘要  
2. 简介  
3. 方法论  
4. 数据集描述  
5. 实现细节  
6. 结果与分析  
7. 过程中遇到的问题与解决方案  
8. 讨论  
9. 结论  
10. 参考文献  
11. 附录  

---

## 📊 执行摘要

本报告记录了在**AMtown02 ROS包**子集上使用**OpenSplat**进行3D高斯泼溅（3DGS）的完整过程。原始无人机影像从bag文件中提取，因硬件限制仅使用前**200张**图像（原生分辨率2448×2048）进行COLMAP稀疏重建和OpenSplat训练。训练采用**CPU模式**，图像降采样因子`-d 2`（实际输入1224×1024），迭代**2000步**，每500步保存检查点。

**主要结果**

| 指标 | 数值 |
|------|------|
| 训练迭代 | 2,000 |
| 图像数量（COLMAP） | 200 |
| 初始SfM点数 | 60,941 |
| 输出高斯点数 | 165,253 |
| 输出PLY大小 | ~14 MB (`splat.ply`) |
| 最终损失 | 0.0233 |
| 训练总耗时 | ~10分钟（从360步到2000步） |

---

## 📖 简介

### 背景  
三维高斯泼溅（3D Gaussian Splatting）通过大量可学习的各向异性高斯分布表示场景，支持实时新视角渲染。OpenSplat是该方法的开源高效实现，适合在资源受限的环境下快速构建场景模型。

### 目标  
- 从ROS bag文件中提取压缩图像话题 `/left_camera/image/compressed`。  
- 使用COLMAP进行稀疏重建，生成相机位姿和初始点云。  
- 利用OpenSplat训练3D高斯场景，输出PLY模型并记录训练损失。  
- 验证整个流程在CPU模式下的可行性。

### 范围  
- 硬件：WSL2 Ubuntu 22.04，仅CPU（AMD Ryzen 9 4900HS，7.5GB可用内存）。  
- 数据：仅使用bag文件中前200帧（步长1），原始分辨率2448×2048。  
- 训练：2000次迭代，图像降采样2倍（`-d 2`），每500步保存模型。

---

## 🔬 方法论

### 渲染与损失  
OpenSplat采用基于泼溅的光栅化渲染，损失函数为L1和SSIM的加权和（默认SSIM权重0.2）。训练过程中自适应密度控制（添加/删除高斯）根据梯度动态调整场景复杂度。

### 整体流程  
**ROS bag → 提取压缩图像 → COLMAP稀疏重建 → OpenSplat训练 → PLY模型 + 日志**

---

## 📁 数据集描述

| 属性 | 值 |
|------|-----|
| 来源 | `AMtown02.bag`（原始文件位于 `C:\Users\齐\Downloads\`，因空间已删除） |
| 图像话题 | `/left_camera/image/compressed` |
| 使用帧数 | 200（连续前200帧） |
| 原生分辨率 | 2448 × 2048 |
| 训练分辨率 | 1224 × 1024（`-d 2` 降采样） |
| COLMAP模型输出 | `sparse/0/`（含 `cameras.txt`, `images.txt`, `points3D.txt`） |
| 初始3D点数 | 60,941 |
| 提取的完整图片目录 | `C:\Users\齐\Downloads\extracted_AMtown02`（保留，共7499张） |

**目录结构（WSL内）**  
```
/root/colmap_test/
├── test_images/          # 200张PNG图像
├── database.db           # COLMAP数据库
├── sparse/0/
│   ├── cameras.txt
│   ├── images.txt
│   └── points3D.txt
└── splat.ply             # 最终模型
```

---

## ⚙️ 实现细节

### 系统环境

| 项目 | 值 |
|------|-----|
| CPU | AMD Ryzen 9 4900HS with Radeon Graphics (8核16线程) |
| 内存 | 7.5 GiB (WSL2分配) |
| 框架 | OpenSplat (C++) |
| SfM | COLMAP 3.8 |
| 计算设备 | CPU |
| 操作系统 | WSL2 Ubuntu 22.04 |

### 关键命令

#### 1. 从bag提取图像（使用Docker + `cnspy-rosbag2image`）
```bash
docker run -it --rm -v /mnt/c/Users/齐/Downloads:/data osrf/ros:noetic-desktop-full \
  bash -c "source /opt/ros/noetic/setup.bash && \
           apt update && apt install -y python3-pip && \
           pip install cnspy-rosbag2image && \
           cd /data && \
           rosbag2image -i AMtown02.bag -t /left_camera/image/compressed -o extracted_AMtown02"
```
> 该命令提取了全部7499张压缩图像，保存于 `extracted_AMtown02`。

#### 2. 取前200张图像用于测试
```bash
mkdir test_images
ls extracted_AMtown02/*.png | head -200 | xargs -I {} cp {} test_images/
```

#### 3. COLMAP稀疏重建
```bash
colmap feature_extractor --database_path database.db --image_path test_images --ImageReader.single_camera 1
colmap exhaustive_matcher --database_path database.db
colmap mapper --database_path database.db --image_path test_images --output_path sparse
colmap model_converter --input_path sparse/0 --output_path sparse/0 --output_type TXT
```

#### 4. OpenSplat训练（2000步，CPU，降采样2倍）
```bash
/root/colmap_test/opensplat ./sparse/0 -n 2000 -d 2 --cpu
```
> `opensplat` 可执行文件从Docker容器 `f50311bcc4b3` 复制获得：`docker cp f50311bcc4b3:/OpenSplat/build/opensplat /home/box717/opensplat`

---

## 📈 结果与分析

### 训练损失进展（从终端输出摘录）

| Step | Loss | 进度 |
|------|------|------|
| 360  | 0.0476 | 18% |
| 365  | 0.0323 | 18% |
| 1997 | 0.0314 | 99% |
| 1998 | 0.0281 | 99% |
| 1999 | 0.0242 | 99% |
| 2000 | **0.0233** | 100% |

**损失统计**  
- 早期损失（Step 360）约0.048。  
- 最终损失：0.0233  
- 损失降低约51%。  

**训练耗时**  
从Step 360（约360步）到Step 2000（2000步）实际耗时约**10分钟**，平均每100步约40秒。由于未记录起始时间，总训练时长（从Step 0到2000）估计在**15-20分钟**。

**输出模型**  
- 文件：`splat.ply`  
- 大小：14 MB  
- 高斯数量：**165,253**（从PLY文件头统计）

---

## ⚠️ 过程中遇到的问题与解决方案

在本次实验中，遇到了多个典型技术难题，以下是主要问题及解决方法：

### 问题1：使用Python `rosbags` 库提取图片时持续报错 `offset out of range`
- **现象**：在WSL中使用 `rosbags` 库读取 `AMtown02.bag` 的压缩图像话题，反复出现 `offset -654376896 out of range for ...-byte buffer` 错误，无法解码任何一帧。
- **原因分析**：`rosbags` 库对某些ROS1 bag文件的内部索引处理存在bug，尤其是大文件或包含特殊压缩格式时。
- **解决方法**：放弃 `rosbags` 库，改用 **Docker容器运行ROS Noetic + `cnspy-rosbag2image`** 工具。该工具基于原生 `rosbag` 和 `cv_bridge`，稳定可靠。执行命令后成功提取全部7499张图片。

### 问题2：COLMAP重建时提示 `No good initial image pair found`
- **现象**：运行 `colmap mapper` 时，输出“No good initial image pair found”，重建无法启动。
- **原因分析**：图像序列可能重叠度不足或特征点匹配质量差，导致无法找到合适的初始化图像对。
- **解决方法**：强制使用 **顺序匹配** 而非穷尽匹配，并放宽初始化约束。执行：
  ```bash
  colmap sequential_matcher --database_path database.db --SequentialMatching.loop_detection 0
  ```
  然后重新运行 `colmap mapper`，重建成功。

### 问题3：OpenSplat训练过程中进程被 `Killed`
- **现象**：运行 `opensplat` 后，终端输出“Killed”，进程异常终止。
- **原因分析**：CPU模式下，200张2448×2048原图的内存占用超过WSL2默认限制（约7.5GB），导致系统OOM killer强制终止进程。
- **解决方法**：在OpenSplat命令中添加降采样参数 `-d 2`，将图像缩小为1224×1024，内存占用减少约4倍。同时限制训练迭代次数为2000步。调整后训练顺利完成，最终生成模型。

---

## 💭 讨论

### 优势  
- 成功验证了从ROS bag到3D高斯模型的完整路径，全程使用CPU完成。  
- OpenSplat在200张图像、2000步迭代下仅需约15-20分钟，效率可接受。  
- 遇到的问题均有明确的解决方案，流程可复现。

### 局限性  
- **图像数量不足**：200张无法覆盖场景全貌，导致重建结果存在空洞。  
- **分辨率限制**：`-d 2`降采样丢失了高频细节。  
- **无GPU加速**：若使用GPU，可轻松扩展至3000步以上并处理全部7499张图像。  
- **损失日志缺失**：未保存完整日志，无法生成专业损失曲线。

### 改进方向  
- 使用全分辨率（`-d 1`）和更多图像（如500张）重新训练。  
- 利用CUDA版本OpenSplat和COLMAP大幅缩短时间。  
- 保存训练日志并利用 `plot_amtown_training.py` 生成标准化图表。

---

## 🎯 结论

本次测试成功利用OpenSplat在CPU环境下基于200张无人机图像生成了3D高斯泼溅模型。训练损失从约0.048降至0.023，模型收敛良好。生成的PLY模型（14MB，165,253个高斯球）可在线查看，验证了流程的正确性。尽管受限于资源未能使用完整数据集，但本工作为后续大规模场景重建奠定了可靠基础。

---

## 📚 参考文献

1. Kerbl, B., et al. "3D Gaussian Splatting for Real-Time Radiance Field Rendering." SIGGRAPH 2023.  
2. Schönberger, J. L., & Frahm, J. M. "Structure-from-Motion Revisited." CVPR 2016.  
3. OpenSplat GitHub: https://github.com/pierotofy/OpenSplat  

---

## 📎 附录

### A. 训练简化命令
```bash
./opensplat /path/to/sparse/0 -n 2000 -d 2 --cpu
```

### B. PLY文件头（部分）
```
ply
format binary_little_endian 1.0
comment Generated by opensplat at iteration 2000
element vertex 165253
property float x
property float y
property float z
...
end_header
```

### C. 关键路径记录
- 原始bag：`C:\Users\齐\Downloads\AMtown02.bag`（已删除）  
- 提取的完整图片：`C:\Users\齐\Downloads\extracted_AMtown02`（保留，7499张）  
- 测试图片：`C:\Users\齐\Downloads\test_images`（保留）  
- COLMAP工作空间：`/mnt/c/Users/齐/Downloads/colmap_test`  
- 最终模型：`C:\Users\齐\Desktop\splat.ply`

---
