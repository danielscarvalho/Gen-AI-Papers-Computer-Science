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

The `papers/` folder holds fourteen papers that trace the path from the Transformer to today's training, alignment, reasoning and adaptation techniques. Two lecture decks are built from them: a 20-slide overview of LLMs, and a 17-slide follow-up on four papers that shaped them.

## Contents

```
.
├── README.md
├── LLM-Generative-AI-Models.pptx        # lecture 1 (20 slides)
├── LLM-Generative-AI-Models.pdf
├── Four-Papers-That-Shaped-LLMs.pptx    # lecture 2 (17 slides)
├── Four-Papers-That-Shaped-LLMs.pdf
└── papers/                              # the source papers (PDF)
```

### Lectures

| File | Description |
|---|---|
| [`LLM-Generative-AI-Models.pptx`](LLM-Generative-AI-Models.pptx) | Lecture 1, 20 slides: *Generative AI Models: Large Language Models (LLMs)* |
| [`LLM-Generative-AI-Models.pdf`](LLM-Generative-AI-Models.pdf) | PDF export of lecture 1 |
| [`Four-Papers-That-Shaped-LLMs.pptx`](Four-Papers-That-Shaped-LLMs.pptx) | Lecture 2, 17 slides: *Four Papers That Shaped LLMs: scaling, sparsity, reasoning and alignment* |
| [`Four-Papers-That-Shaped-LLMs.pdf`](Four-Papers-That-Shaped-LLMs.pdf) | PDF export of lecture 2 |

### Papers

| File | Description |
|---|---|
| [`papers/1706.03762v7.pdf`](papers/1706.03762v7.pdf) | Vaswani et al. (2017), *Attention Is All You Need* |
| [`papers/2005.11401v4.pdf`](papers/2005.11401v4.pdf) | Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* |
| [`papers/2106.09685v2.pdf`](papers/2106.09685v2.pdf) | Hu et al. (2021), *LoRA: Low-Rank Adaptation of Large Language Models* |
| [`papers/2203.15556v1.pdf`](papers/2203.15556v1.pdf) | Hoffmann et al. (2022), *Training Compute-Optimal Large Language Models* (Chinchilla) |
| [`papers/2205.14135v2.pdf`](papers/2205.14135v2.pdf) | Dao et al. (2022), *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness* |
| [`papers/2305.18290v3.pdf`](papers/2305.18290v3.pdf) | Rafailov et al. (2023), *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* |
| [`papers/2402.03300v3.pdf`](papers/2402.03300v3.pdf) | Shao et al. (2024), *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* (GRPO) |
| [`papers/2507.11181v2.pdf`](papers/2507.11181v2.pdf) | Zhang et al. (2025), *Mixture of Experts in Large Language Models* |
| [`papers/The_Turing_Deception.pdf`](papers/The_Turing_Deception.pdf) | Noever & Ciolino (2022), *The Turing Deception* |
| [`papers/Training_language_models_to_follow_instructions_with_human_feedback.pdf`](papers/Training_language_models_to_follow_instructions_with_human_feedback.pdf) | Ouyang et al. (2022), InstructGPT / RLHF |
| [`papers/1701.06538v1.pdf`](papers/1701.06538v1.pdf) | Shazeer et al. (2017), *Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer* |
| [`papers/2001.08361v1.pdf`](papers/2001.08361v1.pdf) | Kaplan et al. (2020), *Scaling Laws for Neural Language Models* |
| [`papers/2201.11903v6.pdf`](papers/2201.11903v6.pdf) | Wei et al. (2022), *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* |
| [`papers/2203.02155v1.pdf`](papers/2203.02155v1.pdf) | Ouyang et al. (2022), *Training language models to follow instructions with human feedback* (InstructGPT; arXiv copy of the paper above) |

## Lecture 1: Generative AI Models: Large Language Models (LLMs)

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

## Lecture 2: Four Papers That Shaped LLMs

A follow-up lecture in the same format, built from four papers: Mixture of Experts, scaling laws, chain-of-thought prompting and InstructGPT.

| # | Slide | Main sources |
|---|---|---|
| 1 | Four Papers That Shaped LLMs | |
| 2 | Four questions, four papers | all four |
| 3 | Conditional computation | Shazeer et al. |
| 4 | The sparsely-gated MoE layer | Shazeer et al. |
| 5 | Noisy top-k gating and load balancing | Shazeer et al. |
| 6 | Results: more quality for less compute | Shazeer et al. |
| 7 | Loss follows power laws | Kaplan et al. |
| 8 | Three resources, three exponents | Kaplan et al. |
| 9 | Spending a fixed compute budget | Kaplan et al.; Hoffmann et al. |
| 10 | Chain-of-thought prompting | Wei et al. |
| 11 | Results on maths word problems (GSM8K) | Wei et al. |
| 12 | Reasoning emerges with scale | Wei et al. |
| 13 | Bigger is not the same as helpful | Ouyang et al. |
| 14 | The three-step RLHF recipe | Ouyang et al. |
| 15 | InstructGPT results | Ouyang et al. |
| 16 | How the four ideas fit together | all four |
| 17 | References | |

## Suggested reading order

1. **Architecture:** Attention Is All You Need → Sparsely-Gated Mixture of Experts → FlashAttention → Mixture of Experts in LLMs (review)
2. **Training at scale:** Scaling Laws for Neural Language Models → Training Compute-Optimal Large Language Models
3. **Reasoning:** Chain-of-Thought Prompting
4. **Alignment:** InstructGPT (RLHF) → Direct Preference Optimization → DeepSeekMath (GRPO)
5. **Adaptation:** LoRA → Retrieval-Augmented Generation
6. **Evaluation:** The Turing Deception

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
- Outrageously Large Neural Networks (Sparsely-Gated MoE): <https://arxiv.org/abs/1701.06538>
- Scaling Laws for Neural Language Models: <https://arxiv.org/abs/2001.08361>
- Chain-of-Thought Prompting: <https://arxiv.org/abs/2201.11903>
- Training language models to follow instructions with human feedback: <https://arxiv.org/abs/2203.02155>

## Notes

- The papers are the property of their authors and publishers and are kept here for teaching and study. Check each paper's license before redistributing it.
- Both decks use Verdana on a white background. Charts marked "illustrative" or "schematic" are sketches, not data from the sources.
