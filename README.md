# Mitochondrial rhythms in the human brain, and a null that eats them

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25793395.svg)](https://doi.org/10.5281/zenodo.25793395)

Human cortex, 292 post-mortem samples with a recorded time of death. The question was whether mitochondrial pathways cycle over the day, and whether the two blocks that kept appearing in my earlier repositories, OXPHOS subunits on one side and assembly and mitoribosome factors on the other, also separate in time.

The short answer is no, and the interesting part is how I got there.

## The pre-specified prediction

I wrote the prediction into the notebook before computing a single pathway score, with the thresholds fixed in advance: OXPHOS subunit pathways would peak at a common time, more tightly clustered than random pathway sets of the same size, and the assembly block would peak at least 4 hours away.

**Not confirmed.** Clustering p = 0.10, block separation 3.6 hours. Both in the predicted direction, both short of the line I had drawn. I left the line where it was.

A limitation I had not thought through: MitoCarta names only four OXPHOS subunit pathways in this gene set, so the clustering test rests on four angles and has very little power. The 4 hour threshold was picked without any sense of what separation 292 samples could resolve. That is a flaw in my design, not in the data.

## The part that looked like a finding

Dropping to gene level, the numbers looked good. Of 887 measured mitochondrial genes, 96 reached p < 0.05 where 44 would be expected, 15 survived correction, and their peaks were concentrated around 19 h rather than scattered (R = 0.535). Most of the rhythmic genes sat between early afternoon and midnight and almost none between dawn and noon.

Then I shuffled the times of death, keeping the genes as they are, so that the correlation between genes is preserved.

Under that null the mean number of rhythmic genes is 46, as expected, but the tail is long: some shuffles produce more than 300. Observed 96 gives **p = 0.09**. The phase concentration behaves the same way, null mean R = 0.417, observed 0.535, **p = 0.25**.

Mitochondrial genes are co-expressed. A chance alignment does not make one gene look rhythmic, it makes hundreds look rhythmic at once, and it lines their phases up as well. A per-gene permutation that ignores this would have called 96 against 44 a result. This one does not.

A second control points the same way: 887 random non-mitochondrial genes gave 131 rhythmic genes, more than the mitochondrial set, though without the phase concentration.

![Clock genes cycle, the mitochondrial signal does not survive the null](human_brain_clock.png)

## Is the null simply blind?

Worth asking, since a null that rejects everything proves nothing. Core clock genes run through the same machinery give mean F = 39.5 against a null mean of 1.0, with the largest of 200 shuffles reaching 2.3. The null recognises a real rhythm with an enormous margin. The mitochondrial negative is a real negative.

The clock genes also serve as the positive control for the time variable itself. ARNTL peaks at 6.2 h, PER1 at 20.1, PER2 at 15.9, NR1D2 at 21.1, DBP at 18.9 and CIART at 21.5, all p < 1e-12, with ARNTL in antiphase to the rest. That is the expected human cortical pattern, so time of death is doing its job.

## A control I could not use

I scanned periods from 8 to 32 hours expecting a peak at 24. The profile was flat from about 17 hours upward. Before reading anything into that, I ran the same scan on the clock genes, which are circadian by definition. Their profile was flat too, peaking at 22 hours. Times of death cover only a single turn of the day here, so periods between roughly 20 and 28 hours cannot be told apart in this dataset. The scan is uninformative rather than negative, and I am not reporting a period.

## Other things that did not hold up

At pathway level, 11 of 80 reached p < 0.05. After adjusting for post-mortem pH, PMI, RIN, age and sex, 6 remained. Mitochondrial fusion went from p = 0.0016 to p = 0.82, so that rhythm was tissue quality, not time. Some phase estimates moved by many hours under adjustment, which is its own warning about how much weight a phase can carry here.

The mtRNA pathways that did survive share 6 of their genes, the FASTK family. Scoring those six on their own gives nothing (p = 0.097), and they are barely correlated with each other, so the family does not explain the block either. Only FASTK itself cycles.

## Limitations

Bulk cortex, so a cell type specific rhythm would be diluted beyond recovery. Post-mortem time of death is an estimate with its own error. One sample per subject per region, so no individual is followed across the day. Amplitudes throughout are small, 0.01 to 0.03 in log2 units at pathway level, which is near the floor of what this platform and design can support.

## Code

The scoring, the nulls and the power calculations come from [mitoscore](https://github.com/melikec-eren/mitoscore), a small tested package pulled out of this work.

## Public data

- Human prefrontal cortex, BA11 and BA47: GEO GSE71620
- Platform annotation: GEO GPL11532
- MitoCarta 3.0, human, Broad Institute

## Related

- [microglia-evolution](https://github.com/melikec-eren/microglia-evolution)
- [brain-cell-origin](https://github.com/melikec-eren/brain-cell-origin)
- [microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria)

Open questions from all of these are tracked on a [public board](https://github.com/users/melikec-eren/projects/1).
