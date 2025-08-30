## Day 18/19: Customizing `ggplot2` Plots for Publication & Exporting (Module 5)

### Today's Goal: Master `ggplot2` customization (labels, titles, colors, themes, scales) and efficiently export plots in various formats.

Today, we move from functional plots to beautiful, informative, and publication-quality figures. We'll explore the extensive customization options within `ggplot2` and learn the best practices for saving your plots in high-resolution formats suitable for scientific communication.

### **Focus: Customization & Export**

#### **1. `ggplot2` Customization Deep Dive**

You've already seen `labs()` and basic `fill`/`color` aesthetics. Now, let's explore more granular control.

-   **Labels and Titles (`labs()`):**

    -   `labs()` is your single, all-in-one function for adding and customizing text on a plot.
        -   **Main Title & Subtitle**: `title` and `subtitle` add a main title and a brief description.

        -   **Axis Labels**: `x` and `y` change the text for the horizontal and vertical axes.

        -   **Legend Titles**: `color`, `fill`, and `size` arguments change the titles of their respective legends.

```{r}
print(gene_expression_df)

library(tidyverse)
ggplot(gene_expression_df, aes(x=GeneID, y= ExpressionValue))+ 
  geom_point()+
  labs(
    title = "My Detailed Plot Title",
    subtitle = "A brief description of the data",
    x = "X-Axis Label",
    y = "Y-Axis Label",
    color = "Legend for Color",
    fill = "Legend for fill",
  )
```

**Axes Control (`scale_x_*`, `scale_y_*`):**

`scale_*` functions give you power over the appearance and range of your axes.

-   **Limits:** Control the range of your axes.

    -   `scale_x_continuous(limits = c(min_val, max_val))`

    -   `scale_y_continuous(limits = c(min_val, max_val))`

-   **Breaks & Labels:** Manually specify where ticks appear and what their labels are.

    -   `scale_x_continuous(breaks = c(10, 20, 30), labels = c("Ten", "Twenty", "Thirty"))`

    -   `scale_y_log10()`: A shortcut for log-transforming the y-axis, which is common for highly skewed data like gene expression counts.

-   **Transformations:** Apply mathematical transformations directly to axes.

    -   `scale_y_log2()` (from `scales` package, often loaded with `ggplot2`) or `scale_y_continuous(trans = "log2")`

```{r}
#example
ggplot(gene_expression_df, aes(x= ExpressionValue))+
  geom_histogram(binwidth = 10)+
  scale_x_continuous(
    limits = c(0, 350),
    breaks = seq(0,300, by = 50))+
  labs(title = "Distribution of Gene Expression", x = "Expression Value (Arbitrary Units)")


#other example
ggplot(data = gene_expression_df, aes(x = SampleType, y = ExpressionValue)) +
  geom_boxplot() +
  scale_y_continuous(
    limits = c(0, 350),
    breaks = seq(0, 300, by = 50)
  )

#limits = c(0, 350): This sets the minimum and maximum values displayed on the x-axis to 0 and 350, respectively.

#breaks = seq(0, 300, by = 50): This customizes the tick marks on the x-axis. seq() creates a sequence of numbers from 0 to 300, with an interval of 50, resulting in tick marks at 0, 50, 100, 150, and so on.
```

**Color, Fill, and Shape Control (`scale_color_*`, `scale_fill_*`, `scale_shape_*`):**

-   **Default Palettes:** `ggplot2` uses default color palettes.

-   **Built-in Palettes (`scale_color_brewer()`, `scale_fill_brewer()`):** Uses ColorBrewer palettes, which are perceptually uniform and good for many contexts.

    -   `type = "seq"` (sequential), `"div"` (diverging), `"qual"` (qualitative/discrete)

    -   `palette = "Blues"`, `"Set1"`, `"Spectral"` etc. (explore `RColorBrewer::display.brewer.all()`)

-   **Manual Control (`scale_color_manual()`, `scale_fill_manual()`):** For precise control over colors.

    -   `values = c("Group1" = "red", "Group2" = "blue", ...)` or a named vector of hex codes.

```{r}
RColorBrewer::display.brewer.all()

#Example
ggplot(gene_expression_df, aes(x = SampleType, y = ExpressionValue, fill = SampleType)) +
  geom_boxplot() +
  scale_fill_manual(values = c("Control" = "darkgreen", "Treated" = "darkred"))+
  labs(title = "Gene Expression by Sample Type", fill = "Experimental Group") # Custom legend title
```

**Themes (`theme()` and pre-set themes):**

-   The `theme()` function is the ultimate tool for controlling every non-data element of your plot. It's used for changing things like font sizes, background colors, grid lines, and legend position.

-   **Pre-set Themes:** Start with a good base theme:

    -   `theme_minimal()`: Clean, minimalist.

    -   `theme_bw()`: Black and white (common for publications).

    -   `theme_classic()`: Similar to `theme_bw` but without major gridlines and with solid axis lines.

-   **Customizing `theme()` elements:**Use `theme()` to override the base theme's settings.

    -   `axis.title.x = element_text(size = 12, face = "bold", color = "darkred") : Controls the x-axis tick labels.`

    -   `plot.title = element_text(hjust = 0.5)` :Controls the plot title's appearance. `hjust = 0.5` centers it.

    -   `panel.grid.major = element_blank()` (remove major grid lines)

    -   `legend.position = "bottom"` (Moves the legend to a new location.)

A great practice is to create a custom theme object to apply to multiple plots for a consistent look in your projects.

```{r}
ggplot(gene_expression_df, aes(x = SampleType, y = ExpressionValue, fill = SampleType)) +
  geom_boxplot() +
  theme_bw()+
  labs(title = "Gene Expression by Sample Type")+
  theme(
    plot.title = element_text(hjust = 0.5, face = "bold", size = 16),
    axis.title.x = element_text(angle = 45, hjust = 1, vjust = 1),
    panel.grid.major = element_blank(), # Remove major grid lines
    panel.grid.minor = element_blank(),
    legend.position = "top"        # Move legend to top
  )
```

-   **Text & Font Control:**

    -   Use `element_text()` within `theme()` for font size, face (`"plain"`, `"bold"`, `"italic"`, `"bold.italic"`), color, etc.

-   **Saving Custom Themes:** You can save a set of `theme()` calls as a custom theme object to apply to multiple plots.

```{r}
#Example
my_publication_theme <- theme_classic()+
  theme(
    plot.title = element_text(hjust = 0.5, face = "bold", size = 14),
    axis.title = element_text(face = "italic", size = 10),
    axis.text = element_text(size = 9),
    legend.position = "top",
    panel.border = element_rect(color = "skyblue", fill = NA, size = 1)
  )

ggplot(gene_expression_df, aes(x = SampleType, y = ExpressionValue, fill = SampleType)) +
  geom_boxplot() +
  theme_bw()+
  labs(title = "Gene Expression by Sample Type")+
  my_publication_theme # Apply your custom theme
```

#### **2. Exporting `ggplot2` Plots**

Saving your plots in a high-quality, reproducible way is as important as creating them.

-   **Using `ggsave()` (Recommended for `ggplot2` objects):**

    -   This is the dedicated function for saving `ggplot2` plots and is generally the most reliable and convenient.

    -   **Syntax:** `ggsave(filename, plot = last_plot(), device = NULL, path = NULL, scale = 1, width = NA, height = NA, units = "in", dpi = 300, ...)`

    -   `filename`: The name of the file (e.g., "my_plot.png", "my_plot.pdf"). The extension determines the file type.

    -   `plot`: The `ggplot2` object to save. If omitted, it saves the last plot displayed.

    -   `device`: Automatically inferred from `filename` extension, but can be specified (e.g., `"png"`, `"pdf"`, `"jpeg"`, `"tiff"`).

    -   `width`, `height`, `units`: Specify dimensions (e.g., `width = 6, height = 4, units = "in"`). Crucial for consistent sizing.

    -   `dpi`: Dots per inch. For publications, typically 300-600 dpi.

    -   `scale`: Multiplier for `width`/`height` (e.g., `scale = 1.2` makes it 20% larger).

```{r}
# First Create your plot
my_plot <- ggplot(gene_expression_df, aes(x = ExpressionValue)) + geom_histogram()
ggsave("my_histogram.png", plot = my_plot, width = 6, height = 4, units = "in", dpi = 300)
ggsave("my_histogram.pdf", plot = my_plot, width = 6, height = 4) # PDFs are vector graphics, resolution independent
```

-   **Choosing the Right File Format:**

    -   **Vector Graphics (PDF, SVG, EPS):**

        -   **Pros:** Scalable without pixelation; ideal for publications and presentations where figures might be resized. Text remains searchable/editable. Small file sizes for simple plots.

        -   **Cons:** Can be slow to render for plots with many thousands of data points.

        -   **Recommendation:** **Always prefer PDF for publications if possible.**

    -   **Raster Graphics (PNG, JPEG, TIFF):**

        -   **Pros:** Good for web use & presentations ; handles complex plots with many data points efficiently; can include transparency (PNG).

        -   **Cons:** Pixelated if zoomed in or scaled up too much; file size can be large for high resolution.

        -   **Recommendation:** Use PNG for web/presentations, TIFF for some journal requirements (high-res, often uncompressed). JPEG is generally not recommended for scientific plots due to lossy compression.

-   **Saving from RStudio Plots Pane (Quick & Dirty, but less reproducible):**

    -   In the RStudio Plots pane, you can click "Export" -\> "Save as Image..." or "Save as PDF...". This is convenient for quick checks, but it's not part of your script, so it's less reproducible. **Always prefer `ggsave()` in your scripts.**

### **Practice Mode/Self-Study Focus**

Create a new R script in your `BIOINFO_R01_Course` project, named `module5_ggplot2_custom_export.R`.

**Setup:**

-   Load `tidyverse`: `library(tidyverse)`.

-   Create Dataframe:

```{r}
# 1. Gene Expression Data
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

# 2. Patient Data
patient_clinical_data <- tribble(
  ~PatientID, ~Age, ~BMI, ~MarkerA_Expr, ~MarkerB_Expr, ~Gender,
  "P001", 45, 22.5, 120, 110, "Male",
  "P002", 62, 28.1, 85, 90, "Female",
  "P003", 38, 25.0, 250, 230, "Female",
  "P004", 55, 20.9, 90, 85, "Male",
  "P005", 71, 31.2, 150, 140, "Male",
  "P006", 29, 21.0, 300, 280, "Female"
)

# 3. Pathway Counts
pathway_counts_data <- tribble(
  ~Pathway, ~NumDEGs, ~Category,
  "Apoptosis", 50, "Cell Process",
  "Cell Cycle", 75, "Cell Process",
  "Immune Response", 120, "Immune System",
  "Metabolism", 40, "Metabolism",
  "DNA Repair", 60, "Genomic Integrity"
)
pathway_counts_data$Pathway <- factor(pathway_counts_data$Pathway,
                                      levels = c("Apoptosis", "Cell Cycle", "DNA Repair", "Metabolism", "Immune Response"))
```

**Tasks:**

1.  **Customize a Box Plot:**

    -   Re-create the **box plot** from Day 11, comparing `ExpressionValue` across `SampleType`.

    -   **Labels:**

        -   Add a main title: "Gene Expression Differences by Treatment Group".

        -   Add a subtitle: "Data from simulated RNA-seq experiment".

        -   Change x-axis label to "Treatment Group".

        -   Change y-axis label to "Normalized Expression Value".

        -   Change legend title for `fill` to "Group".

    -   **Colors:**

        -   Manually set `fill` colors for "Control" and "Treated" to `"#1B9E77"` and `"#D95F02"` respectively (these are from a ColorBrewer palette).

    -   **Axes:**

        -   Set the y-axis limits from `0` to `350`.

        -   Set y-axis breaks at `seq(0, 300, by = 50)`.

    -   **Theme:**

        -   Start with `theme_classic()`.

        -   Center the plot title.

        -   Make axis titles **bold**.

        -   Rotate x-axis text by 45 degrees (`angle = 45`, `hjust = 1`, `vjust = 1`).

        -   Move the legend to the `bottom`.

    -   Store this customized plot in an object called `my_custom_boxplot`.

    -   `print(my_custom_boxplot)`.

```{r}

```

2.  **Customize a Scatter Plot:**

-   Re-create the **scatter plot** from Day 11, showing `MarkerA_Expr` vs. `MarkerB_Expr` from `patient_clinical_data`. Map `Gender` to `color`.

-   **Labels:**

    -   Main title: "Correlation of Marker A and Marker B Expression".

    -   X-axis: "Marker A Expression (AU)".

    -   Y-axis: "Marker B Expression (AU)".

    -   Color legend: "Patient Gender".

-   **Colors:**

    -   Use `scale_color_brewer(palette = "Set1")`.

-   **Add a line:**

    -   Add `geom_smooth(method = "lm", se = FALSE, color = "darkgrey")`.

-   **Theme:**

    -   Use `theme_bw()`.

    -   Remove all grid lines (`panel.grid.major = element_blank()`, `panel.grid.minor = element_blank()`).

    -   Center the plot title.

-   Store this in `my_custom_scatterplot`.

-   `print(my_custom_scatterplot)`.

```{r}

```

3.  **Create and Apply a Custom Theme Object:**

-   Define a custom theme object named `my_journal_theme` that includes:

    -   `theme_minimal()` as base.

    -   `plot.title = element_text(hjust = 0.5, face = "bold", size = 18)`

    -   `axis.title = element_text(size = 12, face = "italic")`

    -   `axis.text = element_text(size = 10)`

    -   `legend.position = "right"`

    -   `panel.spacing = unit(1, "lines")` (useful for facets).

-   Apply `my_journal_theme` to your `pathway_counts_data` bar plot (with `facet_wrap(~Category)` from Day 11's challenge). Store in `my_themed_barplot`.

-   `print(my_themed_barplot)`.

```{r}

```

4.  **Exporting Plots using `ggsave()`:**

-   Export `my_custom_boxplot` as a PNG file:

    -   Filename: `boxplot_expression_custom.png`

    -   Dimensions: `width = 7`, `height = 5`, `units = "in"`

    -   Resolution: `dpi = 300`

-   Export `my_custom_scatterplot` as a PDF file:

    -   Filename: `scatterplot_markers_custom.pdf`

    -   Dimensions: `width = 8`, `height = 6`, `units = "in"`

-   Export `my_themed_barplot` as a TIFF file:

    -   Filename: `barplot_pathways_themed.tiff`

    -   Dimensions: `width = 10`, `height = 7`, `units = "in"`

    -   Resolution: `dpi = 600` (for high-res publication needs)

-   **Verify:** Check your RStudio project directory (`list.files()`) to ensure these files have been created. Open them to inspect their quality.

```{r}

```

**Practice with Shortcuts:**

-   Continue diligently using:

    -   `Alt + -` / `Option + -` for `<-`.

    -   `Ctrl + Enter` / `Cmd + Enter` to execute lines.

    -   `Ctrl + Shift + C` / `Cmd + Shift + C` to comment/uncomment lines.

    -   `F1` for help (e.g., `?theme`, `?ggsave`).

    -   `Ctrl + L` / `Cmd + L` to clear your console.

    -   `Ctrl + Shift + M` / `Cmd + Shift + M` for `%>%`.

**Refrences:**

-   **R for Data Science: (2e)**

    -   **Chapter 1: Data visualisation** (Your go-to for `ggplot2` basics and the Grammar of Graphics).

    -   <https://r4ds.hadley.nz/data-visualize.html>

    -   **Chapter 9 ,10 & 11: Communicate plots** (Advanced customization, themes, saving plots).

    -   **"Data Visualization with ggplot2" Cheat Sheet.**

    -   <https://posit.co/wp-content/uploads/2022/10/data-visualization-1.pdf>
    -   <https://www.kaggle.com/code/akhabash/cheatsheet-70-ggplot-charts>

**Advice on Using References:**

-   **Active Reading:** Don't just read; try out the code examples as you go!

-   **Experiment:** Modify the examples, break them, and see what happens.

-   **Refer Back:** These resources are not meant to be read once and forgotten. You'll constantly refer back to them as you encounter new challenges.

-   **Community:** Don't forget `RStudio Community`, `Stack Overflow`, and `Biostars` for specific questions you can't find answers to in the documentation or books.

Dear Learners, we have completed Our basics of R . So cheers to our consistent hardwork . Take a 2 days break and revise all topic what we have learned till now. Must Refer given References

**Happy Learning( - _ - )**
