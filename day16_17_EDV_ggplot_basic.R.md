# **Day 16/17: Exploratory Data Visualization with `ggplot2` Fundamentals (Module 5)**

### Today's Goal: Understand the "Grammar of Graphics" philosophy and create essential plot types for bioinformatics data using `ggplot2`.

Today, we dive into the world of `ggplot2`, the premier package for creating sophisticated and publication-quality graphics in R. It's built on a powerful underlying philosophy called the "Grammar of Graphics," which, once understood, makes building complex plots incredibly intuitive. We'll start with this grammar and then create several common plot types relevant to biological data.

### **Lecture Focus: Grammar of Graphics & Basic Plot Types**

#### **1. The Grammar of Graphics**

`ggplot2` is not just a collection of plotting functions; it's a systematic way of thinking about data visualization. It breaks down plots into a few fundamental components. Once you understand these, you can combine them in endless ways to create exactly the plot you need.

-   **Core Components of the Grammar:**

    -   **Data:** The dataset you want to visualize. This *must* be a data frame or tibble. `ggplot2` works best with tidy data (which you learned about with `tidyr`!).

    -   **Aesthetics (`aes()`):** This is the **mapping** from variables in your data to visual properties of the plot. You specify *what* variable should go on the x-axis, y-axis, determine color, size, shape, transparency (alpha), etc.

        -   Inside `aes()`, you tell `ggplot2` how to interpret your data columns.

        -   *Example:* `aes(x = gene_expression, y = logFC, color = treatment_group)`

    -   **Geometries (`geom_` functions):** These define *how* the data is actually drawn on the plot. Do you want points, lines, bars, boxes, histograms? Each `geom_` function adds a visual layer.

        -   *Example:* `geom_point()`, `geom_bar()`, `geom_histogram()`, `geom_boxplot(), geom_line()`

    -   **Facets (`facet_wrap()`, `facet_grid()`):** These allow you to create small multiples of plots, breaking your data into subsets based on one or more categorical variables and plotting each subset in its own panel. Great for comparing across groups.

        -   *Example:* `facet_wrap(~ gender)`, `facet_grid(treatment ~ disease_stage)`

    -   **Statistics (`stat_` functions):** These are statistical transformations applied to data before plotting (e.g., binning data for a histogram, calculating means for a bar chart). Often, `geom_` functions have a default `stat_` that they use, so you don't always need to specify it explicitly.

        -   *Example:* `stat_bin` (used by `geom_histogram`), `stat_summary`

    -   **Scales (`scale_*` functions):** These control the mapping from data values to aesthetic values. They define the range, labels, and appearance of axes, colors, sizes, etc.

        -   *Example:* `scale_x_continuous()`, `scale_color_man ual()`, `scale_fill_brewer()`

    -   **Coordinate Systems:** How the data coordinates are mapped to the 2D plane (e.g., Cartesian, polar). `coord_cartesian()` is the default.

    -   **Themes:** Controls the overall non-data ink of the plot (e.g., background color, font sizes, grid lines, legend position).

        -   *Example:* `theme_bw()`, `theme_minimal()`, `theme()` for fine-grained control.

-   **Layering Components to Build Complex Plots:**

    -   The `+` operator is used to add layers to a `ggplot2` plot. You start with the `ggplot()` call (specifying data and default aesthetics), then add `geom_` layers, `facet_` layers, `scale_` layers, `theme_` layers, etc.

```{r}
#Basic Structure
library(ggplot2)
ggplot(data = your_data_frame, aes(x = variable1, y = variable2)) +
  geom_point() + # Add a layer of points
  labs(title = "My Awesome Plot") # Add labels



#example dataset

library(tidyverse)
gene_expression_df <- tibble(
  GeneID = c("BRCA1", "TP53", "MYC", "KRAS", "EGFR", "JUN", "FOS", "PTEN", "AKT1", "PIK3CA"),
  ExpressionValue = c(120.5, 85.3, 210.1, 45.7, 150.0, 99.2, 75.1, 250.8, 180.4, 95.5),
  SampleType = as.factor(c("Treated", "Control", "Treated", "Control", "Treated", "Control", "Control", "Treated", "Treated", "Control")),
  Log2FC = c(2.5, -1.8, 3.1, -0.9, 1.5, -0.2, -1.1, 4.0, 2.1, -0.5),
  AdjustedPValue = c(0.001, 0.045, 0.0001, 0.15, 0.02, 0.85, 0.1, 0.0005, 0.008, 0.5),
  GeneLength = c(1500, 800, 2200, 900, 1800, 500, 650, 3000, 1200, 750)
)

print(gene_expression_df)


#dataset2:patient_metadata_df: For Merging

patient_metadata_df <- tibble(
  SampleID = as.factor(c("Sample1", "Sample2", "Sample3", "Sample4", "Sample5", "Sample6", "Sample7", "Sample8", "Sample9", "Sample10")),
  SampleType = as.factor(c("Treated", "Control", "Treated", "Control", "Treated", "Control", "Control", "Treated", "Treated", "Control")),
  DiseaseStage = as.factor(c("Stage I", "Stage II", "Stage I", "Stage III", "Stage II", "Stage I", "Stage I", "Stage II", "Stage III", "Stage I"))
)

print(patient_metadata_df)
```

#### **2. Common Plot Types for Bioinformatics Data**

Let's apply the Grammar of Graphics to create visualizations commonly used in bioinformatics. For these examples, imagine you have a `gene_expression_df` (a tibble/data frame) with columns like `GeneID`, `ExpressionValue`, `SampleType` (Control/Treated), `Log2FC`, `AdjustedPValue`, `GeneLength`.

#### **Histograms (`geom_histogram`) and Density Plots (`geom_density`)** 📊

-   **Purpose**: To visualize the **distribution** of a single continuous variable. A histogram uses bins, while a density plot uses a smooth curve.

-   **Bioinformatics Context**: Understanding the distribution of gene lengths, read counts, p-values, or quality scores.

```{r}
# Assume 'expression_values' is a numeric column in your data
# Histogram:
ggplot(gene_expression_df, aes(x = ExpressionValue)) +
  geom_histogram(binwidth = 10, fill = "red", color = "black") +
  labs(title = "Distribution of Gene Expression")+
  theme_classic()

#other example
student_ages <- data.frame(Age = c(20, 21, 22, 22, 23, 23, 23, 24, 25))
ggplot(student_ages, aes(x= Age)) +
  geom_histogram(binwidth = 0.3, fill = "lightblue", color = "black")+
  labs(title= "Distribution of Student Age")

```

```{r}
# Density Plot: (often smoother for visualizing shape)
ggplot(data = gene_expression_df, aes(x = ExpressionValue)) +
  geom_density(fill = "lightgreen", alpha = 0.7 ) +
  labs(title = "Density Plot of Gene Expression")

#' alpha parameter inside geom_density() controls the transparency of the fill color.

```

**Box Plots (`geom_boxplot`) and Violin Plots (`geom_violin`):**

-   **Purpose:** To compare the **distribution of a continuous variable across different categorical groups**.

-   **Bioinformatics Context:** Gene expression by treatment group, protein abundance by disease stage, read quality scores by sequencing lane.

```{r}
# Assume 'expression_value' is continuous, 'sample_type' is categorical
# Box Plot: shows median, quartiles, outliers
print(gene_expression_df)
ggplot(gene_expression_df, aes(x= SampleType, y=ExpressionValue))+
  geom_boxplot()+
  labs(title = "Gene Expression by Sample Type", x= "Sample Type",y= "ExpressionValue")

#other example
employee_salaries <- data.frame(Salary = c(50000, 60000, 55000, 80000, 95000),
                                Department = c("Sales", "Sales", "HR", "Eng", "Eng"))
ggplot(employee_salaries, aes(x= Department, y= Salary))+
  geom_boxplot()+
  labs(title ="Salary Distribution by Department.",x= "Department", y= "Salary" )
```

```{r}
# Violin Plot: shows the density shape and distribution
ggplot(gene_expression_df, aes(x= SampleType, y= ExpressionValue, fill= SampleType))+
  geom_violin(alpha = 0.5)+
  geom_boxplot(width = 0.1, outlier.shape = NA)+ # A common overlay for better detail
  labs(title = "Gene Expression Distribution by Sample Type", x = "Sample Type", y = "Expression Value")
  
```

**Scatter Plots (`geom_point`):**

-   **Purpose:** Showing the **relationship between two continuous variables**.

-   **Bioinformatics Context:** Gene expression correlation between two genes, PCA plots (PC1 vs PC2), logFC vs. average expression (MA-plots, conceptually), relationship between two quantitative clinical variables.

```{r}
patient_clinical_data <- tribble(
  ~PatientID, ~Age, ~BMI, ~MarkerA_Expr, ~MarkerB_Expr,
  "P001", 45, 22.5, 120, 110,
  "P002", 62, 28.1, 85, 90,
  "P003", 38, 25.0, 250, 230,
  "P004", 55, 20.9, 90, 85,
  "P005", 71, 31.2, 150, 140,
  "P006", 29, 21.0, 300, 280
)

print(patient_clinical_data)

#Correlation between two gene markers.
ggplot(data = patient_clinical_data, aes(x = MarkerA_Expr, y = MarkerB_Expr)) +
  geom_point(size = 3, color = "darkblue", alpha = 0.7) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    title = "Correlation between Marker A and Marker B Expression",
    x = "Marker A Expression",
    y = "Marker B Expression"
  )
```

```{r}
#other example
student_performance <- data.frame(StudyHours = c(5, 10, 15, 20), ExamScore = c(70, 85, 90, 95))

ggplot(data = student_performance, aes(x = StudyHours, y = ExamScore)) +
  geom_point() +
  geom_smooth(method = "lm", se = FALSE, color = "red") + # Add a linear regression line
  labs(title = "Study Hours vs. Exam Score")
```

#### **Bar Plots (`geom_bar` vs. `geom_col`)** 📊

-   **Purpose**: To display counts or pre-calculated summaries for categorical data.

-   **Key Distinction**:

    -   **`geom_bar()`**: Use when you want `ggplot2` to **count** the number of observations in each category. The y-axis is the count.

    -   **`geom_col()`**: Use when the y-axis values are **already in your data** (pre-summarized values).

**Bioinformatics Context:** Number of differentially expressed genes per pathway, counts of variants per chromosome, frequency of genotypes.

```{r}
variant_data_df <- tribble(
  ~VariantType, ~Count,
  "SNP", 1500,
  "Insertion", 250,
  "Deletion", 300,
  "Duplication", 10
)
print(variant_data_df)
# It's a good idea to convert the categorical variable to a factor
# for consistent ordering in plots.
variant_data_df$VariantType <- factor(variant_data_df$VariantType)

print(variant_data_df)

# Assume 'variant_type' is a categorical column with counts (use geom_bar)
# It automatically counts occurrences of each category
ggplot(data = variant_data_df, aes(x =VariantType, fill = VariantType)) +
  geom_bar() +
  labs(title = "Counts of Variant Types", x = "Variant Type", y = "Count")


# If you have pre-summarized data. use geom_col

ggplot(data = variant_data_df, aes(x = VariantType, y = Count, fill = VariantType)) +
  geom_col() +
  labs(
    title = "Counts of Genetic Variant Types",
    x = "Variant Type",
    y = "Count"
  ) +
  theme_minimal()
```

**Heatmaps (Brief Conceptual Introduction with `ggplot2`):**

-   **Purpose:** Visualizing matrices of values (e.g., gene expression matrix) using color intensity.

-   `ggplot2` can create basic heatmaps using `geom_tile()` or `geom_raster()`, but dedicated heatmap packages like `ComplexHeatmap` are generally more powerful for complex bioinformatics heatmaps (which we'll study later).

```{r}
# Need to convert matrix to long format first for ggplot2 geom_tile()
# This will be covered more extensively in a later module with ComplexHeatmap
```

**`EnhancedVolcano` for Volcano Plots (Brief Intro):**

-   **Purpose:** Specifically for visualizing **differential expression results** (log2 fold change vs. adjusted p-value). It highlights genes that are both highly changed and statistically significant.

-   This is a specialized package, not a core `ggplot2` geom. We'll install and use it in later DGE analysis.

-   *Conceptual Visual:* Imagine a funnel plot where significant genes form two "volcano peaks".

### **Practice Mode/Self-Study Focus**

Create a new R script in your `BIOINFO_R01_Course` project, named `module5_ggplot2_basics.R`.

**Setup:**

-   Make sure `tidyverse` is installed (`install.packages("tidyverse")`) and load it: `library(tidyverse)`. This will load `ggplot2` and `dplyr`.

-   Create some dummy data frames (tibbles) to plot from. You can copy/paste these directly into your script.

```{r}
# 1. Gene Expression Data (for distributions, comparisons)
# Using a tribble for easy in-script creation
gene_expr_data <- tribble(
  ~GeneID, ~ExpressionValue, ~SampleType, ~PatientGroup, ~Log2FC, ~AdjustedPValue,
  "GeneA", 120.5, "Treated", "Group1", 1.5, 0.001,
  "GeneB", 85.3,  "Control", "Group2", -0.8, 0.15,
  "GeneC", 210.1, "Treated", "Group1", 2.2, 0.00001,
  "GeneD", 45.7,  "Control", "Group2", -1.2, 0.003,
  "GeneE", 150.0, "Treated", "Group1", 1.8, 0.0005,
  "GeneF", 99.2,  "Control", "Group2", -0.1, 0.8,
  "GeneG", 300.0, "Treated", "Group1", 3.0, 0.000001,
  "GeneH", 70.0,  "Control", "Group2", -0.5, 0.2,
  "GeneI", 180.0, "Treated", "Group1", 1.9, 0.0001,
  "GeneJ", 60.0,  "Control", "Group2", -0.7, 0.08,
  "GeneK", 250.0, "Treated", "Group1", 2.5, 0.00005,
  "GeneL", 80.0,  "Control", "Group2", -0.3, 0.3
)


# 2. Patient Data (for scatter plot correlation)
patient_clinical_data <- tribble(
  ~PatientID, ~Age, ~BMI, ~MarkerA_Expr, ~MarkerB_Expr,
  "P001", 45, 22.5, 120, 110,
  "P002", 62, 28.1, 85, 90,
  "P003", 38, 25.0, 250, 230,
  "P004", 55, 20.9, 90, 85,
  "P005", 71, 31.2, 150, 140,
  "P006", 29, 21.0, 300, 280
)


# 3. Pathway Counts (for bar plot)
pathway_counts_data <- tribble(
  ~Pathway, ~NumDEGs, ~Category,
  "Apoptosis", 50, "Cell Process",
  "Cell Cycle", 75, "Cell Process",
  "Immune Response", 120, "Immune System",
  "Metabolism", 40, "Metabolism",
  "DNA Repair", 60, "Genomic Integrity"
)
# Ensure Pathway is a factor for proper ordering/grouping
pathway_counts_data$Pathway <- factor(pathway_counts_data$Pathway,
                                      levels = c("Apoptosis", "Cell Cycle", "DNA Repair", "Metabolism", "Immune Response"))
```

**Tasks:**

1.  **Histograms & Density Plots (using `gene_expr_data$ExpressionValue`):**

    -   Create a **histogram** of `ExpressionValue`. Choose a `binwidth` that looks reasonable. Add `fill` and `color` aesthetics to the bars.

    -   Create a **density plot** of `ExpressionValue`. Add `fill` and `alpha` (transparency) aesthetics.

    -   Add a title to both plots using `labs()`.

```{r}
#histogram plot
ggplot(gene_expr_data, aes(x = ExpressionValue))+
  geom_histogram(binwidth =10, fill="lightblue", color="black")+
  labs(title ="Gene_expr_data$ExpressionValue")+
  theme_classic()

#Density Plot
ggplot(gene_expr_data, aes(x = ExpressionValue))+
  geom_density(fill="lightblue", color="black", alpha=0.5)+
  labs(title ="Gene_expr_data$ExpressionValue")+
  theme_classic()
```

2.  **Box Plots & Violin Plots (using `gene_expr_data`):**

-   Create a **box plot** comparing `ExpressionValue` across `SampleType`. Map `SampleType` to both `x` and `fill`. Add a title.

-   Create a **violin plot** comparing `ExpressionValue` across `SampleType`. Overlay a small `geom_boxplot` on top of the violin plot (set `width` and `outlier.shape = NA` for the box plot to make it minimal). Add a title.

```{r}
#Boxplot
ggplot(gene_expr_data, aes(x = SampleType,y=ExpressionValue ))+
  geom_boxplot(, fill="lightgreen", color="black")+
  labs(title ="ExpressionValue Vs SampleType")+
  theme_classic()

#Voilin Plot
ggplot(gene_expr_data, aes(x = SampleType,y=ExpressionValue, fill=SampleType ))+
  geom_violin(alpha=0.5)+
  geom_boxplot(width = 0.1, outlier.shape = NA)+ # A common overlay for better detail
  labs(title = "Gene Expression Distribution by Sample Type", x = "Sample Type", y = "Expression Value")

```

3.  **Scatter Plots (using `patient_clinical_data`):**

-   Create a **scatter plot** showing the relationship between `MarkerA_Expr` (x-axis) and `MarkerB_Expr` (y-axis).

-   Add `geom_point()`.

-   Add a linear regression line using `geom_smooth(method = "lm", se = FALSE)`.

-   Add a title and clear axis labels (`labs()`).

-   **Challenge:** Add a `color` aesthetic to the points based on `Age` (treat `Age` as continuous for now, or you can `mutate` it into age groups if you want a discrete color scale).

```{r}


ggplot(patient_clinical_data, aes(x=MarkerA_Expr, y= MarkerB_Expr, color= Age))+
  geom_point(aes(color= Age), size=3, shape=19)+
 labs(
    title = "Relationship between Marker A and Marker B Expression",
    x = "Marker A Expression",
    y = "Marker B Expression",
    color = "Patient Age" # Sets the legend title for the color aesthetic
  )+
  geom_smooth(method = lm, se = FALSE, cplor="skyblue")
  # 'method = "lm"' specifies a linear model, and 'se = FALSE' removes the confidence interval.
  theme_minimal()

```

4.  **Bar Plots (using `pathway_counts_data`):**

-   Create a **bar plot** showing `NumDEGs` (number of differentially expressed genes) for each `Pathway`.

-   Use `geom_col()` because `NumDEGs` is already summarized (not counts).

-   Map `Pathway` to `x` and `NumDEGs` to `y`. Map `Pathway` to `fill` for different bar colors.

-   Add a title and clear axis labels.

-   **Challenge:** Use `facet_wrap(~Category)` to separate plots by `Category`.

```{r}
print(pathway_counts_data)
ggplot(pathway_counts_data, aes(x=Pathway, y= NumDEGs, fill= Pathway))+
  geom_col()+
 labs(
    title = "pathway_counts_data",
    x = "Pathway",
    y = "NumDEGs"
  )+ facet_wrap(~Category)+
  theme_dark()
```

**Introduction to `EnhancedVolcano` (Conceptual & Setup):**

-   `EnhancedVolcano` is for specialized plots. You don't need to create one yet, but understand its purpose.

-   **Install the package:** `BiocManager::install("EnhancedVolcano")` (This might take some time and ask for updates; say yes).

-   **Load the package:** `library(EnhancedVolcano)` (just to confirm it loads without error).

```{r}
BiocManager::install("EnhancedVolcano")
library(EnhancedVolcano)
```

**Practice with Shortcuts:**

-   Continue diligently using:

    -   `Alt + -` / `Option + -` for `<-`.

    -   `Ctrl + Enter` / `Cmd + Enter` to execute lines.

    -   `Ctrl + Shift + C` / `Cmd + Shift + C` to comment/uncomment lines.

    -   `F1` for help (e.g., `?ggplot`, `?geom_point`).

    -   `Ctrl + L` / `Cmd + L` to clear your console.

    -   `Ctrl + Shift + M` / `Cmd + Shift + M` for `%>%`.

**Refrences:**

-   **R for Data Science: (2e)**

    -   **Chapter 1: Data visualisation** (Your go-to for `ggplot2` basics and the Grammar of Graphics).

    -   <https://r4ds.hadley.nz/data-visualize.html>

    -   **Chapter 9 ,10 & 11: Communicate plots** (Advanced customization, themes, saving plots).

    -   **"Data Visualization with ggplot2" Cheat Sheet.**

    -   <https://posit.co/wp-content/uploads/2022/10/data-visualization-1.pdf>

***Dear Learner's , There is so many thing you have to learn so don't just depend on these notes , you must have to refer other references to excel in R ***
***There is no shortcut to learn everything in one night, you have to go through the learning process so stay consistence and give your best***

* And Next time i will try to add results also using quarto *