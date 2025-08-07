
## Day 5: R Data Structures – The Building Blocks of Bioinformatics Data

### Today's Goal: Understand and work with Lists and Data Frames – the heterogeneous and tabular workhorses of R.

Today, we'll explore **lists** (which can hold *anything*) and **data frames** (the most common structure for tabular data, like spreadsheets). Mastering these is key because real-world biological data is rarely simple and perfectly uniform.

### **Focus: Lists and Data Frames**

### **1. Lists**

Lists are the most flexible R data structure. They are **heterogeneous**, meaning they can store a collection of different types of R objects, each potentially of a different length or structure.

-   **Definition & Characteristics:**

    -   An ordered collection of elements.

    -   Each element can be *any* R object (a vector, a matrix, a data frame, another list, a function, a statistical model result, a plot object, etc.). This flexibility is their superpower.

-   **Creating Lists (`list()`):**

    -   You create a list using the `list()` function, passing in the objects you want to include.

    -   You can name elements during creation, which is highly recommended for readability and easier access.

```{r}
#Example: A list storing hypothetical bioinformatics pipeline output
deseq_results_summary <- list(
  gene_pvalues =c(0.001, 0.05, 0.1, 0.0005), #numeric vector
  significant_genes =c("BRCA1", "TP53"), #character vector
  sample_metadata = data.frame(Sample = c("S1","S2"), Group = c("Treated","Control")),   #dataframe
  num_significant_genes = 2,    #single numeric value
  analysis_date = Sys.Date()    #date object
)
print(deseq_results_summary)


#Example 2 :A list storing various outputs from a survey analysis
survey_results <- list(
  satisfaction_scores = c(8.5, 7.2, 9.1, 6.5, 8.8),  # A numeric vector
  respondent_demographics = c("Female", "Male", "Male", "Female"), # A character vector
  summary_table = data.frame(
    Category = c("Food", "Service"), 
    Average_Score = c(8.1, 7.9)
  ), # A data frame
  analysis_completed = TRUE                           # A logical value
)
print(survey_results)


```

**Accessing Elements in Lists: The `[[ ]]` vs. `[]` vs. `$` Distinction (CRITICAL!)**

-   Understanding the difference here is vital to avoid common R errors and ensure you extract data in the form you expect.

-   **`[[ ]]` (Double Brackets): Extract a single element *from* the list.**

    -   This extracts the *content* of that specific list element. The result will be the object itself, *not* a list.

    -   You can access by **numeric index** (`[[1]]`) or by **name** (`[["gene_pvalues"]]`).

```{r}
#Example: Extract the p-values vector directly
p_vals_vector <- deseq_results_summary[[1]]
print(p_vals_vector)
class(p_vals_vector)   #numeric

# Extract the metadata data frame by name
sample_meta_df <- deseq_results_summary[["sample_metadata"]]
print(sample_meta_df)
class(sample_meta_df)    #data.frame
```

**`[]` (Single Brackets): Extract a sub-list.**

-   This extracts a *portion* of the list, which is itself still a list. Even if you ask for only one element, the result is a list containing that element.

-   You can access by **numeric index** (`[1]`) or by **name** (`["gene_pvalues"]`).

```{r}
#Example: This returns a LIST containing the gene_pvalues element
p_vals_list_subset <- deseq_results_summary[1]
print(p_vals_list_subset)
class(p_vals_list_subset)  #list

#Example This returns a LIST containing the sample_metadata element
meta_list_subset <- deseq_results_summary["sample_metadata"]
print(meta_list_subset)
class(meta_list_subset)  #list


```

**`$` (Dollar Sign): Access by name (convenient shortcut).**

-   This is a convenient shorthand for `[[ "name" ]]` when you want to access a *single* element by its name. It's often used with data frames too.

```{r}
sig_genes_vec <- deseq_results_summary$significant_genes
print(sig_genes_vec)
class(sig_genes_vec)
```

**Recap:**

-   Use `[[ ]]` or `$` when you want to pull out the **actual content** of a single list element (e.g., the vector, matrix, or data frame *inside* the list).

-   Use `[]` when you want to extract a **smaller list** from a larger list.

**Common Use Cases in Bioinformatics:** Storing the complex output from analysis packages (e.g., `lm()`, `aov()`, `DESeq2` results objects, `Seurat` objects for single-cell data often contain lists internally, where different slots hold different types of analysis results).

#### **2. Data Frames**

Data frames are the **most common and versatile** way to store **tabular data** in R. They are specifically designed for datasets that look like spreadsheets or database tables.

-   **Definition & Characteristics:**

    -   A special type of **list** where **each element (column) is a vector of the *same length***.

    -   Because they are lists, **columns can have different data types** (e.g., one column numeric, another character, another logical). This **heterogeneity *between columns* is crucial.**

    -   Each row represents an **observation** (e.g., a patient, a gene, a sample).

    -   Each column represents a **variable** or a feature (e.g., age, treatment, gene expression level).

-   **Creating Data Frames (`data.frame()`):**

    -   You create a data frame by providing vectors (or other data structures) as columns.

    -   *Example (revisited with more detail):*

```{r}
#Example1 :Creating a data frame for a hypothetical list of Patient_Id

Patient_id <- c("P001", "P002", "P003", "P004", "P005")
age <- c(45, 62, 38, 55, 71)
gender <- c("male","female", "female", "male", "male")
treatment <- c("DrugA", "Placebo", "DrugA", "Placebo", "DrugA")
response <- c(8.2, 5.1, 9.5, 6.0, 7.8) #numeric measurement

patient_clinical_data_df <- data.frame(PaitentID = Patient_id, Age = age, Gender = gender, Treatment= treatment, Response = response )
print(patient_clinical_data_df)

#Example2:Creating a data frame for a hypothetical list of employees

employee_id <- c(101, 102, 103,104, 105)
employee_name <- c("Nidix", "Yash", "Khushi", "Ashana", "Anjali")
department <- c("Bioinfo", "DataSci", "Biotech", "Paramedical", "Paramedical")
start_year <- c(2023, 2024, 2022, 2021, 2023)
is_full_time <- c(TRUE, TRUE, TRUE, FALSE, FALSE)

employee_data_df <- data.frame(
  Employee_ID =employee_id,
  Employee_Name =employee_name,
  Department = department,
  Start_yr =start_year,
  Is_Full_Time = is_full_time
)
print(employee_data_df)
```

**Inspecting Data Frames: Getting to Know Your Data**

-   **`str()` (Structure):** Provides a concise summary of the data frame's structure, including column names, data types, and a few initial values. **Essential for quick data exploration!**

    -   `str(patient_clinical_data_df)`

-   **`summary()`:** Provides descriptive statistics for each column (min, max, mean, median, quartiles for numeric; counts for factors/characters).

    -   `summary(patient_clinical_data_df)`

-   **`dim()`:** Returns a numeric vector `c(number_of_rows, number_of_columns)`.

    -   `dim(patient_clinical_data_df)`

-   **`nrow()`, `ncol()`:** Returns just the number of rows or columns.

-   **`colnames()`, `rownames()`:** Get or set column and row names.

    -   `colnames(patient_clinical_data_df)`

    -   `rownames(patient_clinical_data_df)`

-   **⚡️ Shortcut Key: `Ctrl + L` (Windows/Linux) or `Cmd + L` (macOS)** to clear your console – very useful for keeping things tidy as you inspect data.

**Introduction to Tibbles (`tibble` from `tidyverse`): The Modern Standard**

-   Tibbles are an improved version of `data.frame`s provided by the `tidyverse`. While `data.frame` is built into base R, `tibble` offers better default behaviors and cleaner printing.

-   **Key Advantages :**

    1.  **Cleaner Printing:** Only prints the first few rows and columns, along with column types, making large data frames easier to view in the console.

    2.  **No Automatic String-to-Factor Conversion:** `data.frame` by default converts character strings to factors, which can be annoying. Tibbles keep them as characters unless you explicitly convert them.

    3.  **No Partial Matching:** Requires exact column names, reducing ambiguity.

    4.  **Preserves Column Types:** Doesn't simplify columns (e.g., if you extract a single column, it remains a tibble, not automatically dropping to a vector).

-   **Installation:** If you haven't already, install the `tidyverse` package: `install.packages("tidyverse")` then `library(tidyverse)`. `tibble` is part of `tidyverse`.

-   **Creation:** Use `tibble()` directly, or convert an existing `data.frame` with `as_tibble()`.

```{r}
library(tibble) #or library(tidyverse)

patient_clinical_data_tbl <- as_tibble(patient_clinical_data_df)
print(patient_clinical_data_tbl)   
# Observe the nicer output with column types


```

-   **Going forward, we'll primarily use tibbles for tabular data due to their advantages in modern R workflows.**

### **Practice Mode:**

Create a new R script in your `BIOINFO_R01_Course` project, named `module2_lists_dataframes.R`. This is where you'll practice the concepts from today.

1.  **Lists Practice:**

    -   **Create a Complex Biological List:** Imagine the results from a small proteomic experiment. Create a list called `proteomics_analysis_output` that contains:

        -   A **numeric vector** of protein molecular weights.

        -   A **character vector** of identified protein IDs.

        -   A **matrix** of protein intensities across 4 samples (e.g., 5 proteins x 4 samples, so 20 numeric values total).

        -   A **data frame** of sample metadata (e.g., SampleID, DiseaseState, InstrumentRunDate for the 4 samples).

        -   A **single logical value** indicating if quality control passed for the entire experiment.

2.  **Accessing Elements Challenges:**

    -   Extract the `protein intensities matrix` using `[[ ]]` by name. Store it in a variable `protein_intensity_matrix`.

    -   Extract the `protein molecular weights` vector using `$` and store it in `protein_weights_vec`.

    -   Extract a *list containing only* the `sample_metadata` data frame using `[]` by name. Store it in `sample_meta_list_subset`. What is its `class()`?

    -   Access the second protein ID from your `identified_protein_ids` vector *directly from within the list* using nested `[[ ]]`.

    -   Extract the `passed_qc` logical value.

```{r}
# Step 1: Define components
# Create the individual components of the list
protein_molecular_weights <- c(25.4, 67.8, 45.1, 12.9, 98.2)
identified_protein_ids <- c("P12345", "Q98765", "R45678", "S11223", "T78901")

protein_intensities <- matrix(
  data = c(12000, 15000, 11500, 18000, 13000,
           13500, 16000, 12500, 19500, 14500,
           11000, 14000, 10500, 16500, 12000,
           15000, 18000, 14500, 21000, 16000),
  nrow = 5,
  ncol = 4,
  byrow = TRUE
)

sample_metadata <- data.frame(
  SampleID = c("Sample_A", "Sample_B", "Sample_C", "Sample_D"),
  DiseaseState = c("Control", "Treated", "Control", "Treated"),
  InstrumentRunDate = as.Date(c("2025-07-20", "2025-07-21", "2025-07-22", "2025-07-23"))
)
print(sample_metadata)
qc_passed <- TRUE

# Create the final list
proteomics_analysis_output <- list(
  molecular_weights = protein_molecular_weights,
  protein_ids = identified_protein_ids,
  intensities = protein_intensities,
  metadata = sample_metadata,
  qc_status = qc_passed
)

# Print the list to verify its contents
print(proteomics_analysis_output)


###Q.2 Accessing Elements Challenges####



# 1. Extract the protein intensities matrix using [[ ]] by name
protein_intesity_matrix <- proteomics_analysis_output[["intensities"]]
print(class(protein_intesity_matrix))
# 2. Extract the protein molecular weights vector using $
protein_molecular_weights <- proteomics_analysis_output$molecular_weights
print(protein_molecular_weights)
print(class(protein_molecular_weights))

# 3. Extract a list containing only the sample_metadata data frame using [] by name
sample_metadata_list_df <- proteomics_analysis_output["metadata"]
print(sample_metadata_list_df)
print(class(sample_metadata_list_df))

# 4. Access the second protein ID from the vector within the list
second_protein_id <- proteomics_analysis_output[["protein_ids"]][2]
print(second_protein_id)
#alternative using $ for clarity
second_protein_ID <- proteomics_analysis_output$protein_ids[[2]]
print(second_protein_ID)
print(class(second_protein_ID))

# 5. Extract the passed_qc logical value
passed_qc_lgl <-proteomics_analysis_output$qc_status
print(passed_qc_lgl)
class(passed_qc_lgl)
```

**Data Frames / Tibbles Practice:**

-   **Create a Hypothetical Gene Annotation Data Frame (or Tibble):**

    -   `gene_id <- c("ENSG001", "ENSG002", "ENSG003", "ENSG004", "ENSG005")`

    -   `gene_symbol <- c("BRCA1", "TP53", "EGFR", "KRAS", "MYC")`

    -   `chromosome <- c("chr17", "chr17", "chr7", "chr12", "chr8")`

    -   `start_pos <- c(43044295, 7668402, 55019000, 25357285, 128747683)`

    -   `end_pos <- c(43125482, 7687550, 55227700, 25368366, 128753683)`

    -   `is_oncogene <- c(FALSE, TRUE, TRUE, TRUE, TRUE)`

    -   Create a `data.frame` called `gene_annotations_df` from these vectors.

```{r}
# Create individual vectors
gene_id <-  c("ENSG001", "ENSG002", "ENSG003", "ENSG004", "ENSG005")
gene_symbol <- c("BRCA1", "TP53", "EGFR", "KRAS", "MYC")
chromosome <- c("chr17", "chr17", "chr7", "chr12", "chr8")
start_pos <- c(43044295, 7668402, 55019000, 25357285, 128747683)
end_pos <- c(43125482, 7687550, 55227700, 25368366, 128753683)
is_oncogene <- c(FALSE, TRUE, TRUE, TRUE, TRUE)

#create dataframe
gene_annotations_df <- data.frame(
  Gene_id=gene_id,
  Gene_symbol=gene_symbol,
  Chromosome=chromosome,
  Start_Position=start_pos,
  End_Position=end_pos,
  Oncogene_found=is_oncogene,
  nrow=5, ncol=5, byrow=TRUE
)
print(gene_annotations_df)

```

-   **Inspect it:**

    -   Use `str(gene_annotations_df)`. Pay attention to the data types. Did `gene_symbol` or `chromosome` automatically become factors?

    -   Use `summary(gene_annotations_df)`.

    -   Check its `dim()`, `nrow()`, `ncol()`, `colnames()`, `rownames()`.

```{r}
str(gene_annotations_df)
typeof(gene_symbol)
typeof(chromosome)
summary(gene_annotations_df)
dim(gene_annotations_df)
nrow(gene_annotations_df)
ncol(gene_annotations_df)
rownames(gene_annotations_df)
colnames(gene_annotations_df)

```

-   **Convert to Tibble:**

    -   Make sure you have `tibble` installed (`install.packages("tibble")` if needed, then `library(tibble)`).

    -   Convert `gene_annotations_df` to a tibble: `gene_annotations_tbl <- as_tibble(gene_annotations_df)`.

    -   Print `gene_annotations_tbl` and compare its output to `gene_annotations_df`. Notice the column types shown by tibble.

```{r}
library(tibble)
gene_annotations_tbl <- as.tibble(gene_annotations_df)
print(gene_annotations_tbl)
```

### **Refrences**

-   **R for Data Science:**

    -   **Chapter 7: Tibbles** (Comprehensive coverage of tibbles, which are enhanced data frames).

    -   **Chapter 20: Vectors** (Explains different types of vectors, including lists as "list-columns").

-   **The Carpentries R for Genomics:**

    -   **"Data Structures"** lesson (Dedicated sections on lists and data frames).
