# R Programming for Bioinformatics: From Beginner to Advanced

This repository contains the week-by-week project breakdown for the "R Programming for Bioinformatics: From Beginner to Advanced" course. Each section details the learning goals, daily tasks, and project components, emphasizing reproducibility, version control, and hands-on application to biological data.

---

## General Notes for All Assignments

* **Reproducibility:** All assignments should be submitted as **Quarto (`.qmd`) or RMarkdown (`.Rmd`) documents** where applicable, demonstrating reproducible code, output, and interpretations.
* **Version Control:** Students are strongly encouraged to use **Git and GitHub** from Week 2 onwards to track their project progress and commit regularly.
* **Data Sourcing:** Wherever "hypothetical biological data" is mentioned, it implies small, illustrative datasets. When "real biological data" is mentioned, it refers to publicly available, manageable datasets (e.g., from GEO, ArrayExpress) that are either provided by the instructor or found by the student, suitable for the module's scope.

---

## Part 1: Beginner R - Foundations for Bioinformatics

### Module 1: Getting Started with R and RStudio for Biologists (Week 1)

**Goal:** Familiarize with R environment, basic syntax, and help.

#### Project 1.1: First Steps in R & RStudio

* **Day 1-3:** Install R and RStudio. Set up a new RStudio Project. Write an R script (`.R`) to perform 5 basic arithmetic calculations. Add comments to your code explaining each step.
* **Day 4-5:** Create two variables: `dna_sequence` (a character string like `"ATGCGTAC"`) and `gc_percentage` (a numeric value you calculate manually based on the `dna_sequence`). Write an R expression to calculate the length of `dna_sequence`.
* **Day 6-7:** Use the R help system (`?`) to find information on `mean()` and `sd()` functions. Write a short explanation of what the `trim` argument does in `mean()`.
* **Submission:** A simple `.R` script with comments.

---

### Module 2: R Data Structures: The Building Blocks of Bioinformatics Data (Week 2-3)

**Goal:** Master core R data structures and subsetting.

#### Project 2.1: Biological Data Structures & Subsetting

* **Day 1-3 (Week 2):** Create an atomic numeric vector named `gene_expression` with 10 random values. Create a character vector named `sample_names` for these 10 samples. Create a factor named `treatment_group` with two levels ("Control", "Treated") for the 10 samples (5 Control, 5 Treated).
* **Day 4-7 (Week 2):** Combine `gene_expression` and `sample_names` into a named list named `exp_data_list`. Create a matrix named `protein_matrix` (5 rows, 3 columns) of hypothetical protein abundances for 5 proteins across 3 conditions. Practice subsetting `gene_expression` to select the first 3 values, `protein_matrix` to select the second row, and `exp_data_list` to extract `gene_expression`.
* **Day 1-3 (Week 3):** Create a data frame named `patient_data` with columns for `patient_ID` (character), `age` (numeric), `gender` (factor: "Male", "Female"), and `disease_status` (logical: `TRUE` for diseased, `FALSE` for healthy). Populate with 10 hypothetical patients.
* **Day 4-7 (Week 3):** Practice subsetting `patient_data` using different methods:
    * Select only `patient_ID` and `age` columns.
    * Filter rows where `disease_status` is `TRUE`.
    * Select patients older than 60.
    * Select the `gender` column using `$` notation.
* **Submission:** A Quarto/RMarkdown document showing all code, outputs, and explanations for each step. **Push to GitHub.**

---

### Module 3: Data Import, Export, and Wrangling with tidyverse (Week 4-5)

**Goal:** Efficiently import, clean, and transform tabular biological data using tidyverse.

#### Project 3.1: RNA-Seq Data Wrangling

* **Day 1-3 (Week 4):** Import two simulated or small real datasets:
    * `counts.csv`: A gene count matrix (e.g., 50 genes, 6 samples) with gene IDs in the first column.
    * `sample_metadata.tsv`: Sample information (e.g., Sample ID, Treatment, Replicate).
* **Day 4-7 (Week 4):**
    * Use `read_csv()` and `read_tsv()` from `readr` to import.
    * `dplyr` transformations:
        * `select()`: Remove any unnecessary columns from `sample_metadata`.
        * `filter()`: Filter `counts` to include only genes with an average count > 10 across all samples.
        * `mutate()`: In `sample_metadata`, create a new column `sample_type` combining "Treatment" and "Replicate" (e.g., "Treated\_R1").
        * `arrange()`: Order `counts` by gene ID alphabetically.
* **Day 1-3 (Week 5):** `dplyr` joins and summaries:
    * `left_join()`: Merge the filtered `counts` data (long format if needed) with `sample_metadata` based on sample ID.
    * `group_by()` and `summarize()`: Calculate the average expression for each gene across "Control" samples and "Treated" samples separately.
* **Day 4-7 (Week 5):** `tidyr` reshaping and handling missing data:
    * Convert the `counts` data frame from wide format (genes as rows, samples as columns) to long format (`pivot_longer`).
    * Introduce a few NAs into a numeric column of `patient_data` (from Project 2.1). Demonstrate how to `filter()` rows with NAs and how to use `drop_na()`.
    * Export the final merged and summarized data frame to a new CSV file.
* **Submission:** A Quarto/RMarkdown document demonstrating all steps, code, and resulting data frames. **Commit changes to GitHub.**

---

### Module 4: Control Structures, Functions, and Iteration (Week 6-7)

**Goal:** Implement conditional logic, loops, and user-defined functions; use `purrr` for efficient iteration.

#### Project 4.1: Custom Functions for Gene Classification & Iteration

* **Day 1-3 (Week 6):**
    * Write an `if-else` statement to print whether the average expression of a single gene (e.g., "GeneX") is "High" (>100), "Medium" (50-100), or "Low" (<50).
    * Use `ifelse()` or `case_when()` to create a new column `expression_category` in your long-format gene expression data (from Project 3.1) based on these thresholds.
* **Day 4-7 (Week 6):**
    * Write a user-defined function `calculate_gc_content(sequence)` that takes a DNA sequence (character string) as input and returns its GC content as a percentage. Include basic error handling (e.g., if input is not a character or contains invalid bases, return `NA` or `stop()`).
    * Create a character vector `dna_sequences` with 5-10 different DNA sequences (some valid, some with errors like 'N' or numbers).
* **Day 1-3 (Week 7):**
    * Use a `for` loop to iterate through `dna_sequences` and apply your `calculate_gc_content` function to each, storing results in a new vector.
    * Demonstrate vectorization by performing a simple element-wise operation (e.g., `log2(gene_expression_vector + 1)`) without a loop. Explain why it's more efficient.
* **Day 4-7 (Week 7):**
    * Use `lapply()` or `map()` from `purrr` to apply your `calculate_gc_content` function to `dna_sequences`. Compare the syntax and output to your `for` loop.
    * Use `apply()` to calculate the row means and column means of your `counts.csv` matrix (from Project 3.1).
* **Submission:** A Quarto/RMarkdown document with all code, outputs, and explanations, especially comparing loop vs. vectorized/map approaches. **Commit to GitHub.**

---

### Module 5: Exploratory Data Visualization with ggplot2 (Week 8-9)

**Goal:** Create informative and publication-quality plots for biological data.

#### Project 5.1: RNA-Seq Data Visualizations

* **Day 1-3 (Week 8):**
    * Using the long-format gene expression data (from Project 3.1), create a histogram of raw gene counts.
    * Create a box plot or violin plot comparing expression levels of a single specific gene across "Control" vs. "Treated" groups.
    * Create a scatter plot showing the relationship between the expression of two specific genes across all samples.
* **Day 4-7 (Week 8):**
    * Take your differential expression results (or simulate logFC and p-values for 1000 genes). Create a **Volcano Plot** using `ggplot2` (or `EnhancedVolcano` if preferred) to visualize differentially expressed genes. Clearly label significant genes (e.g., logFC > 1 and adjusted p-value < 0.05).
    * Add a relevant theme to your plots (e.g., `theme_bw()`).
* **Day 1-3 (Week 9):**
    * Select the top 20 most variable genes from your count matrix. Create a basic heatmap (using `ggplot2::geom_tile()` or conceptually describe how `ComplexHeatmap` would be used) to visualize their expression patterns across samples.
    * Add custom titles, axis labels, and color scales to at least two of your plots.
* **Day 4-7 (Week 9):**
    * Export all your final plots to high-resolution PNG and PDF files using `ggsave()`.
    * Write a short interpretation for each plot, explaining what biological insights can be derived.
* **Submission:** A Quarto/RMarkdown document with all plots embedded and explained, along with the exported plot files. **Commit to GitHub.**

---

## Part 2: Intermediate R - Statistical Analysis and Biological Data

### Module 6: Statistical Analysis and Hypothesis Testing in R (Week 10-11)

**Goal:** Apply and interpret various statistical tests, including multiple testing correction.

#### Project 6.1: Clinical and Gene Expression Statistical Analysis

* **Day 1-3 (Week 10):**
    * **Hypothesis Testing:** Using a provided clinical dataset (e.g., patient age, BMI, disease status, 2-3 gene expression values), perform an independent two-sample t-test to compare GeneA expression between "Diseased" and "Healthy" patient groups. Check assumptions (normality with `shapiro.test()`, variance with `var.test()`).
    * If assumptions are violated, perform a Wilcoxon Rank-Sum test instead.
* **Day 4-7 (Week 10):**
    * **ANOVA:** Compare the mean of GeneB expression across three `treatment_group` levels (e.g., "DrugA", "DrugB", "Control") using one-way ANOVA. If significant, perform Tukey HSD post-hoc test.
    * If ANOVA assumptions are violated, use the Kruskal-Wallis test.
* **Day 1-3 (Week 11):**
    * **Correlation:** Calculate Pearson and Spearman correlation coefficients between GeneA and GeneC expression across all samples. Interpret the results.
    * **Linear Regression:** Build a simple linear regression model to predict GeneD expression based on `patient_age`. Interpret coefficients and R-squared.
* **Day 4-7 (Week 11):**
    * **Multiple Testing Correction:** Simulate 1000 p-values (e.g., from differential expression analysis). Apply Bonferroni and Benjamini-Hochberg (FDR) correction. Compare the number of significant findings using each method (α=0.05). Explain why FDR is often preferred in bioinformatics.
* **Submission:** A Quarto/RMarkdown document outlining each statistical test, assumption checks, code, results, and interpretations. Clearly state conclusions for each test and the impact of multiple testing correction. **Commit to GitHub.**

---

### Module 7: Introduction to Bioconductor: The Bioinformatics Ecosystem (Week 12)

**Goal:** Understand Bioconductor data structures and annotation.

#### Project 7.1: Genomic Data Representation & Annotation

* **Day 1-3:** Install `BiocManager` and use it to install `GenomicRanges`, `SummarizedExperiment`, and `org.Hs.eg.db`. Verify your Bioconductor version.
* **Day 4-7:**
    * Create a **`GRanges` object** representing 5 hypothetical gene locations (e.g., `chr1:100-200`, `chr1:300-400` etc.) with associated metadata (gene symbol, strand).
    * Import a small RNA-Seq count matrix (e.g., 20 genes, 4 samples) and corresponding sample metadata (e.g., treatment, replicate). Combine them into a **`SummarizedExperiment` object**. Practice accessing `assay()`, `colData()`, and `rowData()`.
    * Use `org.Hs.eg.db` to map a list of 10 Ensembl gene IDs to their corresponding Entrez IDs and gene symbols.
* **Submission:** A Quarto/RMarkdown document showing the creation and manipulation of `GRanges` and `SummarizedExperiment` objects, along with the gene ID mapping results. **Commit to GitHub.**

---

### Module 8: Genomic Data Handling and Visualization (Week 13)

**Goal:** Work with sequence data, advanced genomic ranges, and visualize genomic regions.

#### Project 8.1: Genomic Feature Analysis & Visualization

* **Day 1-3:**
    * Use `Biostrings` to create a `DNAStringSet` from 3-5 short DNA sequences. Perform reverse complement on one, and translate another into an amino acid sequence.
    * Read a small FASTA file (e.g., 3-5 genes' sequences) using `readDNAStringSet()`.
* **Day 4-7:**
    * Obtain a public BED file of hypothetical enhancer regions (or create a small one). Load it into a `GRanges` object.
    * Obtain a public GTF/GFF file (or use a built-in `TxDb` for a small region). Use `GenomicFeatures` to extract gene regions and promoter regions (e.g., 2000 bp upstream of TSS).
    * Use `findOverlaps()` to identify enhancers that overlap with gene promoters. Report the number and IDs of overlapping enhancers/genes.
    * (Optional, if data available): Conceptualize or perform a basic task with `Rsamtools` (e.g., getting coverage over a specific region from a small BAM file).
* **Day 1-3:** Using `Gviz`, create a genomic track plot for a small region of a chromosome. Include:
    * An `IdeogramTrack`.
    * A `GeneRegionTrack` showing gene models for relevant genes.
    * An `AnnotationTrack` for your overlapping enhancers.
* **Day 4-7:** Customize the `Gviz` plot (colors, labels) and export it.
* **Submission:** A Quarto/RMarkdown document demonstrating sequence manipulation, genomic overlap analysis, and the `Gviz` genomic plot with interpretations. **Commit to GitHub.**

---

### Module 9: RNA-Seq Data Analysis Fundamentals (Week 14-15)

**Goal:** Perform a complete bulk RNA-Seq differential gene expression analysis.

#### Project 9.1: Differential Gene Expression Analysis with `DESeq2`/`edgeR`

* **Day 1-3 (Week 14):**
    * Obtain a small public RNA-Seq count matrix (e.g., from GEO, 10-20 samples, ~5000 genes) and its corresponding sample metadata.
    * Load the data into a `DESeqDataSet` object (for `DESeq2`) or `DGEList` object (for `edgeR`). Ensure correct design formula is specified (e.g., `~ condition`).
* **Day 4-7 (Week 14):**
    * Perform normalization (e.g., `estimateSizeFactors()` for `DESeq2`).
    * Execute the differential expression analysis workflow (`DESeq()` for `DESeq2` or `glmFit()` and `glmLRT()` for `edgeR`).
    * Extract results, including log2 fold changes, p-values, and adjusted p-values.
* **Day 1-3 (Week 15):**
    * Generate and interpret key diagnostic plots: **MA-plot** (`plotMA()`) and **Volcano Plot** (`EnhancedVolcano`).
    * Create a **PCA plot** to visualize sample clustering and identify potential batch effects or outliers.
* **Day 4-7 (Week 15):**
    * Identify the top 50 most significant differentially expressed genes.
    * Create a **heatmap** (`ComplexHeatmap`) of their normalized expression across samples, showing sample and gene clustering.
    * Annotate the top genes with gene symbols using `org.Hs.eg.db`. Write a brief summary of findings.
* **Submission:** A comprehensive Quarto/RMarkdown document presenting the entire RNA-Seq analysis workflow, including code, all plots, tables of top genes, and interpretation of the biological findings. **Commit to GitHub.**

---

## Part 3: Advanced R - Specialized Bioinformatics and Reproducibility

### Module 10: Advanced Data Manipulation and Programming Practices (Week 16)

**Goal:** Write efficient R code, handle strings with regex, and debug effectively.

#### Project 10.1: Efficient Data Handling & Debugging

* **Day 1-3:** Take your `counts.csv` or a larger gene expression dataset (e.g., 10,000 genes, 50 samples). Perform a data wrangling task (e.g., filtering, summarizing by group) using both `dplyr` and `data.table`. Use `system.time()` or `profvis` to benchmark their performance and comment on the differences.
* **Day 4-7:**
    * Use `stringr` and **regular expressions** to:
        * Extract the chromosome and start position from a vector of hypothetical variant IDs (e.g., `"chr10_12345_A_G"`).
        * Identify sequences containing a specific motif (e.g., `"TATAAT"`) within your DNA sequences from Project 8.1.
    * Introduce intentional errors (e.g., typos, missing values leading to errors) into a small R script. Practice **debugging** it using `browser()` and `debug()`. Document your debugging process.
* **Submission:** A Quarto/RMarkdown document showcasing `data.table` vs. `dplyr` benchmarking, string manipulation with regex, and a walkthrough of your debugging process. **Commit to GitHub.**

---

### Module 11: Advanced Bioconductor Applications (Week 17-18)

**Goal:** Perform functional enrichment and analyze single-cell RNA-Seq data.

#### Project 11.1: Functional Enrichment & Single-Cell Analysis Intro

* **Day 1-3 (Week 17):**
    * Using the list of differentially expressed genes from Project 9.1 (Entrez IDs), perform a **Gene Ontology (GO) over-representation analysis** using `clusterProfiler`.
    * Visualize the top 10 enriched GO terms (e.g., dot plot).
    * Perform a **KEGG pathway enrichment analysis** on the same gene list. Visualize results.
* **Day 4-7 (Week 17):**
    * Obtain a small public single-cell RNA-Seq dataset (e.g., 500-1000 cells from `SeuratData` or a small GEO dataset).
    * Load the data into a **`Seurat` object**.
    * Perform basic **quality control** (e.g., filtering cells based on `nFeature_RNA`, `percent.mt`).
* **Day 1-3 (Week 18):**
    * Perform **normalization** (`SCTransform` or `NormalizeData`/`ScaleData`).
    * Perform **dimensionality reduction** (PCA, UMAP/t-SNE).
    * **Cluster cells** (`FindNeighbors`, `FindClusters`).
* **Day 4-7 (Week 18):**
    * Visualize cell clusters using `DimPlot()`.
    * Identify top **marker genes** for 1-2 selected clusters using `FindAllMarkers()`.
    * Visualize expression of a few marker genes using `FeaturePlot()` and `VlnPlot()`.
* **Submission:** A Quarto/RMarkdown document detailing the functional enrichment analysis (results, plots, interpretation) and the single-cell RNA-Seq analysis workflow (QC, dimensionality reduction, clustering, marker gene identification, plots). **Commit to GitHub.**

---

### Module 12: Machine Learning for Bioinformatics (Week 19)

**Goal:** Apply unsupervised and supervised ML techniques.

#### Project 12.1: Gene Expression & Disease Classification

* **Day 1-3:**
    * Use the normalized gene expression matrix (or a subset of highly variable genes) from Project 9.1 (or a new dataset).
    * Perform **PCA** and visualize the top 2 principal components to see if samples cluster by `treatment_group` or `disease_status`.
    * Perform **K-means clustering** on the samples (or genes). Experiment with different `k` values and visualize the clusters.
* **Day 4-7:**
    * Using the gene expression data and `disease_status` (or `treatment_group`) as the target variable, split your data into training and testing sets.
    * Train a **Logistic Regression** model (`glm()`) or a **Random Forest** model (`randomForest`) to classify samples based on gene expression.
    * Make predictions on the test set.
    * Evaluate model performance using a **confusion matrix** and calculate accuracy.
* **Submission:** A Quarto/RMarkdown document showing PCA plots, clustering results with visualizations, and the full machine learning classification workflow (data split, model training, prediction, evaluation). Discuss the results and limitations. **Commit to GitHub.**

---

### Module 13: Reproducible Research, Report Generation, and Package Development (Week 20)

**Goal:** Implement full reproducible workflows and begin package development.

#### Project 13.1: Reproducible Report & Initial Package

* **Day 1-3:**
    * Take your analysis from Project 9.1 (RNA-Seq DE analysis). Convert your existing Quarto/RMarkdown document into a polished, self-contained **reproducible report**. Ensure all code chunks are visible or togglable, outputs (plots, tables) are embedded, and interpretations are clear.
    * Render the report to HTML and PDF.
* **Day 4-7:**
    * Create a new Git repository on GitHub for a mock R package.
    * Use `usethis::create_package()` and `usethis::use_r()` to set up a basic package structure.
    * Write 2-3 simple utility functions for bioinformatics (e.g., `calculate_gc_content`, `normalize_counts_log2`) and save them in your package's `R/` directory.
    * Add basic Roxygen2 documentation to one of your functions.
    * Push your package structure to your GitHub repository.
    * (Optional, if time allows): Create a very simple **Shiny app** that takes a number as input and displays its square.
* **Submission:**
    * A link to your well-structured, reproducible Quarto/RMarkdown report (for Project 9.1).
    * A link to your GitHub repository for the mock R package. (Optional: link to Shiny app if deployed).

---

### Module 14: Case Studies, Advanced Topics, and Project Preparation (Week 21-22)

No specific project assignment this week. This time is dedicated for students to:

* **Explore case studies:** Review provided complex bioinformatics workflows (e.g., multi-omics integration examples, advanced network analysis tutorials).
* **Attend troubleshooting clinics:** Bring specific challenges from previous assignments or brainstorm for the Final Project.
* **Final Project Planning:** Dedicate significant time to solidifying their Final Project proposal, data acquisition, and initial setup. This includes finding a suitable dataset, defining the biological question, and outlining analysis steps.

---

## Final Project (Weeks 23-24)

**Goal:** Independently apply all learned skills to a comprehensive bioinformatics problem, resulting in a fully reproducible analysis and presentation.

#### Project Deliverables:

* **Project Proposal (Due End of Week 14):** A 1-2 page document outlining the biological question, chosen public dataset(s), and a high-level plan for analysis.
* **Final Project Code & Data (Due End of Week 23):** A well-organized GitHub repository containing all code, input data (or clear instructions for downloading), and necessary project files. The repository should demonstrate good Git practices.
* **Reproducible Report (Due End of Week 23):** A comprehensive Quarto or RMarkdown report detailing the entire analysis, from data import to final interpretation. This report must be fully reproducible, include high-quality figures and tables, and clearly articulate the biological insights derived from the analysis.
* **Presentation (Week 24):** A 10-15 minute presentation to the class, summarizing the project's objectives, methods, key findings, and biological conclusions.