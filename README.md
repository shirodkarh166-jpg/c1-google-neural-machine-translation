# Google Neural Machine Translation (GNMT)

**Deep Learning (MBTC3202) — CA2 Case Study | Case C1 | Module 5: Recurrent Neural Networks**

Ramrao Adik Institute of Technology, D. Y. Patil Deemed to be University

**Group 12**  
Harsh Shirodkar — 24MT7042  
Bhargavi Kolhe — 24MT7024  
Faculty guide: Mr. Samyak Katke

## Overview

This research-based case study examines Google's 2016 transition from phrase-based machine translation (PBMT) to GNMT. It explains the earlier translation problem, the LSTM encoder-decoder architecture, attention, wordpiece representation, training, data requirements, published results, deployment and limitations. The presentation focuses on the WMT 2014 English-to-French benchmark; the Chinese-to-English launch is discussed separately as evidence of real-world deployment.

## Key findings

- The WMT English-to-French benchmark used 36 million training sentence pairs.
- GNMT uses eight encoder and eight decoder layers of LSTM, together with attention and residual connections.
- The whole-word model scored 37.90 BLEU; the 32,000-wordpiece model scored 38.95 BLEU in the single-model comparison (Table 4).
- In Table 9, human ratings were 3.87 for PBMT, 4.46 for the ensemble of eight GNMT models before reinforcement learning, and 4.82 for human translations. GNMT closed about 62% of the original rating gap: (4.46 - 3.87) / (4.82 - 3.87). This is not accuracy.
- At its separate Chinese-to-English production launch, GNMT served about 18 million translations daily.

## Submission files

| File | Description |
| --- | --- |
| [GNMT_Group_12_Final.pptx](GNMT_Group_12_Final.pptx) | Final 12-slide presentation in RAIT format |
| [GNMT_Source_Log.pdf](GNMT_Source_Log.pdf) | Claim-by-claim sources for the revised slides |
| [GNMT_AI_Declaration.pdf](GNMT_AI_Declaration.pdf) | AI-use declaration |
| README.md | Case overview and references |

## Scope

This is a secondary analysis of published research. Group 12 did not train GNMT or reproduce Google's experiments. The language examples, review-time estimate and proposed monitoring measures are illustrative. No source code or trained model is submitted because this is a research case study.

## References

1. Wu et al. (2016). [Google’s Neural Machine Translation System: Bridging the Gap between Human and Machine Translation](https://arxiv.org/abs/1609.08144).
2. Le & Schuster (2016). [A Neural Network for Machine Translation, at Production Scale](https://research.google/blog/a-neural-network-for-machine-translation-at-production-scale/).
3. Caswell & Liang (2020). [Recent Advances in Google Translate](https://research.google/blog/recent-advances-in-google-translate/).
