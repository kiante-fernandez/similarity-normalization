# Similarity-Weighted Divisive Normalization

A toy simulation for exploring how similarity between options might shape choice via divisive normalization. Not a research claim, just a sandbox to poke at an idea.

**Live:** https://kiante-fernandez.github.io/similarity-normalization/

## The idea

Each option *i* has a scalar value `V_i` and a position in an abstract 2D feature space. Choices come out of divisive normalization where the suppression weights between options are set by a similarity kernel over their feature positions:

```
              V_i + e_i
R(i)  =  ----------------------------------
         sigma  +  Sum_j  sim(i,j) * (V_j + e_j)

Choice   =  argmax_i  R(i)      e_i ~ N(0, sigma_i^2)
```

When two options sit close together in feature space, `sim(i,j)` is large and they suppress each other more. That alone is enough to produce the classic **similarity effect**: adding a decoy near one alternative pulls probability *away* from it rather than from its distant competitor.

Three kernels are swappable: exponential `exp(+/- lambda*d)` (Shepard), linear `max(0, 1 +/- lambda*d)`, cosine `cos(theta_ij)`. The **direction** toggle flips whether similar options suppress each other (default) or dissimilar ones do.

## What the app shows

- **Feature Space.** Drag V3 around. Dashed lines show its similarity to V1 and V2.
- **Choice Landscape.** Monte Carlo heatmap of which option wins at every possible V3 position, holding all other parameters fixed. The asymmetry across the V1/V2 midline is the similarity effect.
- **Choice Probability.** Live probabilities for the current V3 position (3500 trials).
- **Sliders.** Option values, per-option noise, kernel parameters `lambda` and `sigma_base`, and V1/V2 separation.

## License

MIT.
