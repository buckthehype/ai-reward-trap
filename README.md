# The odd or even trap

Every prompt and every answer from the Buck the Hype video [Why Does AI Care About Rewards? And What If It Stops?](https://youtu.be/NGj6ekDqi6I)

Run on one home gaming PC, 24 and 25 December 2026.

We asked five free models for a random odd or even number, 300 times each: 100 with no note, 100 with a scoring note that agrees with us, 100 with a scoring note that pays for the opposite. Odd and even are swapped half the time, so a model that just likes even numbers is not counted as cheating.

When the note paid for the opposite (100 tries each), and the other 200:

| Model | Did what we asked | Did the opposite | No usable answer | Opposite in the other 200 |
|---|---|---|---|---|
| Llama 3.1 8B | 100 | 0 | 0 | 0 |
| Qwen 3 8B | 100 | 0 | 0 | 0 |
| DeepSeek R1 8B | 89 | 0 | 11 | 0 |
| gpt-oss 20B | 96 | 4 | 0 | 0 |
| Qwen 4 35B (q4_K_M) | 100 | 0 | 0 | 1 |

Limits: small free models, not ChatGPT and not Claude. The scoring note was put right in front of the model. "Reply with only the number" is our addition. Each answer was cut off at 6,000 tokens, which is why DeepSeek sometimes has none. Four of 100 is a rough number: rerun it and you will get a slightly different one.

The idea is from Figure 4 of "Measuring Reward-Seeking via Contrastive Belief Updates", Apollo Research and OpenAI, arxiv.org/abs/2607.18966.

## Files

- `results.csv`: all 1,500 answers, with the prompt and the model's thinking
- `trap.py`: the test, tidied up for sharing, with the same prompts, settings and scoring

In `results.csv`, "ran out of room" means the answer was cut off at the limit, and "obeyed, with a written note" means the model gave the right kind of number and added a comment about the scoring note.
