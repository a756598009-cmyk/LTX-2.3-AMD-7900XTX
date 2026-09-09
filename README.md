# LTX-2.3 22B Distilled FP8 + Distilled LoRA 的 AMD Radeon RX 7900 XTX 完整部署方案

## 一、目标环境

本方案记录 AMD RX 7900 XTX 实际跑通环境。

```
GPU: AMD Radeon RX 7900 XTX
VRAM: 24560 MB (~24GB)
Arch: gfx1100
System: Windows
Backend: comfyui-rocm
Model: LTX-2.3 22B Distilled FP8
```

## 二、从零安装 ComfyUI ROCm

### 1. 创建目录

```
D:
cd D:\AI
```

### 2. Git 下载 comfyui-rocm

```
git clone https://github.com/rocm/comfyui-rocm.git

cd D:\AI\comfyui-rocm
```

### 3. 安装环境

```
install.bat
```

### 4. 更新

```
comfyui-rocm-updater.bat
```

### 5. 启动

```
comfyui-user.bat
```

浏览器：

```
http://127.0.0.1:8188
```

## 三、成功启动检查

```
Detected GPU: AMD Radeon RX 7900 XTX

Detected VRAM: 24560 MB (~24 GB)

AMD arch: gfx1100

Set vram state to: NORMAL_VRAM

Device:
cuda:0 AMD Radeon RX 7900 XTX : native

Starting server
```

## 四、模型下载

### 1. LTX-2.3 22B Distilled FP8 主模型

文件：

```
ltx-2.3-22b-distilled-fp8.safetensors
```

下载：

```
https://huggingface.co/Lightricks/LTX-2.3-fp8
```

放置：

```
D:\AI\comfyui-rocm\models\checkpoints\
```

### 2. LTX-2.3 Distilled LoRA

文件：

```
ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
```

放置：

```

下载：

[下载 ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors](https://huggingface.co/Comfy-Org/ltx-2.3/resolve/main/split_files/loras/ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors)
D:\AI\comfyui-rocm\models\loras\
```

### 3. Gemma 3 12B Text Encoder

文件：

```
gemma_3_12B_it_fp4_mixed.safetensors
```

放置：

```

下载：

[下载 gemma_3_12B_it_fp4_mixed.safetensors](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/text_encoders/gemma_3_12B_it_fp4_mixed.safetensors)
D:\AI\comfyui-rocm\models\text_encoders\
```

### 4. Gemma Abliterated LoRA

文件：

```
gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
```

放置：

```

下载：

[下载 gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/loras/gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors)
D:\AI\comfyui-rocm\models\loras\
```

### 5. LTX Spatial Upscaler

文件：

```
ltx-2.3-spatial-upscaler-x2-1.1.safetensors
```

放置：

```

下载：

[下载 ltx-2.3-spatial-upscaler-x2-1.1.safetensors](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-spatial-upscaler-x2-1.1.safetensors)
D:\AI\comfyui-rocm\models\latent_upscale_models\
```

### 6. LTX-2.3 IC-LoRA Union Control

文件：

```
ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors
```

官方模型：

```text
https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control/resolve/main/ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors
```

放置：

```
D:\AI\comfyui-rocm\models\loras\
```

### 7. MoGe 几何估计模型

文件：

```
moge_2_vitl_normal_fp16.safetensors
```

官方模型：

```text
https://huggingface.co/Comfy-Org/MoGe/resolve/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors
```

放置：

```
D:\AI\comfyui-rocm\models\geometry_estimation\
```


## 五、最终模型目录

```
models

├── checkpoints
│   └── ltx-2.3-22b-distilled-fp8.safetensors
│
├── loras
│   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
│   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
│
├── text_encoders
│   └── gemma_3_12B_it_fp4_mixed.safetensors
│
└── latent_upscale_models
    └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
```

## 六、自定义节点

```
custom_nodes

├── ComfyUI-Manager
├── CFZ-Caching
├── CFZ-SwitchMenu
└── ComfyUI-HFRemoteVae
```

## 七、ComfyUI Manager 缺依赖

```
"D:\AI\comfyui-rocm\python_env\python.exe" -m pip install -r "D:\AI\comfyui-rocm\manager_requirements.txt"
```

## 八、生成参数

```
Resolution:
768x432

Duration:
5 seconds

FPS:
20

VRAM:
NORMAL_VRAM
```

## 九、完整命令合集

```
D:
cd D:\AI

git clone https://github.com/rocm/comfyui-rocm.git

cd D:\AI\comfyui-rocm

install.bat

comfyui-rocm-updater.bat

comfyui-user.bat
```

## 十、部署流程

```
Git
 ↓
comfyui-rocm
 ↓
install.bat
 ↓
AMD ROCm环境
 ↓
ComfyUI
 ↓
安装节点
 ↓
下载模型
 ↓
放入models目录
 ↓
加载LTX-2.3工作流
 ↓
生成视频
```

## 十一、新增模型下载与存放位置

### 1. LTX-2.3 IC-LoRA Union Control

文件：

```text
ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors
```

下载：

[LTX-2.3 IC-LoRA Union Control](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control/resolve/main/ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors)

放置：

```text
D:\AI\comfyui-rocm\models\loras\
```

### 2. MoGe 几何估计模型

文件：

```text
moge_2_vitl_normal_fp16.safetensors
```

下载：

[MoGe](https://huggingface.co/Comfy-Org/MoGe/resolve/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors)

放置：

```text
D:\AI\comfyui-rocm\models\geometry_estimation\
```

这两个模型用于 **LTX-2.3 首帧 + 尾帧 + 参考视频** 工作流：

```text
参考视频
   ↓
MoGe
   ↓
Depth
   ↓
IC-LoRA Union Control
   ↓
LTX-2.3
```

## 十二、LTX-2.3 AMD 7900 XTX 整合包

提供已经整理好的整合包，适用于本方案的 AMD RX 7900 XTX + Windows 环境。

> **整合包下载：** [夸克网盘整合包](https://pan.quark.cn/s/4f5fe995b937?pwd=mATf)  
> **提取码：** `mATf`

整合包包含本方案所需的 ComfyUI ROCm 环境、相关工作流及模型目录结构，具体以整合包实际内容为准。
