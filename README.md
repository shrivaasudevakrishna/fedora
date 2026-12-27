# 🐧 Fedora Post-Install Setup Guide

A comprehensive guide to setting up a Fedora development environment with AI tools, Docker, and more.

> **🖥️ Target Hardware & Environment (`krishna@jarvis`)**
> - **OS:** Fedora Linux 45 (KDE Plasma 6.8.3, Wayland) - Kernel `7.3.6`
> - **CPU:** AMD Ryzen 5 5600G (6 Cores / 12 Threads @ 4.46 GHz)
> - **GPU:** NVIDIA GeForce RTX 4070 (12GB VRAM) + AMD Radeon Vega iGPU
> - **Memory:** 48GB DDR4 (`46.33 GiB` usable) + `8.00 GiB` zram Swap
> - **Storage:** 1TB Btrfs SSD (`928.93 GiB` total)

## 📋 Overview

This guide walks you through the complete setup of a Fedora system after installation. The setup includes:
- Repository configuration
- Development tools and utilities
- GPU driver setup
- Containerization with Docker
- AI model server (Ollama)
- Web UI for AI models
- IDE setup (VS Code)
- Local Image, Video, Music & TTS Generation (ComfyUI)

## 🛠️ Prerequisites

Before running the setup, ensure you have:
- Fedora 39+ installed (configured for Fedora 45)
- Internet connection
- Sudo privileges

## 🔧 Step-by-Step Setup

### 1. RPM Fusion Repository Setup

```bash
sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf group upgrade core
```

### 2. Install Development Tools

```bash
sudo dnf install -y gcc gcc-c++ make cmake vim git curl wget htop btop fastfetch moby-engine docker docker-compose python pip nodejs npm akmod-nvidia xorg-x11-drv-nvidia-cuda nvidia-vaapi-driver nvtop
sudo dnf swap -y ffmpeg-free ffmpeg --allowerasing
```

### 3. NVIDIA Driver post installation steps

⏳ Wait ~2–3 minutes for `akmod-nvidia` to finish compiling the kernel module (`modinfo -F version nvidia`), then **reboot** (`sudo reboot`) before continuing.
```bash
nvidia-smi
sudo dnf copr enable @ai-ml/nvidia-container-toolkit
sudo dnf install -y nvidia-container-toolkit nvidia-container-toolkit-selinux
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
sudo systemctl enable --now nvidia-persistenced
sudo systemctl enable --now fstrim.timer
nvtop
```

### 4. Docker Setup

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

### 5. Git Configuration

```bash
git config --global user.name krishna
git config --global user.email shrivaasudevakrishna@gmail.com
git config --list
ssh-keygen -t ed25519 -C "shrivaasudevakrishna@gmail.com"
cat /home/krishna/.ssh/id_ed25519.pub
```
copy the above command output to github ssh keys (Authentication & signing)
```bash
ssh -T git@github.com
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

### 6. uv Package Manager

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 7. Visual Studio Code Setup

```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc && echo -e "[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
autorefresh=1
type=rpm-md
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc" | sudo tee /etc/yum.repos.d/vscode.repo > /dev/null
sudo dnf install --refresh code
```

### 8. Ollama AI Model Server

```bash
curl -fsSL https://ollama.com/install.sh | sh
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo vim /etc/systemd/system/ollama.service.d/override.conf
```
Write below mentioned content into it
```txt
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_CONTEXT_LENGTH=32768"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_MAX_LOADED_MODELS=2"
Environment="OLLAMA_KEEP_ALIVE=30m"
```
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
curl http://localhost:11434
```
Set Persistent vm.swappiness=10
```bash
echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-ollama.conf
sudo sysctl --system
sudo swapoff -a && sudo swapon -a
```

### 9. Configure local AI Models

```bash
# local models
ollama pull embeddinggemma-2:440m
ollama pull gemma4:e4b
ollama pull qwen3.5:9b
ollama pull gemma4:12b
ollama pull qwen3.8:27b
cat << 'EOF' > ~/Modelfile.qwen38-16k
FROM qwen3.8:27b
PARAMETER num_ctx 16384
PARAMETER num_thread 6
EOF
ollama create qwen3.8-16k -f ~/Modelfile.qwen38-16k
rm ~/Modelfile.qwen38-16k
ollama rm qwen3.8:27b
ollama pull flint:40b
ollama pull inkling-2-mini:latest
cat << 'EOF' > ~/Modelfile.inkling-16k
FROM inkling-2-mini:latest
PARAMETER num_ctx 16384
EOF
ollama create inkling-2-mini-16k -f ~/Modelfile.inkling-16k
rm ~/Modelfile.inkling-16k
ollama rm inkling-2-mini:latest
```

### 10. Open WebUI Setup

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

**For local embedding model**
1. Open Admin Panel → Settings → Documents in Open WebUI (http://localhost:3000).
2. Change Embedding Model Engine from Default to Ollama.
3. Set the Ollama Base URL to http://host.docker.internal:11434.
4. Set Embedding Model to embeddinggemma-2:440m and click Save

**Update firewall for docker**
```bash
sudo firewall-cmd --zone=trusted --add-interface=docker0 --permanent
sudo firewall-cmd --reload
```
Access Open WebUI through http://localhost:3000

**Create SearXNG Config & Start Container**
Setup local Web Search in Open WebUI (SearXNG), running a local SearXNG container gives Open WebUI fast, private, zero-rate-limit web search across Google, Brave, DuckDuckGo, and GitHub without needing API keys.
Create a minimal config directory and start SearXNG with JSON output enabled (required by Open WebUI):
```bash
mkdir -p ~/.config/searxng
cat << 'EOF' > ~/.config/searxng/settings.yml
use_default_settings: true
server:
  secret_key: "jarvis-local-searxng-secret-key"
  limiter: false
search:
  formats:
    - html
    - json
EOF

docker run -d \
  --name searxng \
  -p 8081:8080 \
  -v ~/.config/searxng:/etc/searxng:Z \
  --restart always \
  docker.io/searxng/searxng:latest
```
(The `:Z` flag on the volume mount ensures Fedora 45 SELinux permits the container to read `settings.yml`.)

**Connect SearXNG to Open WebUI**
1. Open http://localhost:3000 → click your profile icon → Admin Panel → Settings → Web Search.
2. Toggle Web Search On.
3. Set Web Search Engine to `searxng`.
4. Set SearXNG Query URL to:
```text
http://host.docker.internal:8081/search?q=<query>
```
5. Click Save. You can now toggle the Web Search (globe icon) on in any chat to let models search live docs

### 11. OpenCode Setup

```bash
curl -fsSL https://opencode.ai/v2/install | bash
source ~/.bashrc
opencode --version
mkdir -p ~/.config/opencode
vim ~/.config/opencode/opencode.json
```
Write below mentioned content into it
```json
{
  "$schema": "https://opencode.ai",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (Local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "flint:40b": {
          "name": "Flint 40B-A2.5B (Primary Agentic Coder)",
          "tools": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        },
        "inkling-2-mini-16k": {
          "name": "Inkling 2 Mini 26B-A5B (16K Surgical Coder)",
          "tools": true,
          "limit": {
            "context": 16384,
            "output": 8192
          }
        },
        "gemma4:e4b": {
          "name": "Gemma 4 e4B (All-VRAM Chat & Vision)",
          "tools": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        },
        "gemma4:12b": {
          "name": "Gemma 4 12B (All-VRAM Chat & Vision)",
          "tools": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        },
        "qwen3.5:9b": {
          "name": "Qwen3.5 9B (Instant Subagents)",
          "tools": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        },
        "qwen3.8-16k": {
          "name": "Qwen3.8 27B (Deep Reasoning & Vision)",
          "tools": true,
          "limit": {
            "context": 16384,
            "output": 8192
          }
        }
      }
    }
  },
  "model": "ollama/flint:40b",
  "small_model": "ollama/qwen3.5:9b",
  "mcp": {
    "context7": {
      "type": "local",
      "command": ["npx", "-y", "@upstash/context7-mcp"],
      "enabled": true
    }
  }
}
```
Verify that it works by running below mentioned command in terminal & for vscode install opencode extension from sst
```bash
opencode
```

### 12. ComfyUI Setup (Image, Video + Audio, Music, & TTS)

**A. Deploy ComfyUI via Docker Compose**
`yanwk/comfyui-boot:cu130-slim-v2` runs ComfyUI under `/root/ComfyUI` with PyTorch, CUDA 13, Triton, and SageAttention pre-installed. The `:Z` volume suffixes ensure Fedora 45 SELinux permits read/write access.
```bash
docker rm -f comfyui 2>/dev/null
mkdir -p ~/comfyui/{models/{checkpoints,diffusion_models,unet,vae,text_encoders,loras,upscale_models,kokoro},output,input,custom_nodes,user/default/workflows,hf-hub,torch-hub}
cd ~/comfyui

cat << 'EOF' > ~/comfyui/docker-compose.yml
services:
  comfyui:
    image: yanwk/comfyui-boot:cu130-slim-v2
    container_name: comfyui
    restart: unless-stopped
    gpus: all
    ports:
      - "8188:8188"
    environment:
      - CLI_ARGS=--listen 0.0.0.0 --enable-cors-header --reserve-vram 1.5 --lowvram
      - PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
      - HF_XET_HIGH_PERFORMANCE=1
    volumes:
      - ./models:/root/ComfyUI/models:Z
      - ./output:/root/ComfyUI/output:Z
      - ./input:/root/ComfyUI/input:Z
      - ./custom_nodes:/root/ComfyUI/custom_nodes:Z
      - ./user:/root/ComfyUI/user:Z
      - ./hf-hub:/root/.cache/huggingface/hub:Z
      - ./torch-hub:/root/.cache/torch/hub:Z
EOF

docker compose up -d
```

**B. Download Complete Model Stack (12GB VRAM Optimized)**
* Install `huggingface_hub` on the host and take ownership of `~/comfyui` so your `krishna` user can create directories and save model files inside `models/`:
```bash
pip install -U huggingface_hub
sudo chown -R $USER:$USER ~/comfyui
```
* Every model below fits RTX 4070 12GB using FP8/INT8/Q4 weights while offloading text encoders and VAEs into your 48GB system RAM (`--lowvram`).
```bash
HF_XET_HIGH_PERFORMANCE=1 python3 - << 'EOF'
from huggingface_hub import hf_hub_download
import shutil, os

downloads = [
    # 1. IMAGE MODELS
    ("Comfy-Org/Flux-1-Dev", "flux1-dev-fp8.safetensors", "checkpoints"),
    ("Kijai/flux-fp8", "flux-vae-bf16.safetensors", "vae"),
    ("comfyanonymous/flux_text_encoders", "clip_l.safetensors", "text_encoders"),
    ("comfyanonymous/flux_text_encoders", "t5xxl_fp8_e4m3fn_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/z_image_turbo", "split_files/diffusion_models/z_image_turbo_bf16.safetensors", "diffusion_models"),
    ("Comfy-Org/z_image_turbo", "split_files/text_encoders/qwen_3_4b.safetensors", "text_encoders"),
    ("city96/Qwen-Image-gguf", "qwen-image-Q4_K_M.gguf", "unet"),
    ("Comfy-Org/Qwen-Image_ComfyUI", "split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/Qwen-Image_ComfyUI", "split_files/vae/qwen_image_vae.safetensors", "vae"),

    # 2. VIDEO MODELS (LTX-2 + Wan 2.2 5B)
    ("Kijai/LTXV2_comfy", "diffusion_models/ltx-2-19b-distilled_Q4_K_M.gguf", "unet"),
    ("Kijai/LTXV2_comfy", "VAE/LTX2_video_vae_bf16.safetensors", "vae"),
    ("Kijai/LTXV2_comfy", "VAE/LTX2_audio_vae_bf16.safetensors", "vae"),
    ("Kijai/LTXV2_comfy", "text_encoders/ltx-2-19b-embeddings_connector_distill_bf16.safetensors", "text_encoders"),
    ("Comfy-Org/ltx-2", "split_files/text_encoders/gemma_3_12B_it_fp4_mixed.safetensors", "text_encoders"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors", "diffusion_models"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/vae/wan2.2_vae.safetensors", "vae"),

    # 3. AUDIO / MUSIC / TTS (ACE-Step 1.5 + Kokoro-82M)
    ("Comfy-Org/ACE-Step-1.5", "checkpoints/ace_step_1.5_turbo_aio.safetensors", "checkpoints"),
    ("hexgrad/Kokoro-82M", "kokoro-v1_0.pth", "kokoro"),
    ("hexgrad/Kokoro-82M", "config.json", "kokoro"),

    # 4. IMAGE & VIDEO UPSCALERS
    ("Kim2091/UltraSharp", "4x-UltraSharp.pth", "upscale_models"),
    ("Kim2091/AnimeSharp", "4x-AnimeSharp.safetensors", "upscale_models"),
    ("ai-forever/Real-ESRGAN", "RealESRGAN_x2.pth", "upscale_models"),
]

base = os.path.expanduser("~/comfyui/models")
for repo, filename, subdir in downloads:
    dest_dir = os.path.join(base, subdir)
    os.makedirs(dest_dir, exist_ok=True)
    dest_file = os.path.join(dest_dir, os.path.basename(filename))
    if os.path.exists(dest_file):
        print(f"[SKIP] {dest_file}")
        continue
    print(f"[DOWN] {repo} -> {filename}")
    downloaded = hf_hub_download(repo_id=repo, filename=filename, local_dir=dest_dir)
    if downloaded != dest_file and os.path.exists(downloaded):
        shutil.move(downloaded, dest_file)
print("ALL DOWNLOADS COMPLETE!")
EOF

find ~/comfyui/models -type d -empty -delete
ln -sf ~/comfyui/models/vae/flux-vae-bf16.safetensors ~/comfyui/models/vae/ae.safetensors
```

**C. Install Custom Nodes**
1. Open http://localhost:8188 → click Manager → Custom Nodes Manager.
2. Install these four nodes:
	- ComfyUI-GGUF (city96) - loads `ltx-2-19b-distilled_Q4_K_M.gguf` and `qwen-image-Q4_K_M.gguf`.
	- ComfyUI-KJNodes (kijai) - VRAM management and LTX-2 helper nodes.
	- ComfyUI-VideoHelperSuite (Kosinkadink) - video/audio muxing and MP4 export.
	- ComfyUI-KokoroTTS - lightweight TTS narration on CPU/GPU.
3. Restart the container to load the nodes:
```bash
docker restart comfyui
```

### 13. System cleaner setup
```bash
vim ~/.local/bin/clean
```
Write below mentioned content into it
```bash
#!/bin/bash
# clean - Fedora system cleaner
# Usage: clean | clean --check

# --- --check : show only, don't delete ---
if [ "$1" == "--check" ]; then
  echo "=== What would be cleaned ==="
  echo ""
  echo "DNF cache:"
  du -sh /var/cache/dnf 2>/dev/null || echo "  (none)"
  echo ""
  echo "Journal logs:"
  journalctl --disk-usage
  echo ""
  echo "Thumbnails / Trash:"
  du -sh ~/.cache/thumbnails ~/.local/share/Trash 2>/dev/null || echo "  (none)"
  echo ""
  echo "UV cache:"
  du -sh ~/.cache/uv 2>/dev/null || echo "  (none)"
  echo ""
  echo "Flatpak unused:"
  flatpak uninstall --unused --dry-run 2>/dev/null || echo "  (none)"
  echo ""
  echo "Disk now:"
  df -h / | tail -1
  exit 0
fi

echo "🧹 Cleaning Fedora..."

# 1. DNF - orphaned packages + cache
echo "→ DNF autoremove + clean..."
sudo dnf autoremove -y
sudo dnf clean all

# 2. Journal logs - keep last 7 days, max 500M
echo "→ Cleaning journal logs..."
sudo journalctl --vacuum-time=7d --vacuum-size=500M

# 3. Flatpak unused runtimes
echo "→ Cleaning Flatpak..."
flatpak uninstall --unused -y 2>/dev/null

# 4. Caches
echo "→ Cleaning caches..."
uv cache clean 2>/dev/null
npm cache clean --force 2>/dev/null
rm -rf ~/.cache/thumbnails/*
rm -rf ~/.local/share/Trash/*
docker image prune -f
rm -rf ~/comfyui/output/temp/* 2>/dev/null

echo ""
echo "✅ Done."
echo "Free space:"
df -h / | tail -1
```
Update permission
```bash
chmod +x ~/.local/bin/clean
```

## 📚 Additional Resources

- [Ollama Documentation](https://ollama.com/)
- [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- [Fedora Project](https://fedoraproject.org/)
- [VS Code for Fedora](https://code.visualstudio.com/docs/setup/linux)

## 📝 Notes

- The script includes personal configuration (user name and email) - modify as needed
- SSH keys are generated for GitHub authentication
- NVIDIA drivers require a reboot to be fully functional
- Open WebUI runs on port 3000 by default
- All AI models will be downloaded during the pull step

## 🔒 Security Considerations

- Keep your SSH private keys secure
- Configure Git signing for commit authenticity
- Regularly update system packages with `sudo dnf upgrade`
