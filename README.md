# Daymint Blade Forge

> **StepUp Hackathon 2026** · Track: **Games & Interactive Experiences**  
> Built with **Step Code Desktop** · Powered by **Step 5 (`step-5`)**

A cel-shaded, first-person web blade design and live inspect/playtest workshop—spun out of my indie Godot FPS project *Daymint* (*《铸昼局》*).

## What It Does

- **Input**: Type a blade design brief (e.g., *"cel-shaded reverse-grip karambit, cobalt blue & gold, mechanical ring clasp, crisp fast draw"*) and follow-up tweak requests.
- **Core AI (`step-5`)**: Translates natural-language prompts and multi-turn critiques into a validated parametric blade spec—silhouette geometry, cel-shaded palette & materials, mechanical accents, and draw / inspect / slash animation & feel curves.
- **Live First-Person Playtest**: Instantly hold, draw (`Q`), inspect (`F`), and slash with the generated blade in the browser, then iterate live.

---

## 中文简介

面向独立游戏开发者与喜欢冷兵器手感的玩家的**漫画风第一人称刀具设计与实时把玩工坊**（脱胎于个人 Godot FPS 项目《铸昼局》Daymint）：

- **输入**：一句武器设计需求（以及后续多轮微调意见，如“刀尖更回勾、切刀更利落”）。
- **核心 AI（`step-5`）**：实时生成并迭代经过校验的参数化刀具方案（刀型轮廓、材质配色、机械细节、切刀/检视/挥砍动画曲线与手感参数）。
- **实时上手**：打开网页即可在第一人称视口中直接体验切刀、把玩检视与挥砍，并通过自然语言持续打磨。

## First 48h Plan (Step Code Desktop)

1. Parallel sub-agents in **Step Code Desktop**:
   - Frontend first-person hand/blade rig, cel-shaded rendering, and draw/inspect/slash motion curves (iterated live in Step Code's workspace preview).
   - `step-5` structured blade-spec JSON pipeline + schema validator stress-tested across 10 diverse prompts and multi-turn edits.
2. Deliverable by **Jan 6, 2027**: Live playable browser workshop where anyone can prompt, inspect, slash, and iterate custom stylized blades.
