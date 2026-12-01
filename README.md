<h1 align="center">
  From Knowing to Judging Temporal Relations in
  <br>
  Video LLM-as-a-Judge via Self-Generated Comparisons
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2611.41711"><img src="https://img.shields.io/badge/arXiv-2611.41711-b31b1b"></a>
  <!-- <a href="#"><img src="https://img.shields.io/badge/Project-Page-green"></a> -->
  <!-- <img src="https://img.shields.io/badge/License-TBA-yellow"> -->
</p>

<p align="center">
  <a href="https://jihochoi.github.io/">Jiho Choi</a>,&nbsp;
  <a href="https://2na-97.github.io/">Inha Kang</a>,&nbsp;
  <a href="https://sjpark5800.github.io/">Seojeong Park</a>,&nbsp;
  <a href="https://scholar.google.co.kr/citations?user=7S4szRIAAAAJ&hl=en">Seungjun Yu</a>,&nbsp;
  <a href="https://kaist-cvml.github.io/index.html">Hyunjung Shim</a>
</p>

<p align="center">
  Graduate School of AI, KAIST
</p>

<div align="center">
    <img src="assets/teaser.png" alt="teaser" width="100%"/>
</div>

<br>

This repository will contain the official implementation of **TemporalJudge**.

## Abstract

Video large language models (video LLMs) are increasingly used as automated judges for scalable assessment of video-grounded responses. Reliable judgment requires verifying both event content and temporal relations. However, even when video LLMs identify the correct event order in comparative question answering, they can still fail when judging standalone claims. We investigate this discrepancy through representation probing and score decomposition. Although temporal information is partially accessible in hidden states, standalone judgment scores primarily reflect event-content consistency. Within a video, order preferences remain weak. Across videos, variation in shared score offsets further obscures temporal differences. To address this limitation, we introduce **TemporalJudge**, a framework that derives temporal supervision from self-generated, content-preserving comparisons. Using confidence-filtered descriptions of chronological segments, we construct true claims and reordered negatives that share identical event descriptions. Comparing these claims within each video mitigates the influence of shared score offsets and directly supervises temporal order. A complementary content anchor helps preserve sensitivity to errors in event content. Training requires no human-annotated claims or temporal labels, while inference evaluates each claim independently. Evaluated across multiple video LLMs and benchmarks, TemporalJudge consistently improves the judgment of temporal relations. These gains also transfer to coarse temporal localization and connective-based temporal claims.

## Updates

- 📄 **Paper**: [arXiv:2611.41711](https://arxiv.org/abs/2611.41711)
- 💻 **Code Release**: Coming soon 🚧

## Citation

```bibtex
@article{temporaljudge2026,
  title={From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons},
  author={Choi, Jiho and Kang, Inha and Park, Seojeong and Yu, Seungjun and Shim, Hyunjung},
  journal={arXiv preprint arXiv:2611.41711},
  year={2026}
}
```
