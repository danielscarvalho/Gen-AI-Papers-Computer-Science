# AI-Papers

- Computer Science
- AI

## Reading

Self-study

- Papers
- Books online

   What Is ChatGPT Doing … and Why Does It Work?, Wolfram
   - https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/

   Intro to ML, Bernard
   - https://www.wolfram.com/language/introduction-machine-learning/

   Intro to Statistical Learning
   - https://www.statlearning.com/

Reading list and lecture material on **generative AI and Large Language Models (LLMs)** for a Computer Science class.

The repository holds ten papers that trace the path from the Transformer to today's training, alignment and adaptation techniques, plus a 20-slide lecture deck built from them and from four reference books.

## Contents

| File | Description |
|---|---|
| `LLM-Generative-AI-Models.pptx` | 20-slide lecture: *Generative AI Models: Large Language Models (LLMs)* |
| `1706.03762v7.pdf` | Vaswani et al. (2017), *Attention Is All You Need* |
| `2005.11401v4.pdf` | Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* |
| `2106.09685v2.pdf` | Hu et al. (2021), *LoRA: Low-Rank Adaptation of Large Language Models* |
| `2203.15556v1.pdf` | Hoffmann et al. (2022), *Training Compute-Optimal Large Language Models* (Chinchilla) |
| `2205.14135v2.pdf` | Dao et al. (2022), *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness* |
| `2305.18290v3.pdf` | Rafailov et al. (2023), *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* |
| `2402.03300v3.pdf` | Shao et al. (2024), *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* (GRPO) |
| `2507.11181v2.pdf` | Zhang et al. (2025), *Mixture of Experts in Large Language Models* |
| `The_Turing_Deception.pdf` | Noever & Ciolino (2022), *The Turing Deception* |
| `Training_language_models_to_follow_instructions_with_human_feedback.pdf` | Ouyang et al. (2022), InstructGPT / RLHF |

## The lecture

Each slide has a title, a subtitle, one paragraph explaining the concept, and a diagram or chart. The last slide lists the references.

| # | Slide | Main sources |
|---|---|---|
| 1 | Generative AI Models: Large Language Models | |
| 2 | Where LLMs fit in AI | AIMA; Bernard |
| 3 | What is a language model? | Wolfram; AIMA |
| 4 | Learning from data (bias–variance) | ISL; Bernard |
| 5 | Neural networks | ISL; Bernard; Wolfram |
| 6 | Tokens and embeddings | Wolfram; AIMA |
| 7 | From n-grams to Transformers | AIMA; Vaswani et al. |
| 8 | Self-attention | Vaswani et al. |
| 9 | The Transformer architecture | Vaswani et al. |
| 10 | Generating text | Wolfram |
| 11 | Pre-training | Wolfram; Bernard; ISL |
| 12 | Scaling laws | Hoffmann et al. |
| 13 | Efficient attention | Dao et al. |
| 14 | Mixture of Experts | Zhang et al. |
| 15 | Aligning models with human feedback (RLHF) | Ouyang et al. |
| 16 | Simpler preference optimization (DPO, GRPO) | Rafailov et al.; Shao et al. |
| 17 | Efficient fine-tuning with LoRA | Hu et al. |
| 18 | Retrieval-augmented generation | Lewis et al. |
| 19 | Evaluation and limits | Noever & Ciolino; AIMA; Wolfram |
| 20 | References | |

## Suggested reading order

1. **Architecture:** Attention Is All You Need → FlashAttention → Mixture of Experts
2. **Training at scale:** Training Compute-Optimal Large Language Models
3. **Alignment:** InstructGPT (RLHF) → Direct Preference Optimization → DeepSeekMath (GRPO)
4. **Adaptation:** LoRA → Retrieval-Augmented Generation
5. **Evaluation:** The Turing Deception

## Reference books

- Russell, S. & Norvig, P. (2021). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Wolfram, S. (2023). *What Is ChatGPT Doing … and Why Does It Work?* Wolfram Media.
- Bernard, E. (2021). *Introduction to Machine Learning*. Wolfram Media.
- James, G., Witten, D., Hastie, T. & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer.

## Papers on arXiv

- Attention Is All You Need: <https://arxiv.org/abs/1706.03762>
- Retrieval-Augmented Generation: <https://arxiv.org/abs/2005.11401>
- LoRA: <https://arxiv.org/abs/2106.09685>
- Training Compute-Optimal Large Language Models: <https://arxiv.org/abs/2203.15556>
- FlashAttention: <https://arxiv.org/abs/2205.14135>
- Direct Preference Optimization: <https://arxiv.org/abs/2305.18290>
- DeepSeekMath: <https://arxiv.org/abs/2402.03300>
- Mixture of Experts in Large Language Models: <https://arxiv.org/abs/2507.11181>

## Notes

- The papers are the property of their authors and publishers and are kept here for teaching and study. Check each paper's license before redistributing it.
- The slide deck uses Verdana on a white background. Charts marked "illustrative" are sketches, not data from the sources.
