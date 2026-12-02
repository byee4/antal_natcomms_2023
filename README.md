# A super-enhancer-regulated RNA-binding protein cascade drives pancreatic cancer

B. Yee's code for the hnRNP F eCLIP analysis in:

> Antal CE, Oh TG, Aigner S, Luo EC, Yee BA, Campos T, Tiriac H, Rothamel KL, *et al.*, Yeo GW, Downes M, Evans RM. A super-enhancer-regulated RNA-binding protein cascade drives pancreatic cancer. *Nature Communications* 2023;14:5195. https://doi.org/10.1038/s41467-023-40798-6

## Data

- eCLIP reads (this study): SRA BioProject PRJNA678286, runs `SRR13238743` (AA0779E_eCLIP) and `SRR13238742` (AA0779E_eCLIP_Input). No processed eCLIP files were deposited.
- The same BioProject and GEO GSE234078 hold the paper's RNA-seq, ChIP-seq and ATAC-seq data. Those analyses were done by co-authors (see below).
- Supplementary Data 1 ("hnRNP F bound RNAs", 1,650 genes) is the gene list made by the notebook below.

## Contents

| File | Description | Feeds |
|---|---|---|
| `scripts/for_corina/20180905_corina_hnrnpf_clip.yaml` | Input manifest for the single-end eCLIP pipeline (`eCLIP_singleend`, `wf_get_peaks_scatter_se.cwl`; adapters file from the eclip 0.2.2 install; hg19). UMI extraction, adapter trimming, RepBase repeat removal, STAR mapping, PCR duplicate removal, CLIPper peaks, input normalization and peak compression. | hnRNP F peaks in AA0779E cells (the `...peakClusters.normed.compressed.bed` file that the notebook reads, after annotation against GENCODE v19); bigWigs probably used for the Fig. 3b PRMT1 browser tracks (probable) |
| `notebooks/permanent_data/manuscript_figure_check.ipynb` | Reads the annotated, filtered AA0779E peaks (5,530 peaks), keeps peaks with -log10 P >= 3 and log2 FC >= 3, splits multi-gene peaks, and writes the set of bound gene names (1,650; cell 7). Cell 8 writes a second list with multi-gene peaks dropped (1,581), which the paper does not use. | Supplementary Data 1 (1,650 genes, exact match); ">1600 bound RNAs" in Results; eCLIP circle of the Fig. 3a Venn diagram |

## Tools

From the manifest and notebook: YeoLab eCLIP single-end pipeline (CWL; the manifest points to `eclip/0.2.2` adapters, matching "standard eCLIP processing protocol 0.2" in Methods), hg19 STAR index with splice junctions, RepBase repeat index, CLIPper, GENCODE v19 annotation database for peak annotation. The notebook uses pandas in the `python3essential` kernel.

## Co-author analyses (not included)

| Analysis | Co-author(s) | Code |
|---|---|---|
| H3K27ac and Myc ChIP-seq, super-enhancer calling (HOMER), ATAC-seq (Fig. 1, 7; Supplementary Figs. 1, 7) | C.E. Antal and Salk co-authors | Not found |
| RNA-seq differential expression (TopHat2/Cuffdiff, STAR/DESeq2), vast-tools splicing | C.E. Antal and Salk co-authors | Not found |
| Overlap of eCLIP targets with knockdown/knockout RNA-seq (Fig. 3a Venn, 320 and 40 genes), Metascape/DAVID gene ontology (Supplementary Fig. 3a, b) | C.E. Antal | Not found |
| scRNA-seq reanalysis (Seurat, Harmony, ALRA) | Co-authors (formal analysis) | Not found |
| Mass spectrometry (PXD030423) | J.K. Diedrich | Not found |
| Polysome fraction RNA-seq in FC1245 cells (no published panel or deposited data traced) | E.-C. Luo | `en-ching_luo/notebooks/Corina_polysome/` (git-ignored, local only) |

## Notes

- Notebook outputs were cleared. The notebook ran in the `python3essential (tscc)` kernel.
- Paths refer to the original storage on the UCSD TSCC cluster (`/home/bay001/...`, `/projects/ps-yeolab*/...`). Reads, BAMs, peaks and annotation databases are not included.
- Methods say eCLIP libraries were sequenced paired-end 75 bp. The manifest runs the single-end workflow on read 1 only.
- The paper does not state the peak cutoffs. The notebook uses -log10 P >= 3 and log2 fold change >= 3 over size-matched input.
- The peak annotation step (GENCODE v19 `annotator` run) left no script; only its output was found.
- As run, the manifest also processed four eCLIP pairs that are not in the paper or SRA (293E, 293Y, MiaPaca2 and Panc1, each with its input; see the first commit). Those entries were removed so the manifest covers only the published AA0779E pair.
- Supplementary Data 1 was opened in Excel, which turned SEPT2, SEPT7, SEPT9 and SEPT11 into dates; the notebook's list has the gene names.

## License

See `LICENSE` (UC Regents, non-commercial academic use).
