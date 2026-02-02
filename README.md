# Improving the Accuracy of Multimodal Large Language Models in Solving Geometry Problems

CSE 475 project at Arizona State University. This repository evaluates **InternVL** on geometry and mathematical reasoning tasks under three progressively enriched input settings.

**Authors:** Manav Rajesh Patel, Ronit Shah, Sachin Kothandaraman, Divyesh Patel

## Abstract

The study examines how the quality and richness of multimodal input (diagram only, enhanced diagram, diagram + text) influence InternVL’s accuracy. Results on a fixed geometry dataset show that accuracy improves when diagrams are clarified and paired with textual problem descriptions, highlighting the role of multimodal alignment in structured mathematical tasks.

**Keywords:** InternVL, Vision-Language Models, Geometric Reasoning, Trigonometry, Visual Mathematics

## Evaluation Modes

| Mode  | Input                           | Description                                                           |
| ----- | ------------------------------- | --------------------------------------------------------------------- |
| **1** | Original image + basic question | Base diagram with minimal labels                                      |
| **2** | Enhanced image + basic question | Diagram with auxiliary lines, sharpened edges, clearer labels         |
| **3** | Enhanced image + smart prompt   | Enhanced diagram plus AI-generated textual description of the problem |

## Repository Structure

-   **`Generate_dataset.ipynb`** – Builds the fixed geometry dataset from Geometry3K: original/enhanced images, questions, AI descriptions, smart prompts, and answers.
-   **`Evaluate_InternVL.ipynb`** – Loads InternVL3-38B, runs inference for all three modes, and computes accuracy and comparison with the paper.

## Dataset Layout

Each problem is stored in a folder `problem_XXX/` with:

| File                 | Description                               |
| -------------------- | ----------------------------------------- |
| `image.png`          | Original diagram (Mode 1)                 |
| `image_enhanced.png` | Lightly enhanced diagram (Mode 2)         |
| `question.txt`       | Basic question text                       |
| `prompt.txt`         | Smart prompt with AI description (Mode 3) |
| `answer.txt`         | Ground truth numeric/symbolic answer      |
| `ai_description.txt` | AI-generated geometric description        |
| `metadata.json`      | Problem index and metadata                |

## Setup and Usage

1. **Environment:** Run the notebooks in an environment with sufficient GPU (e.g. Google Colab). Install dependencies as in the first cells of each notebook (`pip install datasets opencv-python-headless transformers timm torch torchvision …`).

2. **Generate dataset:** Open `Generate_dataset.ipynb`, run all cells. This downloads InternVL3-38B, loads Geometry3K, creates the fixed dataset (images + text files), and optionally zips it and copies to Google Drive.

3. **Evaluate:** Open `Evaluate_InternVL.ipynb`, mount Drive and set `DATASET_DIR` to the path of the generated `dataset` folder (e.g. on Drive). Run all cells to download the model, run three-mode evaluation, and save accuracy and per-problem results (e.g. `evaluation_results.json`).

## Implementation Notes

-   **Image enhancement:** Light contrast, sharpness, and brightness adjustments; no grayscale or heavy binarization.
-   **Model:** InternVL3-38B (Hugging Face: `OpenGVLab/InternVL3-38B`) for both description generation and evaluation.
-   **Answer extraction:** Regex and parsing for integers, decimals, fractions, LaTeX-style expressions (e.g. `\sqrt{21}`, `24\sqrt{3}`), and common “answer is X” patterns. Ground truth and predictions are compared with a relative tolerance (e.g. 5%).

## Conclusion and Future Work

The report concludes that InternVL performs best when visual clarity and textual context are combined. Possible extensions: larger and noisier diagrams, multi-step and 3D problems, attention analysis, comparison with other VLLMs, and fine-tuning on geometry-focused data.

## Reference

Project report: _Improving the accuracy of multimodal large language models (VLLMs) in solving geometry problems_ — Manav Rajesh Patel, Ronit Shah, Sachin Kothandaraman, Divyesh Patel (CSE 475, Arizona State University).
