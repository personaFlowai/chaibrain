---
title: Attention Is All You Need
source: https://arxiv.org/abs/1706.03762
type: paper
date_reviewed: 2017-06-12
level_reviewed_at: medium
topics: [transformers, attention, sequence-models, deep-learning]
connects_to: []
---

# Attention Is All You Need

## One line
A sequence model built entirely on attention, with no recurrence or convolution, that trains
faster and translates better than the RNN/CNN models before it.

## Core contribution
The Transformer: an architecture that replaces recurrence with self-attention, letting every
position attend to every other position directly. This makes training parallelizable across the
sequence instead of step-by-step, which is the practical unlock as much as the quality gain.

## Primitives
- Self-attention: each token computes a weighted blend of all tokens, weights based on learned
  query/key similarity.
- Multi-head attention: several attention computations in parallel, each learning a different
  relationship.
- Positional encoding: since there's no recurrence, order is injected by adding position
  signals to the inputs.

## How it works
Encoder-decoder stack. Each layer is multi-head self-attention plus a feedforward network, with
residual connections and layer norm. The decoder also attends over the encoder output. No
sequential dependency along the sequence, so the whole thing parallelizes on GPUs.

## Load-bearing assumption
That attention alone can capture the dependencies recurrence was doing, given enough positional
information and depth. The result rests on positional encoding being sufficient to recover order
that recurrence got for free.

## Weak link / open questions
Attention is quadratic in sequence length, so long sequences get expensive fast. (This later
became a whole research area on efficient attention.)

## Practical grounding
Became the foundation for essentially all large language models that followed. The original
framing was machine translation; the bigger impact was everything built on the architecture
afterward.

## My take
(none captured this session)

## Connections
(none yet, first entry)

## Content seeds
(none captured this session)

## Next steps
(none captured this session)
