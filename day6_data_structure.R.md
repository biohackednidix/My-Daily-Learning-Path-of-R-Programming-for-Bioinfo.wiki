
### Today's Goal: Become an expert at Subsetting and Indexing – critical skills for isolating specific data points in any structure.

Today is a very important day! We've learned about all the core R data structures: atomic vectors, factors, matrices, lists, and data frames/tibbles. Now, we're going to learn how to precisely access, filter, and extract *exactly* the data you need from any R object using **subsetting and indexing**. This skill is absolutely paramount in bioinformatics for cleaning, exploring, and preparing your data for analysis.

### **Focus: Subsetting and Indexing**

#### **1. The Power of Square Brackets: `[]`**

The square bracket `[]` is R's primary tool for subsetting. It is incredibly versatile and its behavior changes slightly depending on the data structure you apply it to. Understanding its nuances is crucial.

-   **General Idea:** You place indices (numbers, names, or logical values) inside the square brackets to specify which elements you want to extract.

-   **Key Principle:** The result of a subsetting operation is almost always the same type of object as the original, but a smaller version. (There are exceptions, like when using `[[ ]]` on a list, or `drop = TRUE` with matrices/data frames, which we'll discuss).

#### **2. Subsetting Atomic Vectors**

This is the simplest form of subsetting.

-   **Recall:** Atomic vectors are 1-dimensional and homogeneous.

-   **Methods:**

    1.  **Numeric Indexing (Positive Integers):** Selects elements by their position.

        -   `my_vector[3]` : Selects the 3rd element.

        -   `my_vector[c(1, 5)]` : Selects the 1st and 5th elements.

        -   `my_vector[2:4]` : Selects elements from position 2 to 4 (inclusive).

```{r}
#Example 1:
gene_expression <- c(120.5, 85.3, 210.1, 45.7, 150.0, 99.2)
# Select the 3rd gene's expression
third_gene_exp <- gene_expression[3]
print(third_gene_exp)

# Select the 1st, 3rd, and 6th gene's expression
selected_gene_exp <- gene_expression[c(1,3,6)]
print(selected_gene_exp)


```

2.  **Numeric Indexing (Negative Integers):** *Excludes* elements by their position.

-   `my_vector[-2]` : Selects all elements *except* the 2nd.

-   `my_vector[-c(1, 5)]` : Excludes the 1st and 5th elements.

```{r}
# Exclude the 2nd gene's expression
exclude_2nd_gene <- gene_expression[-2]
print(exclude_2nd_gene)
```

3.  **Character Indexing (by Names):** If your vector elements have names, you can select them by name.

-   `named_vector["element_name"]`

```{r}
gene_expression <- c(120.5, 85.3, 210.1, 45.7, 150.0, 99.2)
names(gene_expression) <- c("BRCA1", "TP53", "MYC", "EGFR", "KRAS", "JUN")
# Select MYC and EGFR by name
selected_by_name <- gene_expression[c("MYC", "KRAS")]
print(selected_by_name)
```

4.  **Logical Indexing (Boolean Indexing): THE MOST POWERFUL FOR FILTERING!**

-   You provide a `logical` vector (TRUE/FALSE) of the same length as the vector you're subsetting. R will select only the elements where the corresponding logical value is `TRUE`.

-   This is fundamental for **filtering data based on conditions.**

-   Combine conditions using logical operators (& for AND, \| for OR)

```{r}
gene_expression <- c(120.5, 85.3, 210.1, 45.7, 150.0, 99.2)
names(gene_expression) <- c("BRCA1", "TP53", "MYC", "EGFR", "KRAS", "JUN")
# Select genes with expression >100
highly_expressed_genes <- gene_expression[gene_expression>100]
print(highly_expressed_genes)

# Select genes that are NOT highly expressed (expression <= 100)
not_highly_expressed <- gene_expression[gene_expression <= 100]
print(not_highly_expressed)

# Combine conditions using logical operators (& for AND, | for OR)
# Select genes with expression > 100 AND < 200
mid_range_expression <- gene_expression[gene_expression > 100 & gene_expression <200]
print(mid_range_expression)
```

#### **3. Subsetting Matrices and Data Frames (Approx. 60 min)**

Matrices and Data Frames are 2-dimensional, so subsetting involves specifying both rows and columns. The comma is crucial here: `object[rows, columns]`.

-   **Recall:**

    -   **Matrices:** Homogeneous, 2-dimensional.

    -   **Data Frames:** Heterogeneous columns, 2-dimensional, each column is a vector of same length.

-   **General Syntax:** `my_2d_object[row_index_specifier, col_index_specifier]`

    -   If you **leave a specifier blank** (e.g., `my_matrix[2, ]`), **it means "select all".**

-   **Methods (applicable to both matrices and data frames, with nuances):**

    1.  **Numeric Indexing:**

        -   `my_df[1, 2]` : Selects the element at row 1, column 2.

        -   `my_df[c(1, 3), ]` : Selects rows 1 and 3, all columns.

        -   `my_df[, c(2, 4)]` : Selects all rows, columns 2 and 4.

        -   `my_df[-c(1, 5), ]` : Excludes rows 1 and 5, selects all columns.

```{r}
# Example (using patient_clinical_data_df from Day 5):

patient_id <- c("P001", "P002", "P003", "P004", "P005")
age <- c(45, 62, 38, 55, 71)
gender <- c("Male", "Female", "Female", "Male", "Male")
treatment <- c("DrugA", "Placebo", "DrugA", "Placebo", "DrugA")
response <- c(8.2, 5.1, 9.5, 6.0, 7.8)

patient_clinical_data_df <- data.frame(
  PatientID = patient_id,
  Age = age,
  Gender = gender,
  Treatment = treatment,
  Response = response
)

# Select the data for the 3rd patient (row)
third_patient_data <- patient_clinical_data_df[3, ]
print(third_patient_data)

# Select the PatientID and Gender columns for all patients
id_gender_col <- patient_clinical_data_df[c(1,3)]
print(id_gender_col)
#the syntax for subsetting is object[rows, columns]. The comma separates the row indices from the column indices.


# Select Age and Response for the 2nd and 4th patients
subset_list_data <- patient_clinical_data_df[c(2,4), c(2,5)]
print(subset_list_data)

```

2.  **Character Indexing (by Column Names):** This is very common for data frames.

-   `my_df[, "ColumnName"]` : Selects a single column by name.

-   `my_df[, c("Col1", "Col3")]` : Selects multiple columns by name.

-   `my_df["RowName", "ColName"]` : (Less common for data frames unless `rownames` are meaningful).

```{r}
# Example (using patient_clinical_data_df from Day 5):

patient_id <- c("P001", "P002", "P003", "P004", "P005")
age <- c(45, 62, 38, 55, 71)
gender <- c("Male", "Female", "Female", "Male", "Male")
treatment <- c("DrugA", "Placebo", "DrugA", "Placebo", "DrugA")
response <- c(8.2, 5.1, 9.5, 6.0, 7.8)

patient_clinical_data_df <- data.frame(
  PatientID = patient_id,
  Age = age,
  Gender = gender,
  Treatment = treatment,
  Response = response
)

#select only the treatment column (returns a data frame / tibble by default   )
treatment_df_col <- patient_clinical_data_df[, "Treatment"]
print(treatment_df_col)
class(treatment_df_col)

#select the patientID, Age, and Response col
selected_patient_data <- patient_clinical_data_df[, c("PatientID", "Age","Response")]
print(selected_patient_data)
class(selected_patient_data)
```

3.  **Logical Indexing (Boolean Indexing): THE WORKHORSE FOR FILTERING ROWS!**

-   You provide a logical vector for the rows, and optionally for columns.

-   This is how you filter your data based on conditions in one or more columns.

**The `$` Operator (Data Frames/Tibbles):**

-   This is a convenient shortcut to select a single column from a data frame or tibble by name.

-   `my_df$column_name` is equivalent to `my_df[["column_name"]]` in that it returns a *vector* (not a single-column data frame).

```{r}
# Example (using patient_clinical_data_df from Day 5):

patient_id <- c("P001", "P002", "P003", "P004", "P005")
age <- c(45, 62, 38, 55, 71)
gender <- c("Male", "Female", "Female", "Male", "Male")
treatment <- c("DrugA", "Placebo", "DrugA", "Placebo", "DrugA")
response <- c(8.2, 5.1, 9.5, 6.0, 7.8)

patient_clinical_data_df <- data.frame(
  PatientID = patient_id,
  Age = age,
  Gender = gender,
  Treatment = treatment,
  Response = response
)
#Example1: Filter to include only Female Patients
female_patients <- patient_clinical_data_df[patient_clinical_data_df$Gender == "Female", ]
print(female_patients)
class(female_patients)

#patient_clinical_data_df$Gender == "Female": This is a logical condition that checks every value in the Gender column. It returns a vector of TRUE and FALSE values. A value of TRUE means the gender for that patient is "Female", and FALSE means it isn't.

#The comma , separates the row and column specifications.

#The empty space after the comma means "select all columns" for the rows that meet the TRUE condition.


#Example 2: Filter for Male patients AND those older than 50
male_older_50 <- patient_clinical_data_df[patient_clinical_data_df$Gender =="Male" & patient_clinical_data_df$Age >50, ]
print(male_older_50)
class(male_older_50)

#Example 3: Filter for patients who received "DrugA" OR have a Response > 8.0
drugA_or_high_response <- patient_clinical_data_df[patient_clinical_data_df$Treatment =="DrugA" | patient_clinical_data_df$Response > 8.0 , ]
print(drugA_or_high_response)
# |: This is the logical OR operator. It combines the two conditions. If either the condition on the left (Treatment == "DrugA") or the condition on the right (Response > 8.0) is TRUE, the combined result for that row is TRUE.

```

-   **Difference between `df[, "col"]` and `df$col` or `df[["col"]]` (important nuance):**

    -   `df[, "col"]` : Returns a **data frame** (or tibble) with one column.

    -   `df$col` or `df[["col"]]` : Returns a **vector**.

    -   This distinction can matter for downstream functions that expect a specific input type.

    -   To force `df[, "col"]` to return a vector, you can add `drop = TRUE`: `df[, "col", drop = TRUE]`. This is less common with tibbles, which generally avoid "dropping" dimensions automatically.

-   **The `subset()` Function (Briefly mentioned):**

    -   `subset(data, subset = logical_condition, select = columns_to_keep)`

    -   A base R function that can make simple subsetting slightly more readable.

    -   While useful for simple cases, for more complex data manipulation, we will later use the `dplyr` package (part of `tidyverse`), which offers more powerful and consistent functions like `filter()` and `select()`.

```{r}

#Example 1: Same as patient_clinical_data_df[patient_clinical_data_df$Gender == "Female", ]

female_patients_subset_func <- subset(patient_clinical_data_df, Gender =="Female")
print(female_patients_subset_func)

# Example 2: Select only PatientID and Response for female patients
female_patients_selected_cols <- subset(patient_clinical_data_df, Gender == "Female", select = c(PatientID, Response))
print(female_patients_selected_cols)

#Gender == "Female": This is the subset argument
#select = c(PatientID, Response): This is the select argument
#The subset() function will drop all other columns.
```

#### **4. Subsetting Lists (Review and Deepen )**

We touched on this on Day 5, but it's essential to solidify the `[[ ]]` vs. `[]` distinction as it's a common point of confusion.

-   **Recall:** Lists are heterogeneous and can hold *any* R object.

-   **`[[ ]]` (Double Brackets): Extract the *content* of a single list element.**

    -   Returns the object *itself*, not a list.

    -   Access by numeric index: `my_list[[1]]`

    -   Access by name: `my_list[["element_name"]]`

-   **`$` (Dollar Sign): Shortcut for `[[ ]]` when using names.**

    -   `my_list$element_name`

-   **`[]` (Single Brackets): Extract a *sub-list*.**

    -   Returns a *list*, even if you only select one element.

    -   Access by numeric index: `my_list[1]`

    -   Access by name: `my_list["element_name"]`

```{r}
deseq_result_summary <- list(
  gene_pvalues =c(0.001, 0.05, 0.1, 0.0005),
  significant_genes =c("BRCA1", "TP53"),
  sample_metadata = data.frame(sample =c("S!", "S2"), Group =c("Treated", "Control"), num_significant_genes =2)
)

#extract the vector of p-values
p_values_vec <- deseq_result_summary[["gene_pvalues"]]
print(p_values_vec)
class(p_values_vec)

#use of $ sign
sig_genes <- deseq_result_summary$significant_genes
print(sig_genes)
class(sig_genes)

#Single Brackets returns a LIST containing the gene_pvalues element
p_values_list <- deseq_result_summary["gene_pvalues"]
print(p_values_list)
class(p_values_list)

# select multiple elements to get a sub-list
selected_element_list <- deseq_result_summary[c("significant_genes", "sample_metadata")]
print(selected_element_list)
class(selected_element_list)

```

**Nested Subsetting (Combining `$` and `[ ]` or `[[ ]]`):**

-   You can chain subsetting operations to dive into elements within elements (e.g., getting a column from a data frame that is *inside* a list).

```{r}
# Get the 'Group' column from the 'sample_metadata' data frame which is inside the list

sample_groups <- deseq_result_summary$sample_metadata$Group
print(sample_groups)
class(sample_groups)
# In R latest version, the default for data.frame(stringsAsFactors = FALSE) prevents automatic conversion of character strings to factors.
# To create factors, use as.factor() or set stringsAsFactors = TRUE.

# To manually convert it to a factor:
sample_groups_factor <- as.factor(sample_groups)
print(sample_groups_factor)
class(sample_groups_factor)
```

### **Practice Mode ON**

This topic is crucial. Create a new R script in your `BIOINFO_R01_Course` project, named `module2_subsetting_mastery.R`. Be very diligent with each task.

**Vector Subsetting Practice:**

-   Re-create `gene_expression` with names (as in lecture example):

```{r}

```

**Numeric Indexing:**

-   Select the 4th gene expression value.

-   Select the 1st, 2nd, and 5th gene expression values.

-   Exclude the 3rd and 6th gene expression values.

```{r}

```

**Character Indexing:**

-   Select the expression values for "TP53" and "JUN".

```{r}

```

**Logical Indexing (Apply filters):**

-   Select all genes with expression values greater than 100.

-   Select all genes with expression values less than 90.

-   Select all genes with expression values between 100 and 160 (inclusive).

-   Select all genes that are *not* "BRCA1" or "MYC". (Hint: use `%in%` operator and `!`).

```{r}

```

2.  **Data Frame/Tibble Subsetting Practice:**

-   Re-create `patient_clinical_data_df` from the lecture (or convert to tibble if you prefer for better printing).

<!-- -->

-   **Numeric Indexing:**

    -   Select the entire row for the 5th patient.

    -   Select the `PatientID`, `Gender`, and `Response` columns for all patients.

    -   Select the `Age` and `Treatment` for patients 1, 3, and 7.

    -   Exclude the 2nd, 4th, and 6th patients from the data frame.

-   **Character Indexing:**

    -   Select only the `Treatment` column (resulting in a data frame).

    -   Select the `PatientID` and `Response` columns.

-   **`$` Operator:**

    -   Extract the `Age` column as a vector.

    -   Extract the `Treatment` column as a vector.

-   **Logical Indexing (Crucial filtering exercises!):**

    -   Filter the data frame to include only **Male** patients.

    -   Filter to include patients who received **"Placebo" AND have an Age less than 60**.

    -   Filter to include patients whose `Response` is greater than 9.0 OR whose `Gender` is "Female".

    -   Filter to include patients who received "DrugA" or "DrugB", and then select only their `PatientID` and `Response` columns. (This combines row and column selection).

    -   Identify patients whose `PatientID` is *not* "P001" and whose `Age` is greater than 40.

```{r}

```

3.  **List Subsetting Practice (Reinforce `[[ ]]` vs. `[]` vs. `$`):**

-   Use the `proteomics_analysis_output` list you created on Day 5:

<!-- -->

-   **Using `[[ ]]`:**

    -   Extract the `sample_metadata` data frame.

    -   Extract the `identified_protein_ids` vector.

-   **Using `$`:**

    -   Extract the `passed_qc` logical value.

-   **Using `[]`:**

    -   Extract a sub-list containing only the `protein_intensity_matrix`. What is the `class()` of the result?

    -   Extract a sub-list containing the `protein_molecular_weights` and `identified_protein_ids`. What is the `class()` of this result?

-   **Nested Subsetting:**

    -   From the `proteomics_analysis_output` list, get the `DiseaseState` column from the `sample_metadata` data frame.

```{r}

```
