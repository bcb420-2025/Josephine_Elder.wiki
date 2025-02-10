## Potential Datasets
1. **[GSE271717](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE271717): Epstein-Barr virus induces host shutoff extensively via BGLF5-independent mechanisms [RNA-seq]**
2. [GSE265769](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE265769): Effect of anti-PD-1 and/or anti-TIGIT antibodies on hepatocellular carcinoma-patient derived xenografts in humanized mice
3. [GSE275931](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE275931): Exposure to the antiretroviral drug dolutegravir impairs structure and neurogenesis in a forebrain organoid model of human embryonic cortical development

## Selected Dataset
Associated paper: [here](https://pubmed.ncbi.nlm.nih.gov/39298313/)
### Notes on paper:
* Epstein-Barr virus
* Member of gammaherpesvirus family
* Latent infection in memory B lymphocytes
* Causes host shutoff by use of BGLF5 exonuclease activity
  * All mRNAs, including viral mRNAs are susceptible to BGLF5 cleavage
* Study to understand the effects of BGLF5 effects under physiological conditions
* Using recombinant EBV that expresses GFP in early infection and RFP in late infection
  * Using a dual-fluorescent lytic reporter (DFLR)
  * Transformation of primary B cells via infection w DFLR EBV into lymphoblastoid cell lines (LCL)
* Using recombinant virus
  * Non-essential BXLF1 ORF replaced with GFP (mGL) for early phase visualization
  * RFP (mSI) expressed downstream of BILF2 ORF
* RNA extracted from cells that were sorted into latent, early lytic and late lytic fractions
* External RNA controls consortium spike-in RNAs added to allow for normalization of mRNA
  * mRNA abundance measured using ERCC spike-in standard curve
* All DFLR LCLs sequenced were derived from the same donor
* WT condition comprised two independent clones, totaling five biological replicates
* The dBGLF5 condition comprised of one clone, totaling three biological replicates
* Gene expression quantification performed using RSEM
* FPKM values obtained from RSEM

### File Format
Files attached in a TAR format: used to compress multiple files into one file. \
Use `untar(tarfile = "file path", exdir = "directory to put files")` to access all files in R
