## Day 11: Data Reshaping with `tidyr` & Handling Missing Data (Module 3)

### Today's Goal: Become proficient in reshaping data with `tidyr` (pivot, separate, unite) and effectively handle missing data (`NA` values).

Today, we'll dive into how to transform the *structure* of your data frames using the `tidyr` package, which is essential for many statistical analyses and plots. We'll also address a pervasive problem in real-world datasets: missing values, and how to deal with them in R.

### **Focus: Data Reshaping & Missing Data**

#### **1. Data Reshaping with `tidyr`**

The `tidyr` package (also part of the `tidyverse`) helps you bring your data into a "tidy" format.

Tidy data follows three rules:

1.  Each variable forms a column.

2.  Each observation forms a row.

3.  Each type of observational unit forms a table.

Data is often messy, so `tidyr` provides functions to get your data into this tidy format, which is the ideal layout for `dplyr` manipulation and `ggplot2` visualization.

-   **Load `tidyverse`:** Remember to start your script with `library(tidyverse)` to access `tidyr` (and `dplyr`).

-   **`pivot_longer()`: Converting Wide to Long Format**

This is arguably the most common data reshaping task. You use `pivot_longer()` when you have multiple columns that represent the same type of variable and you want to gather them into two new columns: one for the variable's name and one for its value.

-   **Purpose:** To convert a "wide" data frame (many columns) into a "long" data frame (fewer columns, more rows).

<!-- -->

-   **Common Use Case in Bioinformatics:** Gene expression data often comes in a wide format where each sample is a column. For `ggplot2` or certain statistical models, you might need it in a long format where you have `GeneID`, `SampleID`, `ExpressionValue` as columns.

-   **Syntax:** `data %>% pivot_longer(cols = ..., names_to = "new_name_col", values_to = "new_value_col")`

    -   `cols`: The columns you want to pivot (can use `dplyr::select` helpers like `starts_with()`, `everything()`).

    -   `names_to`: The name of the *new column* that will store the original column *names*.

    -   `values_to`: The name of the *new column* that will store the original column *values*.

```{r}
library(tidyverse)

# Wide format gene expression data (from yesterday's gene_expression.tsv example)
gene_expr_tbl <- read_tsv("gene_expression.tsv", )
print(gene_expr_tbl)
str(gene_expr_tbl)
summary(gene_expr_tbl)

#or you can write manually
gene_expr_wide <- tribble(
  ~GeneID, ~SampleA, ~SampleB, ~SampleC, ~SampleD,
  "BRCA1",    120.5,    130.2,    115.8,    125.0,
  "TP53",      85.3,     90.1,     82.5,     88.9
)


gene_expr_wide <- data.frame(gene_expr_tbl)

gene_expr_long <- gene_expr_wide %>% 
  pivot_longer(cols = starts_with("Sample"),  # Selects SampleA, SampleB, etc.
               names_to = "SampleID",           # New column for sample names
               values_to = "Expression" )      # New column for expression values
print(gene_expr_long)

```

**`pivot_wider()`: Converting Long to Wide Format**

-   **Purpose:** The inverse of `pivot_longer()`. It takes a long format with "key-value" columns and pivots them out into new columns.

-   **Common Use Case in Bioinformatics:** If you've performed analysis on long data (e.g., individual gene measurements) and now need a gene-by-sample matrix for a heatmap or specific tool.

`pivot_wider()` is the reverse of `pivot_longer()`. You use it when you want to spread the values from a single column across multiple new columns.

-   To convert a "long" data frame into a "wide" data frame.

-   **Syntax:** `data %>% pivot_wider(names_from = "key_col", values_from = "value_col")`

    -   `names_from`: The column whose values will become the new column names.

    -   `values_from`: The column whose values will fill the new columns.

-   **Bioinformatics Context:** If you've been working with a long data format and need a gene-by-sample matrix for a specific analysis function (e.g., a clustering algorithm) that expects this layout, `pivot_wider()` is the tool to use.

```{r}
#Example (using gene_expr_long from above):
gene_expr_wide_again <- gene_expr_long %>% pivot_wider(names_from = SampleID, values_from = Expression)
print(gene_expr_wide_again)
 # Values in SampleID become new column names
 # Values in Expression fill the new columns
```

**`separate()`: Splitting a Single Column into Multiple Columns**

-   **Purpose:** When a single column contains multiple pieces of information concatenated together (e.g., "chr1:100-200").

-   **Syntax:** `data %>% separate(col, into, sep) data %>% separate(col, into = c("new_col1", "new_col2"), sep = "character")`

    -   `col`: The column to split.

    -   `into`: A character vector of new column names.

    -   `sep`: The delimiter to split by (e.g., `":"`, `"-"`, `"_"`). Can be a regular expression.

```{r}
library(tidyverse)
regions_data <- data.frame(
  ReginID =c("R1", "R2","R3"),
  location =c("chr1:100-200","chr2:500-700","chrX:1000-1100")
)
print(regions_data)
regions_separated <- regions_data %>% 
  separate(location, into = c("chromosome", "StartEnd"), sep = ":") %>% 
  separate(StartEnd,into = c("Start", "End"), sep = "-")
print(regions_separated)


#other e.g
# Gene ID format: GeneID_SampleType_Replicate
complex_data <- data.frame(
  FullID = c("BRCA1_Treated_Rep1", "TP53_Control_Rep2")
)
print(complex_data)
# Separate the complex ID into three meaningful columns
parsed_data <- complex_data %>%
  separate(FullID, into = c("GeneID", "SampleType", "Replicate"), sep = "_")

print(parsed_data)
```

**`unite()`: Combining Multiple Columns into a Single Column**

-   **Purpose:** The inverse of `separate()`. When you want to combine several columns into one, typically for creating a unique identifier or a composite label.

-   **Syntax:** `data %>% unite(col = "new_col", old_col1, old_col2, sep = "_")`

    -   `col`: The name of the *new column* that will store the combined values.

    -   `...`: The columns you want to unite.

    -   `sep`: The separator to place between the combined values.

### Why These Functions Are Crucial

-   **Preparing for `ggplot2`**: Most `ggplot2` functions expect data in a long format. Using `pivot_longer()` is a common first step for creating visualizations like boxplots and bar charts.

-   **Analysis Requirements**: Many statistical analysis packages or functions have strict input requirements. You might need a wide matrix for a clustering algorithm or a long format for a mixed-effects model.

-   **Parsing Complex Data**: In bioinformatics, identifiers often contain embedded metadata. Functions like `separate()` help you extract this information into usable, independent columns, making it much easier to filter and analyze your data.

```{r}
#Example (using regions_separated from above):

regions_united <- regions_separated %>% 
  unite(Chromstartend, chromosome, Start, End, sep = "-")
print(regions_united)
```

#### **2. Handling Missing Data (Approx. 60 min)**

Missing data (represented as `NA` in R, meaning "Not Available" or "Not Applicable") is a common issue in biological datasets. It's crucial to identify it and decide how to handle it.

-   **Identifying `NA` Values:**

    -   `is.na(x)`: Returns a logical vector (or matrix/data frame) indicating `TRUE` where `NA` is present.

    -   `anyNA(x)`: Returns `TRUE` if `x` contains *any* `NA` values, `FALSE` otherwise. Useful for a quick check.

    -   `sum(is.na(x))`: Counts the total number of `NA` values in `x` (since `TRUE` is 1 and `FALSE` is 0).

    -   `colSums(is.na(df))`: Useful for a data frame to see how many `NA`s are in each column.

```{r}
data_with_missing <- c(10, 20, NA, 30, NA, 40)
print(is.na(data_with_missing))
print(anyNA(data_with_missing))
print(sum(is.na(data_with_missing)))


df_with_na <- tribble(
  ~PatientID, ~Age, ~Response,
  "P001", 45,    8.2,
  "P002", 62,    NA,
  "P003", NA,    9.5,
  "P004", 55,    6.0
)
print(colSums(is.na(df_with_na)))
```

**Strategies for Dealing with Missing Data:**

1.  **Exclusion (Removing Rows/Columns with `NA`s):**

    -   `na.omit(df)`: Removes any row that contains *at least one* `NA` value. This is simple but can lead to significant data loss if `NA`s are scattered.

    -   `drop_na(df, col1, col2, ...)` (from `tidyr`): More controlled. Removes rows that have `NA` in *specified* columns. If no columns are specified, it removes rows with `NA` in *any* column (similar to `na.omit`).

```{r}
# Using df_with_na from above example
print(df_with_na)
no_na_rows_omit <- na.omit(df_with_na)
print(no_na_rows_omit)

no_na_in_response <- df_with_na %>% 
  drop_na(Response)      #only remove P002
print(no_na_in_response)
```

2.  **Imputation (Filling in `NA`s):**

-   Replacing `NA` values with estimated values (e.g., mean, median, mode of the column, or more sophisticated methods).

-   **Important Caveat:** Simple imputation methods can distort your data's distribution and statistical properties. More advanced imputation methods exist (e.g., from `mice`, `missForest` packages), but these are beyond the scope of this introductory module.

```{r}
# Example (replace with mean - generally avoid for real analysis without careful consideration):

# Using df_with_na from above
df_imputed_mean_age <- df_with_na %>% 
  mutate(Age = ifelse(is.na(Age),mean(Age, na.rm = TRUE), Age))
print(df_imputed_mean_age)
#na.rm = TRUE argument is essential here, as it tells the mean() function to ignore the NA values when calculating the average.
```

3.  **Keeping `NA`s:** Sometimes, missingness itself is informative, and you might keep them, or use functions that can handle `NA`s (e.g., `mean(x, na.rm = TRUE)`).

-   **Which Strategy to Use?**

    -   Depends heavily on the context, the amount of missing data, and the reason for its absence.

    -   **Always investigate why data is missing before deciding how to handle it.**

    -   But for now, we'll focus on identification and simple exclusion/imputation for practice.

### **Practice Mode On\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_**

Create a new R script in your `BIOINFO_R01_Course` project, named `module3_reshaping_missing.R`. Ensure you have `tidyverse` installed (`install.packages("tidyverse")`) and load it (`library(tidyverse)`).

**Setup:**

-   We'll use `gene_expression.tsv` and `patient_data.csv` from Day 7. Load them again:

```{r}

```

-   Create a small messy dataset for missing data practice:

```{r}

```

**Tasks:**

1.  **Data Reshaping with `tidyr` (using `gene_expr_tbl`):**

    -   **`pivot_longer()`:**

        -   Convert `gene_expr_tbl` from wide to long format.

        -   Columns to pivot: `SampleA`, `SampleB`, `SampleC`, `SampleD`.

        -   New column for names: `SampleID`.

        -   New column for values: `ExpressionValue`.

        -   Store the result in `gene_expr_long`. Print and inspect it.

```{r}

```

**`pivot_wider()`:**

-   Take `gene_expr_long` and convert it *back* to wide format.

-   `names_from`: `SampleID`.

-   `values_from`: `ExpressionValue`.

-   Store the result in `gene_expr_wide_again`. Verify it matches your original `gene_expr_tbl`.

```{r}

```

**`separate()`:**

-   Add a new column `FeatureID` to `gene_expr_tbl` that combines `GeneID` and a dummy `Region` (e.g., "GeneID_Promoter").

    -   First: `gene_expr_features <- gene_expr_tbl %>% mutate(FeatureID = paste0(GeneID, "_Promoter"))`

-   Now, `separate` the `FeatureID` column into two new columns: `GeneName` and `FeatureType`. The separator is `_`.

-   Store the result in `gene_expr_separated`.

```{r}

```

**`unite()`:**

-   Take `gene_expr_separated`.

-   `unite` the `GeneName` and `FeatureType` columns back into a new column called `CombinedFeature`. Use `_` as the separator.

-   Store in `gene_expr_united`.

```{r}

```

2.  **Handling Missing Data (using `messy_data_tbl`):**

-   **Identify `NA`s:**

    -   Use `is.na()` on `messy_data_tbl`.

    -   Use `anyNA()` on `messy_data_tbl`.

    -   Use `colSums(is.na(messy_data_tbl))` to see missing counts per column.

-   **Exclusion:**

    -   Use `na.omit()` on `messy_data_tbl`. Store in `data_no_na_omit`. How many rows remain?

    -   Use `drop_na()` (from `tidyr`) on `messy_data_tbl` to remove rows that have `NA` in *any* column. Store in `data_drop_na_all`. How many rows remain?

    -   Use `drop_na()` to remove rows that have `NA` *only* in the `Gene1` column. Store in `data_drop_na_gene1`.

    -   Use `drop_na()` to remove rows that have `NA` in `Gene2` OR `Gene3`. Store in `data_drop_na_gene2_gene3`.

```{r}

```

**Basic Imputation (Illustrative - use with caution in real analysis):**

-   Replace `NA`s in the `Gene1` column with the *mean* of the non-missing `Gene1` values. Store in `data_imputed_gene1`. (Remember `na.rm = TRUE` for `mean()`).

-   Replace `NA`s in the `ClinVar` column with the string "Unknown". Store in `data_imputed_clinvar`. (Hint: use `replace_na()` from `tidyr` or `ifelse()`).

```{r}

```

**Practice with Shortcuts:**

-   Continue diligently using:

    -   `Alt + -` / `Option + -` for `<-`.

    -   `Ctrl + Enter` / `Cmd + Enter` to execute lines.

    -   `Ctrl + Shift + C` / `Cmd + Shift + C` to comment/uncomment lines.

    -   `F1` for help (e.g., `?pivot_longer`, `?drop_na`).

    -   `Ctrl + L` / `Cmd + L` to clear your console.

    -   **`Ctrl + Shift + M` / `Cmd + Shift + M` for `%>%` (the pipe operator).**

## **References:**

-   **R for Data Science:**

    -   **Chapter 12: Tidy data** (Explains the concept of tidy data).

    -   **Chapter 13: Relational data** (Covers `dplyr::join` functions, if you want to get ahead).

    -   **Chapter 14: Data transformation** (Continues `dplyr`, but `tidyr` reshaping functions are often in `Chapter 12`).

    -   `pivot_longer()` and `pivot_wider()` are covered in depth in **Chapter 12: Tidy data**.

    -   **Chapter 18: Missing values** (Dedicated section on `NA`s and handling strategies).

    -   **"Tidy Data" Cheat Sheet.**
