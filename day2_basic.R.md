
## Day 2: Basic R Syntax & Getting Help – Your Toolkit for Self-Sufficiency

### Today's Goal: Master the absolute fundamentals of R's language and learn how to find answers for yourself.

Today, we'll solidify our understanding of R's core building blocks: how to write basic code, assign values, and understand the fundamental data types. Critically, we'll also focus on the most important skill for any programmer: **how to get help and troubleshoot problems independently**.

### **Lecture Focus: Basic R Syntax & Getting Help**

#### **1. Basic R Syntax and Concepts**

-   **Comments (`#`): Documenting Your Code**

    -   In R, anything following a **`#`** symbol on a line is a **comment**. R ignores it when running your code.

    -   **Why are comments important?** Your future self will thank you! And so will any collaborators. Comments explain *why* you wrote a piece of code, *what* it's supposed to do, or *any assumptions* you've made. Good comments make your code readable and maintainable.

-   **Executing Code (`Ctrl + Enter` / `Cmd + Enter`)**

    -   This is the most frequent action you'll perform in RStudio.

    -   Place your cursor on a line of code in your **Source Editor** (top-left pane) and press `Ctrl + Enter` (Windows/Linux) or `Cmd + Enter` (macOS). The line will be sent to the **Console** (bottom-left pane) and executed.

    -   You can also select multiple lines and execute them together.

    -   To run an entire script, click the `Source` button in the Source Editor toolbar, or use `Ctrl + Shift + S`.

<!-- -->

-   **Variables and Assignment (`<-` vs. `=`)**

    -   A **variable** is a named storage location for a value. Think of it as a label you attach to data.

    -   The **assignment operator** is used to put a value into a variable.

        -   **`<-` (the "gets" operator):** This is the **preferred** and most idiomatic way to assign values in R. It reads naturally as "x gets 5".

        -   **`=` (the equality operator):** While `=` also works for assignment in many contexts, it's primarily used for specifying arguments in function calls (e.g., `plot(x = my_data$var1, y = my_data$var2)`). Sticking to `<-` for assignment helps avoid confusion.

    -   **Good Variable Names:** Choose names that are descriptive and easy to understand (e.g., `gene_expression_matrix`, `patient_age`, `normalized_counts`). Avoid single-letter names unless it's a loop counter (`i`, `j`).

        ```{r}
        Example:
        gene_name <- "BRCA1"
        expression_value <- 150.75
        is_significant <- TRUE

        #You'll see these variables appear in your Environment pane.
        ```

**Basic Arithmetic Operations**

R behaves like a calculator for numbers.

-   `+` (addition)

-   `-` (subtraction)

-   `*` (multiplication)

-   `/` (division)

-   `^` (exponentiation, e.g., `2^3` is 8)

-   `%%` (modulo, gives the remainder of a division, e.g., `10 %% 3` is 1)

-   `%/%` (integer division, gives the whole number quotient, e.g., `10 %/% 3` is 3)

-   **Order of Operations:** R follows standard mathematical order of operations (PEMDAS/BODMAS). Use parentheses `()` to enforce specific orders.

```{r}
num_reads <- 10000000
scaling_factor <- 1e6 # 1 million
cpm <- (500 / num_reads) * scaling_factor # Calculate Counts Per Million for a gene
```

**Data Types: The Nature of Your Data**

-   Every piece of data in R has a **data type**. Understanding these is fundamental, as it dictates what operations you can perform.

-   We primarily use these four **atomic** (single-element) data types:

    1.  **Numeric (`double`):** These are decimal numbers. R stores numbers as "doubles" (double-precision floating-point numbers) by default.

        -   *Examples:* `10.5`, `-3.14`, `0.001`, `1e-5` (scientific notation)

    2.  **Integer (`integer`):** Whole numbers. To explicitly make a number an integer, add `L` after it. Useful for specific functions or memory efficiency with very large datasets.

        -   *Examples:* `5L`, `-100L`

    3.  **Character (`character`):** Text or strings. Always enclosed in double quotes (`" "`) or single quotes (`' '`).

        -   *Examples:* `"Hello World"`, `"gene_id_123"`, `"Patient_A_Treated"`

    4.  **Logical (`logical`):** Boolean values representing `TRUE` or `FALSE`. Can also be abbreviated as `T` or `F`. Used for conditional logic.

        -   *Examples:* `TRUE`, `FALSE`, `T`, `F`

-   *Less common (for now):* `complex` (for complex numbers) and `raw` (for raw bytes).

-   You can check the **data type** and **class** of an R object using `typeof()` and `class()`. While often similar for atomic types, `class()` is more general and used for more complex R objects (which we'll see later).

    ```{r}
    x <-3.4159
    age <- 21L
    subject <-"bioinformatics"
    is_dna <-TRUE

    typeof(x)  # "double"
    typeof(subject) # "character"
    typeof(is_dna)  # "logical"
    class(x)    #numeric
    class(is_dna)
    class(subject)

    ```

#### **2. Getting Help and Resources (Approx. 30 min)**

This is perhaps the most crucial skill you'll develop. You won't memorize every function, but you **must** know how to find information.

-   **The In-R Help System: Your First Stop**

    -   **`?function_name`**: If you know the exact name of a function (e.g., `mean`, `sum`, `nchar`), type `?` followed by the function name in the console and hit Enter. This will open its documentation in the **Help pane** (bottom-right).

        -   The help page tells you:

            -   **Description:** What the function does.

            -   **Usage:** How to call the function and its arguments.

            -   **Arguments:** What each argument means.

            -   **Details:** More in-depth explanations.

            -   **Value:** What the function returns.

            -   **See Also:** Related functions.

            -   **Examples:** Crucial for understanding! Run the examples directly in your console to see how they work.

    -   **`help("function_name")`**: This is equivalent to `?`.

    -   **`??topic`**: If you *don't* know the exact function name but have a keyword (e.g., you want to do something with "linear models" but don't know the function), use `??` followed by your keyword. This performs a fuzzy search across all installed package documentation.

        -   *Example:* `?? "read csv"`

    -   **`vignette()` and `browseVignettes()`: Deep Dives into Packages**

        -   Many R packages, especially in Bioconductor, come with "vignettes." These are typically longer, narrative tutorials that demonstrate how to use the package for common workflows. They are often more helpful than individual function help pages for understanding the overall package design.

        -   `vignette()`: Lists all vignettes for currently loaded packages.

        -   `vignette("package_name")`: Opens the main vignette for a specific package.

        -   `browseVignettes("package_name")`: Opens a web page with all vignettes for that package.

        -   *Example:* `vignette("DESeq2")` (once we install DESeq2).

-   **External Resources: The Broader R Community**

    -   **CRAN Documentation:** Every package on CRAN has a landing page with its documentation, including a link to its manual (all function help pages combined).

    -   **Bioconductor Project Website (`bioconductor.org`):** Your primary resource for Bioconductor packages. Find tutorials (vignettes), support forums, and package overviews.

    -   **RStudio Community (`community.rstudio.com`):** A friendly forum for R and RStudio users. Great for asking questions and finding solutions.

    -   **Stack Overflow:** A massive Q&A site for programmers. Search for R questions first, often you'll find solutions there. When asking, provide a **reproducible example**!

    -   **Biostars:** Similar to Stack Overflow but specifically for bioinformatics questions.

    -   **Online Tutorials and Books:** Many excellent free resources (like the recommended textbooks in our syllabus).

**The Debugging Mindset:**

-   **Errors are Learning Opportunities:** Don't get discouraged! Error messages often contain valuable clues. Learn to read them.

-   **Google is Your Friend:** Copy-paste error messages into Google (with "R" as a keyword).

-   **Break Down Problems:** If something isn't working, simplify it. Test small pieces of code.

### **Practical Lab/Self-Study: First Script & Help (Approx. 3-4 hours)**

Let's consolidate today's lecture with some hands-on practice. Continue working in your `day1_intro.R` script within your `BIOINFO_R01_Course` R Project.

1.  **Review and Expand Your `day1_intro.R` Script:**

    -   Open your `day1_intro.R` script.

    -   **Add more comments** explaining each section and challenging concept.

    -   **Add more variable assignments** using `<-` for different data types (numeric, integer, character, logical).

    -   **Practice more arithmetic operations** with different numbers and variables.

        **Challenge 1: Basic Biological Statistics.**

        -   Imagine you have a vector of hypothetical **gene lengths** in base pairs (e.g., `gene_lengths <- c(1200, 850, 2500, 150, 1800, 700)`).

        -   Calculate the **mean**, **median**, and **total sum** of these gene lengths.

        -   *Hint:* Use the `mean()`, `median()`, and `sum()` functions.

        -   *Self-check:* Use `?mean` etc., to read their help pages.

```{r}
gene_lengths <-c(1200, 345, 4545, 345, 6775, 3543, 463)
mean(gene_lengths)
mode(gene_lengths)
median(gene_lengths)
sum(gene_lengths)
 
?mode
```

**Challenge 2: GC Content of a Small Sequence String.**

-   Revisit our `dna_sequence` from yesterday: `dna_sequence <- "ATGCGTACGT"`.

-   For now, manually count the G's and C's. Calculate the **GC percentage** programmatically using arithmetic operations on the counts you determined.

-   *Example:* If `gc_count <- 6` and `total_bases <- nchar(dna_sequence)`, then `gc_percentage <- (gc_count / total_bases) * 100`.

-   Print the result using `print()` and `paste()` or `paste0()` (to concatenate text and numbers).

```{r}
dna_sequence <- "ATGCGCTGCTGCAGCAGCT"
total_bases <-nchar(dna_sequence)
gc_count <-6
gc_percentage <-(gc_count/total_bases)*100
print(paste("The gc_percentage",gc_percentage))
```

**Challenge 3: Logical Operations.**

-   Create a variable `p_value <- 0.001`.

-   Create a variable `alpha_threshold <- 0.05`.

-   Write a logical expression to check if `p_value` is less than `alpha_threshold`. Assign the result to a logical variable `is_significant`. Print `is_significant`.

-   *Example:* `is_significant <- p_value < alpha_threshold`

```{r}
p_value <-0.009
alpha_thereshold <-0.05
is_significant <-p_value >alpha_thereshold
print(paste0("is_significant ",  is_significant))

```

**Effective Use of the Help System:**

-   For each new function you used in the challenges above (`mean`, `median`, `sum`, `nchar`, `paste`, `paste0`), place your cursor on the function name in your script and press **`F1`**. Read the "Usage" and "Arguments" sections carefully.

-   Try `?? "average"` or `?? "text manipulation"` in the console to explore the fuzzy search.

-   **Bonus:** Browse `bioconductor.org`. Don't install anything, just get a feel for the types of packages available. Click on one or two packages (e.g., `DESeq2`, `GenomicRanges`) and try to find where their "Vignettes" are located. This is just for exposure at this stage.
