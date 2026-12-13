# CrossExam
<h1 align="center">
CrossExam: A Checklist-Based Benchmark for Diagnosing Perceptual Hallucinations in Multimodal LLMs
</h1>

---

<p align="center">
  <strong><em>
    Yihui Zhang<sup>1</sup>,
    Xiang Feng<sup>1</sup>,
    Chi Zhang<sup>1</sup>,
    Xiangrui Yue<sup>1,2</sup>,
    Kewei Wang<sup>3</sup>,<br>
    Yufei Xu<sup>1</sup>,
    Xin Liao<sup>4</sup>,
    Xinbo Gao<sup>5</sup>,
    Jing Zhang<sup>1</sup>
  </em></strong>
</p>

<p align="center">
  <strong>
    <sup>1</sup> School of Computer Science, Wuhan University, China<br>
    <sup>2</sup> Wuhan University of Technology, China<br>
    <sup>3</sup> University of Science and Technology of China, China<br>
    <sup>4</sup> Hunan University, China<br>
    <sup>5</sup> Xidian University, China
  </strong>
</p>

<!-- Add the official arXiv link after publication. -->

## Overview

CrossExam is a diagnostic benchmark for evaluating perceptual hallucinations in multimodal large language models (MLLMs) at the level of atomic visual premises. Each premise represents a visual fact required to solve a problem and is annotated with a standalone question, a reference answer, a hallucination type, and a set of supporting evidence regions. CrossExam aligns three complementary evaluation tasks: Checklist Question Answering, Checklist Evidence Grounding, and Structured Visual Reasoning, enabling fine-grained analysis of isolated perception, spatial grounding, and in-context reasoning.

The benchmark contains **2,709 human-verified problems** and **13,979 atomic visual premises** across OCR, Mathematics, and Science. Evaluations of 14 MLLMs reveal that correct final answers can conceal substantial perceptual errors and grounding failures. The best-performing model's accuracy drops from **88.1% to 49.8%** when faithful perception and exact evidence grounding are additionally required.

<p align="center">
  <img src="./assets/crossexam_overview.png" width="100%" alt="Overview of CrossExam">
</p>

<p align="center">
  Figure 1. CrossExam dataset and evaluation.
</p>

## Release Status

The benchmark dataset, evaluation code, and documentation will be publicly released.

Stay tuned!
