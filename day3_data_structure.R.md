## **Day 3: R Data Structures – The Building Blocks of Bioinformatics Data**

#### Today's Goal: Understand and work with Atomic Vectors and Factors – the fundamental homogeneous data structures in R.

Today, we're diving deep into the simplest and most common R data structures: **Atomic Vectors** and **Factors**. These are crucial because they form the basis for all other complex data structures in R and are essential for handling the various types of data you'll encounter in bioinformatics.

### **Focus: Atomic Vectors and Factors**

#### **1. Atomic Vectors**

Atomic vectors are the most fundamental and common data structure in R. They are like a single, ordered list of items.

-   **Definition & Characteristics:**

    -   **One-dimensional:** Think of them as a single row or a single column of data. They have length, but no rows or columns in the traditional spreadsheet sense.

    -   **Homogeneous:** This is the key defining feature! **All elements within a single atomic vector must be of the *same* basic data type.** For example, a vector can contain only numbers, or only text, or only logical (TRUE/FALSE) values. You cannot mix different fundamental types (e.g., numbers and text) without R performing an automatic conversion (coercion).

    -   **Ordered:** The elements maintain their order.

    -   **Named or unnamed:** Individual elements within a vector can optionally have names.

-   **Creating Atomic Vectors:**

    -   The primary way to create a vector is using the **`c()` function** (which stands for "combine" or "concatenate"). You simply list the elements you want to include, separated by commas.

    -   *Example (Revisiting data types from Day 2):*

```{r}
# Numeric Vector (most common for quantitative data)
# R stores numbers with decimals as "double" precision floating-point numbers by default.

#  Example: Daily temperatures
daily_temperature <- c(3.71, 34.5, 34.4, 12.2, 45.2, 25.4)
print(daily_temperature)
class(daily_temperature)  # Output: "numeric"
typeof(daily_temperature)  # Output: "double"



# Integer Vector (for whole numbers, add 'L' after the number to explicitly make it an integer)
# Integers use less memory and are sometimes required by specific functions.

#  Example: Number of chromosomes
number_of_chromosomes <- c(1L, 2L, 3L, 4L, 5L, 22L)
print(number_of_chromosomes)
class(number_of_chromosomes) # Output: "integer"
typeof(number_of_chromosomes) # Output: "integer"



# Character Vector (for text, names, IDs - enclosed in double or single quotes)
# General Example: List of fruits
favorite_fruits <- c("Apple", "Banana", "Orange", "Grape")
print(favorite_fruits)
class(favorite_fruits) # Output: "character"
typeof(favorite_fruits) # Output: "character"

# Logical Vector (for TRUE/FALSE conditions - can use T/F as shortcuts)
# General Example: Has a student passed an exam?
student_passed <- c(TRUE, FALSE, TRUE, TRUE, FALSE)
print(student_passed)
class(student_passed) # Output: "logical"
typeof(student_passed) # Output: "logical"
```

⚡️ **Shortcut Key:** Alt + - (Windows/Linux) or Option + - (macOS) for `<-`. Use this consistently!

**Vectorized Operations: The R Superpower!**

-   This is one of R's most powerful features for efficiency. Instead of writing loops to perform operations on each element individually (which can be slow in R), you can apply functions or operations directly to the *entire vector* at once. R's underlying code (often C or Fortran) handles these operations in a highly optimized way.

```{r}
# Apply a mathematical function to every element

#Example:Convert Celsius to Fahrenheit
 celsius_temps <- c(24,23,2,24,24,37)
 fahrenhiet_temps <- celsius_temps * 9/5 +32
 print(fahrenhiet_temps)

# Bioinformatics Example: Convert total reads to millions of reads
total_reads <- c(25000000, 30000000, 22000000, 28000000, 35000000)
reads_in_millions <- total_reads / 1e6 # 1e6 is scientific notation for 1,000,000
print(reads_in_millions)

# Perform element-wise logical comparisons
#  Example: Check if daily temperatures are above freezing
daily_temperatures_winter <- c(-5, 2, -1, 0, 3)
above_freezing <- daily_temperatures_winter > 0
print(above_freezing) # Returns a logical vector: TRUE if value > 0, FALSE otherwise

```

**Key takeaway:** When you need to do something to every element of a vector, first check if a vectorized R function or operation already exists. It's almost always faster and more readable than writing a `for` loop.

**Recycling Rules (Important for avoiding unexpected behavior):** When you perform an operation (like `+`, `-`, `*`) between two vectors of different lengths, R will "recycle" (repeat) the elements of the shorter vector to match the length of the longer vector. If the length of the longer vector is not a multiple of the shorter vector's length, R will still perform the operation but will issue a warning message. This warning is your cue to check if the recycling behavior is actually what you intended, as it often indicates a potential error in your logic or data.

```{r}
#Example: Adjusting coordinates
# Longer vector
x_coords <- c(100, 110, 120, 130, 140, 150)
# Shorter vector
move_offset <- c(5, -2) # Will be recycled as c(5, -2, 5, -2, 5, -2)

adjusted_x_coords <- x_coords + move_offset
print(adjusted_x_coords) # [1] 105 108 125 128 145 148


# Example: Combining data with mismatched lengths
vector_A <- c(1, 2, 3)
vector_B <- c(10, 20)
vector_C <- vector_A + vector_B # You'll see a warning here!
print(vector_C) # [1] 11 22 13 (1+10, 2+20, 3+10 - B was recycled once fully, then partially)
```

**Type Coercion (R's Automatic Conversions):**
Remember: Atomic vectors must be homogeneous. If you try to combine elements of different data types within a single `c()` call, R will automatically convert (coerce) all elements to the "most general" or "least restrictive" data type that can accommodate all the values.
The hierarchy of data types (from least to most general) is: `logical < integer < numeric (double) < character`.

```{r}
#  Example: Mixing numbers and text
x <- c(10, "item") # Numeric and Character
print(x) # Output: [1] "10" "item"
class(x) # Output: "character" (10 became "10")


# Example: Mixing logical and integer
x <- c(TRUE, 5L) # Logical and Integer
print(x) # Output: [1] 1 5 (TRUE became 1, FALSE would become 0)
class(x) # Output: "integer"

#Example: Mixing numeric (double) and logical
x <- c(1.5, TRUE) # Numeric (double) and Logical
print(x) # Output: [1] 1.5 1.0
class(x) # Output: "numeric"
```

Understanding type coercion is crucial to prevent silent data transformations that might lead to incorrect analysis.

### 2. Factors 

Factors are a specialized type of vector in R, used specifically to represent categorical data. They are incredibly important for statistical modeling and for ensuring proper plotting.

**Purpose & Why they are special:** Think of categorical data as distinct, non-numeric groups or labels (e.g., "control" vs. "treated" samples, "male" vs. "female" patients, "adenocarcinoma" vs. "squamous cell carcinoma" tumor types, "red", "green", "blue" colors). While you could store these as character vectors, factors offer several advantages:

-   **Defined Levels:** Factors store the unique categories (called "levels") separately, ensuring consistency (e.g., prevents "Control", "control", "CONTROl" from being treated as different categories).

-   **Statistical Correctness:** R's statistical functions (like `lm()`, `aov()`) recognize factors and handle them appropriately for statistical tests (e.g., creating dummy variables for regression).

-   **Plotting Control:** Plotting packages like `ggplot2` use factor levels to determine the order of elements (like bars in a bar plot or boxes in a box plot) and how colors/shapes are assigned. This gives you fine-grained control over your visualizations.

-   **Memory Efficiency:** For very large datasets with repetitive categories, factors can be more memory efficient than character vectors, as they store numbers internally and map them to labels.

**Creating Factors (`factor()`):** You convert a vector (most commonly a character vector) into a factor using the `factor()` function.

```{r}
#  Example: Patient treatment status
x <- c("Treated", "Control", "Control", "Treated", "Control", "Not treated")
print(x)
class(x) # "character"

# Convert to a factor
x <- factor(x)
print(x)
# Output:
#  Treated Control Control Treated Control Not treated
# Levels: Control Not treated  Treated  <- R automatically detected unique levels and sorted them alphabetically.
class(x) # "factor"
```

**`levels()` and Reordering Factor Levels:**
`levels(factor_object)`: This function allows you to inspect (and set) the unique categories (levels) within a factor and their current order.
By default, R sorts levels alphabetically. However, for biological or statistical reasons, you often want a specific order (e.g., "Control" before "Treated", or disease stages from "Mild" to "Severe").
You can explicitly set the order of levels using the `levels` argument in `factor()`:

```{r}
Example: Setting a custom order for plotting:
# Reorder days of the week for display
 x <- c("Wednesday", "Monday", "Friday", "Tuesday", "Thursday")
 days_factor <- factor(x, levels = c("Monday", "Tuesday", "Wednesday", "Thursday", "Friday"))
 print(days_factor)
```

**Ordered Factors:**
For categorical data that has a natural, inherent order (e.g., "low", "medium", "high" dosage; "mild", "moderate", "severe" disease; "Stage I", "Stage II", "Stage III" cancer), you can create an ordered factor. This tells R that there's a progression, not just distinct categories.
Use `ordered = TRUE` in the `factor()` function, and be sure to specify the levels in their correct sequence.

```{r}

#Example: Disease severity
 x <- c("Medium", "Low", "High", "Medium", "Low", "High", "Low")
disease_severity_factor <- factor(x, levels = c("Low", "Medium", "High"), ordered = TRUE)
print(disease_severity_factor)

# Output:
# [1] Medium Low High Medium Low High Low
# Levels: Low < Medium < High  <- Note the '<' indicating explicit order!
```

**Importance for Statistical Modeling and Visualization:**

-   When you fit linear models (`lm()`) or perform ANOVA (`aov()`), R will automatically create dummy variables for factor levels, which is the correct statistical approach.

-   `ggplot2` will use factor levels to determine the order of bars in bar charts or boxes in box plots, and how to assign colors. This is where explicit level ordering becomes powerful for presentation.

**Practice:**

1.  **Atomic Vectors Practice:**

    -   **Create various vectors:**

        -   A numeric vector `gene_lengths` for 7 genes (e.g., `c(1200, 850, 2500, 150, 1800, 700, 1000)`).

        -   A character vector `sample_origin` for 5 samples (e.g., `c("Liver", "Brain", "Kidney", "Liver", "Brain")`).

        -   A logical vector `is_viable` for 5 cell culture replicates (e.g., `c(TRUE, TRUE, FALSE, TRUE, FALSE)`).

        -   An integer vector `experiment_batch` for 5 samples (e.g., `c(1L, 2L, 1L, 3L, 2L)`).

    -   **Inspect them:** Use `class()` and `typeof()` on each of your newly created vectors.

    -   **Vectorized Operations:**

        -   Calculate the square root of each `gene_lengths` value. Store it in `sqrt_gene_lengths`.

        -   Divide `gene_lengths` by `1000` to get lengths in kilobases. Store it in `gene_lengths_kb`.

        -   Determine which `gene_lengths` are greater than `1000` OR less than `200`. Store the logical result in `long_or_short_genes`.

    -   **Recycling Rule Example:**

        -   Create `small_offset <- c(10, 20)`.

        -   Add `small_offset` to `gene_lengths`. Print the result. Did you get a warning? Explain why.

    -   **Type Coercion Example:**

        -   Create `coercion_test_1 <- c(1L, 2.5, "text")`. What is its `class()`? Print it.

        -   Create `coercion_test_2 <- c(FALSE, 10)`. What is its `class()`? Print it.

2.  **Factors Practice:**

    -   **Create a factor for `genotype`:** Use the character vector `c("WT", "Mutant", "WT", "Mutant", "WT", "WT")`.

        -   Inspect its `levels()`.

    -   **Reorder the levels of `genotype`** so that "WT" comes before "Mutant". Verify the new order using `levels()`.

    -   **Create an ordered factor for `tumor_grade`:** Use the character vector `c("Grade 2", "Grade 1", "Grade 3", "Grade 1", "Grade 2")`.

        -   Set the levels to `c("Grade 1", "Grade 2", "Grade 3")` and ensure it's an `ordered = TRUE` factor.

        -   Print `tumor_grade` and observe how R indicates the order.

    -   **Convert a factor back to character:** Try `as.character(genotype)`.

3.  **Practice with Shortcuts:**

    -   Throughout your lab, make a conscious effort to use:

        -   **`Alt + -` / `Option + -`** for `<-`.

        -   **`Ctrl + Enter` / `Cmd + Enter`** to execute lines.

        -   **`Ctrl + Shift + C` / `Cmd + Shift + C`** to comment/uncomment lines.

        -   **`F1`** to get help on functions (`?c`, `?factor`, `?log2`).

        -   **`Ctrl + L` / `Cmd + L`** to clear your console.

-   **Refrences:R for Data Science:**

    -   **Chapter 2: Workflow: basics** (Revisit RStudio, variables, basic functions)

    -   **Chapter 4: Workflow: scripts** (More on basic syntax, comments)

    -   **Chapter 7: Tibbles** (Introduction to tibbles, which build on vectors/data frames) - *While tibbles are covered later, the fundamental concept of columns being vectors is here.*

    -   *Directly on base R vectors and factors, R4DS often dives into them within the context of tibbles/data frames. For a very pure base R view:*

        -   **Base R Cheat Sheet:** Focus on the "Data types" and "Vectors" sections.

-   **The Carpentries R for Genomics:**

    -   **"Introduction to R and RStudio"** lesson (Covers vectors, basic operations).

    -   **"Data Structures"** lesson (Specifically addresses vectors and factors).
