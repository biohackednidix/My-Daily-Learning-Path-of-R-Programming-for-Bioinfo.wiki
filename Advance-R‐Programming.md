# R Programming for Bioinformatics: From Beginner to Advanced

This redesigned and well-developed syllabus outlines a comprehensive journey through R programming, meticulously tailored for bioinformatics students. It emphasizes practical application, reproducible research, and the leveraging of specialized Bioconductor tools, culminating in a significant independent data analysis project.

---

## Course Information

* **Course Code:** BIOINFO-R01
* **Duration:** 24 Weeks (approx. 2-3 hours lecture + 3-4 hours lab/self-study per week)
* **Prerequisites:** Basic understanding of molecular biology and genetics. No prior programming experience is required, but a strong analytical aptitude is highly beneficial.

---

## Course Description

This intensive and practical course provides a complete journey through R programming, meticulously tailored for bioinformatics students. Starting from the absolute fundamentals of R syntax and data structures, we will rapidly progress to advanced data manipulation, robust statistical analysis, and sophisticated data visualization techniques, all applied directly to authentic biological datasets.

A core focus will be on leveraging the extensive capabilities of the **Bioconductor project** for specialized bioinformatics tasks across various omics. Students will gain proficiency in developing **reproducible research workflows**, effective debugging, and code optimization, enabling them to tackle complex bioinformatics challenges, from large-scale genomic data analysis to intricate multi-omics integration and basic machine learning applications. By course completion, you will be an independent, confident, and efficient R user, ready to contribute meaningfully to cutting-edge biological research.

---

## Course Objectives

Upon successful completion of this course, students will be able to:

* **Master R Fundamentals:** Confidently write, debug, and execute R code, understanding core syntax, diverse data types, essential data structures, and control flow.
* **Perform Expert Data Wrangling:** Efficiently import, clean, transform, and manage diverse biological data formats, including large datasets, using the `tidyverse` ecosystem and `data.table`.
* **Apply Statistical Rigor:** Select, implement, and interpret a wide range of statistical tests, modeling techniques, and multiple testing corrections pertinent to bioinformatics questions.
* **Create Publication-Quality Visualizations:** Design and generate insightful, customizable, and reproducible plots for exploratory data analysis, hypothesis testing, and scientific communication using `ggplot2` and other specialized visualization packages.
* **Leverage Bioconductor Proficiently:** Navigate, install, and utilize key Bioconductor packages for specialized bioinformatics tasks across genomics, transcriptomics (bulk and single-cell), epigenomics, and proteomics, including core data structures and annotation resources.
* **Develop Reproducible Research Workflows:** Implement industry best practices for reproducible science, including version control with Git/GitHub, dynamic reporting with RMarkdown/Quarto, and basic R package development.
* **Address Advanced Bioinformatics Problems:** Apply sophisticated R programming, statistical methodologies, and introductory machine learning techniques to complex, high-throughput biological data.
* **Troubleshoot and Optimize Code:** Effectively identify, diagnose, and resolve errors in R code, profile code for bottlenecks, and apply strategies for performance optimization.
* **Communicate Results Effectively:** Present complex bioinformatics findings clearly and concisely, both visually and in written reproducible reports, and create basic interactive applications.

---

## Software and Tools

* **R (latest stable version):** The core programming language.
* **RStudio IDE (latest version):** The integrated development environment for R.
* **CRAN Packages:** `tidyverse` (including `dplyr`, `ggplot2`, `tidyr`, `readr`, `stringr`, `forcats`, `purrr`), `data.table`, `knitr`, `rmarkdown`, `Quarto`, `testthat`, `devtools`, `usethis`, `profvis`, `caret`, `randomForest`, `e1071`, `ggpubr`, `viridis`.
* **Bioconductor Packages:** `BiocManager`, `Biostrings`, `GenomicRanges`, `GenomicFeatures`, `SummarizedExperiment`, `DESeq2`, `edgeR`, `limma`, `Rsamtools`, `VariantAnnotation`, `Gviz`, `clusterProfiler`, `Seurat`, `MSnbase`, `MultiAssayExperiment`, `org.Hs.eg.db`, `TxDb.Hsapiens.UCSC.hg38.knownGene`, `EnhancedVolcano`, `ComplexHeatmap`.
* **Git & GitHub:** For version control and collaborative coding.
* **Web Browser:** For accessing online resources and documentation.

---

## Assessment

* **Weekly Coding Assignments/Problem Sets (40%):** Hands-on application of concepts, with increasing complexity. Includes mini-projects analyzing small biological datasets and challenges focused on debugging and optimization.
* **Midterm Exam (20%):** A take-home or in-class exam covering R fundamentals, data wrangling, basic statistics, core Bioconductor concepts, and introductory visualization.
* **Final Project (30%):** A comprehensive, independent bioinformatics data analysis project using R. Students will choose a biological question, acquire appropriate data, analyze it using learned techniques (including advanced methods), and present their findings in a fully reproducible Quarto/RMarkdown report and a brief presentation.
* **Class Participation & Quizzes (10%):** Engagement in discussions, insightful questions, active participation in lab sessions, and short in-class quizzes to reinforce concepts.

---

## Part 1: Beginner R - Foundations for Bioinformatics

### Module 1: Getting Started with R and RStudio for Biologists (Week 1)

* **Topic 1.1: Why R for Bioinformatics?**
    * Strengths of R: statistical capabilities, vast package ecosystem (CRAN & Bioconductor), powerful visualization, open-source, community support.
    * Comparison with Python and other languages in bioinformatics context (when to choose R).
* **Topic 1.2: R & RStudio Installation and Environment Setup**
    * Downloading and installing R (from CRAN) and RStudio Desktop.
    * Understanding the RStudio interface: Console, Source Editor, Environment Pane, Files/Plots/Packages/Help Pane.
    * Setting up working directories, understanding file paths (absolute vs. relative).
    * Introduction to R Projects for organized workflow.
* **Topic 1.3: Basic R Syntax and Concepts**
    * Comments (`#`), executing code (`Ctrl+Enter`).
    * Variables and assignment operators (`<-`, `=`).
    * Basic arithmetic operations, order of operations.
    * Data types: Numeric (integer, double), Character (strings), Logical (`TRUE`/`FALSE`), Complex, Raw.
* **Topic 1.4: Getting Help and Resources**
    * `?function_name`, `help("function_name")`, `??topic`.
    * CRAN documentation, Bioconductor vignettes, Stack Overflow, R-help lists, online tutorials.
    * Using `vignette()` and `browseVignettes()` for package documentation.
* **Lab/Exercise:** Install R/RStudio. Write your first R script to calculate basic biological statistics (e.g., GC content of a small sequence string). Use the help system effectively. Explore RStudio project setup.

### Module 2: R Data Structures: The Building Blocks of Bioinformatics Data (Week 2-3)

* **Topic 2.1: Atomic Vectors**
    * Definition and creation: `c()`.
    * Types: numeric, character, logical, integer.
    * Vectorized operations: applying functions element-wise (e.g., `log()`, `sqrt()`).
    * Recycling rules, type coercion.
* **Topic 2.2: Factors**
    * Representing categorical data (e.g., experimental conditions: "control", "treated").
    * `factor()`, `levels()`, ordered factors.
    * Importance for statistical modeling and visualization.
* **Topic 2.3: Matrices**
    * Two-dimensional arrays: `matrix()`.
    * Matrix operations: `t()` (transpose), `*` (element-wise), `%*%` (matrix multiplication).
    * Application: gene expression matrices, distance matrices.
* **Topic 2.4: Lists**
    * Heterogeneous collections of R objects: `list()`.
    * Accessing elements: `[[ ]]` vs. `[]` (single vs. double bracket subsetting).
    * Naming list elements.
    * Common in bioinformatics for storing diverse results (e.g., output of a complex analysis function).
* **Topic 2.5: Data Frames**
    * The workhorse for tabular data in R: `data.frame()`.
    * Columns as vectors, rows as observations.
    * Understanding `str()`, `summary()`, `dim()`, `colnames()`, `rownames()`.
    * Introduction to tibbles (from tidyverse) as a modern alternative to `data.frame`.
* **Topic 2.6: Subsetting and Indexing**
    * Using `[]`, `[[ ]]`, and `$` for accessing elements.
    * Numeric, character, and logical subsetting.
    * `subset()` function.
    * Application: selecting specific genes or samples from a dataset, filtering data based on conditions.
* **Lab/Exercise:** Create and manipulate different R data structures representing hypothetical biological data (e.g., a vector of gene names, a matrix of expression values, a data frame of patient metadata). Practice various subsetting techniques, including logical subsetting to identify specific data points.

### Module 3: Data Import, Export, and Wrangling with tidyverse (Week 4-5)

* **Topic 3.1: Reading and Writing Data**
    * `readr` package: `read_csv()`, `read_tsv()`, `read_delim()`.
    * Reading Excel files (`readxl`).
    * Saving data: `write_csv()`, `write_tsv()`.
    * Bioinformatics Context: Importing gene expression tables, variant call files (VCF in a flat format), sample manifests, FASTA/FASTQ metadata.
* **Topic 3.2: Introduction to dplyr for Data Transformation**
    * The pipe operator (`%>%` or `|>`) for chaining operations.
    * `select()`: Choosing specific columns (e.g., gene IDs, sample types).
    * `filter()`: Subsetting rows based on conditions (e.g., genes with expression > X, patients with certain disease status).
    * `mutate()`: Creating or modifying columns (e.g., calculating log2 fold change, adding patient age group, calculating gene length).
    * `arrange()`: Ordering data (e.g., by p-value, by gene length).
    * `summarize()` and `group_by()`: Aggregating data (e.g., average expression per condition, count of samples per tissue type).
    * `left_join()`, `inner_join()`, `full_join()`: Merging data frames based on common identifiers (e.g., merging gene expression with gene annotations, patient metadata).
* **Topic 3.3: Data Reshaping with tidyr**
    * `pivot_longer()`: Converting wide to long format (e.g., converting sample columns into a single "expression" column with an associated "sample_ID" column).
    * `pivot_wider()`: Converting long to wide format (e.g., gene expression from long list to gene-by-sample matrix).
    * `separate()`, `unite()`: Splitting and combining columns.
    * Bioinformatics Context: Preparing data for `ggplot2`, analysis functions that expect specific table layouts, parsing complex identifiers.
* **Topic 3.4: Handling Missing Data**
    * Identifying `NA` values (`is.na()`, `anyNA()`).
    * Strategies for dealing with missing data: `na.omit()`, `drop_na()`, basic imputation concepts.
* **Lab/Exercise:** Import a real RNA-Seq count matrix and a separate sample metadata file. Use `dplyr` to filter, select, mutate, and join these datasets. Reshape a small dataset into long format using `tidyr`. Practice handling missing values in a biological dataset.

### Module 4: Control Structures, Functions, and Iteration (Week 6-7)

* **Topic 4.1: Conditional Logic**
    * `if`, `else if`, `else` statements.
    * `ifelse()` for vectorized conditionals.
    * `case_when()` for multiple conditions (from `dplyr`).
    * Bioinformatics Context: Assigning categories based on expression thresholds, filtering based on specific criteria (e.g., SNP quality flags).
* **Topic 4.2: Loops and Iteration**
    * `for` loops: iterating over elements.
    * `while` loops.
    * Emphasis on Vectorization: Why loops are often slow in R and how to use vectorized functions for efficiency.
* **Topic 4.3: Writing User-Defined Functions**
    * Definition: `function(arguments) { ... return(...) }`.
    * Arguments, default values, scope (local vs. global variables).
    * Function documentation (Roxygen2 style - conceptual).
    * Error handling within functions (`stop()`).
    * Bioinformatics Context: Encapsulating repetitive analysis steps (e.g., a function to calculate GC content for a list of sequences, a function to normalize a single sample, a function to perform a specific statistical test).
* **Topic 4.4: The apply Family and purrr for Functional Programming**
    * `lapply()`, `sapply()`, `vapply()`: Iterating over lists/vectors.
    * `apply()`: Iterating over matrix margins (rows/columns).
    * `tapply()`: Applying a function to ragged arrays.
    * Introduction to `purrr` (from tidyverse): `map()`, `map_df()`, `map2()`, `pmap()` for powerful, consistent, and readable iteration.
    * Bioinformatics Context: Applying a function to each column of a count matrix, processing multiple files in a directory, performing operations on elements within a list of genomic ranges or gene sets.
* **Lab/Exercise:** Write a function to classify genes as "highly expressed," "moderately expressed," or "lowly expressed" based on user-defined thresholds. Use `lapply` or `map` to apply this function across multiple samples or to a list of gene sets. Practice handling potential errors in your functions.

### Module 5: Exploratory Data Visualization with ggplot2 (Week 8-9)

* **Topic 5.1: The Grammar of Graphics**
    * Understanding the core components: data, aesthetics (`aes()`), geometries (`geom_`), facets (`facet_wrap()`, `facet_grid()`), statistics (`stat_`), scales (`scale_*`), coordinate systems, themes.
    * Layering components to build complex plots.
* **Topic 5.2: Common Plot Types for Bioinformatics Data**
    * **Histograms and Density Plots:** Visualizing distributions (e.g., read counts, p-value distributions, gene lengths).
    * **Box Plots and Violin Plots:** Comparing distributions across groups (e.g., gene expression by treatment group, protein abundance by disease stage).
    * **Scatter Plots:** Showing relationships between two continuous variables (e.g., gene expression correlation, PCA plots, logFC vs. average expression).
    * **Bar Plots:** Displaying categorical counts or summaries (e.g., number of differentially expressed genes per pathway, read counts per chromosome).
    * **Heatmaps (brief intro with ggplot2 and conceptual with ComplexHeatmap):** Visualizing matrices of values (e.g., gene expression matrix, correlation matrix).
    * `EnhancedVolcano` for Volcano Plots.
* **Topic 5.3: Customizing Plots for Publication**
    * Titles, subtitles, captions, axis labels (`labs()`).
    * Colors (`scale_color_manual()`, `scale_fill_brewer()`, `viridis`), shapes, sizes, line types.
    * Themes (`theme_bw()`, `theme_minimal()`, `theme()` for fine-grained control).
    * Annotations: `geom_text()`, `annotate()`, `geom_vline()`, `geom_hline()`.
    * Combining plots (`patchwork`, `cowplot` - conceptual).
* **Topic 5.4: Exporting Plots**
    * `ggsave()`: Saving plots to various formats (PDF, PNG, SVG, TIFF) with specified dimensions and resolution.
    * Best practices for figure resolution and file formats for publication.
* **Lab/Exercise:** Create a series of `ggplot2` visualizations using a gene expression dataset: a box plot comparing expression of a specific gene across conditions, a scatter plot of two genes' expression, a histogram of gene lengths, and a volcano plot of differential expression results. Customize the plots for aesthetics, clarity, and publication readiness.

---
## Part 2: Intermediate R - Statistical Analysis and Biological Data

### Module 6: Statistical Analysis and Hypothesis Testing in R (Week 10-11)

* **Topic 6.1: Review of Basic Statistics**
    * Measures of central tendency (mean, median, mode).
    * Measures of dispersion (variance, standard deviation, quartiles, IQR).
    * Basic probability distributions (Normal, Binomial, Poisson, Negative Binomial - relevance for count data).
    * Sampling distributions and the Central Limit Theorem.
* **Topic 6.2: Hypothesis Testing Fundamentals**
    * Null vs. Alternative Hypotheses.
    * P-values, significance level (alpha), statistical vs. practical significance.
    * Type I and Type II errors, power analysis (conceptual).
    * Multiple testing correction: Bonferroni, Benjamini-Hochberg (FDR). Why it's crucial in bioinformatics (e.g., thousands of genes tested).
* **Topic 6.3: Parametric Tests**
    * t-tests: One-sample, independent two-sample, paired two-sample (`t.test()`).
    * Assumptions (normality, equal variance) and how to check them (`shapiro.test()`, `var.test()`, visual inspection).
    * ANOVA (Analysis of Variance): One-way ANOVA (`aov()`) for comparing means across 3+ groups.
    * Post-hoc tests (e.g., Tukey HSD via `TukeyHSD()`, `pairwise.t.test()`).
* **Topic 6.4: Non-parametric Tests**
    * When to use non-parametric tests (e.g., non-normal data, ordinal data).
    * Wilcoxon Rank-Sum test (`wilcox.test()`): Non-parametric alternative to t-test.
    * Kruskal-Wallis test (`kruskal.test()`): Non-parametric alternative to one-way ANOVA.
* **Topic 6.5: Correlation and Regression**
    * Pearson, Spearman, Kendall correlation coefficients (`cor()`, `cor.test()`).
    * Simple Linear Regression (`lm()`): Model building, interpretation of coefficients, R-squared, residual analysis, prediction.
    * Multiple Linear Regression (conceptual overview).
    * Bioinformatics Context: Identifying correlated genes/proteins, modeling gene expression as a function of patient age/BMI, batch effect assessment, predicting continuous biological outcomes.
* **Lab/Exercise:** Perform various statistical tests on a clinical dataset linked to gene expression. For example, compare gene expression between disease groups using t-tests/Wilcoxon tests. Test for differences in a metabolite level across three treatment groups using ANOVA/Kruskal-Wallis. Calculate correlations between two genes or between gene expression and a clinical variable. Perform a simple linear regression to model a biological response. Apply multiple testing correction and interpret adjusted p-values.

### Module 7: Introduction to Bioconductor: The Bioinformatics Ecosystem (Week 12)

* **Topic 7.1: What is Bioconductor?**
    * Mission, core principles (interoperability, documentation, reproducibility, open source).
    * Overview of package categories (software, annotation, experiment data, workflows).
    * Key features: standardized data structures, extensive documentation (vignettes), active community.
* **Topic 7.2: Installing and Managing Bioconductor Packages**
    * `BiocManager::install()`, `BiocManager::valid()`.
    * Importance of `BiocVersion()` and R/Bioconductor version compatibility.
* **Topic 7.3: Core Bioconductor Data Structures**
    * `GenomicRanges` (`GRanges` objects): Efficiently representing genomic coordinates (e.g., genes, peaks, variants, CpG sites). Operations like `start()`, `end()`, `width()`, `strand()`, `seqnames()`.
    * `SummarizedExperiment`: A standardized container for high-throughput assay data (e.g., RNA-Seq counts, proteomics data) along with sample (`colData`) and feature (`rowData`) metadata. Accessors like `assay()`, `colData()`, `rowData()`.
    * DDR (`DelayedArray`, `Rle`, `HDF5Array`): Introduction to handling large, out-of-memory datasets efficiently without loading everything into RAM.
    * `IRanges`, `XVector` as foundational packages.
* **Topic 7.4: Annotation Resources**
    * `org.Db` packages (e.g., `org.Hs.eg.db` for human gene annotations): Mapping gene IDs (Entrez, Ensembl, Symbol), retrieving gene names, chromosome locations.
    * `TxDb` packages (e.g., `TxDb.Hsapiens.UCSC.hg38.knownGene` for transcript databases): Gene models, exon/intron coordinates.
    * `AnnotationDbi`: The general interface for querying annotation databases.
    * Bioinformatics Context: Mapping gene IDs, retrieving gene symbols, finding gene locations, enriching data with biological context.
* **Lab/Exercise:** Create `GRanges` objects from a BED file containing hypothetical genomic features (e.g., ChIP-Seq peaks). Import a small RNA-Seq dataset into a `SummarizedExperiment` object and practice accessing its components. Use an `org.Db` package to retrieve gene symbols and Entrez IDs for a list of Ensembl IDs.

### Module 8: Genomic Data Handling and Visualization (Week 13)

* **Topic 8.1: Working with DNA Sequences (Biostrings)**
    * `DNAString`, `DNAStringSet` objects: Efficient storage and manipulation of biological sequences.
    * Sequence manipulation: reverse complement, translation (`translate()`), one-hot encoding (conceptual).
    * Pattern matching (`vmatchPattern()`, `matchPattern()`) and motif finding (brief overview).
    * Reading/writing FASTA/FASTQ files (`readDNAStringSet()`, `writeXStringSet()`).
* **Topic 8.2: Advanced Genomic Ranges (GenomicRanges, GenomicFeatures)**
    * Operations on `GRanges`: `findOverlaps()`, `countOverlaps()`, `subsetByOverlaps()`, `merge()`, `reduce()`, `disjoin()`, `resize()`.
    * Creating `TxDb` objects from GTF/GFF files (`makeTxDbFromGFF()`).
    * Using `GenomicFeatures` functions for feature extraction (e.g., `genes()`, `exons()`, `transcripts()`).
    * Bioinformatics Context: Overlapping ChIP-Seq peaks with gene bodies, identifying features in specific genomic regions, annotating variants with gene information, calculating gene overlap.
* **Topic 8.3: Alignments and Variant Data**
    * Introduction to BAM files and `Rsamtools` (reading alignments, generating coverage, iterating through BAMs).
    * Variant Call Format (VCF) and `VariantAnnotation` (reading VCFs, filtering variants, annotating variants with consequences).
    * Bioinformatics Context: Basic quality control of alignments, exploring common variants in a population, identifying variants in specific genomic regions.
* **Topic 8.4: Genomic Visualization (Gviz)**
    * Creating custom genomic tracks (`GeneRegionTrack`, `IdeogramTrack`, `DataTrack`, `AnnotationTrack`).
    * Integrating different data types (gene models, coverage, variants, ChIP-Seq peaks) into a single genomic plot.
    * Customizing `Gviz` tracks.
    * Bioinformatics Context: Visualizing specific genomic loci with all relevant data layers for publications or detailed exploration.
* **Lab/Exercise:** Load and manipulate DNA sequences from a FASTA file. Analyze overlaps between a set of hypothetical enhancers and known gene promoters using `findOverlaps`. Generate a coverage plot from a BAM file over a specific genomic region using `Gviz`, overlaying gene models and potentially variant calls.

### Module 9: RNA-Seq Data Analysis Fundamentals (Week 14-15)

* **Topic 9.1: RNA-Seq Data Overview**
    * From reads to counts: RNA-Seq workflow overview (alignment, quantification).
    * Understanding count data characteristics (discrete, wide dynamic range, mean-variance relationship, overdispersion).
    * Factors influencing RNA-Seq data: library size, gene length, GC content, batch effects.
* **Topic 9.2: Differential Gene Expression Analysis with DESeq2 or edgeR**
    * Data Preparation: Importing count matrix and sample metadata into `DESeqDataSet` (`DESeq2`) or `DGEList` (`edgeR`).
    * Normalization: `estimateSizeFactors()` (`DESeq2`), TMM (`edgeR`). Why normalization is critical and its purpose.
    * Dispersion Estimation (`estimateDispersions()`).
    * Model Fitting and Likelihood Ratio Testing (`DESeq()` or `glmFit()`, `glmLRT()`): Design formulas for experimental setups (e.g., simple two-group, paired design, designs with covariates).
    * Extracting Results: `results()`, `topTags()`. Interpretation of Log2 fold change, p-value, adjusted p-value (FDR).
* **Topic 9.3: Interpreting and Visualizing Results**
    * **MA-plots:** Visualizing log fold change vs. average expression (`plotMA()`).
    * **Volcano Plots:** Identifying differentially expressed genes based on LFC and p-value (`EnhancedVolcano` package).
    * **Heatmaps:** Visualizing expression patterns of top differentially expressed genes (`ComplexHeatmap`). Hierarchical clustering of genes and samples.
    * **PCA Plots:** Assessing sample clustering, identifying outliers, and detecting batch effects (`plotPCA()`, `prcomp()`).
    * Bioinformatics Context: Identifying genes up/downregulated under specific conditions, understanding experimental variation, diagnosing batch effects.
* **Lab/Exercise:** Perform a complete differential gene expression analysis using a provided RNA-Seq count matrix and sample metadata (e.g., comparing treated vs. control samples). Generate relevant diagnostic plots (MA, Volcano, PCA) and heatmaps of top differentially expressed genes. Extract and annotate lists of differentially expressed genes with `org.Hs.eg.db`.

---

## Part 3: Advanced R - Specialized Bioinformatics and Reproducibility

### Module 10: Advanced Data Manipulation and Programming Practices (Week 16)

* **Topic 10.1: Efficient Data Handling for Large Datasets**
    * `data.table`: Introduction to `data.table` syntax and its advantages for large data manipulation (speed, memory efficiency, "keying" for fast lookups).
    * Comparison of `data.table` with `dplyr` (strengths and weaknesses of each).
    * Best practices for memory management in R.
* **Topic 10.2: String Manipulation and Regular Expressions (stringr)**
    * `str_detect()`, `str_extract()`, `str_replace()`, `str_split()`, `str_subset()`.
    * Writing effective regular expressions (regex) for pattern matching in biological strings (e.g., parsing gene IDs, extracting domains from sequence headers, cleaning clinical notes).
* **Topic 10.3: Debugging in R**
    * Understanding common R error messages and warnings.
    * Debugging tools: `browser()`, `debug()`, `trace()`, `recover()`.
    * `tryCatch()` for robust error handling and conditional execution.
    * Strategies for systematic debugging in complex scripts.
* **Topic 10.4: Performance Optimization**
    * Profiling R code (`profvis`, `system.time()`, `Rprof()`).
    * Strategies for writing faster R code: vectorization, pre-allocation, avoiding implicit loops, choosing efficient data structures.
    * Conceptual Introduction to Rcpp for integrating C++ for critical performance bottlenecks.
    * Introduction to parallel processing in R (e.g., `BiocParallel`).
* **Lab/Exercise:** Re-do a previous data wrangling task using `data.table` to observe performance differences. Practice advanced string manipulation to extract specific information from a sequence identifier or a complex patient ID. Debug a provided R script with multiple errors using `browser()` and `trace()`. Profile a slow function in your code and attempt to optimize it using vectorization.

### Module 11: Advanced Bioconductor Applications (Week 17-18)

* **Topic 11.1: Functional Enrichment Analysis (clusterProfiler, topGO)**
    * Gene Ontology (GO) and Pathway Analysis (KEGG, Reactome, WikiPathways).
    * Over-representation analysis (ORA) vs. Gene Set Enrichment Analysis (GSEA - conceptual overview).
    * Interpreting and visualizing enrichment results (e.g., dot plots, bar plots, network plots).
    * Bioinformatics Context: Understanding the biological functions enriched in a list of differentially expressed genes, identifying key pathways involved in a disease.
* **Topic 11.2: Single-Cell RNA-Seq Analysis Fundamentals (Seurat or BiocSingular)**
    * Overview of scRNA-Seq unique challenges (sparsity, high dimensionality, batch effects) and typical workflow steps.
    * Quality control, normalization (`SCTransform`), scaling.
    * Dimensionality reduction (PCA, t-SNE, UMAP).
    * Clustering cells (`FindNeighbors()`, `FindClusters()`).
    * Identifying marker genes (`FindAllMarkers()`, `FindMarkers()`).
    * Visualizing single-cell data (e.g., `DimPlot`, `FeaturePlot`, `VlnPlot`).
    * Bioinformatics Context: Discovering novel cell populations, understanding cellular heterogeneity, identifying cell-type specific markers in complex tissues.
* **Topic 11.3: Other Omics Data (Brief Introduction)**
    * **ChIP-Seq:** Basic concepts, peak calling (conceptual), differential binding analysis (`DiffBind` - conceptual and basic usage).
    * **Proteomics:** Introduction to `MSnbase` for mass spectrometry-based proteomics data (data representation, basic processing).
    * **Methylation Data:** Introduction to `minfi` for Infinium array data (data structure, basic normalization, differential methylation conceptual).
    * **Metabolomics:** Overview of data types and relevant packages (conceptual).
* **Lab/Exercise:** Perform a GO/pathway enrichment analysis on a list of differentially expressed genes from a previous module. Conduct a basic single-cell RNA-Seq analysis workflow (QC, normalization, dimensionality reduction, clustering, marker gene identification) on a small public dataset using `Seurat`.

### Module 12: Machine Learning for Bioinformatics (Week 19)

* **Topic 12.1: Introduction to Machine Learning Concepts**
    * Supervised vs. Unsupervised Learning.
    * Training, validation, and test sets; cross-validation strategies.
    * Bias-variance trade-off, overfitting, underfitting.
    * Introduction to the `caret` package for a unified interface to ML models.
* **Topic 12.2: Unsupervised Learning: Clustering**
    * K-means clustering (`kmeans()`).
    * Hierarchical clustering (`hclust()`, `cutree()`).
    * Determining optimal number of clusters (conceptual).
    * Bioinformatics Context: Identifying patient subgroups based on gene expression profiles, co-expression networks, batch effect detection.
* **Topic 12.3: Dimensionality Reduction**
    * Principal Component Analysis (PCA): `prcomp()` for reducing data complexity, interpreting principal components, visualizing with `ggplot2`.
    * t-SNE and UMAP for visualizing high-dimensional data (conceptual overview, application in scRNA-Seq context).
    * Bioinformatics Context: Visualizing relationships between samples or genes, identifying dominant sources of variation, noise reduction.
* **Topic 12.4: Supervised Learning: Classification (Introduction)**
    * Logistic Regression (`glm()`).
    * Random Forests (`randomForest` package).
    * Support Vector Machines (`e1071` package - conceptual).
    * Basic model training (`train()`), prediction (`predict()`), and evaluation.
    * Model Evaluation: Accuracy, precision, recall, F1-score, confusion matrix, ROC curves (conceptual).
    * Bioinformatics Context: Classifying disease vs. healthy samples based on molecular markers, predicting drug response, classifying tumor subtypes.
* **Lab/Exercise:** Perform PCA on a gene expression matrix. Apply k-means and hierarchical clustering to group samples or genes and visualize the results. Train a simple logistic regression model or a Random Forest model to classify samples based on gene expression (e.g., disease vs. control) and evaluate its performance using a confusion matrix.

### Module 13: Reproducible Research, Report Generation, and Package Development (Week 20)

* **Topic 13.1: Version Control with Git and GitHub**
    * Introduction to Git concepts: repository, commit, branch, merge, pull requests.
    * Integrating Git with RStudio.
    * Pushing code to GitHub for collaboration, backup, and sharing.
    * Best practices for committing and branching in data analysis projects.
    * Bioinformatics Context: Tracking changes in analysis scripts, collaborating on projects with team members, sharing analysis pipelines.
* **Topic 13.2: Dynamic Reports with Quarto/RMarkdown**
    * Introduction to Quarto for modern reproducible computational narratives.
    * Syntax for Quarto/RMarkdown (`.qmd` / `.Rmd` files): Markdown, R code chunks, YAML header.
    * Output formats: HTML, PDF (with LaTeX integration), Word, presentations.
    * Embedding figures, tables (`kableExtra`), and code output.
    * Parameterizing reports for different inputs/analyses.
    * `knitr` and `rmarkdown` packages under the hood.
    * Bioinformatics Context: Generating reproducible analysis reports, lab notebooks, supplementary materials for publications, and even full manuscripts.
* **Topic 13.3: Creating Interactive Web Applications with Shiny (Basic)**
    * Introduction to Shiny app structure: `ui.R` and `server.R` components.
    * Basic input widgets (`sliderInput`, `selectInput`) and output elements (`plotOutput`, `tableOutput`).
    * `reactive()` expressions for efficient updates.
    * Bioinformatics Context: Building simple interactive dashboards for data exploration (e.g., allowing users to filter genes or visualize specific plots, exploring differential expression results dynamically).
* **Topic 13.4: Introduction to R Package Development**
    * Motivation for R packages (organization, sharing, reusability, testing).
    * Basic package structure (`DESCRIPTION`, `R/`, `man/`, `vignettes/`).
    * Using `devtools` and `usethis` to streamline package development (`create_package()`, `use_r()`, `use_package()`, `check()`).
    * Writing simple functions for a package.
    * Basic unit testing with `testthat`.
    * Bioinformatics Context: Encapsulating common utility functions or analysis workflows for personal use or sharing with a lab/community.
* **Lab/Exercise:** Create a Quarto/RMarkdown document that performs a simple analysis (e.g., differential expression of a few genes, or a clustering analysis) and generates plots, and then renders it to HTML and PDF. Set up a Git repository for your course project and make your first commit, practicing adding and committing changes. Explore building a very simple Shiny app to visualize a dataset.

### Module 14: Case Studies, Advanced Topics, and Project Preparation (Week 21-22)

* **Topic 14.1: Multi-omics Data Integration (Conceptual)**
    * Strategies for combining diverse data types (genomics, transcriptomics, proteomics, metabolomics, epigenomics).
    * Introduction to `MultiAssayExperiment` Bioconductor object as a framework for multi-omics data.
    * Conceptual overview of integration methods (e.g., correlation-based, network-based, factor analysis methods like MOFA+, WGCNA).
* **Topic 14.2: Biological Network Analysis (igraph)**
    * Representing biological networks (protein-protein interaction, gene regulatory networks, metabolic networks) as graphs.
    * Basic network properties: degree, betweenness centrality, closeness centrality.
    * Visualization of networks using `igraph` and potentially `ggraph`.
    * Bioinformatics Context: Identifying key nodes in a biological network, understanding pathway crosstalk.
* **Topic 14.3: Advanced Statistical Modeling (Brief Exposure, if time permits)**
    * Generalized Linear Models (GLMs): Extension of linear models for non-normal data (e.g., count data using Poisson/Negative Binomial regression, logistic regression revisited).
    * Survival Analysis (`survival` package): Basic concepts of Kaplan-Meier curves and Cox proportional hazards models for time-to-event data.
* **Topic 14.4: Strategies for Big Data in R**
    * Review of out-of-memory computations (e.g., `DelayedArray`, `HDF5Array`, `ff`, `disk.frame`).
    * Using databases with R (`DBI`, `RMySQL`, `RSQLite`): Connecting to, querying, and writing to databases.
    * Cloud computing with R (conceptual).
* **Topic 14.5: Final Project Work & Troubleshooting Clinic**
    * Dedicated time for students to work on their final projects.
    * One-on-one and group troubleshooting sessions with the instructor/TAs.
    * Review of common pitfalls and best practices for robust and reproducible bioinformatics analysis.
    * Tips for presenting complex bioinformatics findings.

---

## Final Project (Weeks 23-24)

Students will undertake a significant independent bioinformatics data analysis project, serving as the capstone of the course. This project allows students to apply all learned skills to a real-world biological problem of their choosing.

* **Project Proposal (End of Week 14):** Students will submit a brief proposal outlining their chosen biological question, the public bioinformatics dataset(s) they plan to acquire (e.g., from GEO, TCGA, ENCODE, ArrayExpress), and their planned analysis steps (including specific R packages and methodologies).
* **Data Acquisition & Preparation (Weeks 15-16):** Students identify, download, and preprocess their chosen dataset(s), performing initial quality control and data wrangling using learned `tidyverse` and Bioconductor techniques.
* **Analysis (Weeks 17-22):** Perform comprehensive data analysis using R and relevant Bioconductor packages. This should include data wrangling, advanced statistical testing, sophisticated visualization, and potentially advanced methods like clustering, functional enrichment, basic machine learning, or multi-omics integration. Emphasis on appropriate method selection and robust statistical inference.
* **Reproducible Report (Week 23):** The core output will be a fully reproducible Quarto or RMarkdown report. This report must include all code, results (tables, high-resolution figures), interpretations, and a discussion of biological insights, allowing anyone to regenerate the entire analysis from scratch. It should demonstrate best practices for reproducible research (clear code, commentary, logical flow).
* **Presentation (Week 24):** Students will present their findings to the class (10-15 minutes), emphasizing the biological insights gained from their R-based analysis, the challenges faced, and the solutions implemented.

---

## Recommended Textbooks and Resources

* **R for Data Science** by Hadley Wickham & Garrett Grolemund (Online free: [r4ds.had.co.nz](https://r4ds.had.co.nz)): Essential for mastering the `tidyverse` and modern R programming.
* **Advanced R** by Hadley Wickham (Online free: [adv-r.hadley.nz](https://adv-r.hadley.nz)): For deeper understanding of R programming concepts, performance, and package development.
* **Bioinformatics Data Skills** by Vince Buffalo (O'Reilly): A practical guide with good R examples for common bioinformatics tasks.
* **Modern Statistics for Modern Biology** by Susan Holmes & Wolfgang Huber (Online free: [statr.me/msmb/](https://statr.me/msmb/)): Excellent for statistical concepts in a biological context, with R code.
* **Orchestrating Single-Cell Analysis with Bioconductor** by Robert Castelo, et al. (Online free: [bioconductor.org/books/3.17/OSCA/](https://bioconductor.org/books/3.17/OSCA/)): A comprehensive resource for single-cell RNA-Seq analysis using Bioconductor.
* **The Bioconductor Project Website:** [bioconductor.org](https://bioconductor.org) (documentation, vignettes, support forums – your first stop for Bioconductor questions!).
* **RStudio Community:** [community.rstudio.com](https://community.rstudio.com)
* **Stack Overflow:** For general R programming questions.
* **Biostars:** For bioinformatics-specific questions.
* **The Carpentries R for Genomics:** [datacarpentry.org/r-genomics/](https://datacarpentry.org/r-genomics/) (Excellent hands-on lesson material for some concepts).