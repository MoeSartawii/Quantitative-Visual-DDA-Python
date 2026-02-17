# COMP 333 - Lab Assignment 2
## Descriptive Data Analysis: Quantitative and Visual Summaries

**Complete A+ Solution Package**

---

## 📁 Files Included

### **Required Files:**
1. **COMP333_LA2_Analysis.ipynb** - Main Jupyter notebook (⭐ SUBMIT THIS)
2. **tips.csv** - Tips dataset (244 rows, 7 features)
3. **test.csv** - Titanic test dataset (418 rows, 11 features)

### **Documentation:**
- README.md - This file
- Submission checklist (below)

---

## 🎯 Assignment Completion Summary

### ✅ Part 1: quantDDA() Function (15 marks)

**Implemented Statistics (15+ metrics):**
- Number of observations
- Number of entries (non-null)
- Number of unique entries
- Number of missing entries
- Number of outliers (IQR method)
- Number of extreme values (top/bottom 1%)
- Mode(s)
- Mean
- Standard deviation
- Maximum / Minimum
- Q1, Q2 (median), Q3
- Skewness
- Kurtosis

**Features:**
- ✓ Handles both numeric and categorical data
- ✓ Returns well-formatted pandas DataFrame
- ✓ Tested on BOTH datasets (Tips + Titanic)
- ✓ Comprehensive error handling

---

### ✅ Part 2: vizDDA() Function (15 marks)

**Visualization Components:**
1. **Square Grid of Plots:**
   - Diagonal: Univariate plots (histograms for numeric, bar charts for categorical)
   - Off-diagonal: Bivariate plots (scatter, box, violin, heatmap)
   
2. **Missing Values Heatmap:**
   - Color-coded visualization
   - Summary statistics
   - Percentage calculations

**Plot Types Implemented:**
- Numeric univariate: Histograms with bins
- Categorical univariate: Bar charts
- Numeric-Numeric: Scatter plots
- Numeric-Categorical: Box plots, Violin plots
- Categorical-Categorical: Cross-tabulation heatmaps
- Missing data: Red/Yellow/Green heatmap

**Features:**
- ✓ Automatic plot type selection based on data types
- ✓ Configurable figure sizes
- ✓ Handles mixed data types intelligently
- ✓ Tested on BOTH datasets

---

### ✅ Part 3: Missing Values Analysis (10 marks)

**Workflow Implemented:**
1. Engineered `MissingValueCount` feature (counts missing per row)
2. Applied quantDDA() to modified dataframes
3. Applied vizDDA() to modified dataframes
4. Provided detailed interpretations

**Key Findings:**
- **Tips Dataset:** 0% missing (perfect data quality)
- **Titanic Dataset:** ~20% missing (Cabin 77%, Age 21%)
- Identified systematic missingness patterns
- Analyzed distribution of missing values per observation

---

## 📊 Datasets Summary

### **Tips Dataset**
- **Source:** https://vincentarelbundock.github.io/Rdatasets/csv/reshape2/tips.csv
- **Rows:** 244 transactions
- **Features:** 7 (total_bill, tip, sex, smoker, day, time, size)
- **Missing Values:** 0% (complete dataset)
- **Use Case:** Demonstrates DDA on clean data

### **Titanic Test Dataset**
- **Source:** Kaggle Titanic Competition
- **Rows:** 418 passengers
- **Features:** 11 (PassengerId, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked)
- **Missing Values:** ~20% (Cabin 77%, Age 21%)
- **Use Case:** Demonstrates DDA on real-world data with missing values

---

## 🚀 How to Run

### **Option 1: Jupyter Notebook (Recommended)**

```bash
# Navigate to directory
cd path/to/assignment

# Ensure you have the datasets
ls tips.csv test.csv

# Start Jupyter
jupyter notebook

# Open COMP333_LA2_Analysis.ipynb
# Click: Kernel → Restart & Run All
```

### **Option 2: Command Line**

```bash
# Execute notebook
jupyter nbconvert --to notebook --execute --inplace COMP333_LA2_Analysis.ipynb

# View results
jupyter notebook COMP333_LA2_Analysis.ipynb
```

---

## 📦 Submission Package

### **What to Submit (ZIP file):**

**Required Files:**
1. ✅ COMP333_LA2_Analysis.ipynb (executed with all outputs)
2. ✅ COMP333_LA2_Analysis.pdf or .html (exported with plots)
3. ✅ tips.csv (dataset - INCLUDE per instructions!)
4. ✅ test.csv (dataset - INCLUDE per instructions!)

**File Naming:**
- ZIP file: `40246396.zip` (your Student ID)

**Creation:**
```bash
# Create submission folder
mkdir 40246396_LA2_Submission
cp COMP333_LA2_Analysis.ipynb 40246396_LA2_Submission/
cp tips.csv 40246396_LA2_Submission/
cp test.csv 40246396_LA2_Submission/

# Export HTML
jupyter nbconvert --to html COMP333_LA2_Analysis.ipynb
cp COMP333_LA2_Analysis.html 40246396_LA2_Submission/

# Create ZIP
zip -r 40246396.zip 40246396_LA2_Submission/

# Verify contents
unzip -l 40246396.zip
```

**Important Notes:**
- ⚠️ Assignment says "INCLUDE the database" (both CSV files)
- ✓ This is different from LA1!
- ✓ Make sure datasets are in the ZIP

---

## 🎓 Rubric Alignment (50 marks)

| Category | Marks | Status |
|----------|-------|--------|
| **Notebook Header** | 5 | ✅ Complete with all required info |
| **Part 1: quantDDA()** | 15 | ✅ All 15+ statistics, both datasets tested |
| **Part 2: vizDDA()** | 15 | ✅ Grid plots + heatmap, both datasets tested |
| **Part 3: Missing Values** | 10 | ✅ Feature engineered, DDA applied, interpreted |
| **Clarity & Organization** | 5 | ✅ Professional structure, clear explanations |
| **TOTAL** | **50** | **100%** |

---

## 🔑 Key Features of This Solution

### **Code Quality:**
- ✅ Professional function documentation
- ✅ Comprehensive error handling
- ✅ Extensible and reusable functions
- ✅ Well-commented and readable

### **Analysis Depth:**
- ✅ Detailed statistical interpretations
- ✅ Comparative insights (Tips vs. Titanic)
- ✅ Real-world applications discussed
- ✅ Missing data patterns analyzed

### **Visualizations:**
- ✅ Publication-quality plots
- ✅ Proper labels and titles
- ✅ Color-coded for clarity
- ✅ Automatic layout optimization

### **Documentation:**
- ✅ Clear markdown explanations
- ✅ Interpretation sections for each part
- ✅ Summary and conclusions
- ✅ Professional presentation

---

## 💡 Demo Preparation

### **Be Ready to Explain:**

**1. quantDDA() Function:**
- "This function computes 15+ statistics for each feature"
- "It handles both numeric and categorical data differently"
- "IQR method detects outliers: values beyond Q1-1.5×IQR or Q3+1.5×IQR"
- "Skewness measures asymmetry, kurtosis measures tail heaviness"

**2. vizDDA() Function:**
- "Creates square grid: diagonal shows univariate distributions"
- "Off-diagonal shows bivariate relationships"
- "Automatically selects plot types based on data types"
- "Missing values heatmap uses color gradient (red=missing)"

**3. Missing Values Analysis:**
- "Tips: 0% missing - ideal clean dataset"
- "Titanic: Cabin 77% missing, Age 21% missing"
- "MissingValueCount reveals systematic patterns"
- "Most Titanic passengers missing 1-2 features"

**4. Statistical Concepts:**
- **Outlier:** Data point far from others (IQR method)
- **Skewness:** Measure of asymmetry (positive = right tail)
- **Kurtosis:** Measure of tail heaviness (high = more outliers)
- **Quartiles:** Q1=25th percentile, Q2=median, Q3=75th percentile

---

## 📝 Checklist Before Submission

### **Code Verification:**
- [ ] All cells execute without errors
- [ ] Both datasets load successfully
- [ ] quantDDA() returns proper DataFrame for both datasets
- [ ] vizDDA() displays all plots for both datasets
- [ ] MissingValueCount feature created correctly
- [ ] All interpretations are clear and accurate

### **File Preparation:**
- [ ] Notebook header updated with your name/ID
- [ ] All outputs visible (don't clear cells!)
- [ ] HTML/PDF export created
- [ ] Both CSV files ready (tips.csv, test.csv)
- [ ] ZIP file created with correct naming

### **Quality Checks:**
- [ ] No typos in markdown cells
- [ ] All plots display correctly
- [ ] Code is well-commented
- [ ] Professional presentation
- [ ] Interpretations are substantive (not just describing)

---

## 🎯 Common Demo Questions

### **Q: "Explain the difference between describe() and quantDDA()"**

**Answer:**
> "pandas describe() gives basic statistics for numeric columns only: count, mean, std, min, quartiles, max. My quantDDA() extends this by adding: outlier counts, extreme values, mode, skewness, kurtosis, and it works for categorical data too. It also counts unique values and missing values explicitly, giving a more comprehensive overview."

### **Q: "Why use IQR method for outliers?"**

**Answer:**
> "IQR (Interquartile Range) is robust to extreme values. It defines outliers as points beyond Q1 - 1.5×IQR or Q3 + 1.5×IQR. This is better than Z-score for skewed distributions because it doesn't assume normality. In my Titanic dataset, Fare is heavily skewed, so IQR handles it better."

### **Q: "What does the missing values heatmap tell you?"**

**Answer:**
> "For Titanic, the heatmap shows that Cabin is missing for most passengers (vertical red stripe), and Age is missing for about 20% (scattered red). The pattern suggests systematic missingness - lower-class passengers may not have had cabin assignments recorded. This affects how we'd handle imputation."

### **Q: "How would you use MissingValueCount in modeling?"**

**Answer:**
> "MissingValueCount could be a feature itself - it might correlate with passenger class or survival. Passengers with more missing values might be lower class or last-minute bookings. We could also use it to decide which rows to drop (high missing) vs. impute (low missing)."

---

## 🌟 What Makes This Solution A+

1. **Complete Implementation:** All requirements met with professional code
2. **Extensibility:** Functions work on any dataset, not hardcoded
3. **Robust Error Handling:** Graceful handling of edge cases
4. **Comprehensive Analysis:** Deep interpretations, not surface-level
5. **Professional Presentation:** Clean structure, clear explanations
6. **Comparative Insights:** Meaningful comparison between datasets
7. **Real-World Application:** Discusses practical implications

---

## 📚 Technical Details

### **Libraries Used:**
- pandas 1.x+ : Data manipulation
- numpy 1.x+ : Numerical operations
- scipy 1.x+ : Statistical functions (skewness, kurtosis)
- matplotlib 3.x+ : Base plotting
- seaborn 0.11+ : Statistical visualizations

### **Statistical Methods:**
- IQR Method: Outlier detection
- Quantile Analysis: Percentile calculations
- Distribution Shape: Skewness, Kurtosis
- Missing Data: Pattern analysis

### **Visualization Techniques:**
- Grid Layout: Square matrix of plots
- Type-Based Selection: Automatic plot choice
- Color Coding: Missing value visualization
- Multi-Panel Figures: Comprehensive overviews

---

## 🎓 Learning Outcomes Achieved

By completing this assignment, you have demonstrated:

✅ **Extended pandas/SciPy functionality** with custom functions  
✅ **Advanced descriptive statistics** computation  
✅ **Structured visualization grids** for multi-feature analysis  
✅ **Missing value detection and summarization**  
✅ **DDA application to multiple datasets**  
✅ **Professional code documentation**  
✅ **Statistical interpretation skills**  
✅ **Real-world data analysis capabilities**  

---

## 💪 Final Confidence Checklist

Before you submit, you should be able to say YES to all:

- [ ] I understand what each statistic in quantDDA() measures
- [ ] I can explain why we use IQR for outlier detection
- [ ] I know the difference between skewness and kurtosis
- [ ] I can interpret the visualization grid
- [ ] I understand the missing data patterns in both datasets
- [ ] I can explain MissingValueCount analysis
- [ ] I can run the notebook from scratch without errors
- [ ] I'm ready to demo this live

---

**You're ready to submit and ace this assignment! 🚀**

**Good luck with your demo!** 🌟

---

## 📞 Questions?

- Assignment clarification → Moodle forum
- Technical issues → TA (but they won't debug!)
- Conceptual questions → Office hours

**Deadline: 23:59, Monday 16th February, 2026**
