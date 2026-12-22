# Diffusion caching strategies

This repo has a realisation of a homework assignment on imagining and implementing different methods of caching diffusion generation from step to step to address the computation/quality trade-off.

There was a computation budget of 120 TFLOPs, and quality was benchmarked via MSE against images obtained with vanilla generation.

Three methods were implemented as homework:

### Well-done FORA
That was just a selection of steps for FORA.

### Low-rank FORA
The main idea was to make computations with FORA caches even cheaper by using low-rank versions of the caches and reusing the freed-up FLOPs on more denoising steps.

### FORA with separate CFG updates
The main idea was to use FORA more frequently for uncond generation and less frequently for cond generation.


The FLOPs and MSE metrics for DrawBench prompts 0, 23 and 52 are in the table below.

| Method | Mean TFLOPs per image| Mean pixel MSE |
|---|---:|---:|
| Well-done FORA | 104.22 | 0.021490 |
| Low-rank FORA | 117.82 | 0.012909 |
| FORA with separate CFG updates | 119.38 | 0.013454 |


