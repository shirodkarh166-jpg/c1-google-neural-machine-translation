# C1 · Google Neural Machine Translation

**Deep Learning (MBTC3202) · CA2 · Module 5 · Recurrent Neural Networks**  
Ramrao Adik Institute of Technology · Group 12  
Harsh Shirodkar and Bhargavi Kolhe

## Case study

How did Google improve translation quality while keeping response times short? This case study examines the 2016 Google Translate deployment. It follows a sentence through the LSTM encoder, attention mechanism and decoder, then compares bilingual ratings for Chinese-to-English translations.

## Files

| File | Contents |
| --- | --- |
| [Presentation](GNMT_Group_12_Final.pptx) | Eight slides, including the data requirement canvas on slide 4 and the class question and answer on slide 7 |
| [Source log](GNMT_Source_Log.pdf) | Numerical claims by slide, primary sources and calculation details |
| [AI-use declaration](GNMT_AI_Declaration.pdf) | How Group 12 used AI in preparing the case study |

## Interpreting the results

In [Wu et al., Table 10](https://arxiv.org/pdf/1609.08144#page=19), Chinese-to-English translations received mean scores of 3.694 for the phrase-based system, 4.263 for GNMT and 4.636 for human translations. GNMT closed approximately 60% of the original rating gap.

The training figures for the public English-to-French benchmark describe a separate experiment. The classroom examples and review-time estimate illustrate the method. This repository analyses published results and includes no model implementation or training data.

## Primary sources

- [Wu et al. (2016), Google’s Neural Machine Translation System](https://arxiv.org/abs/1609.08144)
- [Google Research (2016), A Neural Network for Machine Translation, at Production Scale](https://research.google/blog/a-neural-network-for-machine-translation-at-production-scale/)
- [Caswell and Liang (2020), Recent Advances in Google Translate](https://research.google/blog/recent-advances-in-google-translate/)
- [General Data Protection Regulation, Articles 5, 6 and 44](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
