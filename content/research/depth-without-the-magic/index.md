---
title: Depth Without the Magic
date: 2026-12-10
summary: Gradient descent finds different solutions depending on how a model is parametrized. What happens when the optimizer no longer cares?
math: false
aliases:
  - /blog/depthwitouththemagic/
---

I got into ML through this paper. Before that, I had never heard of machine learning models, and I found it fascinating that when we have many optima, very cool things can happen. That is the whole idea of the paper: the "cool thing" called inductive bias. We discuss how different parametrizations change where the optimizer converges, which leads to interesting emergent properties. This is already fun, but then our idea was: if parametrizations are what make these properties emerge, what if we collapsed them? This is where NGD comes into the picture. NGD (natural gradient descent) is an optimizer that is, in theory, parametrization invariant, so whichever parametrization we use, we should always get the same trajectory. This is what you can see in the figure above. With gradient descent, two parametrizations lead to two trajectories, but NGD collapses them into one. So we asked: which trajectory is it? Can we describe it?

It was a very fun first project and I loved working with my co-authors Ferenc Huszár and Anna Mészáros. If you are interested, you can read the paper at [arxiv.org/abs/2111.11542](https://arxiv.org/abs/2111.11542).

**Inductive bias:** the inherent bias that comes from the optimizer, the model or something else, which "makes the choice" between the optima.
