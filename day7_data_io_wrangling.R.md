## Day 7: Data Import, Export, and Wrangling with `tidyverse` (Module 3)

### Today's Goal: Learn to import and export data, and begin transforming your data efficiently using `dplyr` (part of the `tidyverse`).

Today, we transition from understanding R's internal data structures to interacting with external files. Real-world bioinformatics data often comes in text files (CSV, TSV), and you'll need to read them into R. Similarly, you'll need to save your processed data and results. We'll also introduce the concept of data wrangling with the `tidyverse`, which will revolutionize how you manipulate your data.

### **Focus: Data Import, Export, and `dplyr` Basics**

#### **1. Data Import: Reading External Files into R**

Most of your bioinformatics data won't be typed in manually. It will come from experiments, databases, or public repositories, usually in text-based file formats.

-   **Setting Your Working Directory (CRITICAL!):**

    -   Before you read or write files, R needs to know where to look. Your **working directory** is the default location R will look for files to read and save files to write.

    -   **The Best Practice (Using RStudio Projects):** If you've been following the advice to use RStudio Projects, your working directory is automatically set to the project's root folder when you open the `.Rproj` file. This is the **most robust and recommended method** to manage your files.

        -   To check your current working directory: `getwd()`

        -   To list files in your working directory: `list.files()`

    -   **Avoid `setwd()`:** While `setwd("path/to/your/folder")` can force your working directory, it makes your scripts less portable and can lead to errors if others run your code on their machines (because their path will be different). **Stick to RStudio Projects!**

-   **Common Text File Formats:**

    -   **CSV (Comma Separated Values):** Data values are separated by commas. Filename typically ends with `.csv`.

    -   **TSV (Tab Separated Values):** Data values are separated by tab characters. Filename typically ends with `.tsv` or `.txt`.

    -   **Plain Text Files:** Generic text files where columns might be separated by spaces or other delimiters.

-   **Reading CSV/TSV Files (Base R):**

    -   **`read.csv()`:** For comma-separated files.

        -   `my_data <- read.csv("my_data.csv", header = TRUE, stringsAsFactors = TRUE)`

        -   `header = TRUE` (default): Assumes the first row is column names. Set to `FALSE` if no header.

        -   `stringsAsFactors = TRUE` (default in older R, often `FALSE` in newer R): Converts character columns to factors. (As discussed with tibbles, this can sometimes be undesirable, so pay attention to the default or explicitly set it to `FALSE`).

    -   **`read.delim()`:** For tab-separated files (or other delimiters).

        -   `my_data <- read.delim("my_data.tsv", header = TRUE, sep = "\t")`

        -   `sep = "\t"`: Specifies that the delimiter is a tab character. For other delimiters, you'd specify (e.g., `sep = ";"`, `sep = " "`).

-   **Reading CSV/TSV Files (`readr` package - part of `tidyverse`): THE MODERN STANDARD**

    -   The `readr` package (part of the `tidyverse`) provides faster and more consistent functions for reading delimited files. These are generally preferred over base R `read.csv`/`read.delim` for their speed and better default behaviors (e.g., they don't convert strings to factors by default).

    -   **Install `tidyverse` (if you haven't already):** `install.packages("tidyverse")`

    -   **Load `tidyverse` (at the start of your script):** `library(tidyverse)`

    -   **`read_csv()`:** Reads comma-separated files. Returns a tibble.

        -   `my_data_tbl <- read_csv("my_data.csv")`

    -   **`read_tsv()`:** Reads tab-separated files. Returns a tibble.

        -   `my_data_tbl <- read_tsv("my_data.tsv")`

    -   **`read_delim()`:** For any delimiter.

        -   `my_data_tbl <- read_delim("my_data.txt", delim = "|")`

    -   **Advantages of `readr` functions:**

        -   Faster, especially for large files.

        -   Returns tibbles by default (cleaner printing, no `stringsAsFactors` issues).

        -   Better at guessing column types, and provides a message about its guesses.

        -   More consistent arguments.

-   **Reading Excel Files (`readxl` package - part of `tidyverse`):**

    -   Excel files (`.xls`, `.xlsx`) are binary and cannot be read by `read.csv`/`read_csv`.

    -   You need the `readxl` package.

    -   **Install:** `install.packages("readxl")`

    -   **Load:** `library(readxl)`

    -   **`read_excel()`:**

        -   `my_excel_data <- read_excel("my_workbook.xlsx")`

        -   If multiple sheets: `my_excel_data <- read_excel("my_workbook.xlsx", sheet = "Sheet2")`

        -   Or by sheet number: `my_excel_data <- read_excel("my_workbook.xlsx", sheet = 2)`

#### **2. Data Export: Writing Files from R**

After you've analyzed your data, you'll want to save your results or processed data back to a file.

-   **Writing CSV/TSV Files (Base R):**

    -   **`write.csv()`:** Writes a data frame to a CSV file.

        -   `write.csv(my_data_df, "processed_data.csv", row.names = FALSE, quote = FALSE)`

        -   `row.names = FALSE`: **Crucially important!** Prevents R from writing the row numbers as a new column in your output file. Almost always set this to `FALSE`.

        -   `quote = FALSE`: Prevents R from putting quotes around all character strings in the output file. Often desired for cleaner output.

    -   **`write.table()`:** More general function for writing tables with any delimiter.

        -   `write.table(my_data_df, "processed_data.tsv", sep = "\t", row.names = FALSE, quote = FALSE)`

-   **Writing CSV/TSV Files (`readr` package - part of `tidyverse`):**

    -   **`write_csv()`:** Writes to CSV.

        -   `write_csv(my_data_tbl, "processed_data_readr.csv")`

    -   **`write_tsv()`:** Writes to TSV.

        -   `write_tsv(my_data_tbl, "processed_data_readr.tsv")`

    -   **Advantages:** `readr` functions are designed to produce clean, consistent text files, often automatically handling `row.names = FALSE` and `quote = FALSE` appropriately without explicit arguments. They also support writing `NA` as empty strings by default, which is generally better.

#### **3. Introduction to Data Wrangling with `dplyr`**

The `dplyr` package (also part of the `tidyverse`) provides a powerful and intuitive set of functions for common data manipulation tasks. It's designed to make your code more readable and efficient.

-   **The Philosophy:** `dplyr` functions are verb-like (e.g., `filter()`, `select()`, `mutate()`, `arrange()`, `group_by()`, `summarise()`) and operate on data frames (or tibbles).

-   **The Pipe Operator: `%>%` (from `magrittr` package, loaded with `tidyverse`)**

    -   This is fundamental to `tidyverse` style. It allows you to **chain multiple operations together** in a highly readable way, where the output of one function becomes the input of the next.

    -   Think of it as "THEN DO THIS..."

    -   **Shortcut:** `Ctrl + Shift + M` (Windows/Linux) or `Cmd + Shift + M` (macOS)

```{r}
# Example (using patient_clinical_data_df from Day 5):
library(dplyr)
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
# Example 1. (without pipe):
# Harder to read
filtered_and_selected_data <- select(filter(patient_clinical_data_df, Age > 50), PatientID, Age)
print(filtered_and_selected_data)

# Example 2. (with pipe):
# Much more readable!
filtered_and_selected_data_piped <- patient_clinical_data_df %>% filter(Age > 50) %>% select(PatientID, Age)
print(filtered_and_selected_data_piped)
```

**Key `dplyr` Verbs:**

1.  **`filter()`: Select rows based on conditions.**

    -   Equivalent to logical subsetting with `[rows, ]`.

    -   `data %>% filter(condition1, condition2, ...)`

```{r}

female_patient_dpylr <- patient_clinical_data_df %>% filter(Gender =="Female" )
print(female_patient_dpylr)

# Multiple conditions (implicitly ANDed)
old_male_patient <- patient_clinical_data_df %>% filter(Age >70 , Gender == "Female")
print(old_male_patient)

# OR condition
drugA_or_old <- patient_clinical_data_df %>% filter(Treatment =="DrugA"  |Age <50 )
print(drugA_or_old)
```

**`2. select()`: Select columns by name.**

-   Equivalent to column subsetting with `[, columns]`.

-   `data %>% select(column1, column2, ...)`

-   *Helper functions:* `starts_with()`, `ends_with()`, `contains()`, `matches()` (regex), `everything()`

```{r}
#select specific columns
specific_col <- patient_clinical_data_df %>% select(PatientID, Treatment, Response)
print(specific_col)

# Select all columns EXCEPT Gender
no_gender_data <- patient_clinical_data_df %>% select(-Gender)
print(no_gender_data)
#negative sign help to exclude

# Select columns whose names start with "T"
t_col <- patient_clinical_data_df %>% select(starts_with("T"))
print(t_col)
```

**`3. mutate()`: Create new columns or modify existing ones.**

-   `data %>% mutate(new_col = expression, modified_col = new_expression)`

```{r}
# Add a new column for Response per year of age
patient_data_with_rate <- patient_clinical_data_df %>% mutate(ResponsePerYear = Response/Age)
print(patient_data_with_rate)

# Overwrite an existing column (e.g., convert Age to years from diagnosis)
patient_data_modified_age <- patient_clinical_data_df %>% mutate(Age = Age - 5)
print(patient_data_modified_age) # Hypothetically reducing age by 5 years
```

**`4. arrange()`: Order rows by column values.**

-   `data %>% arrange(column_to_sort_by)`

-   `data %>% arrange(desc(column_to_sort_by))` for descending order.

```{r}
# Sort patients by Age in ascending order (default)
patient_by_age <- patient_clinical_data_df %>% arrange(Age)
print(patient_tbl)

# Sort patients by Response in descending order
patient_by_response_desc <- patient_clinical_data_df %>% arrange(desc(Response))
print(patient_by_response_desc)

patient_by_id_desc <- patient_clinical_data_df %>% arrange(desc(PatientID))
print(patient_by_id_desc)

```

**`5. summarise()`/`summarize()`: Condense multiple rows into a single summary row.**

-   Often used with `group_by()`.

-   `data %>% summarise(new_summary_col = function(column))`

```{r}
patient_data <- patient_by_response_desc %>% summarise(AverageResponse = mean(Response))
print(patient_data)

```

**`6. group_by()`: Group rows for summary operations.**

-   This function doesn't change the data frame itself, but it adds a "grouping" metadata that `summarise()` (and other `dplyr` functions) will respect.

-   `data %>% group_by(grouping_column) %>% summarise(...)`

```{r}
#Ex 1
patient_data_gr <- patient_clinical_data_df %>% group_by(Response) %>% summarise(AvgResponse=mean(Response))
print(patient_data_gr)

#Ex 2
#Summary by Treatment Group:
summary_by_Treatment <- patient_clinical_data_df %>% group_by(Treatment) %>% summarise(meanResponse = mean(Response), medianAge = median(Age), NumPatient = n())
# n() is a dplyr helper to count rows in each group
print(summary_by_Treatment)

```

### **Practicing like nobody’s watching (but everyone is). 👀**

Create a new R script in your `BIOINFO_R01_Course` project, named `module3_data_io_wrangling.R`.

**Setup:**

-   Make sure your RStudio Project is open.

-   If you don't have them, create a dummy `patient_data.csv` and `gene_expression.tsv` file in your project directory (you can manually create them with Notepad/TextEdit .) Copy below data

    **`patient_data.csv` content:**

| PatientID | Age | Gender | Treatment | Response | DiseaseStage |
|-----------|-----|--------|-----------|----------|--------------|
| P001      | 45  | Male   | DrugA     | 8.2      | I            |
| P002      | 52  | Female | Placebo   | 5.1      | II           |
| P003      | 38  | Female | DrugA     | 9.5      | I            |
| P004      | 55  | Male   | Placebo   | 6        | III          |
| P005      | 71  | Male   | DrugA     | 7.8      | II           |
| P006      | 29  | Female | DrugA     | 10.1     | I            |
| P007      | 48  | Male   | Placebo   | 5.5      | III          |
| P008      | 65  | Female | DrugA     | 8.8      | II           |
| P009      | 33  | Male   | DrugA     | 7.2      | I            |
| P010      | 58  | Female | Placebo   | 6.7      | III          |
|           |     |        |           |          |              |

: **Patient_data.csv**

`gene_expression.tsv` content (Tab-separated, so copy-paste might need adjustment if it loses tabs):

| GeneID | SampleA | SampleB | SampleC | SampleD |
|--------|---------|---------|---------|---------|
| BRCA1  | 120.5   | 130.2   | 115.8   | 125.0   |
| TP53   | 85.3    | 90.1    | 82.5    | 88.9    |
| MYC    | 210.1   | 205.7   | 212.3   | 208.5   |
| EGFR   | 45.7    | 48.1    | 43.5    | 46.9    |
| KRAS   | 150.0   | 155.2   | 148.0   | 152.5   |
| JUN    | 99.2    | 102.5   | 97.0    | 100.1   |
|        |         |         |         |         |

: **Gene_Expression.tsv**

**Pro-tip:** For TSV, sometimes it's easier to create in Excel/Google Sheets, put data in cells, then "Save As" tab-delimited text.

**Tasks:**

1.  **Importing Data:**

    -   Check your working directory: `getwd()`

    -   List files: `list.files()` (Confirm your `.csv` and `.tsv` files are there).

    -   **Import `patient_data.csv` using `read_csv()` from `readr`.** Store it in `patients_tbl`.

        -   Inspect it: `print(patients_tbl)`, `str(patients_tbl)`, `summary(patients_tbl)`. Notice the output for tibbles.

    -   **Import `gene_expression.tsv` using `read_tsv()` from `readr`.** Store it in `gene_expr_tbl`.

        -   Inspect it: `print(gene_expr_tbl)`, `str(gene_expr_tbl)`.

```{r}
# Check your working directory to make sure you're in the right place
getwd()
list.files()

# Load the tidyverse library for powerful data handling
library(tidyverse)

# Import the data using readr functions
patient_tbl <- read.csv("patient_data.csv",header = TRUE, stringsAsFactors = TRUE)
print(patient_tbl)
str(patient_tbl)
summary(patient_tbl)

gene_expr_tbl <- read_tsv("gene_expression.tsv", )
print(gene_expr_tbl)
str(gene_expr_tbl)
summary(gene_expr_tbl)


```

2.  **Basic `dplyr` Wrangling (using `patients_tbl`):**

-   **Filter:**

    -   Filter `patients_tbl` to find all patients with `Age` greater than 50. Store in `old_patients`.

    -   Filter to find `Female` patients on `DrugA`. Store in `female_drugA`.

    -   Filter to find patients with `DiseaseStage` "I" or "III". Store in `stage_I_III`.

-   **Select:**

    -   Select only the `PatientID`, `Age`, and `Response` columns. Store in `id_age_response_tbl`.

    -   Select all columns *except* `DiseaseStage` and `Treatment`. Store in `no_stage_treatment_tbl`.

-   **Mutate:**

    -   Add a new column `BMI` (Body Mass Index) to `patients_tbl` (assume `Weight` and `Height` are known for simplicity; let's just make up a calculation: `BMI = Response * 2 + Age / 10`). Store in `patients_with_bmi`.

    -   Create a new logical column `HighResponse` which is `TRUE` if `Response > 7.0`, `FALSE` otherwise. Add this to `patients_tbl`. Store in `patients_with_high_response_flag`.

-   **Arrange:**

    -   Arrange `patients_tbl` by `Age` in ascending order. Store in `patients_sorted_age`.

    -   Arrange `patients_tbl` by `Response` in descending order. Store in `patients_sorted_response_desc`.

-   **Chain Operations with Pipe (`%>%`):**

    -   Use the pipe to perform the following:

        -   Start with `patients_tbl`.

        -   `filter` for `Male` patients.

        -   `select` their `PatientID`, `Age`, and `Response`.

        -   `mutate` a new column `AgeGroup` (e.g., "Young" if Age \<= 40, "Middle" if 40 \< Age \<= 60, "Old" if Age \> 60). (Hint: use `case_when()` if you get stuck, or nested `ifelse()`).

        -   `arrange` them by `Response` in descending order.

        -   Store the final result in `male_patient_analysis`.

```{r}
#Filter
#1
old_patients <- patient_tbl %>% filter( Age > 50)
print(old_patients)

#2
female_drugA <- patient_tbl %>% filter(Treatment == "DrugA")
print(female_drugA)

#3
stage_I_II_III <- patient_tbl %>% filter(DiseaseStage == "I"| DiseaseStage == "III")
print(stage_I_II_III)
```

```{r}
#select
#1
id_age_response_tbl <- patient_tbl %>% select(PatientID, Age, Response)
print(id_age_response_tbl)

#2
no_stage_treatment_tbl <- patient_tbl %>% select(-DiseaseStage,-Treatment)
print(no_stage_treatment_tbl)

```

```{r}
#Mutate
#1
patients_with_bmi <- patient_tbl %>% mutate(BMI = Response * 2 + Age / 10)
print(patients_with_bmi)

#2
patients_with_high_response_flag <- patient_tbl %>% mutate(HighResponses =Response > 7.0 )
print(patients_with_high_response_flag)

#Arrange
#1
patients_sorted_age <- patient_tbl %>% arrange(Age)
print(patients_sorted_age)

#2 
patients_sorted_response_desc <- patient_tbl %>% arrange(desc(Response))
print(patients_sorted_response_desc)

```

```{r}
#Chained Operation with Pipe %>% 
# Make sure to have the tidyverse library loaded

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

male_patient_analysis <- patient_clinical_data_df %>%
  # Step 1: Filter for Male patients
  filter(Gender == "Male") %>%
  
  # Step 2: Select specific columns (PatientID, Age, Response)
  select(PatientID, Age, Response) %>%
  
  # Step 3: Mutate a new column AgeGroup with conditional logic
  mutate(AgeGroup = case_when(
    Age <= 40 ~ "Young",
    Age > 40 & Age <= 60 ~ "Middle",
    Age > 60 ~ "Old"
  )) %>%
  
  # Step 4: Arrange the results by Response in descending order
  arrange(desc(Response))

# Print the final result
print(male_patient_analysis)
```

2.  **Summarize and Group By (`patients_tbl`):**

-   Calculate the `mean` `Age` for all patients.

-   Calculate the `median` `Response` and the `number of patients` (`n()`) for each `Treatment` group. Store this in `treatment_summary`.

-   Calculate the `mean` `Response` and `mean` `Age` for each combination of `Gender` and `Treatment`. Store this in `gender_treatment_summary`.

```{r}
#1
mean_age_Patients <- patient_tbl %>% summarise(MeanAge = mean(Age))
print(mean_age_Patients)

#2
treatment_summary <- patient_tbl %>% 
  group_by(Treatment) %>% 
  summarise(
   MedianResponse =  median(Response),
   NumPatients = n()
  )
#n() function is a helper that counts the number of rows
#summarise() to perform the calculations within each group
print(treatment_summary)

#3
#To get a summary for every unique combination of two or more columns, you pass all the grouping columns to group_by().
gender_treatment_summary <- patient_tbl %>% 
  group_by(Treatment, Gender) %>% 
  summarise(
    meanResponse = mean(Response),
    meanAge = mean(Age)
  )
print(gender_treatment_summary)

#To explicitly remove the grouping after summarising, you can add .groups = "drop".
```

4.  **Exporting Data:**

-   Export your `male_patient_analysis` tibble to a new CSV file named `male_patient_analysis.csv` using `write_csv()`.

-   Export your `treatment_summary` tibble to a new TSV file named `treatment_summary.tsv` using `write_tsv()`.

-   Verify that these files are created in your project directory by checking `list.files()`.

```{r}
#base R function 
write.csv(male_patient_analysis, "male_patient_analysis.csv",  row.names = FALSE, quote = FALSE)

#alterntive with readr package - part of tidyverse-----recommended
#write_csv(male_patient_analysis, "male_patient_analysis.csv")

write.table(treatment_summary, "treatment_summary.tsv", sep = "\t", row.names = FALSE, quote = FALSE)
  
#alternative 
#write_tsv(treatment_summary, "treatment_summary.tsv")

#verify
list.files()
```

**Practice with Shortcuts:**

-   Continue diligently using:

    -   `Alt + -` / `Option + -` for `<-`.

    -   `Ctrl + Enter` / `Cmd + Enter` to execute lines.

    -   `Ctrl + Shift + C` / `Cmd + Shift + C` to comment/uncomment lines.

    -   `F1` for help.

    -   `Ctrl + L` / `Cmd + L` to clear your console.

    -   **`Ctrl + Shift + M` / `Cmd + Shift + M` for `%>%` (the pipe operator).**

#### **Refrences:**

-   **R for Data Science:**

    -   **Chapter 8: Data import** (`readr` functions are covered here in detail).

    -   **Chapter 10: Tibbles** (Introduces `dplyr::filter()`, `dplyr::select()`).

    -   **Chapter 11: Data transformation** (Covers `dplyr::mutate()`, `dplyr::arrange()`, `dplyr::summarise()`, `dplyr::group_by()`, and the pipe `%>%`).

    -   **"Data Transformation with dplyr" Cheat Sheet.**

    -   **"Data Import" Cheat Sheet.**

-   **The Carpentries R for Genomics:**

    -   **"Data Structures"** ( cover basic read/write).

    -   **"Dataframe manipulation with dplyr"** lesson.
