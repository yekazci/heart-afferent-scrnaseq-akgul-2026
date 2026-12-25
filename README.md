# Single-cell RNA-seq analyses for Akgul Caglar et al. 2026

We sequenced heart-innervating sensory neurons in bulk and found genes enriched in them. Bulk
RNA-seq cannot say whether an enriched gene marks one distinct neuron population or is spread
evenly across many. These scripts answer that by querying three published single-cell atlases
for our genes, which places our populations inside an established cell-type nomenclature.

The analyses support Supplementary Figures S8 and S9 and part of the Discussion in:

> Akgul Caglar, T., Y. E. Kazci, Z. B. Durdu, et al. 2026. "Heart-Specific Spinal and Vagal
> Afferents: Transcriptomic Signatures and Optogenetically Modulated Functional Coupling With
> Cardiomyocytes." *Comprehensive Physiology* 16, no. 4: e70203.
> https://doi.org/10.1002/cph4.70203

## The three datasets and what each answered

**Zeisel et al. 2018, dorsal root ganglion.** Loom file read through SeuratDisk, then violin
plots of our candidate genes across the authors' own cluster assignments. Heart-specific DRG
neurons map to PSNP6, a non-peptidergic cluster carrying `P2rx2`, `Sst`, `Nppb` and `Il31ra`.
The figure contains its own control: `Trpv1` and `Scn10a` stay broad across clusters, as
pan-nociceptor markers should, while the candidate genes collapse onto one. Published as
Figure S8.

**Kupari et al. 2019, vagal sensory neurons.** Expression table and annotation read from GEO
GSE124312, cells restricted to the NG clusters, then queried. Seven of the nine genes are
broadly expressed across clusters. `Hcrtr2` and `Lypd6` are not: both concentrate in NG3, and
`Hcrtr2` appears in that cluster and almost nowhere else. That is the useful result, since
those two genes give a way to reach the cluster experimentally. Published as Figure S9.

**Zhao et al. 2022.** Eight 10x samples read with `Read10X`, one Seurat object each, then
integrated using shared variable features and `FindIntegrationAnchors` with reciprocal PCA.
Used to ask whether `Ptgdr`, `Cckar` and `Ptprr` behave in an independent dataset as our bulk
data suggested. They do, and that agreement is cited in the Discussion.

## A note on method

Two of the three scripts use the original authors' published cluster assignments rather than
re-clustering. That is deliberate. The question was where our genes sit within an established
nomenclature, so re-deriving clusters would have produced labels that no longer matched the
papers we wanted to align with. The Zhao analysis is the exception, because that dataset had
to be integrated across eight samples before anything could be asked of it.

What makes both figures readable is the contrast rather than any single panel. Genes that are
broad stay broad, and the candidates stand out against them.

## Limits

These are analysis scripts from 2022, not a pipeline. Paths point at local copies of the
downloaded data and would need changing. Each script ends with `sessionInfo()`, so the package
versions it ran under are recorded in the file itself.

## Data sources

Zeisel et al. 2018 (mousebrain.org), Kupari et al. 2019 (GEO GSE124312), Zhao et al. 2022.
Analyses used Seurat and SeuratDisk.
