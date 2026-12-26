---
layout: post
title: "Sign Language & AI – Recent Papers (December 26, 2026)"
date: 2026-12-26 11:23:37 +0000
categories: [sign-language, ai]
tags: [sign-language, AI, ASL, research]
paper_count: 11
paper_catalog_json: >-
  [
    {
      "title": "Every Sign Counts: Human-in-the-Loop Mining for Sign Spotting in News Videos",
      "authors": [
        "Sumit Chaturvedi",
        "Suvrat Chaturvedi",
        "Julie Dorsey"
      ],
      "published": "2026-12-24",
      "tags": [
        "pose-estimation",
        "recognition",
        "translation"
      ],
      "url": "http://arxiv.org/abs/2612.41394v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Progress in sign language translation has been driven by large corpora of subtitled continuous signing, most prominently for British Sign Language (BSL), where sign-spotting has further turned subtitles into sign-level annotations. Such co-articulated annotations, needed to train large-vocabulary sign recognition and shown to improve translation, do not exist for Indian Sign Language (ISL). We build the first, mining a subtitled news channel over several rounds. In each round, a backbone,…",
      "why_it_matters": "This paper is relevant because it tackles sign language translation."
    },
    {
      "title": "Auditing the Evaluation of Sign Language Production with Known-Content Controls",
      "authors": [
        "Anton Pelykh",
        "Ozge Mercanoglu Sincan",
        "Richard Bowden"
      ],
      "published": "2026-12-24",
      "tags": [
        "pose-estimation",
        "translation"
      ],
      "url": "http://arxiv.org/abs/2612.41070v1",
      "source_site": "NeurIPS",
      "task_category": "Sign Language Translation",
      "short_summary": "Sign language is a dense temporal signal which carries meaning through the coordinated movement of hands, face and body. This makes the performance of sign language production (SLP) models difficult to evaluate. In the literature, it is typically measured in two ways: a distance between the generated motion and a reference sequence, and the ability of a sign language translation model to recover the intended sentence from the generated motion, known as back-translation. Both numbers are…",
      "why_it_matters": "This paper is relevant because it tackles sign language translation."
    },
    {
      "title": "KiMamba-FS: Kinematic Keyframe Selection and Text-Guided Mamba for Few-Shot Sign Language Recognition",
      "authors": [
        "Trong Tran",
        "Duc Cuong Pham",
        "Dat Tran-Anh",
        "Van Thuong Vu",
        "Nam Vu"
      ],
      "published": "2026-12-23",
      "tags": [
        "ASL",
        "recognition",
        "transformer"
      ],
      "url": "http://arxiv.org/abs/2612.38650v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Few-Shot Sign Language Recognition (FSLR) aims to recognize unseen sign categories from only a few labeled examples, reducing the dependence on large annotated corpora. This task remains challenging because sign videos contain fine-grained spatiotemporal dynamics, while supervision is highly limited. Although Transformer-based models can capture long-range temporal dependencies, their quadratic complexity with respect to sequence length limits their efficiency for video modeling. In contrast,…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "Few-Shot Sign Language Recognition via Dynamic Text and Sequential Label Pairing",
      "authors": [
        "Trong Tran Van",
        "Hoai Nam Vu",
        "Duc Cuong Pham",
        "Manh Dung Nguyen",
        "Dat Tran-Anh",
        "Cuong Pham"
      ],
      "published": "2026-12-23",
      "tags": [
        "ASL",
        "neural-network",
        "pose-estimation",
        "recognition"
      ],
      "url": "http://arxiv.org/abs/2612.38530v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Current multimodal contrastive learning frameworks for Sign Language Recognition (SLR) might often face on challenges such as complex, semantically imbalanced, and high-dimensional video kinematics that are supervised by sparse and static text glosses. Those might limit the learning of fine-grained physical movements, degrading representation quality in low-resource scenarios. To address these challenges, we propose DPSign-FL, a novel few-shot framework that incorporates dense semantic…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "ISL-Connect: A Large-Scale Real-World Indian Sign Language Dataset Collected from Deaf Signers",
      "authors": [
        "Sudhamsu Mouli",
        "Nithin Raj K",
        "Ananay Gupta",
        "Tejal Dahake",
        "Anushka Pandit",
        "Riya Gandhi",
        "Sahir Shahryar",
        "Anuja Pinge",
        "Muskan Shaikh",
        "William C Neubauer",
        "Celeste Mason",
        "Ken Takaki",
        "Swaroop Joshi",
        "Sravan Danda",
        "Surjya Ghosh",
        "Thad Starner",
        "Sougata Sen"
      ],
      "published": "2026-12-20",
      "tags": [
        "ASL",
        "recognition"
      ],
      "url": "http://arxiv.org/abs/2612.32802v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Large-scale video datasets that capture real-world variability across users and environments are essential for building robust sign language recognition systems, particularly for mobile applications used on the move. However, large-scale datasets for Indian Sign Language (ISL) remain limited, especially in free-living conditions. To address this gap, we introduce ISL-Connect, a large-scale video dataset of isolated ISL words collected from 15 Deaf signers using commodity tablets in…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "SignEcho: Asymmetric Unification and Self-Verification for Isolated Sign Language Recognition and Generation",
      "authors": [
        "Chang Liu",
        "Niccolò Biondi",
        "Ke Han",
        "Gloria Isotton",
        "Teng Long",
        "Feng Xue",
        "Davide Talon",
        "Elisa Ricci"
      ],
      "published": "2026-12-13",
      "tags": [
        "ASL",
        "recognition",
        "translation"
      ],
      "url": "http://arxiv.org/abs/2612.20616v2",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Recent efforts to unify sign language recognition and generation typically adopt a shared motion representation, either discrete tokens or continuous features. However, the two tasks have different modeling requirements, as recognition benefits from continuous features that keep the fine hand details separating similar signs, whereas generation favors discrete tokens that select one of the many valid motions of a gloss. Moreover, existing unified models largely focus on joint training, leaving…",
      "why_it_matters": "This paper is relevant because it tackles sign language translation."
    },
    {
      "title": "Attention to Sign: Multilingual Transfer Learning for Low-Resource Khmer Sign Language Recognition",
      "authors": [
        "Sovandy Phal",
        "Vat Vann",
        "Hangcheav Chhi",
        "Meakputsoktheara Mony",
        "Panhaprasith Chim",
        "Hengsreng Toek",
        "Rottana Ly"
      ],
      "published": "2026-12-12",
      "tags": [
        "neural-network",
        "pose-estimation",
        "recognition",
        "transformer"
      ],
      "url": "http://arxiv.org/abs/2612.20018v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Khmer Sign Language (KSL) is used daily by Cambodia's Deaf community, yet remains almost entirely unsupported by automatic recognition. Prior work from our institution found that MediaPipe keypoints generalize better than raw RGB frames under limited data. Building on this, we present a KSL isolated sign recognition system coupling an anatomically structured, visibility-aware Graph Convolutional Network (GCN) with a temporal Transformer encoder and a CLS token. Unlike a generic skeleton GCN,…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "FIND: Boosting Gloss-Free Sign Language Translation with Fine-Grained Action Descriptions",
      "authors": [
        "Rui Zhao",
        "Xuewen Zhong",
        "Yuegan Yi",
        "Haoran Chen",
        "Xiaoyun Zheng",
        "Jiaqi Song",
        "Yidong Chen"
      ],
      "published": "2026-12-11",
      "tags": [
        "ASL",
        "pose-estimation",
        "translation"
      ],
      "url": "http://arxiv.org/abs/2612.18503v1",
      "source_site": "AAAI",
      "task_category": "Sign Language Translation",
      "short_summary": "Accurate sign language translation (SLT) relies on a precise understanding of sign actions. While gloss-based supervision has demonstrated empirical gains in SLT performance, its costly expert annotation and reliance on language-specific lexicons and conventions motivate a shift toward gloss-free SLT. Such methods rely exclusively on target sentences, which capture overall semantics but provide limited supervision for underlying sign actions. Recent efforts leverage multi-modal large language…",
      "why_it_matters": "This paper is relevant because it tackles sign language translation."
    },
    {
      "title": "Towards Few-Shot Sign Language Recognition",
      "authors": [
        "Haoran Chen",
        "Rui Zhao",
        "Yang Zhang",
        "Yuegan Yi",
        "Xuewen Zhong",
        "Tanzhuo Yang",
        "Yidong Chen"
      ],
      "published": "2026-12-11",
      "tags": [
        "ASL",
        "pose-estimation",
        "recognition"
      ],
      "url": "http://arxiv.org/abs/2612.18177v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Isolated sign language recognition (SLR) typically assumes a fixed gloss vocabulary with sufficient labeled videos for each category. However, emerging concepts and domain-specific applications often introduce new glosses for which only a few labeled examples are available. Existing few-shot recognition protocols mainly evaluate models over small candidate sets, such as 5-way or 10-way classification, which may substantially underestimate the difficulty of SLR over large gloss vocabularies. In…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "RGB vs. Landmark Based Deep Learning for Word Level ASL Recognition",
      "authors": [
        "KaiJun He",
        "Yaw Ofori-Addae",
        "Emma Park",
        "Shi Ming Chung",
        "Alhassan S. Yasin"
      ],
      "published": "2026-12-10",
      "tags": [
        "ASL",
        "pose-estimation",
        "recognition"
      ],
      "url": "http://arxiv.org/abs/2612.17634v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "Word-level sign language recognition from video is a prerequisite for practical sign-to-text tools, yet it remains difficult because signs are dynamic, signer-dependent, and recorded under highly variable conditions. We investigate word-level American Sign Language (ASL) recognition from short clips of the MS-ASL dataset using two deep-learning pipelines that differ in their input representation: an appearance-based CNN-LSTM that couples a pretrained ResNet-18 frame encoder with a recurrent…",
      "why_it_matters": "This paper is relevant because it advances sign language recognition."
    },
    {
      "title": "SignFlow-SLT: Towards Practical Continuous Russian Sign Language Translation Through Data, Architecture, and Training",
      "authors": [
        "Ilya Ovodov",
        "Petr Surovtsev",
        "Marina Bessmertnaia",
        "Ilia Mistiurin",
        "Maxim Kashirin",
        "Mars Karamov",
        "Alexander Kapitanov",
        "Alexander Nagaev"
      ],
      "published": "2026-12-08",
      "tags": [
        "pose-estimation",
        "recognition",
        "translation"
      ],
      "url": "http://arxiv.org/abs/2612.13984v1",
      "source_site": "arXiv",
      "task_category": "Sign Language Recognition",
      "short_summary": "We present SignFlow-SLT, a gloss-free sign language translation system that translates continuous Russian Sign Language (RSL) and Signed Russian (SR) directly from RGB video into written Russian. This work investigates the interplay between training data composition, model architecture, and training strategy in developing practical SLT systems. We construct a large-scale corpus comprising 2.33 million video recordings totaling approximately 6,100 hours and demonstrate the importance of…",
      "why_it_matters": "This paper is relevant because it tackles sign language translation."
    }
  ]
---


<style>
:root {
  --card-border: #e0e4ec;
  --card-bg: #f9fafc;
  --chip-bg: #eef2ff;
  --chip-text: #162447;
  --accent: #3d5afe;
}
.paper-filter-panel {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin: 1.5rem 0;
  border: 1px solid var(--card-border);
  border-radius: 0.75rem;
  padding: 1rem;
  background: #fff;
}
.filter-group {
  flex: 1 1 240px;
}
.filter-group strong {
  display: block;
  margin-bottom: 0.5rem;
}
.filter-btn {
  border: 1px solid var(--card-border);
  border-radius: 999px;
  padding: 0.35rem 0.9rem;
  margin: 0.25rem 0.35rem 0 0;
  background: #fff;
  cursor: pointer;
  font-size: 0.9rem;
}
.filter-btn.active {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
}
.filter-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.paper-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin: 1.5rem 0;
}
.paper-card {
  border: 1px solid var(--card-border);
  border-radius: 1rem;
  padding: 1.1rem;
  background: var(--card-bg);
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}
.paper-chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  font-size: 0.8rem;
}
.chip {
  background: var(--chip-bg);
  color: var(--chip-text);
  border-radius: 999px;
  padding: 0.1rem 0.65rem;
}
.paper-links a {
  text-decoration: none;
  color: var(--accent);
  font-weight: 600;
}
.paper-summary {
  font-size: 0.92rem;
  line-height: 1.35rem;
}
.snapshot-table {
  width: 100%;
  border-collapse: collapse;
  margin: 1rem 0;
  font-size: 0.95rem;
}
.snapshot-table th,
.snapshot-table td {
  border: 1px solid var(--card-border);
  padding: 0.45rem 0.6rem;
  text-align: left;
}
.snapshot-table thead {
  background: var(--card-bg);
}
</style>

This digest compiles recent arXiv publications on sign-language translation, recognition, and related gesture research. The content is structured to make it easy to browse by task or venue.

*Generated on December 26, 2026 at 11:23 UTC with 11 papers.*

### Source snapshot
<table class="snapshot-table">
  <thead>
    <tr><th>Source</th><th>Papers</th></tr>
  </thead>
  <tbody>
    <tr><td>arXiv</td><td>9</td></tr>
    <tr><td>NeurIPS</td><td>1</td></tr>
    <tr><td>ICML</td><td>0</td></tr>
    <tr><td>ICLR</td><td>0</td></tr>
    <tr><td>AAAI</td><td>1</td></tr>
    <tr><td>IJCAI</td><td>0</td></tr>
    <tr><td>ACL</td><td>0</td></tr>
    <tr><td>NAACL</td><td>0</td></tr>
    <tr><td>EMNLP</td><td>0</td></tr>
    <tr><td>COLING</td><td>0</td></tr>
    <tr><td>CVPR</td><td>0</td></tr>
    <tr><td>ICCV</td><td>0</td></tr>
    <tr><td>ECCV</td><td>0</td></tr>
  </tbody>
</table>


### Task spotlight
<table class="snapshot-table">
  <thead>
    <tr><th>Task</th><th>Papers</th></tr>
  </thead>
  <tbody>
    <tr><td>Sign Language Recognition</td><td>9</td></tr>
    <tr><td>Sign Language Translation</td><td>2</td></tr>
    <tr><td>Sign Language Production</td><td>0</td></tr>
    <tr><td>Other Sign Language Topic</td><td>0</td></tr>
    <tr><td>Co-speech Gesture Generation</td><td>0</td></tr>
    <tr><td>Gesture Recognition</td><td>0</td></tr>
  </tbody>
</table>


Use the filters below to mix-and-match conference venues and the task-driven taxonomy popularised by the awesome list. Hover over cards to explore summaries or click through to the original paper/code links.

<div class="paper-filter-panel"><div class="filter-group" data-group="task"><strong>Task focus</strong><button class="filter-btn active" data-filter-group="task" data-filter-value="all">All</button><button class="filter-btn" data-filter-group="task" data-filter-value="sign-language-recognition">Sign Language Recognition (9)</button><button class="filter-btn" data-filter-group="task" data-filter-value="sign-language-translation">Sign Language Translation (2)</button><button class="filter-btn" data-filter-group="task" data-filter-value="sign-language-production" disabled aria-disabled='true'>Sign Language Production (0)</button><button class="filter-btn" data-filter-group="task" data-filter-value="other-sign-language-topic" disabled aria-disabled='true'>Other Sign Language Topic (0)</button><button class="filter-btn" data-filter-group="task" data-filter-value="co-speech-gesture-generation" disabled aria-disabled='true'>Co-speech Gesture Generation (0)</button><button class="filter-btn" data-filter-group="task" data-filter-value="gesture-recognition" disabled aria-disabled='true'>Gesture Recognition (0)</button></div><div class="filter-group" data-group="source"><strong>Conference & source</strong><button class="filter-btn active" data-filter-group="source" data-filter-value="all">All</button><button class="filter-btn" data-filter-group="source" data-filter-value="arxiv">arXiv (9)</button><button class="filter-btn" data-filter-group="source" data-filter-value="neurips">NeurIPS (1)</button><button class="filter-btn" data-filter-group="source" data-filter-value="icml" disabled aria-disabled='true'>ICML (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="iclr" disabled aria-disabled='true'>ICLR (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="aaai">AAAI (1)</button><button class="filter-btn" data-filter-group="source" data-filter-value="ijcai" disabled aria-disabled='true'>IJCAI (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="acl" disabled aria-disabled='true'>ACL (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="naacl" disabled aria-disabled='true'>NAACL (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="emnlp" disabled aria-disabled='true'>EMNLP (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="coling" disabled aria-disabled='true'>COLING (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="cvpr" disabled aria-disabled='true'>CVPR (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="iccv" disabled aria-disabled='true'>ICCV (0)</button><button class="filter-btn" data-filter-group="source" data-filter-value="eccv" disabled aria-disabled='true'>ECCV (0)</button></div></div>
<div class="paper-grid" id="paper-grid">
<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>Every Sign Counts: Human-in-the-Loop Mining for Sign Spotting in News Videos</h3>
  <p class="paper-authors"><strong>Authors:</strong> Sumit Chaturvedi, Suvrat Chaturvedi, Julie Dorsey</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-24</p>
  <p class="paper-tags"><strong>Tags:</strong> pose-estimation, recognition, translation</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.41394v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Progress in sign language translation has been driven by large corpora of subtitled continuous signing, most prominently for British Sign Language (BSL), where sign-spotting has further turned subtitles into sign-level annotations. Such co-articulated annotations, needed to train large-vocabulary sign recognition and shown to improve translation, do not exist for Indian Sign Language (ISL). We build the first, mining a subtitled news channel over several rounds. In each round, a backbone,…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it tackles sign language translation.
  </div>
</article>

<article class="paper-card" data-source="neurips" data-task="sign-language-translation">
  <div class="paper-chip-row">
    <span class="chip">NeurIPS</span>
    <span class="chip">Sign Language Translation</span>
  </div>
  <h3>Auditing the Evaluation of Sign Language Production with Known-Content Controls</h3>
  <p class="paper-authors"><strong>Authors:</strong> Anton Pelykh, Ozge Mercanoglu Sincan, Richard Bowden</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-24</p>
  <p class="paper-tags"><strong>Tags:</strong> pose-estimation, translation</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.41070v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Sign language is a dense temporal signal which carries meaning through the coordinated movement of hands, face and body. This makes the performance of sign language production (SLP) models difficult to evaluate. In the literature, it is typically measured in two ways: a distance between the generated motion and a reference sequence, and the ability of a sign language translation model to recover the intended sentence from the generated motion, known as back-translation. Both numbers are…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it tackles sign language translation.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>KiMamba-FS: Kinematic Keyframe Selection and Text-Guided Mamba for Few-Shot Sign Language Recognition</h3>
  <p class="paper-authors"><strong>Authors:</strong> Trong Tran, Duc Cuong Pham, Dat Tran-Anh, Van Thuong Vu, Nam Vu</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-23</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, recognition, transformer</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.38650v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Few-Shot Sign Language Recognition (FSLR) aims to recognize unseen sign categories from only a few labeled examples, reducing the dependence on large annotated corpora. This task remains challenging because sign videos contain fine-grained spatiotemporal dynamics, while supervision is highly limited. Although Transformer-based models can capture long-range temporal dependencies, their quadratic complexity with respect to sequence length limits their efficiency for video modeling. In contrast,…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>Few-Shot Sign Language Recognition via Dynamic Text and Sequential Label Pairing</h3>
  <p class="paper-authors"><strong>Authors:</strong> Trong Tran Van, Hoai Nam Vu, Duc Cuong Pham, Manh Dung Nguyen, Dat Tran-Anh, Cuong Pham</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-23</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, neural-network, pose-estimation, recognition</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.38530v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Current multimodal contrastive learning frameworks for Sign Language Recognition (SLR) might often face on challenges such as complex, semantically imbalanced, and high-dimensional video kinematics that are supervised by sparse and static text glosses. Those might limit the learning of fine-grained physical movements, degrading representation quality in low-resource scenarios. To address these challenges, we propose DPSign-FL, a novel few-shot framework that incorporates dense semantic…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>ISL-Connect: A Large-Scale Real-World Indian Sign Language Dataset Collected from Deaf Signers</h3>
  <p class="paper-authors"><strong>Authors:</strong> Sudhamsu Mouli, Nithin Raj K, Ananay Gupta, Tejal Dahake, Anushka Pandit, Riya Gandhi, Sahir Shahryar, Anuja Pinge, Muskan Shaikh, William C Neubauer, Celeste Mason, Ken Takaki, Swaroop Joshi, Sravan Danda, Surjya Ghosh, Thad Starner, Sougata Sen</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-20</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, recognition</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.32802v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Large-scale video datasets that capture real-world variability across users and environments are essential for building robust sign language recognition systems, particularly for mobile applications used on the move. However, large-scale datasets for Indian Sign Language (ISL) remain limited, especially in free-living conditions. To address this gap, we introduce ISL-Connect, a large-scale video dataset of isolated ISL words collected from 15 Deaf signers using commodity tablets in…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>SignEcho: Asymmetric Unification and Self-Verification for Isolated Sign Language Recognition and Generation</h3>
  <p class="paper-authors"><strong>Authors:</strong> Chang Liu, Niccolò Biondi, Ke Han, Gloria Isotton, Teng Long, Feng Xue, Davide Talon, Elisa Ricci</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-13</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, recognition, translation</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.20616v2" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Recent efforts to unify sign language recognition and generation typically adopt a shared motion representation, either discrete tokens or continuous features. However, the two tasks have different modeling requirements, as recognition benefits from continuous features that keep the fine hand details separating similar signs, whereas generation favors discrete tokens that select one of the many valid motions of a gloss. Moreover, existing unified models largely focus on joint training, leaving…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it tackles sign language translation.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>Attention to Sign: Multilingual Transfer Learning for Low-Resource Khmer Sign Language Recognition</h3>
  <p class="paper-authors"><strong>Authors:</strong> Sovandy Phal, Vat Vann, Hangcheav Chhi, Meakputsoktheara Mony, Panhaprasith Chim, Hengsreng Toek, Rottana Ly</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-12</p>
  <p class="paper-tags"><strong>Tags:</strong> neural-network, pose-estimation, recognition, transformer</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.20018v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Khmer Sign Language (KSL) is used daily by Cambodia's Deaf community, yet remains almost entirely unsupported by automatic recognition. Prior work from our institution found that MediaPipe keypoints generalize better than raw RGB frames under limited data. Building on this, we present a KSL isolated sign recognition system coupling an anatomically structured, visibility-aware Graph Convolutional Network (GCN) with a temporal Transformer encoder and a CLS token. Unlike a generic skeleton GCN,…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="aaai" data-task="sign-language-translation">
  <div class="paper-chip-row">
    <span class="chip">AAAI</span>
    <span class="chip">Sign Language Translation</span>
  </div>
  <h3>FIND: Boosting Gloss-Free Sign Language Translation with Fine-Grained Action Descriptions</h3>
  <p class="paper-authors"><strong>Authors:</strong> Rui Zhao, Xuewen Zhong, Yuegan Yi, Haoran Chen, Xiaoyun Zheng, Jiaqi Song, Yidong Chen</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-11</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, pose-estimation, translation</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.18503v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Accurate sign language translation (SLT) relies on a precise understanding of sign actions. While gloss-based supervision has demonstrated empirical gains in SLT performance, its costly expert annotation and reliance on language-specific lexicons and conventions motivate a shift toward gloss-free SLT. Such methods rely exclusively on target sentences, which capture overall semantics but provide limited supervision for underlying sign actions. Recent efforts leverage multi-modal large language…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it tackles sign language translation.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>Towards Few-Shot Sign Language Recognition</h3>
  <p class="paper-authors"><strong>Authors:</strong> Haoran Chen, Rui Zhao, Yang Zhang, Yuegan Yi, Xuewen Zhong, Tanzhuo Yang, Yidong Chen</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-11</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, pose-estimation, recognition</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.18177v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Isolated sign language recognition (SLR) typically assumes a fixed gloss vocabulary with sufficient labeled videos for each category. However, emerging concepts and domain-specific applications often introduce new glosses for which only a few labeled examples are available. Existing few-shot recognition protocols mainly evaluate models over small candidate sets, such as 5-way or 10-way classification, which may substantially underestimate the difficulty of SLR over large gloss vocabularies. In…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>RGB vs. Landmark Based Deep Learning for Word Level ASL Recognition</h3>
  <p class="paper-authors"><strong>Authors:</strong> KaiJun He, Yaw Ofori-Addae, Emma Park, Shi Ming Chung, Alhassan S. Yasin</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-10</p>
  <p class="paper-tags"><strong>Tags:</strong> ASL, pose-estimation, recognition</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.17634v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> Word-level sign language recognition from video is a prerequisite for practical sign-to-text tools, yet it remains difficult because signs are dynamic, signer-dependent, and recorded under highly variable conditions. We investigate word-level American Sign Language (ASL) recognition from short clips of the MS-ASL dataset using two deep-learning pipelines that differ in their input representation: an appearance-based CNN-LSTM that couples a pretrained ResNet-18 frame encoder with a recurrent…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it advances sign language recognition.
  </div>
</article>

<article class="paper-card" data-source="arxiv" data-task="sign-language-recognition">
  <div class="paper-chip-row">
    <span class="chip">arXiv</span>
    <span class="chip">Sign Language Recognition</span>
  </div>
  <h3>SignFlow-SLT: Towards Practical Continuous Russian Sign Language Translation Through Data, Architecture, and Training</h3>
  <p class="paper-authors"><strong>Authors:</strong> Ilya Ovodov, Petr Surovtsev, Marina Bessmertnaia, Ilia Mistiurin, Maxim Kashirin, Mars Karamov, Alexander Kapitanov, Alexander Nagaev</p>
  <p class="paper-published"><strong>Published:</strong> 2026-12-08</p>
  <p class="paper-tags"><strong>Tags:</strong> pose-estimation, recognition, translation</p>
  <p class="paper-links"><a href="http://arxiv.org/abs/2612.13984v1" target="_blank" rel="noopener">Read the paper</a></p>
  <div class="paper-summary">
    <strong>Summary:</strong> We present SignFlow-SLT, a gloss-free sign language translation system that translates continuous Russian Sign Language (RSL) and Signed Russian (SR) directly from RGB video into written Russian. This work investigates the interplay between training data composition, model architecture, and training strategy in developing practical SLT systems. We construct a large-scale corpus comprising 2.33 million video recordings totaling approximately 6,100 hours and demonstrate the importance of…
  </div>
  <div class="paper-summary">
    <strong>Why it matters:</strong> This paper is relevant because it tackles sign language translation.
  </div>
</article>
</div>

<script>
(function() {
  const grid = document.getElementById('paper-grid');
  if (!grid) return;
  const cards = Array.from(grid.querySelectorAll('.paper-card'));
  const filterState = { task: 'all', source: 'all' };

  function applyFilters() {
    cards.forEach(card => {
      const taskMatch = filterState.task === 'all' || card.dataset.task === filterState.task;
      const sourceMatch = filterState.source === 'all' || card.dataset.source === filterState.source;
      card.style.display = taskMatch && sourceMatch ? 'flex' : 'none';
    });
  }

  document.querySelectorAll('.filter-group').forEach(group => {
    const groupKey = group.getAttribute('data-group');
    const buttons = Array.from(group.querySelectorAll('.filter-btn'));
    buttons.forEach(btn => {
      btn.addEventListener('click', () => {
        if (btn.disabled) return;
        buttons.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        filterState[groupKey] = btn.getAttribute('data-filter-value');
        applyFilters();
      });
    });
  });
})();
</script>
