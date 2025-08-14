## Day 12/13: Control Structures & Iteration Fundamentals (Module 4)

### Today's Goal: Learn to use conditional logic (`if/else`, `ifelse`, `case_when`) and understand loops (`for`, `while`), with a critical emphasis on R's vectorized efficiency.

Today, we're shifting gears from data manipulation to programming logic. We'll learn how to write code that makes decisions based on conditions and how to automate repetitive tasks. Crucially, we'll also understand R's philosophy of **vectorization**, which is key to writing fast and efficient code.

### **Focus: Conditional Logic & Loops**

#### **1. Conditional Logic**

Conditional statements allow your code to execute different blocks of instructions based on whether a specified condition is `TRUE` or `FALSE`.

-   **`if`, `else if`, `else` Statements: For Single Conditions**

-   These statements are used for a single, non-vectorized decision. They check a condition and, if `TRUE`, run the code inside the curly braces `{}`.

    -   **`if`**: The first condition to check. If it's `TRUE`, the code inside the block runs, and the program skips the rest.

    -   **`else if`**: An optional, secondary condition to check if the `if` statement was `FALSE`.

    -   **`else`**: The final, catch-all block of code that runs if all preceding `if` and `else if` conditions were `FALSE`.

    <!-- -->

    -   These are used to control the flow of execution based on one or more logical conditions. They are typically used when you need to perform actions that affect entire blocks of code or when a function needs to make a single decision.

    -   **Syntax:**

        ```{r}
        if (condition) {
          # Code to execute if condition is TRUE
        } else if (another_condition) {
          # Code to execute if condition is FALSE AND another_condition is TRUE
        } else {
          # Code to execute if ALL preceding conditions are FALSE
        }

        #example
        temperature <- 25

        if (temperature > 30) {
          message("It's a hot day!")
        } else if (temperature >= 20) {
          message("It's a pleasant day.")
        } else {
          message("It's a bit chilly.")
        }
        # Output: "It's a pleasant day."
        ```

-   **Important:** The `condition` must evaluate to a single `TRUE` or `FALSE`. If it's a vector of logicals, `if` will only look at the first element and warn you.

    ```{r}
    #Example
    gene_p_values <- 0.0001
    significance_threshold <- 0.05
    if (gene_p_values < significance_threshold) {
      message("Gene is statistically significant!")
    } else {
      message("Gene is not statistically significant!")
    }


    logFC <- 1.8
    if (logFC > 1 && gene_p_values > significance_threshold){
      message("Gene is significantly upregulated.")
    } else if (logFC < -1 && gene_p_value < significance_threshold){
      message("Gene is significantly downregulated")
    } else {
      message("Gene is not differentially expressed (or not significant).")
    }
    ```

#### `ifelse()`: For Vectorized Conditionals ⚡️

`ifelse()` is a vectorized function, meaning it works on entire vectors at once. It checks a condition on each element and returns a new vector with values based on whether the condition was `TRUE` or `FALSE`.

-   **Syntax:** `ifelse(test, yes, no)`

    -   `test`: The logical condition to check (e.g., `vector > 10`).

    -   `yes`: The value to return if the condition is `TRUE`.

    -   `no`: The value to return if the condition is `FALSE`.

```{r}
student_grades <- c(85, 22, 68, 75, 95,30,23)
pass_fail_status <- ifelse(student_grades >=30, "Pass", "Fail")
print(pass_fail_status)

#other example
expression_values <- c(50, 120, 80, 210, 30)
# Classify genes as "High" or "Low" based on a threshold of 100
expression_category <- ifelse(expression_values > 100, "High", "Low")
print(expression_category) # [1] "Low" "High" "Low" "High" "Low"
```

-   **Why `ifelse()` over a `for` loop + `if/else`?** `ifelse()` is a vectorized function, meaning it's much faster and more efficient for element-wise operations on large vectors compared to writing a `for` loop that contains an `if/else` statement.

**`case_when()` (from `dplyr`): For Multiple Complex Conditions (Vectorized & Readable)**

-   When you have many `if/else if/else` conditions that apply element-wise to a vector, `case_when()` provides a very readable and powerful alternative to nested `ifelse()` statements.

-   **Syntax:** `data %>% mutate(new_col = case_when(condition1 ~ result1, condition2 ~ result2, ...))`

    -   The `~` reads as "if this condition is true, then return this result."

    -   `condition ~ result` pairs. The first condition that evaluates to `TRUE` for a given element determines its result.

    -   The last condition can be `TRUE ~ result` to act as an `else` statement.

```{r}
library(dplyr)
quiz_scores <- c(95, 78, 55, 82,24,26)
grades <- case_when(
  quiz_scores >= 90 ~ "A",
  quiz_scores >= 75 ~ "B",
  quiz_scores >= 55 ~ "C",
  TRUE ~ "F"               # The 'else' condition
)
print(grades)

#Example2
patient_ages <- c(25, 45, 62, 38, 71)
age_group <- case_when(
  patient_ages <= 30 ~ "Young",
  patient_ages <= 50 ~ "Middle-aged",
  TRUE  ~ "Elderly" # The "else" equivalent
)
print(age_group)
```

**Bioinformatics Context for Conditionals:**

-   Assigning categories based on expression thresholds (e.g., "upregulated", "downregulated", "no change").

-   Filtering data based on specific criteria (e.g., SNP quality flags, patient age groups, specific disease subtypes).

-   Implementing logical checks within analysis pipelines (e.g., `if (file.exists("counts.txt")) { ... } else { stop("Counts file not found!") }`).

### **2. Loops and Iteration**

Loops allow you to repeat a block of code multiple times.

However, in R, vectorized functions are almost always faster and more efficient than loops. You should only use a loop when a vectorized solution is not available or would be overly complex.

**Types of Loops in R**

-   **`for` loops: Iterating Over Elements**

    -   Used when you know in advance how many times you want to iterate, or when you want to iterate over each element in a sequence (e.g., a vector, list, or sequence of numbers).

    -   A `for` loop iterates over a sequence of values (e.g., numbers, names in a vector, etc.).

        -   **Syntax:** `for (variable in sequence) { ... }`
        -   **How it works**: R assigns each element from the `sequence` to the `variable` one by one and executes the code inside the curly braces `{}` for each element.

```{r}
gene_names <- c ("BRCA1", "TP53", "MYC")
for (gene in gene_names){
  message(paste("Processing gene:", gene))
}

#Iterating by Index
for(i in 1:5){
  message(paste("The no. is ", 1))
}

for (i in 1:length(gene_names)) {
  message(paste("Processing gene Index", i, ":", gene_names[i]))
}
```

```{r}

#GC Content Calculation for Multiple Sequences using for loop
library(stringr)
dna_sequences <- c ("ATCG", "GGCATG", "TTAGGCTA")
for (seq in dna_sequences){
  gc_count <- stringr::str_count(seq, "[GC]")
  gc_content <- gc_count / nchar(seq) * 100
  message(paste(seq, "GC Content:", round(gc_content, 2), "%"))
}

#stringr::str_count(): This function, from the stringr package, counts the number of times a specific pattern appears in a string.

#nchar(seq): This function returns the total number of characters in the seq string (the total length of the DNA sequence).
# The paste() function combines text and variables.
# round() rounds the percentage to two decimal places.
```

```{r}
#Multiplication Table
for (i in 1:5) {
  for (j in 1:5) {
    cat(j, "x", i, "=", i*j, "\t")
  }
  cat("\n")
}
# Nested loops to generate and print a 5x5 multiplication table.

# The outer loop iterates through the numbers 1 to 5.

# This loop controls the 'rows' of the table, with the variable 'i' representing the first number in each multiplication expression.

# The inner loop also iterates 1 to 5.
# It runs completely for each 'i', representing the columns.
# 'j' is the second number in the multiplication (e.g., ... x 1).

# The cat() function concatenates and prints the numbers and text.
# It prints the full multiplication expression (e.g., "1 x 2 = 2").
# The "\t" is a tab character used to align the output into columns.

# After the inner loop completes a full cycle (j=1 to 5),
# this cat() function prints a new line character ("\n").
# This moves the cursor to the next line, starting a new row for the table.


#Multiplication Table for only for table of 5
for (i in 5:5) {
  for (j in 1:10) {
    cat(i, "x", j, "=", i*j, "\n")
  }
}
# cat() prints to console, \t adds a tab, \n adds a new line.
```

#### Nested Loops: Loops Within Loops

A nested loop is when you place one loop inside another. The inner loop executes completely for **every single iteration** of the outer loop. This structure is ideal for working with two-dimensional data, like matrices or tables.

**How it Works:** Imagine a grid with rows and columns. The outer loop moves down the rows, and for each row, the inner loop moves across all the columns.

-   **Outer Loop:** `for (i in 1:number_of_rows)`

-   **Inner Loop:** `for (j in 1:number_of_columns)`

The code inside the inner loop runs for every combination of `i` and `j`. The total number of times the inner code runs is `number_of_rows` multiplied by `number_of_columns`.

```{r}
for (i in 1:3) {  # Outer loop: runs 3 times (for rows)
  for (j in 1:3) { # Inner loop: runs 3 times for each outer loop iteration (for columns)
    # This code runs 3 * 3 = 9 times.
    cat(paste("Row:", i, "Col:", j, "\t"))
  }
  cat("\n") # Starts a new line after each row is complete
}
```

**Day13**

**`while` loops: Condition-Based Iteration**

-   A `while` loop continues to execute as long as a given condition remains `TRUE`. It's useful when you don't know how many times the loop needs to run beforehand. It's less common than a `for` loop in typical data analysis.

    -   **Syntax**: `while (condition) { ... }`

        \# Code to execute as long as condition is TRUE \# Must include something to eventually make condition FALSE to avoid infinite loop!

-   **Important**: You must include code inside the loop to eventually make the `condition` `FALSE`, or you will create an infinite loop!

```{r}
#Example (simplified, typically avoid in R for common tasks):
count <- 0
while(count < 5) {
  #message("Counting...")
  count <- count + 1
  print(count)
}
```

**CRITICAL Emphasis on Vectorization: Why Loops are Often Slow in R!**

-   This is one of the most important performance concepts in R.

-   **The Problem:** Unlike languages like C++ or Python (with optimized libraries), R's `for` loops are implemented at a higher level and can be much slower for element-wise operations on large datasets. Each iteration in a loop involves R interpreting and executing code, which adds overhead.

-   **The Solution: Vectorization!** As we saw with atomic vectors, R's built-in functions (e.g., `log2()`, `sum()`, `+`, `ifelse()`) and many package functions (like `dplyr` verbs) are *vectorized operations*. This means they operate on entire vectors or matrices at once by calling highly optimized underlying C or Fortran code ,handles this much faster than a standard R loop.

**Analogy:**

-   A loop is like a cashier scanning one item at a time.

-   A vectorized operation is like a scanner that reads the entire shopping cart at once.

```{r}
# Example: A million calculations
big_vector <- 1:1000000 # 1 million random numbers

# Vectorized Approach (FAST!)
system.time(
  result_vectorized <- big_vector * 2
)

# For Loop Approach (SLOW!)
system.time({
  result_loop <- numeric(length(big_vector)) # Pre-allocation is important for loops, but still slow
  for (i in 1:length(big_vector)) {
    result_loop[i] <- big_vector[i] * 2
  }
})
```

When you run this, you'll see a dramatic difference in the time taken. The vectorized `numbers` operation will complete in a fraction of a second, while the `for` loop will take significantly long

**Key takeaway:** Always strive for vectorized solutions first. Only use `for` loops when a vectorized alternative doesn't exist, or when the task involves complex dependencies between iterations (e.g., reading multiple files and processing them sequentially, where each step builds on the previous one's output in a non-vectorized way).

**Bioinformatics Context for Loops:**

-   When to use:

    -   Iterating over a list of files to read and process them one by one.

    -   Applying a complex custom function to each gene or sample that cannot be easily vectorized.

    -   Running simulations.

-   When to avoid (and prefer vectorized/`tidyverse`):

    -   Element-wise operations (e.g., calculating log2 fold change for every gene).

    -   Filtering or selecting rows/columns.

    -   Summarizing data (use `dplyr::summarise()` with `group_by()`).

### **Practice Mode On**

Create a new R script in your `BIOINFO_R01_Course` project, named `module4_conditionals_loops`**Setup:**

-   Load `tidyverse` as we'll use `case_when()`.

-   Create some dummy data:

```{r}
library(tidyverse)

gene_expression_data <- c(500, 100, 20, 1500, 75, 10)
gene_ids <- c("GeneA", "GeneB", "GeneC", "GeneD", "GeneE", "GeneF")
p_values <- c(0.01, 0.06, 0.005, 0.12, 0.03, 0.08)
sample_types <- c("Control", "Treated", "Control", "Treated", "Control")
```

**Tasks:**

1.  **Conditional Logic Practice:**

    -   **`if/else` Statement:**

        -   Write an `if/else` statement that checks if the `mean()` of `gene_expression_data` is greater than 200. Print a message indicating whether it is high or not.

        -   Write an `if/else if/else` statement to classify the first `p_value` as "Very Significant" (p \< 0.01), "Significant" (0.01 \<= p \< 0.05), or "Not Significant" (p \>= 0.05).

    -   **`ifelse()` Function (Vectorized):**

        -   Using `gene_expression_data`, create a new vector `expression_status` where values \> 100 are "High", and others are "Low".

        -   Using `p_values`, create a new vector `significance_status` where values \< 0.05 are "Significant", and others are "Not Significant".

    -   **`case_when()` Function (from `dplyr`):**

        -   Create a tibble `gene_data_tbl` with `GeneID`, `Expression`, `PValue` columns using the data from `gene_ids`, `gene_expression_data`, `p_values`.

        -   Add a new column `ExpressionCategory` to `gene_data_tbl` using `case_when()`:

            -   "Highly Expressed" if `Expression` \>= 1000

            -   "Moderately Expressed" if `Expression` \>= 100 AND `Expression` \< 1000

            -   "Lowly Expressed" if `Expression` \< 100

        -   Add another column `DifferentialStatus` using `case_when()`:

            -   "Upregulated" if `ExpressionCategory` is "Highly Expressed" AND `PValue` \< 0.05

            -   "Downregulated" if `ExpressionCategory` is "Lowly Expressed" AND `PValue` \< 0.05

            -   `TRUE ~ "No Change"` (default for others)

        -   Print the resulting `gene_data_tbl`.

```{r}

```

2.  **Loops and Vectorization Practice:**

-   **`for` loop basics:**

    -   Write a `for` loop that iterates through `gene_ids` and prints each gene ID, along with its corresponding expression value from `gene_expression_data`.

    -   Write a `for` loop that iterates from 1 to 5 and prints "Processing sample X" for each iteration.

-   **`while` loop basics (simple):**

    -   Write a `while` loop that prints numbers from 5 down to 1.

-   **Vectorization Comparison (CRITICAL!):**

    -   Create a very large numeric vector: `large_numbers <- runif(9000000)`.

    -   **Method 1 (Loop - Pre-allocate and fill):**

```{r}

```

-   **Method 2 (Vectorized):**

```{r}

```

-   **Compare the `elapsed` times.** You should see a dramatic difference! Comment on your observations in your script.

-   *Self-reflection:* Why is one method so much faster? When would you still use a `for` loop?

## **References:**

-   **R for Data Science:**

    -   **Chapter 15: Functions** (Covers `if`/`else` logic).

    -   **Chapter 21: Iteration** (Covers loops, but importantly, transitions to `purrr` alternatives).

-   **Advanced R by Hadley Wickham:**

    -   **Chapter 5: Control Flow** (In-depth on `if`/`else`, `for`/`while` loops).

    -   **Chapter 24: Performance** (Explains vectorization in detail).

-   **The Carpentries R for Genomics:**

    -   **"Conditional Statements and Loops"** lesson.
