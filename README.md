# Spatial_vLLM: Query-Guided Spatial & Video Reasoning Large Language Model

Spatial_vLLM is a specialized vision-language model (VLM) designed to tackle **spatial reasoning, video understanding, and visual grounding** tasks by introducing query-aware visual encoding and memory-efficient video representation. Unlike traditional VLMs that treat visual inputs as query-agnostic patches, our framework lets the model "know what to look for" from the start, significantly boosting performance on spatial-aware tasks.

---

## ✨ Key Innovations
1.  **Query-Aware Visual Encoding**
    -   The visual backbone (internVIT / ViT-H) is guided by the text query early in processing, prioritizing task-relevant spatial regions, scales, and motion patterns.
    -   Eliminates the "all-patches-are-equal" bottleneck of vanilla VLMs, especially for multi-frame video inputs.

2.  **Memory-Compressed Video Representation**
    -   A lightweight `Memory Compress` module reduces redundant frame information into compact, task-relevant latent features.
    -   Combines `SpatialTG` (spatial grounding tokens) and `VideoITG` (video instance-level tokens) to preserve key spatial-temporal context without blowing up memory usage.

3.  **Unified Spatial & Temporal Reasoning Pipeline**
    -   Integrates multi-frame prediction (up to 30 frames) with bounding-box-level supervision (`GT_Box` / `PRED_Box`), enabling fine-grained spatial localization.
    -   Built on top of strong LLM backbones (Qwen2.5-7B / LLaVA-7B) to translate visual features into natural language answers.

4.  **Efficient End-to-End Architecture**
    -   Uses a `Mirror DeepStack` visual encoder to process multi-scale features in parallel.
    -   Lightweight and scalable, optimized for both single-image spatial reasoning and long-form video QA.

---

## 🚀 Core Capabilities
-   ✅ Spatial reasoning & visual grounding (object position, scale, and relationship understanding)
-   ✅ Video question answering with temporal context awareness
-   ✅ Multi-frame prediction and future state reasoning
-   ✅ Cross-modal alignment between text queries and visual features
-   ✅ Memory-efficient inference for long video sequences

---

## 🛠️ Tech Stack
-   Visual Backbone: `internVIT-600M` / `ViT-H/16 (840M)`
-   LLM Backbone: `Qwen2.5-7B` / `LLaVA-7B`
-   Modules: `Memory Compress`, `SpatialTG`, `VideoITG`, `Mirror DeepStack`
-   Decoding: Custom detokenizer optimized for structured spatial outputs (coordinates, counts, etc.)

---

## 📌 Motivation
Traditional vision-language models treat text queries as an afterthought, leading to wasted compute on irrelevant visual patches and poor performance on spatial-aware tasks. Spatial_vLLM addresses this by:
1.  Injecting query signals into the visual encoder from the first stage
2.  Compressing video memory into task-relevant latent features
3.  Aligning multi-frame predictions with fine-grained spatial supervision

This makes Spatial_vLLM ideal for embodied AI, robotics, video surveillance QA, and any application requiring strong spatial reasoning.

---

## 📖 Citation 
If you use Spatial_vLLM in your work, please cite our project:
```bibtex
@misc{spatial_vllm,
  author = {Your Name},
  title = {Spatial_vLLM: Query-Guided Spatial & Video Reasoning Large Language Model},
  year = {2025},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/your-username/Spatial_vLLM}}
}
