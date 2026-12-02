---
layout: post
title: Where to Approximate in Neurosymbolic Inference?
date: 2026-12-01 12:00:00+0100
description: A bottom-up view of approximate compilation for neurosymbolic inference, instantiated with Tensor Trains.
tags: neurosymbolic tensor-trains knowledge-compilation NeurIPS
categories: research
related_posts: false
---

**Accepted at NeurIPS 2026.** Full paper: [arxiv.org/abs/2611.13862](https://arxiv.org/abs/2611.13862v1)

> **TL;DR:** Using circuits and Tensor Trains (TTs), we build NeSy _approximate compilers_ that scale to problems previously out of reach.

Probabilistic reasoning with neural networks and constraints is crucial, but very hard! Can we find a compromise between computational cost and expressiveness?

Neurosymbolic AI often involves intractable logical queries. The usual solution is to compile the logical formula into a circuit that can answer queries efficiently. And when there are many constraints, to multiply their respective circuits bottom-up into one.

Circuits are powerful but quickly blow up in size. We can scale them to the largest problems with approximations, but _where_ the approximation enters matters a lot.

In our new work **APRICOT**, we unify existing approaches under a three-step bottom-up compilation pipeline. Then we instantiate two steps with Tensor Train decompositions, deriving new pipelines that multiply approximate circuits and recompress their products via SVD- or interpolation-based techniques.

<div class="row justify-content-center">
    <div class="col-12">
        <iframe src="{{ '/assets/html/apricot.html' | relative_url }}?v=magic3"
                frameborder="0"
                scrolling="no"
                style="width: 100%; aspect-ratio: 1020 / 660; border: none;"
                title="Where to approximate in neurosymbolic inference: slides"></iframe>
    </div>
</div>

### Poster

<a href="{{ '/assets/pdf/apricot-neurips2026-poster.pdf' | relative_url }}">
  <img src="{{ '/assets/img/apricot-neurips2026-poster.jpg' | relative_url }}"
       alt="NeurIPS 2026 poster: Where to Approximate in Neurosymbolic Inference?"
       class="img-fluid rounded z-depth-1" style="width: 100%;">
</a>

Click the poster for the full-resolution PDF.
