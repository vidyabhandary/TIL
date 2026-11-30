# Experience Replay 
— Preventing Catastrophic Forgetting

## **1. Concept**

When an LLM is fine-tuned on specialized data, it can become better at the new task while losing proficiency in previously learned tasks.

This phenomenon is called **catastrophic forgetting**.

**Experience Replay** mitigates this problem by mixing representative examples of previously learned tasks into the new training dataset.

The 80:20 ratio is illustrative, not a universal recommendation.

Research demonstrates that replay-based continual learning can help preserve existing LLM capabilities during subsequent fine-tuning.&#x20;

## **2. Realistic Business Case**

An enterprise fine-tunes its general-purpose LLM for legal contract analysis.

| Capability            | Original LLM | Domain-only training | With replay |
| --------------------- | ------------ | -------------------- | ----------- |
| Contract analysis     | 72%          | 94%                  | 92%         |
| Summarization         | 91%          | 76%                  | 89%         |
| Instruction following | 93%          | 79%                  | 91%         |

Illustrative evaluation results.

Experience replay sacrifices a little domain-specific performance in this example to preserve broader capabilities, potentially making the model more useful across the enterprise.

## **3. When to Use and Avoid**

**Use:** Sequential fine-tuning, domain adaptation and maintaining multipurpose enterprise LLMs.

**Avoid:** When specialization is intentional and preserving previous capabilities is unnecessary, or when previous training data cannot legally be reused.

Replay reduces forgetting but does not guarantee its prevention.

## **4. Architectural Decision Takeaway**

Maintain an approved, representative replay dataset alongside your fine-tuning pipeline. Evaluate both new and previously learned capabilities before promoting a checkpoint.

**Architecture principle:** Optimize fine-tuning for capability retention as well as capability acquisition. Improving one business function should not silently degrade another.

Topic ledger update: Experience Replay / Catastrophic Forgetting Mitigation (G).