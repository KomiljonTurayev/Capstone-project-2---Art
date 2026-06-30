# Capstone Project 2 — AI Art Covers

**Student:** Komiljon Turayev  
**Tool:** ComfyUI (self-hosted, local)  
**Hardware:** NVIDIA RTX 3060, 4GB VRAM, 16GB RAM, Windows 11

## Overview

AI-generated alternative covers for 5 iconic media pieces using Stable Diffusion 1.5 (Dreamshaper v8 and AbsoluteReality v1.8.1) running locally via ComfyUI.

## Covers

| # | Type | Title | Model |
|---|------|-------|-------|
| 1 | Book | 1984 — George Orwell | Dreamshaper v8 |
| 2 | Book | Harry Potter and the Philosopher's Stone | Dreamshaper v8 |
| 3 | CD Album | Thriller — Michael Jackson | AbsoluteReality v1.8.1 |
| 4 | CD Album | Metallica (Black Album) | Dreamshaper v8 |
| 5 | DVD | The Matrix | AbsoluteReality v1.8.1 |

## Generated Covers

### 1984 — George Orwell
| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/1984.jpg) | ![AI](images/generated/1984_ai.png) |

### Harry Potter
| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/harry_potter.jpg) | ![AI](images/generated/harry_potter_ai.png) |

### Thriller
| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/thriller.jpg) | ![AI](images/generated/thriller_ai.png) |

### Metallica — Black Album
| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/black_album.jpg) | ![AI](images/generated/black_album_ai.png) |

### The Matrix
| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/the_matrix.jpg) | ![AI](images/generated/the_matrix_ai.png) |

## Technical Details

- **Sampler:** DPM++ 2M Karras
- **Steps:** 25–30
- **CFG Scale:** 7
- **Resolutions:** 512×768 (books), 800×800 (albums), 800×600 (DVD)

## Full Submission

See [Generative AI_CP2_Komiljon_Turayev.md](Generative%20AI_CP2_Komiljon_Turayev.md) for complete workflow details, prompts, and pipeline screenshots.
