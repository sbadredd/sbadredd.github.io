---
layout: post
title: Where to Approximate in Neurosymbolic Inference?
date: 2026-12-01 12:00:00+0100
description: A bottom-up view of approximate compilation for neurosymbolic inference, instantiated with Tensor Trains.
tags: neurosymbolic tensor-trains knowledge-compilation ICML
categories: research
related_posts: false
---

**Workshop paper:** [CoLoRAI @ ICML 2026](https://grigoris.ece.wisc.edu/workshops/colorai-icml-2026/)

Probabilistic reasoning with neural networks and constraints is crucial, but very hard! Can we find a compromise between computational cost and expressiveness?

Neurosymbolic AI often involves intractable logical queries. The usual solution is to compile the logical formula into a circuit that can answer queries efficiently. And when there are many constraints, to multiply their respective circuits bottom-up into one.

Circuits are powerful but quickly blow up in size. We can scale them to the largest problems with approximations, but _where_ the approximation enters matters a lot.

In our new work, we unify existing approaches under a three-step bottom-up compilation pipeline. Then we instantiate two steps with Tensor Train decompositions, deriving new pipelines that exactly multiply approximate circuits and recompress their products via SVD- or interpolation-based techniques.

<div class="row justify-content-center">
    <div class="col-12">
        <iframe src="{{ '/assets/html/apricot.html' | relative_url }}"
                frameborder="0"
                scrolling="no"
                style="width: 100%; aspect-ratio: 1020 / 660; border: none;"
                title="Where to approximate in neurosymbolic inference: slides"></iframe>
    </div>
</div>
