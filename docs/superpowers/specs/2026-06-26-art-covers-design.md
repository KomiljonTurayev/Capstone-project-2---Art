# Capstone Project 2 — AI Art Cover Design Spec

**Date:** 2026-06-26  
**Author:** Komiljon Turayev  
**Goal:** Generate AI alternative covers for 5 iconic media pieces using a self-hosted image generation solution (ComfyUI + SD 1.5), and document everything in a final `.md` file.

---

## 1. Scope

Create AI-generated alternative covers for the following media:

| # | Type | Title | Artist/Author |
|---|------|-------|---------------|
| 1 | Book | 1984 | George Orwell |
| 2 | Book | Harry Potter and the Philosopher's Stone | J.K. Rowling |
| 3 | CD Album | Thriller | Michael Jackson |
| 4 | CD Album | Metallica (Black Album) | Metallica |
| 5 | DVD | The Matrix | Wachowski Sisters |

Minimum requirement: 3 (1 book + 1 audio + 1 video). This project delivers 5.

---

## 2. Technical Stack

| Component | Choice | Reason |
|-----------|--------|--------|
| Generation tool | ComfyUI (local, Windows) | Self-hosted, efficient VRAM usage |
| Primary model | Dreamshaper v8 (SD 1.5) | Excellent for artistic/illustrative styles, works on 4GB VRAM |
| Secondary model | AbsoluteReality v1.8 (SD 1.5) | Photorealistic output for Thriller and Matrix |
| Hardware | RTX 3060, 4GB VRAM, 16GB RAM | Local machine |
| Python | 3.10.x (required by ComfyUI) |  |

No external APIs or public tools (Sora, Replicate, etc.) are used. All generation is local.

---

## 3. Generation Parameters (Per Cover)

| Parameter | Value |
|-----------|-------|
| Sampler | DPM++ 2M Karras |
| Steps | 25–30 |
| CFG Scale | 7 |
| Resolution | 512×768 (books), 800×800 (albums), 800×600 (DVD) |
| Seed | Recorded per image for reproducibility |

---

## 4. Style Direction Per Cover

| Media | Model | Style |
|-------|-------|-------|
| 1984 | Dreamshaper v8 | Dystopian, dark, Soviet propaganda poster aesthetic, bold typography |
| Harry Potter | Dreamshaper v8 | Fantasy, magical painterly illustration, warm golden tones |
| Thriller | AbsoluteReality v1.8 | Gothic horror, dramatic lighting, moonlit graveyard |
| Black Album | Dreamshaper v8 | Minimalist, coiled snake on dark background, metal aesthetic |
| The Matrix | AbsoluteReality v1.8 | Cyberpunk, green digital rain, neon, dystopian city |

---

## 5. Workflow (Per Cover)

1. Find and save the original cover image (Google/Wikipedia)
2. Open ComfyUI txt2img workflow
3. Write detailed English prompt
4. Set generation parameters (steps, CFG, sampler, seed)
5. Generate image
6. Save output to `images/generated/`
7. Take screenshot of ComfyUI pipeline/node graph after generation
8. Record all settings

---

## 6. Project Folder Structure

```
Capstone project 2 - Art/
├── images/
│   ├── originals/          ← original cover images (sourced from web)
│   ├── generated/          ← AI-generated covers
│   └── screenshots/        ← ComfyUI pipeline screenshots
├── prompts/                ← prompt .txt files per cover
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-06-26-art-covers-design.md
└── Generative AI_CP2_Komiljon_Turayev.md   ← final submission file
```

---

## 7. Final `.md` File Structure

The submission file `Generative AI_CP2_Komiljon_Turayev.md` will contain, for each of the 5 covers:

- **Original cover** — embedded image
- **AI-generated cover** — embedded image
- **Workflow section:**
  - Model name, version, and download link
  - LoRAs/adapters/extensions (if any)
  - Technical details: steps, CFG, sampler, seed, resolution
  - Screenshot of the ComfyUI pipeline after execution
  - Prompt used (positive and negative)
  - Resources: ComfyUI version, local hardware (RTX 3060, 4GB VRAM, 16GB RAM)

---

## 8. Setup Steps (ComfyUI Installation)

1. Install Python 3.10
2. Clone ComfyUI from GitHub
3. Install PyTorch with CUDA support (CUDA 11.8 for RTX 3060)
4. Download Dreamshaper v8 and AbsoluteReality v1.8 checkpoints from CivitAI
5. Place models in `ComfyUI/models/checkpoints/`
6. Launch ComfyUI: `python main.py --lowvram`

---

## 9. Success Criteria

- [ ] ComfyUI installed and running locally
- [ ] 5 AI-generated covers created (2 books, 2 CD albums, 1 DVD)
- [ ] All workflow details documented (model, prompts, parameters, screenshots)
- [ ] Final `.md` file complete with originals + AI images + workflow
- [ ] Uploaded to Git repository
