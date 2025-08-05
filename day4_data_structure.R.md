## **Day 4: R Data Structures – The Building Blocks of Bioinformatics Data**

### Today's Goal: Understand and work with Matrices – the two-dimensional homogeneous data structure.

Today, we'll focus on **Matrices**. Think of them as the R equivalent of a simple spreadsheet or a grid of numbers, where every cell contains the same type of data. While they might seem similar to data frames (which we'll cover next), their homogeneous nature and specific mathematical operations make them distinct and powerful for certain bioinformatics tasks.

**Focus: Matrices**

#### **1. Matrices**

Matrices are two-dimensional arrays, meaning they have both rows and columns. Just like atomic vectors, they are **homogeneous**: all elements (or "cells") within a matrix must be of the *same* data type (e.g., all numbers, all characters, all logical values). This makes them highly optimized for mathematical computations.

-   **Definition & Characteristics:**

    -   **Two-dimensional:** Organized in rows and columns.

    -   **Homogeneous:** Contains elements of only *one* basic data type. If you try to mix types, R will perform type coercion (e.g., numbers will become characters if you include text).

    -   **Rectangular:** All rows have the same number of columns, and all columns have the same number of rows.

    -   **Indexed:** Elements can be accessed by their row and column position.

-   **Creating Matrices (`matrix()`):**

    -   The primary function to create a matrix is **`matrix()`**.

    -   Key arguments for `matrix()`:

        -   **`data`**: A vector containing the values that will populate the matrix. R will fill the matrix from this vector.

        -   **`nrow`**: The desired number of rows.

        -   **`ncol`**: The desired number of columns.

        -   **`byrow`**: A `logical` value (`TRUE` or `FALSE`).

            -   If `byrow = FALSE` (this is the **default**), the matrix is filled **column by column**. This means R takes values from your `data` vector and fills the first column, then the second column, and so on.

            -   If `byrow = TRUE`, the matrix is filled **row by row**. R takes values and fills the first row, then the second row, etc.

    -   **Important Note:** The total number of elements in your `data` vector (`length(data)`) must be equal to `nrow * ncol` (the total cells in the matrix), or a multiple of it (in which case R will recycle the data, potentially with a warning).

        ```{r}
        #Example 1: Filling by Column (Default Behavior)


        #Example: Gene expression counts for 4 genes across 3 samples
        # Values read gene1-s1, gene2-s1, gene3-s1, gene4-s1, gene1-s2, etc.
        expression_values_col_order <- c(
          100, 250, 120, 50,  # Sample 1 counts for Gene1, Gene2, Gene3, Gene4
          200, 300, 180, 100, # Sample 2 counts
          150, 200, 130, 70   # Sample 3 counts
        )
        gene_expression_matrix_col <- matrix(data = expression_values_col_order, nrow = 4, ncol = 3) # byrow = FALSE (default, so no need to specify)
        print(gene_expression_matrix_col)
        # Notice how 100, 250, 120, 50 fill the first column downwards.


        #Example 2: Filling by Row (byrow = TRUE)


        #Example: Same values, but imagine they were ordered by reading row by row
        # Gene1 counts (S1, S2, S3), Gene2 counts (S1, S2, S3), etc.
        expression_values_row_order <- c(
          100, 200, 150, # Gene1 counts for Sample1, Sample2, Sample3
          250, 300, 200, # Gene2 counts
          120, 180, 130, # Gene3 counts
          50,  100, 70   # Gene4 counts
        )

        gene_expression_matrix_row <- matrix(
          data = expression_values_row_order,
          nrow = 4, # 4 genes
          ncol = 3, # 3 samples
          byrow = TRUE # Explicitly fill row by row
        )
        print(gene_expression_matrix_row)
        # Notice how 100, 200, 150 fill the first row across.
        ```

**Assigning Row and Column Names:**

-   Giving meaningful names to rows and columns is **highly recommended** for readability and easier indexing.

-   Use `rownames()` and `colnames()` functions.

```{r}
#example
rownames(gene_expression_matrix_row)
colnames(gene_expression_matrix_col)
print(gene_expression_matrix_row)
```

-   **Matrix Operations:**

    -   **`t()` (Transpose):** This function flips a matrix along its diagonal, swapping rows and columns. What was a row becomes a column, and vice versa. This is a very common operation in bioinformatics, e.g., if you have genes as rows and samples as columns, and a function requires samples as rows.

        -   `transposed_matrix <- t(gene_expression_matrix_row)`

        -   `print(transposed_matrix)`

    -   **`*` (Element-wise Multiplication/Arithmetic):** When you use standard arithmetic operators (`+`, `-`, `*`, `/`) with a matrix and a single number (or another matrix of the same dimensions), the operation is performed on each individual element of the matrix.

        -   `scaled_matrix <- gene_expression_matrix_row * 0.5` \# Half the expression values

        -   `print(scaled_matrix)`

    -   **`%*%` (Matrix Multiplication - Dot Product):** This is the mathematical matrix multiplication. It follows specific rules of linear algebra (number of columns in the first matrix must equal the number of rows in the second matrix). While we won't delve into its mathematical details now, be aware of this operator, as it's used in advanced statistical modeling (e.g., linear regression, principal component analysis).

        -   *Conceptual Example:* `result_matrix <- matrix_A %*% matrix_B`

-   **Inspecting Matrices: Getting to Know Your Matrix Data**

    -   `dim(matrix_object)`: Returns a numeric vector with two elements: `c(number_of_rows, number_of_columns)`.

        -   `dim(gene_expression_matrix_row)` \# [1] 4 3

    -   `nrow(matrix_object)`: Returns just the number of rows.

    -   `ncol(matrix_object)`: Returns just the number of columns.

    -   `rownames(matrix_object)`: Returns a character vector of row names.

    -   `colnames(matrix_object)`: Returns a character vector of column names.

    -   `class(matrix_object)`: Will return "matrix".

    -   `typeof(matrix_object)`: Will return the underlying data type (e.g., "numeric", "character").

-   **Application in Bioinformatics:**

    -   **Gene Expression Matrices:** This is perhaps the most ubiquitous use. You'll often see RNA-Seq count data or microarray intensity data stored as matrices, where rows are genes and columns are samples.

    -   **Distance Matrices:** Storing calculated biological distances or similarities between samples or genes (e.g., based on their expression profiles, or genetic variations). These are often inputs for clustering algorithms.

    -   **Adjacency Matrices:** Representing connections in biological networks (e.g., protein-protein interaction networks, where 1 indicates an interaction, 0 indicates no interaction).

**Practice Mode**

Let's get hands-on with matrices. Open your `BIOINFO_R01_Course` R Project and create a new script named `module2_matrices.R`. Use comments and shortcuts!

**Creating Matrices:**

-   **Challenge 1: Gene-by-Sample Expression Matrix.**

    -   Create a numeric vector `counts_data` with 12 arbitrary integer values (e.g., `c(50, 120, 80, 200, 30, 90, 150, 70, 110, 60, 130, 100)`).

    -   Create a matrix named `gene_counts_matrix` from `counts_data` with:

        -   4 rows (representing 4 genes).

        -   3 columns (representing 3 samples).

        -   Fill the matrix **by row** (`byrow = TRUE`).

    -   Assign `rownames` as `c("GeneX", "GeneY", "GeneZ", "GeneW")`.

    -   Assign `colnames` as `c("SampleA", "SampleB", "SampleC")`.

    -   Print the matrix.

```{r}
counts_data <- c(50, 120, 80, 200, 30, 90, 150, 70, 110, 60, 130, 100)
#matrix(counts_data)
gene_counts_matrix <- matrix(data = counts_data, nrow = 4, ncol = 3, byrow = TRUE)
rownames(gene_counts_matrix) <- c("GeneX", "GeneY", "GeneZ", "GeneW")
colnames(gene_counts_matrix) <- c("SampleA", "SampleB", "SampleC")
print(gene_counts_matrix)
#done
#remember don't forget to assign matrix_object to row&colnames
```

**Challenge 2: Experiment with `byrow`.**

-   Create another matrix `gene_counts_matrix_col_fill` using the *same `counts_data`* but with `byrow = FALSE` (or just omit `byrow`). Compare its structure to `gene_counts_matrix`

    ```{r}
    counts_data <- c(50, 120, 80, 200, 30, 90, 150, 70, 110, 60, 130, 100)
    #matrix(counts_data)
    gene_counts_matrix <- matrix(data = counts_data, nrow = 4, ncol = 3, byrow = FALSE)
    rownames(gene_counts_matrix) <- c("GeneX", "GeneY", "GeneZ", "GeneW")
    colnames(gene_counts_matrix) <- c("SampleA", "SampleB", "SampleC")
    print(gene_counts_matrix)
    ```

**Matrix Operations: Practice**

-   **Transpose:** Create a new matrix `transposed_counts` by transposing `gene_counts_matrix`. Print it. What are its `dim()`?

-   **Element-wise Arithmetic:**

    -   Divide all values in `gene_counts_matrix` by `100` to get a rough "expression score". Store it in `expression_scores`.

    -   Add `50` to every element in `gene_counts_matrix` (simulating a background offset). Store it in `adjusted_counts`.

```{r}
transposed_counts <- t(gene_counts_matrix)
print(transposed_counts)
print(dim(gene_counts_matrix))

#Element-wise Arithmetic:
expression_scores <- gene_counts_matrix/100
print(expression_scores)

adjusted_counts <- gene_counts_matrix+50
print(adjusted_counts)

```

-   **Matrix Multiplication (Conceptual):**

    -   Create a simple "weight" matrix: `weights <- matrix(c(0.2, 0.3, 0.5), ncol = 1)`.

    -   Attempt to perform matrix multiplication: `result_product <- gene_counts_matrix %*% weights`. (This should give an error or warning about non-conformable arguments because `gene_counts_matrix` is 4x3 and `weights` is 3x1. If you transpose `gene_counts_matrix` (which is 3x4), then `transposed_counts %*% weights` *would* work! This demonstrates the dimension requirement for `%*%`).

    -   *Self-reflection:* Why did the `%*%` operation fail/succeed? (Number of columns in first matrix must match number of rows in second).

```{r}
weights <- matrix(c(0.2,0.3,0.5), ncol = 1)
print(weights)  #3x1

#Try multiplying gene_counts_matrix (4x3) with weights (3x1)
result_product <- gene_counts_matrix %*% weights
print(result_product)

#Transpose the matrix (now it's 3x4)
transposed_counts <- t(gene_counts_matrix)
print(transposed_counts)

# Multiply transposed_counts (3x4) with weights (3x1)
# Now 3x4 %*% 3x1 still won't work — oops! Need to switch order:
# Let's try 3x1 (weights) %*% 4x3 (wrong again)
# We need: 3x4 %*% 4x1 — so fix weights or transpose it accordingly.
# CORRECT version: transpose weights to 1x3
weights_t <- t(weights)
print(weights_t)
result_product <- weights_t %*% transposed_counts
print(result_product)



```

**Inspecting Matrices:**

-   Use `dim()`, `nrow()`, `ncol()`, `rownames()`, `colnames()`, `class()`, `typeof()` on your `gene_counts_matrix` and `transposed_counts`. Understand the output for each.

-   **⚡️ Shortcut Key: `F1`** on `matrix()` to review its help page. Pay attention to the "Details" and "Examples" sections.

```{r}
print(dim(gene_counts_matrix))
print(nrow(gene_counts_matrix))
print(ncol(gene_counts_matrix))
print(rownames(gene_counts_matrix))
print(colnames(gene_counts_matrix))
print(class(gene_counts_matrix))
print(typeof(gene_counts_matrix))

??matrix
print(dimnames(gene_counts_matrix))

```

-   **R for Data Science:**

    -   While R4DS heavily favors data frames/tibbles, matrices are foundational. Look for mentions of `as.matrix()` or matrix-like structures when they talk about converting data frames.

    -   **Chapter 25: R Markdown** (Indirectly, for `knitr::kable()` which often works with matrices).

-   **Advanced R by Hadley Wickham:**

    -   **Chapter 2: Data Structures** (More theoretical, but covers matrices in depth under "Vectors - Attributes" as matrices are 2D vectors).

-   **The Carpentries R for Genomics:**

    -   **"Data Structures"** lesson (Dedicated section on matrices).

#Finally done!! Thanks to myself and god to give me energy to practice late night
