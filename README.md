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

The `papers/` folder holds fourteen papers that trace the path from the Transformer to today's training, alignment, reasoning and adaptation techniques. Four lecture decks are built from them and from current industry sources: an overview of LLMs, four papers that shaped them, AI trends for 2026–2027, and AI assistants for business and coding.

## Contents

```
.
├── README.md
├── LLM-Generative-AI-Models.pptx        # lecture 1 (20 slides)
├── LLM-Generative-AI-Models.pdf
├── Four-Papers-That-Shaped-LLMs.pptx    # lecture 2 (17 slides)
├── Four-Papers-That-Shaped-LLMs.pdf
├── AI-Trends-2026-2027.pptx             # lecture 3 (18 slides)
├── AI-Trends-2026-2027.pdf
├── AI-Assistants-Business-Coding.pptx   # lecture 4 (20 slides)
├── AI-Assistants-Business-Coding.pdf
└── papers/                              # the source papers (PDF)
```

### Lectures

| File | Description |
|---|---|
| [`LLM-Generative-AI-Models.pptx`](LLM-Generative-AI-Models.pptx) | Lecture 1, 20 slides: *Generative AI Models: Large Language Models (LLMs)* |
| [`LLM-Generative-AI-Models.pdf`](LLM-Generative-AI-Models.pdf) | PDF export of lecture 1 |
| [`Four-Papers-That-Shaped-LLMs.pptx`](Four-Papers-That-Shaped-LLMs.pptx) | Lecture 2, 17 slides: *Four Papers That Shaped LLMs: scaling, sparsity, reasoning and alignment* |
| [`Four-Papers-That-Shaped-LLMs.pdf`](Four-Papers-That-Shaped-LLMs.pdf) | PDF export of lecture 2 |
| [`AI-Trends-2026-2027.pptx`](AI-Trends-2026-2027.pptx) | Lecture 3, 18 slides: *AI Trends 2026–2027: agents, governance and inference everywhere* |
| [`AI-Trends-2026-2027.pdf`](AI-Trends-2026-2027.pdf) | PDF export of lecture 3 |
| [`AI-Assistants-Business-Coding.pptx`](AI-Assistants-Business-Coding.pptx) | Lecture 4, 20 slides: *AI Assistants at Work: business and coding, agents, local tools and MCP* |
| [`AI-Assistants-Business-Coding.pdf`](AI-Assistants-Business-Coding.pdf) | PDF export of lecture 4 |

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

## Lecture 3: AI Trends 2026–2027

What consultancies forecast, what frontier labs ship, and two opposite bets on running large models cheaply.

| # | Slide | Main sources |
|---|---|---|
| 1 | AI Trends 2026–2027 | |
| 2 | Three lenses on the same shift | all sources |
| 3 | IBM: the next ten years of AI | IBM Think |
| 4 | PwC: five predictions for 2027 | PwC |
| 5 | Deloitte Tech Trends 2026 | Deloitte |
| 6 | KPMG AI Pulse: agents reach production | KPMG |
| 7 | Where the four firms agree | IBM; PwC; Deloitte; KPMG |
| 8 | OpenAI: scale, speed and agents | OpenAI |
| 9 | xAI: Grok inside SpaceX | xAI |
| 10 | What both labs are betting on | OpenAI; xAI |
| 11 | The real bottleneck: moving weights | Taalas; Deloitte |
| 12 | Taalas: the model becomes the chip | Taalas |
| 13 | Taalas HC1: a hard-wired Llama | Taalas |
| 14 | Colibrì: a 744B model on a normal PC | Colibrì |
| 15 | Colibrì in practice: tricks and speeds | Colibrì |
| 16 | Two opposite bets | Taalas; Colibrì |
| 17 | What this means for computer scientists | synthesis |
| 18 | References | |

## Lecture 4: AI Assistants at Work

How an LLM becomes an agent, how MCP connects agents to tools, and how today's assistants use local tools, MCP and graphical interfaces. Main reference: Grootendorst & Alammar, *An Illustrated Guide to AI Agents* (O'Reilly, 2026).

| # | Slide | Main sources |
|---|---|---|
| 1 | AI Assistants at Work | |
| 2 | From chatbots to agents | Grootendorst & Alammar |
| 3 | The augmented LLM | Grootendorst & Alammar |
| 4 | The agent loop | Grootendorst & Alammar |
| 5 | Memory | Grootendorst & Alammar; GitHub; xAI |
| 6 | An agent in 20 lines (Python) | written for the lecture |
| 7 | MCP: a USB port for AI tools | MCP; Anthropic |
| 8 | MCP in 2026: from project to infrastructure | Anthropic; VentureBeat |
| 9 | Wolfram via MCP: curated data and exact algorithms | Wolfram Research |
| 10 | Example: an agent asks Wolfram | Wolfram MCP (live calls) |
| 11 | Anthropic Claude Code on desktop | Anthropic |
| 12 | GitHub Copilot | GitHub |
| 13 | Cursor | Cursor; press |
| 14 | Grok Bot | xAI; press |
| 15 | Four assistants side by side | product sources |
| 16 | Three ways to give an agent hands | product sources |
| 17 | Why local tools matter | product sources |
| 18 | Risks and guardrails | MCP; SerpApi |
| 19 | Trends to watch | synthesis |
| 20 | References | |

## Suggested reading order

1. **Architecture:** Attention Is All You Need → Sparsely-Gated Mixture of Experts → FlashAttention → Mixture of Experts in LLMs (review)
2. **Training at scale:** Scaling Laws for Neural Language Models → Training Compute-Optimal Large Language Models
3. **Reasoning:** Chain-of-Thought Prompting
4. **Alignment:** InstructGPT (RLHF) → Direct Preference Optimization → DeepSeekMath (GRPO)
5. **Adaptation:** LoRA → Retrieval-Augmented Generation
6. **Evaluation:** The Turing Deception

## Reference books

- Grootendorst, M. & Alammar, J. (2026). *An Illustrated Guide to AI Agents: Concepts and Code for Building Agents with LLMs, Tools, and Memory*. O'Reilly Media.

- Russell, S. & Norvig, P. (2021). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Wolfram, S. (2023). *What Is ChatGPT Doing … and Why Does It Work?* Wolfram Media.
- Bernard, E. (2021). *Introduction to Machine Learning*. Wolfram Media.
- James, G., Witten, D., Hastie, T. & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer.

## Industry and product sources (lectures 3 and 4)

- IBM Think: [O futuro da IA](https://www.ibm.com/br-pt/think/insights/artificial-intelligence-future)
- PwC: [2027 AI business predictions](https://www.pwc.com/us/en/services/ai/ai-predictions.html)
- Deloitte: [Tech Trends 2026](https://www.deloitte.com/us/en/about/press-room/deloitte-tech-trends-2026.html)
- KPMG: [AI Quarterly Pulse Survey](https://kpmg.com/us/en/articles/2025/ai-quarterly-pulse-survey)
- OpenAI: [DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/)
- xAI: [News](https://x.ai/news) · [Introducing Grok Bot](https://x.ai/news/introducing-grok-bot)
- Taalas: [The path to ubiquitous AI](https://taalas.com/the-path-to-ubiquitous-ai/)
- Colibrì: [github.com/JustVugg/colibri](https://github.com/JustVugg/colibri) · [website](https://justvugg.github.io/colibri/)
- Claude Code: [Desktop documentation](https://code.claude.com/docs/en/desktop)
- GitHub Copilot: [Enhance agent mode with MCP](https://docs.github.com/en/enterprise-cloud@latest/copilot/tutorials/enhance-agent-mode-with-mcp)
- Model Context Protocol: [modelcontextprotocol.io](https://modelcontextprotocol.io) · [Joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)
- Wolfram: [MCP for Wolfram Language and Wolfram|Alpha](https://www.wolfram.com/artificial-intelligence/mcp/)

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
- All decks use Verdana on a white background. Charts marked "illustrative" or "schematic" are sketches, not data from the sources.
- Lectures 3 and 4 describe fast-moving products and markets as of December 2026; company performance figures (Taalas, Colibrì, Grok) are the makers' own claims unless stated otherwise.
