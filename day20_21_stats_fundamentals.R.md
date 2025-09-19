## Day 20/21: Statistical Analysis & Hypothesis Testing Fundamentals (Module 6)

### Today's Goal: Review basic statistics, understand the principles of hypothesis testing (including multiple testing correction), and apply common parametric tests (t-tests, intro to ANOVA) in R.

Today, we lay the statistical groundwork. We'll refresh our understanding of descriptive statistics, delve into the critical concepts of hypothesis testing (p-values, type I/II errors), and introduce why **multiple testing correction** is absolutely vital in bioinformatics. Then, we'll apply common parametric tests like t-tests and an introduction to ANOVA in R.

### **Focus: Basic Statistics, Hypothesis Testing, & Parametric Tests**

#### **1. Review of Basic Statistics**

Before we test hypotheses, let's quickly review how we describe data.

-   **Measures of Central Tendency:** Where the "center" of your data lies.

    -   **Mean:** The average (`mean()`). Sum of all values divided by the count.

    -   **Median:** The middle value when data is ordered (`median()`).

    -   *Why it's useful*: It's robust to outliers. If one sample has an extremely high expression value, the median won't be as affected as the mean.

    -   **Mode:** The most frequently occurring value (R doesn't have a built-in `mode()` function, as it's less common in continuous data analysis , often calculated manually or with packages.)

-   **Measures of Dispersion:** How spread out your data is.

    -   **Variance:** Average of squared differences from the mean (`var()`).

    -   **Standard Deviation (SD):** Square root of variance (`sd()`). Most commonly used measure of spread, interpretable in the original units.

    -   The average distance of a data point from the mean. Calculated by `sd()`.

    -   **Quartiles & IQR (Interquartile Range):** Divide data into four equal parts (`quantile()`, `IQR()`). IQR is the range of the middle 50% of data, also Like the median, it's robust to outliers.

```{r}
gene_expression <- c(10, 12, 15, 12, 18, 20, 25, 30, 100) # Note the outlier 100
mean(gene_expression)    # 29.88
median(gene_expression)  # 18
sd(gene_expression)      # 28.18
IQR(gene_expression)     # 13 (Q3-Q1)
summary(gene_expression) # Provides min, Q1, median, mean, Q3, max
```

-   **Basic Probability Distributions (Relevance to Bioinformatics):**

    -   **Normal Distribution (Gaussian):** Bell-shaped curve, symmetrical. Many continuous biological measurements (e.g., height, weight, some clinical lab values) might approximate this. Used in parametric tests like t-tests, ANOVA.

    -   **Binomial Distribution:** For binary outcomes (success/failure, e.g., presence/absence of a mutation).

    -   **Poisson Distribution:** For count data where events are rare and independent (e.g., number of rare mutations in a region). Variance equals mean.

    -   **Negative Binomial Distribution:** **Crucial for RNA-Seq count data!** Accounts for *overdispersion* (variance \> mean), which is common in count data, where events are not perfectly independent. Packages like `DESeq2` and `edgeR` use this.

-   **Sampling Distributions and the Central Limit Theorem (Conceptual):**

    -   **Sampling Distribution:** The distribution of a statistic (e.g., mean) if you repeatedly sampled from a population.

    -   **Central Limit Theorem (CLT):** Even if the population distribution is not normal, the *sampling distribution of the mean* will tend to be normal as the sample size increases. This is why statistical tests often work even on non-normal data if sample sizes are large enough.

### **2. Hypothesis Testing Fundamentals**

This is the framework for making data-driven decisions.

-   **Null Hypothesis (**H_0) vs. **Alternative Hypothesis** (H_A):

    -   **Null Hypothesis (**H_0): The "no effect" hypothesis. It's the default assumption we try to disprove.

        -   *Example*: "There is **no difference** in gene expression between the Treated and Control groups."

    -   **Alternative Hypothesis (**H_A): The claim we are trying to find evidence for.

        -   *Example*: "There **is a difference** in gene expression between the Treated and Control groups."

-   **P-values: The "Weight of Evidence"**

-   A **p-value** is the probability of observing your data (or something more extreme) **if the null hypothesis were true**.

    -   **Low p-value (\< 0.05)**: Your data is very unlikely if the null hypothesis is true. You **reject** **null hypothesis** and conclude the result is statistically significant.

    -   **High p-value (\> 0.05)**: Your data is consistent with the null hypothesis. You **fail to reject** **null hypothesis.**

    > **Crucial Misinterpretation:** A p-value is **not** the probability that the null hypothesis is true. It's about the data's likelihood under the null.

-   **Significance Level (Alpha,** alpha):

    -   A pre-defined threshold (commonly alpha=0.05). If p-value \< alpha, we consider the result statistically significant. This sets our acceptable Type I error rate.

-   **Statistical Significance vs. Practical Significance:**

    -   A result can be statistically significant (low p-value) but have a very small effect size that is not biologically meaningful. Conversely, a large biological effect might not be statistically significant in small studies due to low power. Always consider both!

-   **Type I and Type II Errors:**

    -   **Type I Error (**alpha): **False Positive.** Rejecting the null hypothesis when it is actually true (e.g., concluding a gene is differentially expressed when it isn't). Our alpha level directly controls the rate of Type I errors.

    -   **Type II Error (**beta): **False Negative.** Failing to reject the null hypothesis when it is actually false (e.g., missing a truly differentially expressed gene). **Power** (1−beta) is the probability of correctly rejecting a false null hypothesis.

-   **Power Analysis (Conceptual):** Designing experiments to have sufficient power to detect a biologically meaningful effect.

-   **Multiple Testing Correction: WHY IT'S CRUCIAL IN BIOINFORMATICS!-The False Positive Problem**

    -   When you perform *many* statistical tests (e.g., testing 20,000 genes for differential expression), the probability of getting at least one false positive by chance increases dramatically.

    -   If you test 20,000 genes at alpha=0.05, you'd expect 20,000 times 0.05=1,000 false positives ***just by chance*****!**

    -   **To combat this, we use correction methods:**

        -   **Bonferroni Correction:** The simplest but Very stringent. Multiplies each p-value by the number of tests (or divides alpha by the number of tests). `p.adjust(p_values, method = "bonferroni")`. Can lead to many false negatives (Type II errors) if you have many tests.

        -   **Benjamini-Hochberg (FDR - False Discovery Rate):** The **standard in omics data**. Controls the expected proportion of false positives among *all* rejected null hypotheses. Less stringent than Bonferroni, providing more power. `p.adjust(p_values, method = "fdr")`. This is what `DESeq2` and `edgeR` use.

    -   **Key takeaway:** Always use adjusted p-values (FDR) when performing many tests!

### **3. Parametric Tests**

Parametric tests assume your data comes from a specific distribution (often normal) and usually involve parameters (like mean, variance).

-   **t-tests (`t.test()`): Comparing Means of Two Groups**

    -   **One-sample t-test:** Compares the mean of a single sample to a known or hypothesized population mean.

        -   `t.test(data_vector, mu = hypothesized_mean)`

    -   **Independent Two-sample t-test:** Compares the means of two independent groups (e.g., Treated vs. Control).

        -   `t.test(response_var ~ group_var, data = my_df)`

        -   **Assumptions:**

            1.  **Independence:** Observations within groups and between groups are independent.

            2.  **Normality:** Data in each group (or residuals for paired/linear model) are approximately normally distributed.

            3.  **Homoscedasticity (Equal Variance):** The variance of the two groups is approximately equal. (`var.equal = TRUE` argument in `t.test()`). If not equal, use Welch's t-test (`var.equal = FALSE`, default in R).

        -   **How to Check Assumptions:**

            -   **Normality:**

                -   Visual: Histograms, Q-Q plots (`qqnorm()`, `qqline()`).

                -   Statistical Test: Shapiro-Wilk test (`shapiro.test()`). *Caution:* Sensitive to sample size (too sensitive for large N, too insensitive for small N). Visual inspection is often better.

            -   **Equal Variance:**

                -   Visual: Box plots (look for similar box heights).

                -   Statistical Test: F-test for variance equality (`var.test()`).

-   **ANOVA (Analysis of Variance - `aov()`): Comparing Means of 3+ Groups**

    -   **Purpose:** Extends the t-test to compare means across **three or more independent groups** (e.g., Drug A vs. Drug B vs. Placebo).

    -   **Null Hypothesis:** All group means are equal.

    -   **Alternative Hypothesis:** At least one group mean is different from the others.

    -   **Syntax (One-way ANOVA):** `aov_result <- aov(response_var ~ group_var, data = my_df)`

    -   `summary(aov_result)`: Displays the ANOVA table (F-statistic, p-value).

    -   **Important:** ANOVA tells you *if* a difference exists, but not *which* specific groups differ. This requires post-hoc tests (covered next session).

    -   **Assumptions:** Same as t-test for independence, normality of residuals, and homoscedasticity (equal variance across all groups).

### **Practice Mode/Self-Study Focus**

Create a new R script in your `BIOINFO_R01_Course` project, named `module6_stats_fundamentals.R`. Load `tidyverse` for `dplyr` functionality.

**Setup:**

-   Create a hypothetical dataset for our statistical tests. This combines patient data and some mock gene expression values.

```{r}
library(tidyverse)

# Simulated patient data for statistical analysis
patient_data_stats <- tribble(
  ~PatientID, ~TreatmentGroup, ~GeneX_Expression, ~GeneY_Expression, ~Age,
  "P001", "Control", 120.5, 80, 45,
  "P002", "TreatedA", 150.2, 95, 62,
  "P003", "Control", 110.8, 85, 38,
  "P004", "TreatedB", 180.1, 110, 55,
  "P005", "Control", 105.0, 78, 71,
  "P006", "TreatedA", 160.7, 105, 29,
  "P007", "Control", 115.3, 82, 48,
  "P008", "TreatedB", 190.0, 115, 65,
  "P009", "Control", 108.9, 75, 33,
  "P010", "TreatedA", 170.5, 108, 58,
  "P011", "TreatedB", 175.0, 112, 42,
  "P012", "Control", 112.5, 88, 50
)

# Ensure TreatmentGroup is a factor
patient_data_stats$TreatmentGroup <- factor(patient_data_stats$TreatmentGroup,
                                            levels = c("Control", "TreatedA", "TreatedB"))
print(patient_data_stats)
```

**Tasks:**

1.  **Descriptive Statistics:**

    -   Calculate the `mean`, `median`, `sd`, `IQR`, and `summary()` for `GeneX_Expression` across all patients.

    -   Use `dplyr::group_by()` and `summarise()` to calculate the `mean`, `median`, and `sd` of `GeneY_Expression` for *each* `TreatmentGroup`.

```{r}
summary(patient_data_stats)
mean_geneX <- mean(patient_data_stats$GeneX_Expression)
print(paste("Mean GeneX Expression:", mean_geneX))

median_geneX <- median(patient_data_stats$GeneX_Expression)
print(paste("Median GeneX Expression:", median_geneX))

sd_geneX <- sd(patient_data_stats$GeneX_Expression)
print(paste("SD GeneX Expression:", sd_geneX))

iqr_geneX <- IQR(patient_data_stats$GeneX_Expression)
print(paste("IQR GeneX Expression:", iqr_geneX))

print("Summary of GeneX Expression:")
summary(patient_data_stats$GeneX_Expression)


Treatment_summary <- patient_data_stats %>% 
  group_by(TreatmentGroup) %>% 
  summarise(
    mean_geneY = mean(GeneY_Expression),
    median_geneY = median(GeneY_Expression),
    sd_geneY = sd(GeneY_Expression),
    .groups = "drop" # Drops the grouping from the final tibble
  )
print(Treatment_summary)
```

1.  **Hypothesis Testing Fundamentals:**

    -   **P-value interpretation:** If a t-test gives a p-value of 0.002, what does that mean in the context of the null hypothesis? If it's 0.2, what does it mean? Write your interpretation as comments in your script.

    -   **Multiple Testing Correction:**

        -   Create a vector of 10 hypothetical raw p-values, some below 0.05, some above (e.g., `raw_p_values <- c(0.001, 0.02, 0.04, 0.055, 0.1, 0.008, 0.03, 0.0001, 0.2, 0.015)`).

        -   Apply Bonferroni correction: `p.adjust(raw_p_values, method = "bonferroni")`. How many are significant at `alpha = 0.05` after correction?

        -   Apply Benjamini-Hochberg (FDR) correction: `p.adjust(raw_p_values, method = "fdr")`. How many are significant at `FDR < 0.05`?

        -   Comment on the difference in the number of significant findings between Bonferroni and FDR, and why FDR is preferred in omics.

```{r}
# --- Hypothesis Testing Fundamentals ---

# P-value Interpretation:
# A p-value is the probability of observing our data (or more extreme data)
# if the null hypothesis were true.

# Scenario 1: p-value = 0.002
# Interpretation: This is a very low p-value (< 0.05).
# It means that it's highly unlikely we would see this data if the null hypothesis
# were true. Therefore, we reject the null hypothesis and conclude that the
# result is statistically significant.

# Scenario 2: p-value = 0.2
# Interpretation: This is a high p-value (> 0.05).
# It means our data is quite likely under the null hypothesis.
# We fail to reject the null hypothesis and conclude that the result
# is not statistically significant.



# --- Multiple Testing Correction ---

# A vector of 10 hypothetical raw p-values
raw_p_values <- c(0.001, 0.02, 0.04, 0.055, 0.1, 0.008, 0.03, 0.0001, 0.2, 0.015)


# --- Bonferroni Correction ---
# This method is very strict. It multiplies each p-value by the number of tests.
bonferroni_adjusted_p <- p.adjust(raw_p_values, method = "bonferroni")
print("Bonferroni Adjusted p-values:")
print(bonferroni_adjusted_p)

# Count how many are significant at alpha = 0.05
bonferroni_significant <- sum(bonferroni_adjusted_p < 0.05)
print(paste("Number significant with Bonferroni:", bonferroni_significant))
# Expected result: Fewer or no significant findings.

# --- Benjamini-Hochberg (FDR) Correction ---
# This method is less stringent than Bonferroni and is standard for omics data.
fdr_adjusted_p <- p.adjust(raw_p_values, method = "fdr")
print("FDR Adjusted p-values:")
print(fdr_adjusted_p)

# Count how many are significant at FDR < 0.05
fdr_significant <- sum(fdr_adjusted_p < 0.05)
print(paste("Number significant with FDR:", fdr_significant))
# Expected result: More significant findings than Bonferroni.

# --- Commentary ---
# The number of significant findings is much higher with FDR than with Bonferroni.
# Bonferroni is very conservative and assumes each test is independent, which is
# often not true in biological data (e.g., genes in the same pathway). It drastically
# reduces Type I errors (false positives) at the cost of increasing Type II errors
# (false negatives).
#
# FDR (False Discovery Rate) is preferred in bioinformatics because it controls
# the expected proportion of false positives among all discoveries. This provides
# more statistical power to find true signals without letting the number of
# false positives get out of hand, which is ideal when performing thousands of tests.
```

1.  **Parametric Tests:**

    -   **Independent Two-sample t-test:**

        -   Compare `GeneX_Expression` between the `"Control"` and `"TreatedA"` groups.

        -   Extract subsets of data first:

```{r}
control_expr <- patient_data_stats %>% filter(TreatmentGroup == "Control") %>% pull(GeneX_Expression)
treatedA_expr <- patient_data_stats %>% filter(TreatmentGroup == "TreatedA") %>% pull(GeneX_Expression)
print(control_expr)
print(treatedA_expr)

t.test(control_expr, treatedA_expr)

#alternative method
t.test(GeneX_Expression ~ TreatmentGroup, data = filter(patient_data_stats, TreatmentGroup %in% c("Control","TreatedA")))
#GeneX_Expression is the response variable (the continuous data you want to test).
#~ (the tilde) means "is a function of."
#TreatmentGroup is the grouping variable (the categorical variable defining your two groups)
#filter(patient_data_stats, ...) uses the dplyr filter function to create a new, temporary data frame.
#TreatmentGroup %in% c("Control", "TreatedA") is the filtering condition. It keeps only the rows from patient_data_stats where the TreatmentGroup is either "Control" or "TreatedA"
```

-   Perform the t-test: `t.test(control_expr, treatedA_expr)`.

-   Alternatively, use the formula interface: `t.test(GeneX_Expression ~ TreatmentGroup, data = filter(patient_data_stats, TreatmentGroup %in% c("Control", "TreatedA")))`.

-   **Check Assumptions (for t-test):**

    -   **Normality:**

        -   `shapiro.test(control_expr)` and `shapiro.test(treatedA_expr)`. (Note: small sample size, so test might not be reliable).

        -   Create `ggplot2` histograms/density plots (from Day 11) for each group and visually inspect.

        -   Create Q-Q plots: `qqnorm(control_expr); qqline(control_expr)`.

    -   **Equal Variance:**

        -   `var.test(control_expr, treatedA_expr)`.

        -   Visually inspect box plots (from Day 11) for `GeneX_Expression` by `TreatmentGroup` for `Control` and `TreatedA`.

-   Interpret the t-test output (p-value, confidence interval, means).

<!-- -->

-   **One-way ANOVA (Introduction):**

    -   Perform an ANOVA to compare `GeneY_Expression` across *all three* `TreatmentGroup`s (`Control`, `TreatedA`, `TreatedB`).

    -   `aov_result <- aov(GeneY_Expression ~ TreatmentGroup, data = patient_data_stats)`

    -   Get the summary: `summary(aov_result)`.

    -   Interpret the ANOVA table's p-value. What does it tell you (and what *doesn't* it tell you yet)?

### **Primary Resource (Highly Recommended for Theory and Biological Context):**

1.  **Modern Statistics for Modern Biology** by Susan Holmes & Wolfgang Huber

    -   **Online (Free):** [https://statr.me/msmb/](https://www.google.com/search?q=https://statr.me/msmb/)

    -   **Relevance:** This book is specifically designed for biologists and covers the statistical theory with R examples.

    -   **Specific Sections for Day 13:**

        -   **Descriptive Statistics:** For measures of central tendency, dispersion, and understanding basic data summaries.

        -   **Randomness and Probability:** For a deeper dive into probability distributions (Normal, Binomial, Poisson) and the concepts of random variables. (While it doesn't have a dedicated "Negative Binomial" intro, understanding the other distributions is foundational).

        -   **The Central Limit Theorem and Confidence Intervals:** Covers the CLT and its implications for sampling distributions.

        -   **Hypothesis Testing:** This is your **primary chapter** for understanding null/alternative hypotheses, p-values, Type I/II errors, and power.

        -   **Multiple Testing:** **Crucial!** This chapter directly addresses the problem of multiple comparisons and explains methods like Bonferroni and False Discovery Rate (Benjamini-Hochberg).

### **Additional Resources (for R Implementation and General Understanding):**

2.  **R for Data Science (R4DS) by Hadley Wickham & Garrett Grolemund:**

    -   **Online (Free):** <https://r4ds.had.co.nz/>

    -   **Specific Sections for Day 13 (Implementation focused):**

        -   **Chapter 11: Data transformation** (revisit `group_by()` and `summarise()` for calculating descriptive statistics per group).

        -   **Chapter 15: Functions** (for creating your own helper functions for stats, if needed).

3.  **The Carpentries R for Genomics:**

    -   **Online (Free):** [https://datacarpentry.org/r-genomics/](https://www.google.com/search?q=https://datacarpries.org/r-genomics/)

    -   **Relevance:** Provides hands-on examples for basic statistical tests within an R environment.

    -   **Specific Sections for Day 13:**

        -   **"Hypothesis Testing"** lesson (Often covers t-tests and basic p-value interpretation).

4.  **R's Built-in Help System:**

    -   `?mean`, `?sd`, `?t.test`, `?aov`, `?shapiro.test`, `?var.test`, `?p.adjust`

    -   Always refer to the help pages for specific functions to understand their arguments, outputs, and examples.

**How to Use These References:**

-   **For Statistical Theory:** Start with **Modern Statistics for Modern Biology**. Read the relevant chapters to deepen your understanding of the "why" behind the statistical methods.

-   **For R Implementation:** Use your **R for Data Science** knowledge and the **Carpentries R for Genomics** for practical R code examples of descriptive statistics, t-tests, and `p.adjust()`.

-   **For Specifics:** When using a function, always refer to R's built-in help (`?function_name`).
