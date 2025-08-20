## Day 14 & 15: Functions & Functional Programming (`apply` family, `purrr`) (Module 4)

### Today's Goal: Learn to write reusable user-defined functions and master efficient iteration with R's `apply` family and the `tidyverse`'s `purrr` package.

Today, we delve into the heart of good programming practices: creating your own functions. This allows you to encapsulate repetitive tasks, making your code cleaner, more robust, and easily reusable. We'll also explore specialized iteration tools that are generally more efficient than `for` loops for many common scenarios.

### **Focus: Functions & Functional Programming**

#### **1. Writing User-Defined Functions** 

A function is a block of organized, reusable code that is used to perform a single, related action. Functions make your code **modular**, **reusable**, and **organized**.

-   **Definition & Syntax:**

    -   Functions in R are objects (just like numbers, vectors, or data frames).

    -   They are defined using the `function()` keyword.

    -   **Syntax:**

```{r}
function_name <- function(argument1, argument2 = default_value) {
# code to perform a task like: calculations, operations, other function calls
return(result)       # What the function sends back
}
```

-   **`function_name`**: The name you give your function.

-   **`function()`**: This keyword signals that you are creating a function.

-   **`arguments`**: These are the inputs the function needs to work. They are listed inside the parentheses. You can set a `default_value` for an argument, making it optional.

-   **`return()`**: This specifies the output of the function. If `return()` is omitted, the function returns the result of the last executed expression. It's a good practice to explicitly use `return()` for clarity.

<!-- -->

-   A **function** is like a mini-program inside your program.

-   It **takes inputs (arguments)**, does some work, and then **gives an output (return value)**.

-   The main benefit: You don’t repeat code again and again — just write it once as a function and reuse it whenever you want.

**Arguments and Default Values:**

-   You can define arguments with or without default values. Arguments without defaults *must* be provided when calling the function.

    ```{r}
    #Example 1: Function Without Default Argument
    # Function to calculate GC content (argument 'dna_sequence' has no default)

    library(tidyverse)
    calculate_gc <- function(dna_sequence) {
       #strsplit() Split DNA into individual bases
       #toupper() ensures the function is case-insensitive.
      bases <- strsplit(toupper(dna_sequence), "")[[1]]
      # Count G and C
      num_g <- sum(bases == "G")
      num_c <- sum(bases == "C")
     # nchar(dna_sequence): Returns the total number of characters in the sequence.
      total_bases <- nchar(dna_sequence)
      gc_percent <- (num_g + num_c)/ total_bases * 100
      return(gc_percent)
    }
    calculate_gc("ATGCATGGC")
    #This function can now be reused on any DNA sequence.



    ```

```{r}
#Example 2: Function With Default Argument
#Now suppose we want to classify if a gene is significant based on its p-value.
#Here, we can allow the user to set a threshold (alpha). If the user doesn’t set it, we’ll assume the standard 0.05.

classify_gene <- function(p_value, alpha = 0.05){
  if (p_value < alpha) {
    return("significant")
  } else {
    return("Not Significant")
  }
}
# Example calls:
classify_gene(0.001)          # Uses default alpha = 0.05 → "Significant"
classify_gene(0.001, 0.01)    # Overrides default alpha → "Significant"
classify_gene(0.03, 0.01)     # Now "Not Significant"
```

```{r}
#Let's take some general example understand better
#General Example (calculate_cost): A function to calculate the total cost of items with sales tax.

Calculate_cost <- function(price, tax_rate = 0.08){
  total_cost <- price *(1 + tax_rate)
  return(total_cost)
}
#example calls
Calculate_cost(109)
```

```{r}
#General Example (convert_temp): A function to convert Celsius to Fahrenheit with a default scale.
convert_temp <- function(temp_celsius, type = "fahrenheit") {
  if (type == "fahrenheit"){
    return((temp_celsius * 9/5) + 32)
  } else {
    stop("Only 'fahrenheit conversion is supported.")
  }
}
convert_temp(-1)
```

**Scope (Local vs. Global Variables):**

-   Variables created *inside* a function are **local** to that function. They only exist while the function is running and are destroyed afterward. This is good because it prevents functions from accidentally overwriting variables in your main environment.

-   Functions can *read* variables from the global environment, but it's generally best practice to pass all necessary data *into* the function as arguments.

-   Imagine your house 🏠

    -   **Global variable** = A TV in the living room.\
        → Everyone in the house can use it.

    -   **Local variable** = A book kept in your bedroom.\
        → Only you (inside that room) can use it. If you leave the room, it stays there, and others outside can’t see it.

-   ✨ Rule to remember:

    -   **Global = everywhere**

    -   **Local = only inside the function**

```{r}
global_var <- 10
my_function <- function(x){
  local_var <-  5       # This variable only exists inside the function
  result <- x + local_var + global_var   # Can read global_var
  return(result)
}
print(my_function(2))
# print(local_var) # Error: object 'local_var' not found

```

**Function Documentation (Conceptual - Roxygen2 style):**

-   While we won't fully implement R package development until later (Module 13), it's good practice to start documenting your functions using comments that follow the `Roxygen2` style. This makes your code more understandable.

-   **Roxygen2-style documentation**. It’s basically a way of writing **smart comments** above your function so that later on, when you build packages (Module 13), R can automatically create help pages (`?function_name`) for your functions — just like the built-in ones in R.

-   `#'` for documentation lines.

-   `@param` for arguments, `@return` for return value, `@examples` for usage.

✨ Think of it like this:

-   Normal comments = notes for **you**.

-   Roxygen2 comments = notes for **you + future users** (turned into documentation).

```{r}
#' Calculate the GC content of a DNA sequence.
#' 
#' This function takes a DNA sequence as a character string and returns its GC content as a percentage.
#' Non-DNA characters are ignored.
#' 
#' @param dna_sequence A character string representing a DNA sequence.
#' @return A numeric value representing the GC content percentage.
#' @examples 
#' calculate_gc_documented("ATGCATGC")   # Should be 50
#' calculate_gc_documented("AAAATTCCC")   # Should be ~33.33

calculate_gc_documented <- function(dna_sequence) {
  bases <- strsplit(toupper(dna_sequence), "")[[1]]
   num_g <- sum(bases == "G")
   num_c <- sum(bases == "C")
   total_bases <- nchar(dna_sequence)
   if (total_bases ==0)
     return(0)
   gc_percent <- (num_g + num_c)/ total_bases *100
   return(gc_percent)
}
calculate_gc_documented("ATGCATGC")
calculate_gc_documented("AAAATTCCC")
```

**Basic Error Handling (`stop()`):**

-   Use `stop()` to immediately halt function execution and throw an informative error message if a critical assumption is violated (e.g., wrong input type, missing required data). This makes your functions more robust.

-   It's like pressing an **emergency brake** 🚨.\
    If something is wrong with the input, you can stop the function right away and show an **error message** instead of letting it run incorrectly.

```{r}
#example
safe_divide <- function(numerator, denominator){
  # Check if inputs are numbers
  #the exclamation mark ! reverses the logical result 
  #!TRUE   # FALSE
  #!FALSE  # TRUE
  #So, !is.numeric(numerator) means "numerator is NOT numeric".
  # || means "logical OR".
  #The condition will be TRUE if either one of the checks is TRUE.
  if (!is.numeric(numerator) || !is.numeric(denominator)){
    stop("Both numerator and denominator must be numeric.")
  }
  if (denominator == 0){
    stop("Cannot divide by zero.")
  }
  return(numerator/denominator)
}
safe_divide(10,5)
safe_divide(10,0)  # Throws error
safe_divide("a",45) # Throws error
```

**Bioinformatics Context for Functions:**

-   Functions let you **encapsulate repetitive steps**. Instead of rewriting the same lines of code for each dataset/sample/plot, you put them into a function → clean, reusable, and less error-prone.

-   Creating utility functions specific to your lab's data formats or common calculations.

```{r}
#Example
#Instead of writing the same ggplot code again and again, wrap it in a function:
library(ggplot2)
plot_volcano <- function(results){
  ggplot(results, aes(x = logFC, y =-log10(pval)))+
    geom_point()+
    theme_minimal()
}
plot_volcano(de_results)
#plot_volcano(other data plot)
```

#### **2. The `apply` Family and `purrr` for Functional Programming**

These functions are designed for applying a function to elements or margins of various data structures, often as more efficient and readable alternatives to `for` loops. This is called "functional programming."

-   **The `apply` Family (Base R):**

    -   **`lapply(X, FUN, ...)`:** Stands for "**L**ist **apply"**. Applies a function `FUN` to *each element* of a list (or vector, which `lapply` internally coerces to a list). **Always returns**

    -   **`Syntax: lapply(X, FUN)`**

-   **Bioinformatics Context**: Applying a normalization function to each sample in a list of expression vectors.

    ```{r}
    #Example
    gene_sequences <- list("ATGC", "GCGTA", "AATTCCGG")
    gc_results_list <- lapply(gene_sequences, calculate_gc_documented)
    #calculate_gc_documented is used from above example
    print(gc_results_list) # Returns a list of GC percentages
    ```

-   **`sapply(X, FUN, simplify = TRUE, ...)`:** A "simplified `lapply()`. Similar to `lapply()`, but it tries to simplify the result to a vector or matrix if possible. If simplification is not possible (or `simplify = FALSE`), it returns a list.

-   **Syntax**: `sapply(X, FUN)`

-   **Bioinformatics Context**: Getting a single vector of mean expression values from a list of samples.

```{r}
#Example
gc_results_vector <- sapply(gene_sequences, calculate_gc_documented)
print(gc_results_vector)
class(gc_results_vector)


#General Example: Using lapply() to get the length of each word in a list of sentences, and sapply() to get a clean vector.
sentences <- list("I am here", "You are there")
lapply(sentences, nchar)      # Returns a list of vectors
sapply(sentences, nchar)      # Returns a matrix
```

-   **`vapply(X, FUN, FUN.VALUE, ...)`:** **V**erify **apply**.

-   Stricter version of `sapply()`. You must specify `FUN.VALUE`, which is a template of the expected output type and length for each application of `FUN`.

-   The safest option. You provide a template (`FUN.VALUE`) of the expected output type. If the function returns something different, it throws an error.

-   This is good for robustness.

-   **Syntax**: **`vapply(X, FUN, FUN.VALUE, ...)`**

    ```{r}
    # Expecting a single numeric value for each GC calculation
    gc_results_vapply <- vapply(gene_sequences, calculate_gc_documented, FUN.VALUE = numeric(1))
    print(gc_results_vapply)
    class(gc_results_vapply)
    ```

**`apply()` (Used for Matrices)**

-   **`apply(X, MARGIN, FUN, ...)`:** Applies a function to the **margins** (rows or columns) of a matrix or array.

-   `X`: The matrix or array.

-   `MARGIN`: `1` **for rows**, `2` **for columns**.

-   `FUN`: The function to apply.

```{r}
#Example: Calculate row means (gene means) and column sums (sample library sizes) on a matrix
gene_counts_matrix <- matrix(c(100, 200, 150, 50, 250, 300, 200, 100, 120, 180, 130, 70), nrow = 4, ncol = 3, byrow = TRUE, dimnames = list(paste0("Gene", 1:4), paste0("Sample", 1:3)))
row_means <- apply(gene_counts_matrix, 1, mean)
col_means <- apply(gene_counts_matrix, 2, sum)
print(row_means)
print(col_means)


#General Example: Calculating row means and column means for a dataset of exam scores.
student_scores <- matrix(c(90, 85, 95, 70, 75, 80), nrow= 2, byrow = TRUE, dimnames = list(c("Math", "Science"), c("Alex", "Bob", "Chris")))
# Average score per subject (rows))
avg_score_by_subject <- apply(student_scores, 1, mean)
# Total score per student (columns)
total_score_by_subject <- apply(student_scores, 2, sum)
print(avg_score_by_subject)
print(total_score_by_subject)
```

**`tapply()`** **(for Grouped Aggregation)**

**`tapply(X, INDEX, FUN, ...)`:** Applies a function to subsets of a vector, where the subsets are defined by factor levels. Used for "ragged arrays" or "group-wise" operations.

This is for "group-wise" operations. It takes a vector (`expression_values`), splits it into groups defined by a factor (`treatment_groups`), and then applies a function (`mean`) to each group.

-   `X`: The vector to be split into groups.

-   `INDEX`: A factor (or list of factors) that defines the groups.

-   `FUN`: The function to apply to each group.

```{r}
#Example: Average expression by treatment group.
expression_values <- c(10, 15, 8, 20, 25, 12)
treatment_groups <- factor(c("Control", "Treated", "Control", "Treated", "Treated", "Control"))
avg_expr_by_treatment <- tapply(expression_values, treatment_groups, mean)
print(avg_expr_by_treatment)

#General Example: Calculating the average age for each gender.
patient_ages <- c(34, 56, 21, 78, 45, 60, 30)
patient_sex <- factor(c("Female", "Male", "Female", "Male", "Female", "Male", "Female"))
avg_age_by_sex <- tapply(patient_ages, patient_sex, mean)
print(avg_age_by_sex)
```

**Introduction to `purrr` (from `tidyverse`): Consistent & Readable Functional Programming**

-   `purrr` provides a consistent and powerful set of functions for functional programming, often integrating beautifully with the pipe `%>%`. It aims to be more predictable than `sapply` (always returning a list by default) and covers a wider range of iteration patterns.

-   **Installation/Loading:** `library(tidyverse)` (since `purrr` is part of it).

-   **`map(X, FUN, ...)`:** The `purrr` equivalent of `lapply()`. Always returns a `list`.

    ```{r}
    gc_results_map <- map(gene_sequences, calculate_gc_documented)
    print(gc_results_map)
    ```

-   **`map_dbl(X, FUN, ...)`:** Maps and tries to return a `double` (numeric) vector.

-   This is the `purrr` equivalent of `sapply()` for numeric results. It's preferred for its consistent syntax and predictability within the `tidyverse` pipe.

    ```{r}
    gc_results_map_dbl <- map_dbl(gene_sequences, calculate_gc_documented)
    print(gc_results_map_dbl)

    dna_sequences_list <- list(seq1 = "ATGCGTAC", seq2 = "GCTACGTAGCT")
    gc_results_map_dbl <- map_dbl(dna_sequences_list, calculate_gc_documented)
    print(gc_results_map_dbl)

    #General Example: Calculating the mean of multiple lists of numbers.
    list_of_sets <- list(set1 = c(1, 2, 3), set2 = c(4, 5, 6))
    mean_results <- map_dbl(list_of_sets, mean)
    print(mean_results)
    ```

-   **`map_chr(X, FUN, ...)`:** Maps and tries to return a `character` vector.

-   It is a strict and predictable alternative to `sapply()` when you know the output should be character strings.

    ```{r}
    #create a simple function that classifies a gene as either a "Protein-Coding" gene or a "Non-Coding" gene based on a numeric ID. 

    # A function that returns a character string for each gene ID
    classify_gene_type <- function(gene_id){
      if (gene_id > 100) {
        return("Protein Coding")
      } else {
        return("Non-coding")
      }
    }
    # A list of gene IDs to classify
    gene_ids <- list(150, 85, 210, 45, 99.9)
    # Use map_chr() to apply the function and get a character vector as output
    gene_classifications <- map_chr(gene_ids, classify_gene_type)
    print(gene_classifications)

    # map_chr() iterates through each gene_id in the list, applies the classify_gene_type function, and collects the returned character strings into a single, clean character vector.
    ```

-   **`map_df(X, FUN, ...)`:** Maps and tries to return a `data.frame` (or tibble). Very useful for applying a function that returns a row or small table and combining results.

    ```{r}
    #Example using map_df for a function returning a tibble:
    get_gene_summary <- function(gene_id, expr_vec){
      tibble(
        Gene = gene_id,
        MeanExpr = mean(expr_vec),
        MedianExpr = medina(expr_vec)
      )
    }
    # Hypothetical data: list where each element is a gene's expression vector
    all_gene_data <- list(
      BRCA1 = c(100, 120, 110),
      TP53 = c(50, 45, 60),
      MYC = c(200, 210, 190)
    )

    gene_summaries <- all_gene_data %>% 
      map_df(~ get_gene_summary(gene_id = .x, expr_vec = .y), .id = "GeneID")
    # .x is value, .y is name

    # Correct map_df usage for named lists:
    gene_summaries_correct <- tibble(GeneID = names(all_gene_data), Expression = all_gene_data) %>% 
      unnest(Expression) %>% 
      group_by(GeneID) %>% 
      summarise(MeanExpr = mean(Expression), MedianExpr = median(Expression))
    print(gene_summaries_correct)

    ```

    ```{r}
    # Re-doing simplified map_df example directly if function returns consistent structure
    # Let's refine get_gene_summary to take gene_data_tbl from Day 9 and apply to each row (conceptual for now)
    # For map_df, the function should return a single row or similar structure.
    # More common with map_df is if a function returns a small DF and you bind them.
    ```

    ```{r}
    # Example: A simpler map_df scenario:
    calculate_summary <- function(numbers){
      tibble(mean_val = mean(numbers), sd_val = sd(numbers))
    }
    data_list <- list(
      set1 = c(1,2,3),
      set2 = c(4,5,6),
      set3 = c(7,8,9)
    )
    summary_df <- map_df(data_list, calculate_summary, .id = "SetName")
    print(summary_df)
    ```

-   **`map2(X, Y, FUN, ...)`:** Iterates over two lists/vectors simultaneously.

-   **`pmap(LIST_OF_ARGS, FUN, ...)`:** Iterates over multiple arguments (provided as a list or data frame) simultaneously, passing them by name to the function.

#### **Bioinformatics Context for `apply` / `purrr`:**

-   Applying a function (e.g., normalization, quality check) to each column (sample) of a count matrix.

-   Processing multiple files in a directory.

-   Performing operations on elements within a list of genomic ranges or gene sets.

-   Iterating over experimental replicates.

### **Practice Mode/Self-Study Focus**

Create a new R script in your `BIOINFO_R01_Course` project, named `module4_functions_apply_purrr.R`.

**Setup:**

-   Load `tidyverse`: `library(tidyverse)`

-   Keep your `calculate_gc_documented` function from the lecture for use in this lab.

```{r}

```

-   Create some data for exercises:

```{r}

```

#### **Tasks:**

1.  **Writing User-Defined Functions:**

    -   **Challenge 1: `normalize_counts()` function.**

        -   Write a function `normalize_counts(counts_vector, library_size)` that takes a vector of gene counts for a single sample and that sample's total `library_size`.

        -   It should return counts per million (CPM): `(counts_vector / library_size) * 1e6`.

        -   Add basic error handling: `stop()` if `counts_vector` is not numeric or `library_size` is not a single positive numeric value.

        -   Add Roxygen2-style documentation comments.

        -   Test your function with `normalize_counts(c(10,20,30), 1000000)`.

```{r}

```

**Challenge 2: `is_gene_highly_variable()` function.**

-   Write a function `is_gene_highly_variable(expression_vector, threshold = 0.5)` that takes a numeric vector of gene expression values across samples.

-   It should return `TRUE` if the `sd(expression_vector) / mean(expression_vector)` (coefficient of variation) is greater than `threshold`, otherwise `FALSE`.

-   Add basic error handling for non-numeric input or division by zero mean.

```{r}


```

**`2. apply` Family Practice:**

-   **`apply()` with `sample_counts_matrix`:**

    -   Calculate the `mean` expression for each **gene** (rows). Store in `mean_expr_per_gene`.

    -   Calculate the `sum` of counts for each **sample** (columns), representing total library size. Store in `total_reads_per_sample`.

-   **`lapply()` / `sapply()` / `vapply()` with `dna_sequences_list`:**

    -   Use `lapply()` to apply your `calculate_gc_documented` function to `dna_sequences_list`. Store in `gc_results_list`. Print it.

    -   Use `sapply()` to apply your `calculate_gc_documented` function to `dna_sequences_list`. Store in `gc_results_sapply`. Print it. What's the difference in output type between `lapply` and `sapply` here?

    -   Use `vapply()` to apply `calculate_gc_documented` to `dna_sequences_list`, explicitly stating `FUN.VALUE = numeric(1)`. Store in `gc_results_vapply`.

-   **`tapply()` with `patient_ages` and `patient_sex`:**

    -   Calculate the `mean` `patient_ages` for each `patient_sex` group. Store in `avg_age_by_sex`.

    -   Calculate the `median` `patient_ages` for each `patient_sex` group.

    ```{r}

    ```

**`3. purrr` Practice:**

-   **`map_dbl()` with `dna_sequences_list`:**

    -   Apply `calculate_gc_documented` to `dna_sequences_list` using `map_dbl()`. Store in `gc_results_map_dbl`.

-   **`map_df()` (conceptual/simulated):**

    -   Imagine you have a list of patient objects, and each object is processed by a function that returns a small tibble of results.

    -   Create a simple function:

```{r}

```

-   Create a list of arguments for 3 hypothetical patients:

```{r}

```

-   Use `map_df()` to apply `get_patient_summary` to each element in `patient_args_list`. You'll need `pmap_df` here because `get_patient_summary` expects multiple arguments.

```{r}

```

-   ***Self-correction:*** For `pmap_df`, the input is a list of *vectors/lists* where each *element* of the top-level list represents an argument, and each argument's values are a vector. Or a data frame directly. Let's simplify for `map_df` or stick to `pmap`.

-   Better `map_df` example:

```{r}

```

**Practice with Shortcuts:**

-   Continue diligently using:

    -   `Alt + -` / `Option + -` for `<-`.

    -   `Ctrl + Enter` / `Cmd + Enter` to execute lines.

    -   `Ctrl + Shift + C` / `Cmd + Shift + C` to comment/uncomment lines.

    -   `F1` for help.

    -   `Ctrl + L` / `Cmd + L` to clear your console.

    -   `Ctrl + Shift + M` / `Cmd + Shift + M` for `%>%`.

### **References:**

-   **R for Data Science:**

    -   **Chapter 25: Functions** (Comprehensive guide to writing functions).

    -   **Chapter 26: Iteration** (Covers the `apply` family and `purrr` extensively).

    -   **"Purrr" Cheat Sheet.**

-   **Advanced R by Hadley Wickham:**

    -   **Chapter 6: Functions** (Deeper dive into function arguments, scope).

    -   **Chapter 9: Functionals** (Explores `apply` family and functional programming).
