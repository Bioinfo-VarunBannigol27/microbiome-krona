# 🧬 Shotgun Metagenomics & MAG Quality Validation Pipeline

An end-to-end, command-line bioinformatic pipeline executed within an isolated Linux/Ubuntu environment. This project processes raw human gut microbiome sequencing reads to perform quality engineering, taxonomic profiling, *de novo* genome assembly, microbial binning, and downstream quality metrics validation.

## 📊 Live Interactive Dashboard
👉 **[Click Here to Explore the Live Krona Microbiome Chart](https://github.io)**

---

## 🛠️ Pipeline Architecture & Toolsets

1. **Data Quality Control & Engineering (`qc_env`)**
   * Tool: `fastp`
   * Action: Automated adapter trimming, polyG tail clipping, and low-quality base filtration (Q30).

2. **High-Speed Taxonomic Alignment (`taxonomy_env`)**
   * Tool: `Kraken2` + 8 GB Capped Standard Reference Database
   * Result: Achieved a **59.19% microbial classification rate** (1.45 million raw reads resolved), identifying a gut community heavily anchored by fiber-digesting anaerobic organisms.
   * Visualization: `KronaTools` text parsing for hierarchical, multi-layered HTML visualization.

3. **De Novo Assembly (`assembly_env`)**
   * Tool: `MEGAHIT`
   * Action: Graph-based reconstruction merging overlapping short-read sequences into a continuous **47 MB contig framework**.

4. **Metagenomic Binning (`assembly_env`)**
   * Tool: `MetaBAT2`
   * Action: Partitioned mixed assembled contigs into **5 distinct Metagenome-Assembled Genomes (MAGs)** based on tetranucleotide frequencies and coverage depth.

5. **Functional Annotation (`prokka_env`)**
   * Tool: `Prokka` + UniProt/Swiss-Prot Database
   * Result: Mapped **2,983 protein-coding sequences (CDS)**, 37 tRNAs, and 3 rRNAs inside the primary bacterial genome draft (`bin.1`).

6. **Genome Quality Metrics Validation (`assembly_env`)**
   * Tool: `CheckM` (`taxonomy_wf` targeting the *Bacteroidetes* lineage)
   * Evaluation Metrics:
     * **Bin 1:** **97.52% Genome Completeness** | 10.77% Contamination (High-Quality Draft MAG).
     * **Bin 4 & 5:** ~61.5% Genome Completeness | ~6.5% Contamination (Medium-Quality Draft MAGs).

---

## 🔬 Core Biological Insights
* The sample maps a dense distal human gut ecosystem dominated by the Phylum **Bacteroidota (31.71%)**.
* High-resolution species mapping pinpointed **Alistipes onderdonkii (9.90%)** as the dominant anchor species, a critical anaerobic microbe responsible for short-chain fatty acid (SCFA) production, which actively reduces gut wall inflammation.

---

## 🚀 How to Run Locally

### Dependencies
Ensure you have Miniconda/Conda installed on your Linux machine.

### Execution Steps
```bash
# Clone the project repository
git clone https://github.com
cd microbiome-krona

# View raw dataset structure
cat krona_counts.txt | head -n 20
```
