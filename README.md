# Bahdanau-Attention-from-scratch

A PyTorch implementation of *Neural Machine Translation by Jointly Learning to Align and Translate* (Bahdanau et al., 2014).

## Summary

An implementation of Bahdanau additive attention from scratch, comparing attention-based sequence-to-sequence models against traditional fixed-vector encoder-decoder models.

Experiments use Multi30k (English → German).

## Key Results

| Model | Parameters | Test BLEU |
|---|---:|---:|
| Fixed Vector | 13.32M | 24.42 |
| Bahdanau Attention | 13.51M | **33.02** |

**Improvement: +8.6 BLEU points** (mean of 3 seeds).

## BLEU by Sentence Length

| Source Length | Fixed Vector | Attention |
|---|---:|---:|
| 1–10 words | 29.68 | **34.84** |
| 11–15 words | 26.41 | **34.80** |
| 16–20 words | 20.80 | **32.72** |
| 21+ words | 12.85 | **21.48** |

## Visualizations

### BLEU vs Sentence Length

<img src="plots/bleu_vs_length.png" alt="BLEU vs Length" width="500">

### Attention Heatmaps

<p>
<a href="plots/attention_heatmap_0.png"><img src="plots/attention_heatmap_0.png" alt="Attention heatmap, sentence 1" width="32%"></a>
<a href="plots/attention_heatmap_1.png"><img src="plots/attention_heatmap_1.png" alt="Attention heatmap, sentence 2" width="32%"></a>
<a href="plots/attention_heatmap_2.png"><img src="plots/attention_heatmap_2.png" alt="Attention heatmap, sentence 3" width="32%"></a>
</p>

## Reference

Bahdanau, D., Cho, K., Bengio, Y. (2014). [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473).

## License

MIT
