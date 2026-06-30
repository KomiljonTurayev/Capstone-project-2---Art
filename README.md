# Capstone Project 2 — AI Art Covers

**Student:** Komiljon Turayev  
**Tool:** ComfyUI (self-hosted, local)  
**Hardware:** NVIDIA RTX 3060, 4GB VRAM, 16GB RAM, Windows 11

## Overview

AI-generated alternative covers for 5 iconic media pieces using Stable Diffusion 1.5 (Dreamshaper v8 and AbsoluteReality v1.8.1) running locally via ComfyUI.

---

## 1. 1984 — George Orwell (Book)

| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/1984.jpg) | ![AI](images/generated/1984_ai.png) |

**Model:** Dreamshaper v8 | **Steps:** 28 | **CFG:** 7 | **Seed:** 42 | **Resolution:** 512×768

---

## 2. Harry Potter and the Philosopher's Stone — J.K. Rowling (Book)

| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/harry_potter.png) | ![AI](images/generated/harry_potter_ai.png) |

**Model:** Dreamshaper v8 | **Steps:** 28 | **CFG:** 7 | **Seed:** 137 | **Resolution:** 512×768

---

## 3. Thriller — Michael Jackson (CD Album)

| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/thriller.png) | ![AI](images/generated/thriller_ai.png) |

**Model:** AbsoluteReality v1.8.1 | **Steps:** 30 | **CFG:** 7 | **Seed:** 666 | **Resolution:** 800×800

---

## 4. Metallica (Black Album) — Metallica (CD Album)

| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/black_album.png) | ![AI](images/generated/black_album_ai.png) |

**Model:** Dreamshaper v8 | **Steps:** 25 | **CFG:** 7 | **Seed:** 1991 | **Resolution:** 800×800

---

## 5. The Matrix — Wachowski Sisters (DVD)

| Original | AI Generated |
|----------|-------------|
| ![Original](images/originals/the_matrix.png) | ![AI](images/generated/the_matrix_ai.png) |

**Model:** AbsoluteReality v1.8.1 | **Steps:** 30 | **CFG:** 7 | **Seed:** 1999 | **Resolution:** 800×600

---

## Technical Details

| Parameter | Value |
|-----------|-------|
| Sampler | DPM++ 2M Karras |
| Steps | 25–30 |
| CFG Scale | 7 |
| Generation tool | ComfyUI (local) |
| Models | Dreamshaper v8, AbsoluteReality v1.8.1 |

## Full Submission

See [Generative AI_CP2_Komiljon_Turayev.md](Generative%20AI_CP2_Komiljon_Turayev.md) for complete workflow details, prompts, and pipeline screenshots.
