# Measuring Order-of-Magnitude Estimation Skill with a Daily Game: Instrument Design and Log-Ratio Scoring

**Hafiz Muhammad Salman** · December 2026 · Draft (arXiv cs.HC submission in preparation)

## Abstract
Order-of-magnitude estimation, the ability to approximate a quantity within a factor of a few, is a core quantitative skill exercised in Fermi problems, engineering judgement, and everyday decisions. We describe Magnitudle, a free daily estimation game that operationalises this skill as a repeatable measurement instrument. Each day the instrument presents a small set of target objects with verified sizes and records a single size guess per target. Guesses are scored by the log-ratio between guess and truth, mapped to four bands (spot on, close, warm, far) with thresholds at factors of 1.25, 2, and 5. We show that log-ratio scoring is scale invariant and symmetric between over- and under-estimation, properties that absolute-error scoring lacks, and we describe how target selection controls the span and difficulty of a daily set. A worked analysis of one daily set (7 targets spanning 2.16 orders of magnitude) illustrates the instrument. We close with an evaluation protocol for studying estimation skill longitudinally with daily instruments of this kind. The game is available at [magnitudle](https://www.magnitudle.net/).

## 1. Introduction
Fermi estimation asks a solver to approximate a quantity that cannot be measured directly, by decomposing it into factors that can. The skill is not recall of facts; it is the ability to place a quantity on the correct scale and to refine that placement with anchors. Despite its importance, estimation skill is rarely measured repeatedly in the same individuals over time, because most estimation tasks are one-off exercises.

Daily games offer a measurement opportunity. A daily instrument presents the same task structure every day, with fresh items, and records performance under comparable conditions. An estimation daily game can therefore collect longitudinal estimation data at a scale that laboratory studies cannot easily reach, provided the scoring rule measures estimation quality rather than guessing luck.

This paper describes such an instrument, Magnitudle, and its scoring rule. Our contributions are: (i) a scoring rule based on log-ratios with empirically interpretable bands; (ii) a target selection scheme that controls daily-set span and variant specificity; and (iii) an evaluation protocol for longitudinal estimation-skill studies using daily instruments.

## 2. The Instrument
Each day, the instrument presents a set of target objects. A target is a named object together with a variant qualifier that fixes which instance is meant, for example a soprano ukulele of a specific model, an average male platypus, or a regulation basketball hoop. Variant specificity matters: the size of "a ukulele" is ambiguous across soprano, concert, and baritone instruments, while the size of a named model is a checkable fact. Each target carries a verified true size in metres.

The player enters one guess per target, in metres. One guess per target prevents hill-climbing toward the answer and makes each response a clean sample of the player's prior scale placement. An optional hint names only the order of magnitude and a familiar comparison object, never the answer. Hint use is itself a measurable behaviour: it separates players who need scale placement from players who need refinement.

## 3. Log-Ratio Scoring
Let g > 0 be a guess and t > 0 the true size. The log-ratio error is e(g, t) = |log10(g/t)|. Bands by factor f = max(g/t, t/g): spot on (f <= 1.25), close (1.25 < f <= 2), warm (2 < f <= 5), far (f > 5).

Log-ratio scoring is scale invariant (e(cg, ct) = e(g, t)), symmetric between over- and under-estimation by the same factor, and decomposable: a player's mean e summarises typical multiplicative accuracy, and 10^mean(e) reads as "typically within a factor of X".

## 4. A Worked Daily Set
The daily set of 20 December 2026 contains 7 targets spanning 0.1375 m to 20 m, a span of about 2.16 orders of magnitude: Ukulele (Kala KA-15S, Soprano) 0.535 m; Platypus (Average Male) 0.5 m; NBA basketball hoop 3.913 m; Bumblebee Bat wingspan 0.1375 m; Ferrari 250 GTO 4.4 m; Hippopotamus 3.5 m; Brachiosaurus 20 m. A guess of 0.5 m for the ukulele scores spot on (factor 1.07); a guess of 1.5 m for the platypus scores warm (factor 3).

## 5. Evaluation Protocol
Report per-player daily mean log-ratio error and its geometric factor as the primary skill statistic; report band frequencies by scale class; record hint use as a covariate; model longitudinal change with mixed-effects models on e. Item difficulty is estimable from population response distributions because daily sets are shared.

## 6. Limitations
This paper describes an instrument and a scoring rule; it does not yet report player data. The worked set is a single day. Band thresholds should be validated against player response distributions.

## 7. Conclusion
A daily estimation game, scored by log-ratios, turns a familiar pastime into a measurement instrument for order-of-magnitude estimation skill. The instrument is live and free to play at [magnitudle](https://www.magnitudle.net/), and its daily question feed is public.

## Acknowledgments
This manuscript was prepared with the assistance of an AI writing tool; all claims, data, and references were checked by the author.

## References
- E. Fermi, as recounted in E. Segre, Enrico Fermi: Physicist, University of Chicago Press, 1970.
- H. C. von Baeyer, Fermi's approach to physics, The Physics Teacher, 1983.
- Magnitudle: a free daily estimation game. https://www.magnitudle.net/
