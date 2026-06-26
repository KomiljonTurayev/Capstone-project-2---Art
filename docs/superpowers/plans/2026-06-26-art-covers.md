# AI Art Cover Generation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Generate AI alternative covers for 5 iconic media pieces using ComfyUI locally on Windows, then document everything in a final `.md` submission file.

**Architecture:** Install ComfyUI with SD 1.5 checkpoints on local Windows machine (RTX 3060, 4GB VRAM). Generate each cover via txt2img workflow. Document originals, AI results, prompts, parameters, and pipeline screenshots in a single Markdown submission file.

**Tech Stack:** ComfyUI, Python 3.10, PyTorch + CUDA 11.8, Dreamshaper v8, AbsoluteReality v1.8, Git

## Global Constraints

- Self-hosted only — no Sora, Replicate, or any public API
- Hardware: RTX 3060, 4GB VRAM, 16GB RAM, Windows 11
- Sampler: DPM++ 2M Karras across all generations
- CFG Scale: 7 for all images
- Steps: 25–30 for all images
- All generated images saved as PNG
- Final file name: `Generative AI_CP2_Komiljon_Turayev.md`

---

## Task 1: Set Up Project Folder Structure and Git

**Files:**
- Create: `images/originals/` (empty dir)
- Create: `images/generated/` (empty dir)
- Create: `images/screenshots/` (empty dir)
- Create: `prompts/` (empty dir)
- Create: `Generative AI_CP2_Komiljon_Turayev.md` (empty skeleton)

- [ ] **Step 1: Create folder structure**

Open PowerShell in `D:\python_projects\Capstone project 2 - Art\` and run:

```powershell
New-Item -ItemType Directory -Force images/originals
New-Item -ItemType Directory -Force images/generated
New-Item -ItemType Directory -Force images/screenshots
New-Item -ItemType Directory -Force prompts
```

- [ ] **Step 2: Initialize Git repository**

```powershell
git init
git add .
git commit -m "chore: initialize project structure"
```

- [ ] **Step 3: Verify**

```powershell
Get-ChildItem -Recurse -Directory
```

Expected output: folders `images/originals`, `images/generated`, `images/screenshots`, `prompts` visible.

---

## Task 2: Install ComfyUI on Windows

**Files:**
- Create: `C:\ComfyUI\` (ComfyUI installation)

- [ ] **Step 1: Install Python 3.10**

Download from: https://www.python.org/downloads/release/python-31011/
Install with "Add Python to PATH" checked.

Verify:
```powershell
python --version
```
Expected: `Python 3.10.x`

- [ ] **Step 2: Install PyTorch with CUDA 11.8**

```powershell
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Verify:
```python
python -c "import torch; print(torch.cuda.is_available())"
```
Expected: `True`

- [ ] **Step 3: Clone ComfyUI**

```powershell
cd C:\
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt
```

- [ ] **Step 4: Launch ComfyUI to verify it works**

```powershell
python main.py --lowvram
```

Expected: Console shows `To see the GUI go to: http://127.0.0.1:8188`
Open browser at `http://127.0.0.1:8188` — default workflow canvas visible.

- [ ] **Step 5: Commit**

```powershell
cd "D:\python_projects\Capstone project 2 - Art"
git add .
git commit -m "docs: add ComfyUI installation notes"
```

---

## Task 3: Download Checkpoint Models

**Files:**
- Create: `C:\ComfyUI\models\checkpoints\dreamshaper_8.safetensors`
- Create: `C:\ComfyUI\models\checkpoints\absolutereality_v181.safetensors`

- [ ] **Step 1: Download Dreamshaper v8**

Go to: https://civitai.com/models/4384/dreamshaper
Click "Download" on version 8 (dreamshaper_8.safetensors, ~2GB).
Save to: `C:\ComfyUI\models\checkpoints\`

- [ ] **Step 2: Download AbsoluteReality v1.8.1**

Go to: https://civitai.com/models/81458/absolutereality
Click "Download" on version 1.8.1 (absolutereality_v181.safetensors, ~2GB).
Save to: `C:\ComfyUI\models\checkpoints\`

- [ ] **Step 3: Verify models load in ComfyUI**

Start ComfyUI (`python main.py --lowvram`), open browser at `http://127.0.0.1:8188`.
Click the "Load Checkpoint" node → dropdown should show both model names.

---

## Task 4: Collect Original Cover Images

**Files:**
- Create: `images/originals/1984.jpg`
- Create: `images/originals/harry_potter.jpg`
- Create: `images/originals/thriller.jpg`
- Create: `images/originals/black_album.jpg`
- Create: `images/originals/the_matrix.jpg`

- [ ] **Step 1: Download original covers**

Search Google Images and save the official covers:

| File | Search query |
|------|-------------|
| `images/originals/1984.jpg` | "1984 George Orwell book cover original" |
| `images/originals/harry_potter.jpg` | "Harry Potter Philosopher's Stone UK first edition cover" |
| `images/originals/thriller.jpg` | "Michael Jackson Thriller album cover original" |
| `images/originals/black_album.jpg` | "Metallica Black Album cover original 1991" |
| `images/originals/the_matrix.jpg` | "The Matrix DVD cover original 1999" |

Save each at minimum 500×500px resolution.

- [ ] **Step 2: Commit originals**

```powershell
git add images/originals/
git commit -m "assets: add original cover images"
```

---

## Task 5: Generate Cover — 1984 (George Orwell)

**Files:**
- Create: `prompts/1984.txt`
- Create: `images/generated/1984_ai.png`
- Create: `images/screenshots/1984_comfyui.png`

- [ ] **Step 1: Write and save prompt**

Create `prompts/1984.txt` with content:

```
POSITIVE:
dystopian book cover art, 1984 George Orwell, massive surveillance eye watching from dark storm clouds, Soviet constructivist propaganda poster style, bold red and black color scheme, industrial city silhouette below, totalitarian atmosphere, highly detailed digital painting, dramatic lighting, sharp edges

NEGATIVE:
blurry, low quality, watermark, text errors, cartoonish, bright colors, modern design, cheerful
```

- [ ] **Step 2: Configure ComfyUI workflow**

In ComfyUI (`http://127.0.0.1:8188`):
- Load checkpoint: `dreamshaper_8`
- Paste POSITIVE prompt into positive conditioning node
- Paste NEGATIVE prompt into negative conditioning node
- Set Empty Latent Image: width=512, height=768
- Set KSampler: steps=28, cfg=7, sampler=dpm++2m, scheduler=karras, seed=42

- [ ] **Step 3: Generate image**

Click "Queue Prompt". Wait for generation (~20-30 seconds).
Save output PNG to `images/generated/1984_ai.png`.

- [ ] **Step 4: Take pipeline screenshot**

Press `Ctrl+Shift+S` or use browser screenshot tool.
Save to `images/screenshots/1984_comfyui.png`.
The screenshot must show the full node graph with all settings visible.

- [ ] **Step 5: Commit**

```powershell
git add prompts/1984.txt images/generated/1984_ai.png images/screenshots/1984_comfyui.png
git commit -m "feat: generate 1984 AI cover"
```

---

## Task 6: Generate Cover — Harry Potter

**Files:**
- Create: `prompts/harry_potter.txt`
- Create: `images/generated/harry_potter_ai.png`
- Create: `images/screenshots/harry_potter_comfyui.png`

- [ ] **Step 1: Write and save prompt**

Create `prompts/harry_potter.txt`:

```
POSITIVE:
fantasy book cover art, young wizard with round glasses and lightning bolt scar, holding a glowing wand, Hogwarts castle in misty background, magical golden sparkles and stars, painterly illustration style, warm amber and deep blue tones, enchanted atmosphere, detailed digital painting, storybook aesthetic

NEGATIVE:
blurry, low quality, watermark, realistic photo, dark horror, modern, cartoonish, text errors
```

- [ ] **Step 2: Configure ComfyUI workflow**

- Load checkpoint: `dreamshaper_8`
- Paste prompts into conditioning nodes
- Empty Latent Image: width=512, height=768
- KSampler: steps=28, cfg=7, sampler=dpm++2m, scheduler=karras, seed=137

- [ ] **Step 3: Generate image**

Click "Queue Prompt". Save output to `images/generated/harry_potter_ai.png`.

- [ ] **Step 4: Take pipeline screenshot**

Save to `images/screenshots/harry_potter_comfyui.png`.

- [ ] **Step 5: Commit**

```powershell
git add prompts/harry_potter.txt images/generated/harry_potter_ai.png images/screenshots/harry_potter_comfyui.png
git commit -m "feat: generate Harry Potter AI cover"
```

---

## Task 7: Generate Cover — Thriller (Michael Jackson)

**Files:**
- Create: `prompts/thriller.txt`
- Create: `images/generated/thriller_ai.png`
- Create: `images/screenshots/thriller_comfyui.png`

- [ ] **Step 1: Write and save prompt**

Create `prompts/thriller.txt`:

```
POSITIVE:
album cover art, gothic horror aesthetic, moonlit graveyard at midnight, zombies rising from the ground, dramatic horror movie poster composition, orange fire and candle glow, dark fog, cinematic dramatic lighting, detailed digital painting, highly detailed, sharp focus

NEGATIVE:
blurry, low quality, watermark, cartoonish, bright daylight, cheerful colors, text errors, modern pop aesthetic
```

- [ ] **Step 2: Configure ComfyUI workflow**

- Load checkpoint: `absolutereality_v181`
- Paste prompts into conditioning nodes
- Empty Latent Image: width=800, height=800
- KSampler: steps=30, cfg=7, sampler=dpm++2m, scheduler=karras, seed=666

- [ ] **Step 3: Generate image**

Click "Queue Prompt". Save output to `images/generated/thriller_ai.png`.

- [ ] **Step 4: Take pipeline screenshot**

Save to `images/screenshots/thriller_comfyui.png`.

- [ ] **Step 5: Commit**

```powershell
git add prompts/thriller.txt images/generated/thriller_ai.png images/screenshots/thriller_comfyui.png
git commit -m "feat: generate Thriller AI cover"
```

---

## Task 8: Generate Cover — Metallica Black Album

**Files:**
- Create: `prompts/black_album.txt`
- Create: `images/generated/black_album_ai.png`
- Create: `images/screenshots/black_album_comfyui.png`

- [ ] **Step 1: Write and save prompt**

Create `prompts/black_album.txt`:

```
POSITIVE:
album cover art, minimalist design, large coiled black serpent snake on matte black background, subtle dark texture, heavy metal aesthetic, high contrast, simple powerful composition, slight vignette, professional album artwork

NEGATIVE:
colorful, complex background, blurry, low quality, watermark, text, bright colors, cartoonish, detailed scenery
```

- [ ] **Step 2: Configure ComfyUI workflow**

- Load checkpoint: `dreamshaper_8`
- Paste prompts into conditioning nodes
- Empty Latent Image: width=800, height=800
- KSampler: steps=25, cfg=7, sampler=dpm++2m, scheduler=karras, seed=1991

- [ ] **Step 3: Generate image**

Click "Queue Prompt". Save output to `images/generated/black_album_ai.png`.

- [ ] **Step 4: Take pipeline screenshot**

Save to `images/screenshots/black_album_comfyui.png`.

- [ ] **Step 5: Commit**

```powershell
git add prompts/black_album.txt images/generated/black_album_ai.png images/screenshots/black_album_comfyui.png
git commit -m "feat: generate Black Album AI cover"
```

---

## Task 9: Generate Cover — The Matrix (DVD)

**Files:**
- Create: `prompts/the_matrix.txt`
- Create: `images/generated/the_matrix_ai.png`
- Create: `images/screenshots/the_matrix_comfyui.png`

- [ ] **Step 1: Write and save prompt**

Create `prompts/the_matrix.txt`:

```
POSITIVE:
movie poster, cyberpunk aesthetic, man in long black trench coat and sunglasses standing in dark rain-soaked city street, green digital rain code falling from sky, neon green glow, dystopian futuristic atmosphere, cinematic dramatic lighting, highly detailed digital painting, sharp focus, film noir

NEGATIVE:
blurry, low quality, watermark, bright colors, cartoon, cheerful, daytime, text errors, simple background
```

- [ ] **Step 2: Configure ComfyUI workflow**

- Load checkpoint: `absolutereality_v181`
- Paste prompts into conditioning nodes
- Empty Latent Image: width=800, height=600
- KSampler: steps=30, cfg=7, sampler=dpm++2m, scheduler=karras, seed=1999

- [ ] **Step 3: Generate image**

Click "Queue Prompt". Save output to `images/generated/the_matrix_ai.png`.

- [ ] **Step 4: Take pipeline screenshot**

Save to `images/screenshots/the_matrix_comfyui.png`.

- [ ] **Step 5: Commit**

```powershell
git add prompts/the_matrix.txt images/generated/the_matrix_ai.png images/screenshots/the_matrix_comfyui.png
git commit -m "feat: generate The Matrix AI cover"
```

---

## Task 10: Write Final Submission File

**Files:**
- Create: `Generative AI_CP2_Komiljon_Turayev.md`

- [ ] **Step 1: Create the submission Markdown file**

Create `Generative AI_CP2_Komiljon_Turayev.md` with the following structure (fill in actual seeds and generation details recorded during Tasks 5–9):

````markdown
# Generative AI — Capstone Project 2: AI Art Covers

**Student:** Komiljon Turayev  
**Date:** 2026-06-26  
**Tool:** ComfyUI (self-hosted, local)  
**Hardware:** NVIDIA RTX 3060, 4GB VRAM, 16GB RAM, Windows 11  

---

## 1. 1984 — George Orwell (Book)

### Original Cover
![1984 Original](images/originals/1984.jpg)

### AI-Generated Cover
![1984 AI](images/generated/1984_ai.png)

### Workflow
- **Model:** Dreamshaper v8 — https://civitai.com/models/4384/dreamshaper
- **LoRAs/Adapters:** None
- **Steps:** 28 | **CFG:** 7 | **Sampler:** DPM++ 2M Karras | **Seed:** 42
- **Resolution:** 512×768
- **Positive Prompt:** dystopian book cover art, 1984 George Orwell, massive surveillance eye watching from dark storm clouds, Soviet constructivist propaganda poster style, bold red and black color scheme, industrial city silhouette below, totalitarian atmosphere, highly detailed digital painting, dramatic lighting, sharp edges
- **Negative Prompt:** blurry, low quality, watermark, text errors, cartoonish, bright colors, modern design, cheerful
- **Pipeline Screenshot:**
![1984 ComfyUI Pipeline](images/screenshots/1984_comfyui.png)
- **WebUI:** ComfyUI v0.3.x, local Windows installation

---

## 2. Harry Potter and the Philosopher's Stone — J.K. Rowling (Book)

### Original Cover
![Harry Potter Original](images/originals/harry_potter.jpg)

### AI-Generated Cover
![Harry Potter AI](images/generated/harry_potter_ai.png)

### Workflow
- **Model:** Dreamshaper v8 — https://civitai.com/models/4384/dreamshaper
- **LoRAs/Adapters:** None
- **Steps:** 28 | **CFG:** 7 | **Sampler:** DPM++ 2M Karras | **Seed:** 137
- **Resolution:** 512×768
- **Positive Prompt:** fantasy book cover art, young wizard with round glasses and lightning bolt scar, holding a glowing wand, Hogwarts castle in misty background, magical golden sparkles and stars, painterly illustration style, warm amber and deep blue tones, enchanted atmosphere, detailed digital painting, storybook aesthetic
- **Negative Prompt:** blurry, low quality, watermark, realistic photo, dark horror, modern, cartoonish, text errors
- **Pipeline Screenshot:**
![Harry Potter ComfyUI Pipeline](images/screenshots/harry_potter_comfyui.png)
- **WebUI:** ComfyUI v0.3.x, local Windows installation

---

## 3. Thriller — Michael Jackson (CD Album)

### Original Cover
![Thriller Original](images/originals/thriller.jpg)

### AI-Generated Cover
![Thriller AI](images/generated/thriller_ai.png)

### Workflow
- **Model:** AbsoluteReality v1.8.1 — https://civitai.com/models/81458/absolutereality
- **LoRAs/Adapters:** None
- **Steps:** 30 | **CFG:** 7 | **Sampler:** DPM++ 2M Karras | **Seed:** 666
- **Resolution:** 800×800
- **Positive Prompt:** album cover art, gothic horror aesthetic, moonlit graveyard at midnight, zombies rising from the ground, dramatic horror movie poster composition, orange fire and candle glow, dark fog, cinematic dramatic lighting, detailed digital painting, highly detailed, sharp focus
- **Negative Prompt:** blurry, low quality, watermark, cartoonish, bright daylight, cheerful colors, text errors, modern pop aesthetic
- **Pipeline Screenshot:**
![Thriller ComfyUI Pipeline](images/screenshots/thriller_comfyui.png)
- **WebUI:** ComfyUI v0.3.x, local Windows installation

---

## 4. Metallica (Black Album) — Metallica (CD Album)

### Original Cover
![Black Album Original](images/originals/black_album.jpg)

### AI-Generated Cover
![Black Album AI](images/generated/black_album_ai.png)

### Workflow
- **Model:** Dreamshaper v8 — https://civitai.com/models/4384/dreamshaper
- **LoRAs/Adapters:** None
- **Steps:** 25 | **CFG:** 7 | **Sampler:** DPM++ 2M Karras | **Seed:** 1991
- **Resolution:** 800×800
- **Positive Prompt:** album cover art, minimalist design, large coiled black serpent snake on matte black background, subtle dark texture, heavy metal aesthetic, high contrast, simple powerful composition, slight vignette, professional album artwork
- **Negative Prompt:** colorful, complex background, blurry, low quality, watermark, text, bright colors, cartoonish, detailed scenery
- **Pipeline Screenshot:**
![Black Album ComfyUI Pipeline](images/screenshots/black_album_comfyui.png)
- **WebUI:** ComfyUI v0.3.x, local Windows installation

---

## 5. The Matrix — Wachowski Sisters (DVD)

### Original Cover
![The Matrix Original](images/originals/the_matrix.jpg)

### AI-Generated Cover
![The Matrix AI](images/generated/the_matrix_ai.png)

### Workflow
- **Model:** AbsoluteReality v1.8.1 — https://civitai.com/models/81458/absolutereality
- **LoRAs/Adapters:** None
- **Steps:** 30 | **CFG:** 7 | **Sampler:** DPM++ 2M Karras | **Seed:** 1999
- **Resolution:** 800×600
- **Positive Prompt:** movie poster, cyberpunk aesthetic, man in long black trench coat and sunglasses standing in dark rain-soaked city street, green digital rain code falling from sky, neon green glow, dystopian futuristic atmosphere, cinematic dramatic lighting, highly detailed digital painting, sharp focus, film noir
- **Negative Prompt:** blurry, low quality, watermark, bright colors, cartoon, cheerful, daytime, text errors, simple background
- **Pipeline Screenshot:**
![The Matrix ComfyUI Pipeline](images/screenshots/the_matrix_comfyui.png)
- **WebUI:** ComfyUI v0.3.x, local Windows installation
````

- [ ] **Step 2: Commit the submission file**

```powershell
git add "Generative AI_CP2_Komiljon_Turayev.md"
git commit -m "feat: add final submission markdown file"
```

---

## Task 11: Push to GitHub and Submit

- [ ] **Step 1: Create GitHub repository**

Go to https://github.com/new
- Repository name: `capstone-project-2-art`
- Visibility: Public
- Do NOT initialize with README (we already have commits)
- Click "Create repository"

- [ ] **Step 2: Push to GitHub**

```powershell
git remote add origin https://github.com/<your-username>/capstone-project-2-art.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: Verify on GitHub**

Open the repository URL in browser. Confirm all files are visible:
- `images/originals/` — 5 original covers
- `images/generated/` — 5 AI covers
- `images/screenshots/` — 5 ComfyUI pipeline screenshots
- `prompts/` — 5 prompt files
- `Generative AI_CP2_Komiljon_Turayev.md` — final submission

- [ ] **Step 4: Create link submission document**

Create a `.md` or `.docx` file named `Generative AI_CP2_Komiljon_Turayev_link.md`:

```markdown
# Capstone Project 2 — Git Repository Link

**Student:** Komiljon Turayev  
**Repository:** https://github.com/<your-username>/capstone-project-2-art
```

Upload this file to the course platform and click Submit.

---

## Success Checklist

- [ ] ComfyUI installed and working locally
- [ ] Both models (Dreamshaper v8, AbsoluteReality v1.8.1) loaded
- [ ] 5 original covers saved to `images/originals/`
- [ ] 5 AI-generated covers saved to `images/generated/`
- [ ] 5 ComfyUI pipeline screenshots saved to `images/screenshots/`
- [ ] 5 prompt files saved to `prompts/`
- [ ] `Generative AI_CP2_Komiljon_Turayev.md` complete with all sections
- [ ] All files committed and pushed to GitHub
- [ ] Link submitted on course platform
