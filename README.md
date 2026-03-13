# 🔍 AI Frontier Models: Uncovering the Blind Spots of Base LLMs

## 📌 Project Overview
This repository contains an experimental analysis of **Base Large Language Models (LLMs)** to identify their "blind spots." Base models are pre-trained purely on next-token prediction algorithms and lack Supervised Fine-Tuning (SFT) or Reinforcement Learning from Human Feedback (RLHF). 

The goal of this project is to practically demonstrate why base models fail at instruction-following and how they hallucinate or fall into continuous text-generation loops when prompted with specific tasks (QA, Formatting, Logic).

## 🛠️ Tech Stack & Tools
* **Model Tested:** `Qwen/Qwen2.5-1.5B` (Open-source Base Model)
* **Frameworks:** `PyTorch`, `Hugging Face Transformers`, `Accelerate`
* **Compute:** Google Colab (NVIDIA T4 GPU, FP16 precision)

## 🔬 The Experiment
I loaded the 1.5 Billion parameter base model into the GPU and tested it across various diverse scenarios (factual QA, language translation, mathematical logic, JSON formatting constraints). 

As expected from a non-aligned model, the primary failure modes (Blind Spots) observed were:
1. **Lack of Stopping Criteria:** Failure to output the `<|endoftext|>` token appropriately, leading to hallucinated system prompts or endless question generation.
2. **Formatting Failures:** Inability to output strict formats like JSON.
3. **Text-Continuation Bias:** Treating direct instructions as a pattern to complete rather than a command to execute.

## 📊 Dataset Created
I compiled the results of this experiment into a dataset containing 10 diverse failure cases (Input, Expected Output, and actual Model Output). 

👉 **[View the Public Dataset on Hugging Face](https://huggingface.co/datasets/khanwarda/qwen-1.5b-blindspots)**

## 💡 Proposed Solution: Fine-Tuning Strategy
To transform this base model into a reliable, instruction-following AI assistant, it requires **Supervised Fine-Tuning (SFT)**. 
* **Data Requirement:** A diverse instruction dataset (e.g., `databricks-dolly-15k` or high-quality synthetic data generated via larger models like Gemini 2.0).
* **Estimated Size:** 10,000 to 50,000 high-quality `Instruction-Output` pairs to effectively align the model without causing catastrophic forgetting.

---
*This project was completed as part of a technical research challenge, demonstrating practical capabilities in loading, inferencing, and analyzing open-weights AI models.*
