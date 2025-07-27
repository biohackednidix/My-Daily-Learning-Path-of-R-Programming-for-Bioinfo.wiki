# R Programming for Bioinformatics: Project-Integrated Syllabus

This syllabus outlines a comprehensive, project-driven course designed to progressively build R programming skills for bioinformatics applications. The course emphasizes hands-on experience, culminating in a significant independent data analysis project.

## Course Overview

* **Course Duration:** 12 Weeks (approx. 24-36 contact hours + significant independent study)
* **Contact Time:** 2-3 sessions/week (e.g., 2-hour lecture, 2-hour lab)
* **Independent Work:** ~6-9 hours/week

## Part 1: Beginner R - Foundations for Bioinformatics (Weeks 1-4)
**Goal:** Build strong R fundamentals, data structures, basic manipulation, and initial visualization.

---

### Week 1: R & RStudio Basics and Your First Bioinformatics Script
* **Module Focus:** Introduction to R/RStudio, basic syntax, variables, help system.
* **Daily Focus:**
    * **Day 1 (Lecture):** Course Introduction, R/RStudio installation walkthrough, why R for Bioinformatics.
    * **Day 2 (Lab):** RStudio interface tour. Practice basic arithmetic, variable assignment. First R script: "Hello World" and simple calculations.
    * **Day 3 (Independent):** Explore RStudio cheatsheets. Practice simple R operations. Familiarize with R documentation.
* **Project Component 1.1: Basic Sequence Stats (Mini-Assignment)**
    * **Task:** Write an R script to:
        * Define a short DNA sequence as a character string.
        * Calculate its length.
        * Count the occurrences of 'A', 'T', 'C', 'G'.
        * Calculate the GC content.
        * Print all results clearly to the console.
    * **Submission:** Your R script (`.R` file) and its output.

---

### Week 2: Data Structures: Vectors, Factors, Matrices (Genomic Focus)
* **Module Focus:** Atomic vectors, factors, matrices, subsetting.
* **Daily Focus:**
    * **Day 1 (Lecture):** Deep dive into vectors (numeric, character, logical). Introduction to factors for categorical data.
    * **Day 2 (Lab):** Practice creating and manipulating vectors/factors. Introduction to matrices for tabular data (e.g., small expression matrices). Hands-on with subsetting using indices and logical vectors.
    * **Day 3 (Independent):** Practice subsetting complex matrices. Read about data frames.
* **Project Component 1.2: Mock Gene Expression Data (Mini-Assignment)**
    * **Task:**
        * Create a character vector of 5 hypothetical gene names.
        * Create a numeric vector of 5 hypothetical expression values.
        * Create a factor vector for 2 experimental conditions ("Control", "Treated") for 10 samples (repeating conditions).
        * Create a 5x10 numeric matrix representing mock gene expression data (5 genes, 10 samples).
        * From the matrix, extract expression values for the 3rd gene across all samples.
        * Extract expression values for "Control" samples only (using logical subsetting).
    * **Submission:** An R script demonstrating all steps.

---

### Week 3: Data Frames & `dplyr` Fundamentals (Patient & Gene Metadata)
* **Module Focus:** Data frames, `dplyr` for basic data wrangling (`select`, `filter`, `mutate`, `arrange`).
* **Daily Focus:**
    * **Day 1 (Lecture):** Data frames as the core. Introduction to `dplyr` and the pipe (`%>%`). `select()`, `filter()`.
    * **Day 2 (Lab):** Hands-on with `dplyr`. Practice filtering rows based on conditions (e.g., patients over 60), selecting specific columns (e.g., patient ID, age).
    * **Day 3 (Independent):** Explore `mutate()` and `arrange()` examples. Prepare for next week's integration.
* **Project Component 1.3: Patient Cohort Filtering (Mini-Assignment)**
    * **Task:**
        * Create a `data.frame` representing mock patient metadata with columns: `patient_ID`, `age`, `gender`, `diagnosis` (e.g., "Healthy", "DiseaseA", "DiseaseB"). (Min 15 rows).
        * Use `dplyr::filter()` to select only patients with "DiseaseA" diagnosis and age > 50.
        * Use `dplyr::select()` to keep only `patient_ID` and `diagnosis` from the filtered data.
        * Use `dplyr::arrange()` to sort the original data by age in descending order.
        * Use `dplyr::mutate()` to add a new column `age_group` (e.g., "Young" < 40, "Middle" 40-60, "Old" > 60).
    * **Submission:** An R script with the `data.frame` creation and all `dplyr` operations.

---

### Week 4: Advanced `dplyr`, `tidyr` & Data Import/Export (Integration)
* **Module Focus:** `summarize`, `group_by`, `join`, `tidyr` (`pivot_longer`, `pivot_wider`), data import/export.
* **Daily Focus:**
    * **Day 1 (Lecture):** `summarize()` with `group_by()`. Different types of joins (`left_join`, `inner_join`). Introduction to `tidyr`.
    * **Day 2 (Lab):** Practice merging patient metadata with small expression data. Reshaping data between wide and long formats. Hands-on with `read_csv()` and `write_csv()`.
    * **Day 3 (Independent):** Practice all `dplyr` and `tidyr` functions on practice datasets.
* **Project Component 1.4: Integrated Gene/Patient Data Wrangling (Assignment 1)**
    * **Task:**
        * **Download:** Provided mock `gene_expression.csv` (wide format: Genes x Samples) and `sample_metadata.csv` (Sample x Clinical features).
        * **Import:** Load both into R as data frames.
        * **Wrangle Expression:** Use `tidyr::pivot_longer()` to convert `gene_expression.csv` into a long format (`gene_ID`, `sample_ID`, `expression_value`).
        * **Merge:** `left_join()` the long expression data with `sample_metadata.csv` based on `sample_ID`.
        * **Summarize:** Using `group_by()` and `summarize()`, calculate the average expression for each gene within each diagnosis group.
        * **Export:** Save the summarized data to a new CSV file.
    * **Submission:** An R script, the merged data, and the summarized data CSV files.

---

## Part 2: Intermediate R - Statistical Analysis and Biological Data (Weeks 5-8)
**Goal:** Apply statistical concepts, introduce Bioconductor, and analyze fundamental genomic data types.

---

### Week 5: Control Structures, Functions & `apply`/`purrr` (Automating Tasks)
* **Module Focus:** Conditional statements, loops, writing functions, `apply` family, `purrr`.
* **Daily Focus:**
    * **Day 1 (Lecture):** `if`/`else`, `for` loops (and why to avoid for large tasks). `ifelse()`, `case_when()`.
    * **Day 2 (Lab):** Hands-on function writing. Practice `lapply()`, `sapply()` for iterating over lists/vectors. Introduce `map()` from `purrr`.
    * **Day 3 (Independent):** Refactor a previous script into reusable functions.
* **Project Component 2.1: Batch Processing & Gene Classification Function (Mini-Assignment)**
    * **Task:**
        * Write a function `classify_gene(expression_value, threshold)` that returns "High" if value > threshold, "Low" otherwise.
        * Create a list of 3 mock gene expression vectors (e.g., for 3 different samples).
        * Use `lapply()` or `purrr::map()` to apply `classify_gene` to each vector in the list, using a common threshold.
        * (Advanced): Write a function to process multiple CSV files in a directory (conceptual for now, we'll use it later).
    * **Submission:** R script with the function and its application.

---

### Week 6: Basic Data Visualization with `ggplot2` (Biological Insights)
* **Module Focus:** Grammar of Graphics, common plot types, customization.
* **Daily Focus:**
    * **Day 1 (Lecture):** `ggplot2` core concepts: `aes`, `geom`, `facet`. Histograms, box plots, scatter plots.
    * **Day 2 (Lab):** Practice building plots. Create a scatter plot of two genes from the combined gene/patient data, colored by diagnosis. Create box plots of single gene expression across different diagnosis groups.
    * **Day 3 (Independent):** Explore `ggplot2` themes and additional geoms.
* **Project Component 2.2: Visualizing Expression Differences (Mini-Assignment)**
    * **Task:** Using the merged, long-format gene expression data from Week 4:
        * Create a box plot or violin plot showing the distribution of expression for a single, pre-selected gene across different diagnosis groups. Customize colors and labels.
        * Create a scatter plot of two selected genes, where each point is a sample, colored by diagnosis. Add appropriate axis labels and a title.
        * Save both plots as high-resolution PNG files.
    * **Submission:** R script and the two PNG plot files.

---

### Week 7: Statistical Analysis in R (Hypothesis Testing)
* **Module Focus:** Descriptive stats, hypothesis testing, t-tests, ANOVA, correlation.
* **Daily Focus:**
    * **Day 1 (Lecture):** Review descriptive statistics. Introduction to hypothesis testing: p-values, Type I/II errors. Paired/unpaired t-tests.
    * **Day 2 (Lab):** Practice `t.test()`. Perform t-tests comparing gene expression between two diagnosis groups. Introduce `lm()` for simple regression.
    * **Day 3 (Independent):** Explore non-parametric tests (`wilcox.test`). Understand assumptions for parametric tests.
* **Project Component 2.3: Identifying Significant Differences (Mini-Assignment)**
    * **Task:** Using the merged gene expression data from Week 4:
        * Select two specific diagnosis groups for comparison (e.g., "Healthy" vs. "DiseaseA").
        * For a single chosen gene, perform an independent two-sample t-test to compare its expression between these two groups.
        * Report the p-value, t-statistic, and means for each group.
        * Calculate the Pearson correlation between the expression of two specific genes.
        * (Optional/Advanced): Perform a one-way ANOVA on a single gene's expression across 3+ diagnosis groups.
    * **Submission:** R script with the statistical tests and their summarized outputs.

---

### Week 8: Introduction to Bioconductor & Genomic Ranges (Foundation for Omics)
* **Module Focus:** Bioconductor ecosystem, `SummarizedExperiment`, `GRanges`, annotation.
* **Daily Focus:**
    * **Day 1 (Lecture):** What is Bioconductor? Core data structures (`GRanges`, `SummarizedExperiment`).
    * **Day 2 (Lab):** Install `BiocManager`. Practice creating `GRanges` objects from simple coordinates. Convert the Week 4 `gene_expression` and `sample_metadata` into a `SummarizedExperiment` object. Explore annotation packages (`org.Hs.eg.db`).
    * **Day 3 (Independent):** Read `SummarizedExperiment` and `GRanges` vignettes.
* **Project Component 2.4: Setting Up Your Bioconductor Data (Assignment 2)**
    * **Task:**
        * **Download:** A small, real (or mock-real) gene annotation file (e.g., a subset of genes.gtf or a simple BED file representing gene locations).
        * **GRanges Creation:** Import the gene annotation file and convert it into a `GRanges` object. Explore its properties (length, ranges, metadata).
        * **SummarizedExperiment Creation:** Convert the wide-format `gene_expression.csv` (from Week 4) and `sample_metadata.csv` into a `SummarizedExperiment` object. Ensure `rowData` contains `gene_ID` and `colData` contains all sample metadata.
        * **Basic Annotation:** Use `org.Hs.eg.db` to map a few Ensembl Gene IDs from your expression data to Entrez IDs and Gene Symbols.
    * **Submission:** R script showing `GRanges` and `SummarizedExperiment` creation, and basic annotation.

---

## Part 3: Advanced R - Specialized Bioinformatics and Reproducibility (Weeks 9-12)
**Goal:** Tackle advanced bioinformatics analyses, implement machine learning basics, and master reproducible research practices.

---

### Week 9: RNA-Seq Differential Expression Analysis (`DESeq2`/`edgeR`)
* **Module Focus:** RNA-Seq workflow, normalization, DGE analysis, visualization.
* **Daily Focus:**
    * **Day 1 (Lecture):** Overview of RNA-Seq pipeline. Count data characteristics. Introduction to `DESeq2` (or `edgeR`) for DGE.
    * **Day 2 (Lab):** Guided walkthrough of `DESeq2` (or `edgeR`) analysis using a provided small RNA-Seq count matrix. Steps: `DESeqDataSet` creation, normalization, `DESeq()` run, `results()`.
    * **Day 3 (Independent):** Explore `DESeq2`/`edgeR` vignettes. Interpret MA plots and Volcano plots.
* **Project Component 3.1: Differential Expression on a Small Dataset (Mini-Assignment)**
    * **Task:**
        * **Download:** A small, public RNA-Seq count matrix and corresponding sample metadata (e.g., from `airway` package data).
        * **DGE Analysis:** Perform a full differential gene expression analysis using `DESeq2` (or `edgeR`) comparing two relevant conditions.
        * **Results:** Extract the results table, identify top 20 significant genes.
        * **Visualization:** Generate an MA plot and a Volcano plot from the results. Save them.
    * **Submission:** R script, DGE results table (CSV), MA plot, and Volcano plot PNGs.

---

### Week 10: Functional Enrichment & Machine Learning Basics (Biological Interpretation & Prediction)
* **Module Focus:** GO/Pathway enrichment, clustering, PCA.
* **Daily Focus:**
    * **Day 1 (Lecture):** What is functional enrichment? GO, KEGG concepts. Introduction to `clusterProfiler`. Overview of unsupervised ML: clustering, PCA.
    * **Day 2 (Lab):** Perform GO enrichment on the differentially expressed gene list from Week 9 using `clusterProfiler`. Visualize results. Practice PCA on a normalized gene expression matrix. Perform k-means clustering.
    * **Day 3 (Independent):** Explore `clusterProfiler` documentation. Understand PCA biplots.
* **Project Component 3.2: Exploring Biological Pathways and Patterns (Mini-Assignment)**
    * **Task:**
        * **Functional Enrichment:** Take the list of significant genes (e.g., top 100-200 by adjusted p-value) from your Week 9 DGE analysis. Perform a GO Biological Process enrichment analysis using `clusterProfiler`. Visualize the top 10 enriched terms.
        * **Dimensionality Reduction:** Perform Principal Component Analysis (PCA) on the normalized and variance-stabilized gene expression matrix from Week 9 (use `DESeq2::vst()` or `normTransform()` for this). Create a PCA scatter plot, coloring samples by experimental condition.
        * **Clustering:** Apply k-means clustering (e.g., k=2 or k=3) to the samples based on the first few principal components.
    * **Submission:** R script, enrichment plot PNG, PCA plot PNG.

---

### Week 11: Reproducible Research: RMarkdown & Git/GitHub (Professional Workflow)
* **Module Focus:** RMarkdown for dynamic reports, Git/GitHub for version control.
* **Daily Focus:**
    * **Day 1 (Lecture):** Principles of reproducible research. Introduction to RMarkdown syntax.
    * **Day 2 (Lab):** Hands-on RMarkdown: create a new `.Rmd` document. Embed code chunks, output, and text. Render to HTML. Introduction to Git commands (`init`, `add`, `commit`) and connecting to GitHub.
    * **Day 3 (Independent):** Set up a GitHub repository. Push your RMarkdown report.
* **Project Component 3.3: Your First Reproducible Report (Mini-Assignment)**
    * **Task:**
        * **RMarkdown Report:** Create an RMarkdown document that combines the following:
            * Introduction to the RNA-Seq dataset used in Week 9.
            * Code chunks for performing the DGE analysis (from Week 9).
            * Embedded MA plot and Volcano plot (from Week 9).
            * Code chunks for the GO enrichment analysis (from Week 10).
            * Embedded GO enrichment plot (from Week 10).
            * Brief interpretation of the DGE and enrichment results.
        * **Version Control:** Initialize a Git repository for this RMarkdown project. Make an initial commit. Create a public repository on GitHub and push your project to it.
    * **Submission:** Link to your public GitHub repository containing the `.Rmd` file, the rendered HTML report, and any necessary data/plots.

---

### Week 12: Final Project Preparation & Advanced Topics (Consolidation)
* **Module Focus:** Multi-omics (conceptual), advanced `stringr`/`data.table` (brief), Final Project planning.
* **Daily Focus:**
    * **Day 1 (Lecture):** Overview of multi-omics integration strategies. Quick tour of `stringr` for complex text parsing. `data.table` for speed.
    * **Day 2 (Lab/Project Work):** Dedicated time for final project planning, data exploration, and troubleshooting. Instructor available for one-on-one consultation.
    * **Day 3 (Independent):** Continue working on Final Project. Review challenging topics.
* **Project Component 3.4: Final Project Proposal & Data Acquisition (Prep for Final Project)**
    * **Task:**
        * **Identify a Project:** Choose a biological question and corresponding public dataset (e.g., from GEO, TCGA, ArrayExpress, or another source). This should be more complex than previous assignments.
        * **Proposal:** Submit a short (~1-2 page) proposal outlining:
            * Your biological question.
            * The dataset you plan to use (accession IDs, brief description).
            * The R/Bioconductor analysis steps you intend to perform (e.g., DGE, clustering, pathway analysis, variant filtering).
            * Expected outcomes/visualizations.
        * **Data Acquisition:** Download and perform initial import/inspection of your chosen dataset.
    * **Submission:** Project proposal document and confirmation of data download.

---

## Final Project (Weeks 13-14 - Independent Work)
**Goal:** Execute a comprehensive bioinformatics analysis, demonstrate mastery of R/Bioconductor, and produce a fully reproducible report.
**Timeline:** 2 weeks dedicated to intensive independent work.

**Deliverables:**
* **Final Project RMarkdown Report:** A comprehensive, self-contained, and fully reproducible RMarkdown document (`.Rmd`) that details:
    * **Introduction:** Biological background, research question.
    * **Data Description:** Source, preprocessing steps.
    * **Methods:** Detailed R/Bioconductor analysis steps (including code).
    * **Results:** Key findings, figures (high-quality `ggplot2` plots), tables.
    * **Discussion:** Interpretation of results, limitations, future directions.
    * References.
    * The report must knit successfully to HTML (or PDF).
* **GitHub Repository:** A public GitHub repository containing:
    * The `.Rmd` file.
    * Necessary raw data (or instructions/scripts to download it if too large).
    * Any auxiliary scripts or processed data files.
    * The rendered HTML (or PDF) report.
* **Presentation (Optional, but highly recommended):** A 10-15 minute presentation summarizing the project's background, methods, key results, and conclusions.

**Examples of Final Projects:**
* Differential gene expression analysis of a complex RNA-Seq dataset (e.g., comparing multiple cell types or disease stages).
* Integrated analysis of RNA-Seq and ChIP-Seq data.
* Variant analysis in a small cohort, including annotation and basic visualization.
* Single-cell RNA-Seq basic pipeline: QC, dimensionality reduction, clustering, marker gene identification.
* Building a simple Shiny app to explore a pre-analyzed dataset.
* Survival analysis on a patient cohort using clinical and gene expression data.

---

This detailed, project-driven syllabus provides a structured yet flexible pathway for bioinformatics students to progressively master R, integrating concepts with practical, relevant applications week by week. The emphasis on reproducible outputs from early assignments culminates in a strong final project, preparing them for real-world research.

https://g.co/gemini/share/0d3df7f3a638