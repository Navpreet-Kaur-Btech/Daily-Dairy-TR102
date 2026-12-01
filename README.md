# Daily-Dairy-TR102

# 20-Working-Day Industrial Training Daily Diary

**Student Name:** Navpreet Kaur  
**CRN:** 2415199  
**University Roll Number (URN):** 2435100  
**Branch:** Computer Science and Engineering  
**College:** Guru Nanak Dev Engineering College, Ludhiana, Punjab  
**Training Duration:** Four Weeks (20 Working Days)  
**Project Title:** Mutual Fund Analysis Dashboard Using Python and Power BI  
**Project Domain:** Data Analytics and Financial Analytics  

> **Note:** Dates and supervisor sign-off fields below are kept editable (`[DD-MM-YYYY]`) so they can be updated to match the student's actual verified training schedule and institutional attendance record.

---

## Week 1: Introduction and Dataset Collection

### Day 1
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 1 (Week 1)
- **Topic of the Day:** Project Introduction and Understanding Mutual Funds
- **Objective:** Understand the scope of the four-week industrial training project and core Indian mutual fund concepts (NAV, AUM, Expense Ratio, CAGR, SIP, Lumpsum, and SEBI risk categories).
- **Detailed Activities Performed:** Reviewed the training objectives and studied the structure of Indian mutual funds, including Equity, Debt, Hybrid, Solution Oriented, and Index schemes. Studied the reference repository (`niravtrivedi23/mutual-fund-analysis-Dashboard-Python-PowerBI`) to understand analytical workflow design.
- **Tools and Technologies Used:** Web documentation, SEBI fund categorisation guides, GitHub reference study, Markdown notes.
- **Practical Work Completed:** Drafted the project problem statement, module breakdown, and initial requirement checklist.
- **Output / Learning Outcome:** Clear understanding of mutual fund performance parameters and how financial indicators combine into a balanced screening framework.

### Day 2
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 2 (Week 1)
- **Topic of the Day:** Studying Python, Libraries, and Project Requirements
- **Objective:** Review Python modular programming and the data analytics stack (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `openpyxl`, `streamlit`).
- **Detailed Activities Performed:** Planned the repository folder hierarchy (`data/`, `src/`, `notebooks/`, `outputs/`, `powerbi/`, `tests/`, `reports/`), created `requirements.txt` and `.gitignore`, and defined centralized constants in `src/config.py`.
- **Tools and Technologies Used:** Python 3.x, VS Code / IDE, Git, `pip`, `requirements.txt`.
- **Practical Work Completed:** Created project skeleton, virtual environment setup guide, and `src/config.py`.
- **Output / Learning Outcome:** Established clean modular software architecture separating configuration, cleaning, analysis, ranking, and reporting.

### Day 3
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 3 (Week 1)
- **Topic of the Day:** Dataset Identification and Collection
- **Objective:** Identify required attributes for Indian mutual fund analysis and prepare the raw sample dataset (`sample_mutual_funds.csv`).
- **Detailed Activities Performed:** Defined the 19-column schema covering scheme ID, scheme name, AMC, fund type, category, sub-category, AUM, NAV, 1Y/3Y/5Y returns, expense ratio, risk level, fund age, rating, fund manager, minimum SIP/lumpsum, and SIP 3Y XIRR. Created a clearly labelled synthetic sample dataset (`65` raw rows including intentional noise for preprocessing validation).
- **Tools and Technologies Used:** CSV schema design, Python/PowerShell data scripting, Excel.
- **Practical Work Completed:** Generated `data/raw/sample_mutual_funds.csv` with realistic synthetic distributions and documented its synthetic nature.
- **Output / Learning Outcome:** Ready-to-process raw dataset supporting all required Power BI slicers and analytical modules without misrepresenting synthetic data as live market data.

### Day 4
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 4 (Week 1)
- **Topic of the Day:** Understanding Dataset Columns and Data Types
- **Objective:** Inspect column data types, units (INR Crores, percentages, years), and formatting anomalies across the raw dataset.
- **Detailed Activities Performed:** Implemented `load_dataset()` in `src/data_cleaning.py` supporting both CSV and Excel inputs with file validation and exception handling. Examined string-encoded numbers (`"Rs. ..."`, `"16.4%"`), inconsistent category casing, and missing field patterns.
- **Tools and Technologies Used:** Python, Pandas, `pathlib`.
- **Practical Work Completed:** Built schema loader and initial column-type profiling logic.
- **Output / Learning Outcome:** Identified all type-conversion rules required before quantitative computations can run safely.

### Day 5
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 5 (Week 1)
- **Topic of the Day:** Data Exploration and Identification of Data-Quality Problems
- **Objective:** Audit raw dataset dimensions, missing values, duplicates, and out-of-range financial entries.
- **Detailed Activities Performed:** Built `inspect_data_quality()` to count row/column dimensions, exact and case-insensitive scheme duplicates, missing values per column, and invalid negative values (such as negative NAV or expense ratios).
- **Tools and Technologies Used:** Python, Pandas, Jupyter Notebook (`notebooks/mutual_fund_analysis.ipynb`).
- **Practical Work Completed:** Generated pre-cleaning diagnostic metrics (`65` raw rows, `3` duplicate entries, `2` invalid negative records, and `4` missing numeric cells).
- **Output / Learning Outcome:** Documented a complete data-quality audit baseline for Week 2 cleaning tasks.

---

## Week 2: Data Cleaning and Analysis

### Day 6
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 6 (Week 2)
- **Topic of the Day:** Handling Missing Values
- **Objective:** Design and implement statistically sound imputation rules for missing numerical and categorical fields.
- **Detailed Activities Performed:** Implemented category-median imputation (with global-median fallback) for `return_1yr`, `return_5yr`, and `fund_rating`, and safe default labels (`"Unknown AMC"`, `"Not Disclosed"`) for optional text columns.
- **Tools and Technologies Used:** Python, Pandas, NumPy.
- **Practical Work Completed:** Updated `clean_mutual_fund_data()` in `src/data_cleaning.py` with missing-value tracking.
- **Output / Learning Outcome:** Zero remaining null values in the cleaned dataset while preserving category-level distributions.

### Day 7
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 7 (Week 2)
- **Topic of the Day:** Removing Duplicate Records and Correcting Data Types
- **Objective:** Eliminate duplicate records, drop invalid rows, standardize category names, detect IQR outliers, and export `cleaned_mutual_funds.csv`.
- **Detailed Activities Performed:** Built `_parse_numeric_value()`, `_standardize_text()`, and `detect_iqr_outliers()`. Removed 3 duplicate entries and 2 invalid records, standardized aliases (`"small-cap"` -> `"Small Cap"`, `"mod high"` -> `"Moderately High"`), mapped `risk_score` (`1–6`), and saved `data/cleaned/cleaned_mutual_funds.csv`.
- **Tools and Technologies Used:** Python, Regular Expressions (`re`), Pandas, NumPy.
- **Practical Work Completed:** Completed Module 2 (`src/data_cleaning.py`) producing `60` validated scheme records.
- **Output / Learning Outcome:** Clean, strongly typed dataset ready for statistical analysis and machine-learning normalization.

### Day 8
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 8 (Week 2)
- **Topic of the Day:** Performing Statistical Analysis
- **Objective:** Compute descriptive statistics (mean, median, mode, min, max, standard deviation), grouped aggregations, and Pearson correlations.
- **Detailed Activities Performed:** Implemented `compute_descriptive_statistics()`, `compute_grouped_summaries()`, `compute_correlation_matrix()`, and `run_eda_summary()` in `src/eda_analysis.py`. Generated `outputs/analytical_summary.json`.
- **Tools and Technologies Used:** Python, Pandas, NumPy, JSON.
- **Practical Work Completed:** Completed statistical profiling across Fund Type, Category, Risk Level, AMC, and Fund Manager.
- **Output / Learning Outcome:** Quantified key dataset benchmarks (Total AUM, average 1Y/3Y/5Y returns, average expense ratio, and inter-metric correlations).

### Day 9
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 9 (Week 2)
- **Topic of the Day:** Exploratory Data Analysis and Graph Generation
- **Objective:** Visualize distributions, risk-return patterns, AMC concentration, and expense ratios using clear charts.
- **Detailed Activities Performed:** Built `src/visualization.py` using Matplotlib and Seaborn to generate category bar plots, return density curves, expense-vs-return scatter plots, AUM by fund type, risk boxplots, AMC rankings, and correlation heatmaps.
- **Tools and Technologies Used:** Python, Matplotlib, Seaborn, `.NET System.Drawing` chart renderer.
- **Practical Work Completed:** Generated analytical visual assets saved under `outputs/charts/`.
- **Output / Learning Outcome:** Clear visual interpretation of return dispersion, cost efficiency, and category distribution.

### Day 10
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 10 (Week 2)
- **Topic of the Day:** Data Normalization Using Scikit-learn
- **Objective:** Apply `MinMaxScaler` to bring heterogeneous financial metrics onto a uniform `[0, 1]` scale.
- **Detailed Activities Performed:** Studied feature-scaling behaviour on skewed financial variables (returns, expense ratio, fund age, and risk score). Implemented `_scale_series()` with zero-variance protection in `src/fund_ranking.py`.
- **Tools and Technologies Used:** Python, Scikit-learn (`MinMaxScaler`), NumPy.
- **Practical Work Completed:** Verified normalized columns (`norm_return_3yr`, `norm_consistency_1yr`, `norm_expense_efficiency`, `norm_fund_age`, `norm_risk_moderation`).
- **Output / Learning Outcome:** Uniform `[0, 1]` feature vectors preventing large-magnitude fields from dominating smaller percentage metrics.

---

## Week 3: Fund Ranking and Dashboard

### Day 11
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 11 (Week 3)
- **Topic of the Day:** Developing the Fund-Scoring Methodology
- **Objective:** Design a transparent, weighted multi-factor scoring formula with clear assumptions and academic disclaimers.
- **Detailed Activities Performed:** Defined the 5-factor formula: 35% 3-Year Return, 20% 1-Year Return Consistency (`1 / (1 + |1Y - 3Y|)`), 20% Expense Ratio Efficiency (`1 - norm_ER`), 15% Fund Age, and 10% Risk Moderation (`1 - norm_risk_score`), scaled to `0–100`. Documented assumptions and limitations.
- **Tools and Technologies Used:** Python, Pandas, Scikit-learn, Mathematical modelling.
- **Practical Work Completed:** Implemented and documented `normalize_and_rank_funds()` in `src/fund_ranking.py`.
- **Output / Learning Outcome:** Explainable quantitative scoring framework that avoids black-box ranking and investment recommendations.

### Day 12
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 12 (Week 3)
- **Topic of the Day:** Identifying and Ranking the Top 30 Funds
- **Objective:** Apply the scoring formula across all cleaned schemes, break ties deterministically, and extract the Top 30 list.
- **Detailed Activities Performed:** Executed ranking sorted by `composite_score` (descending), `return_3yr` (descending), and `expense_ratio` (ascending). Saved `data/processed/processed_mutual_funds.csv` and generated the Top 15 bar chart.
- **Tools and Technologies Used:** Python, Pandas, Scikit-learn.
- **Practical Work Completed:** Produced `overall_rank` `1–60` and extracted the Top 30 schemes table.
- **Output / Learning Outcome:** Verified Top 30 dataset demonstrating balanced return, expense, age, and risk moderation scores.

### Day 13
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 13 (Week 3)
- **Topic of the Day:** Exporting Processed Results to Excel
- **Objective:** Package raw, cleaned, processed, Top 30, and summary tables into formatted multi-sheet Excel workbooks.
- **Detailed Activities Performed:** Developed `src/excel_exporter.py` using `openpyxl` styling (navy header fill, frozen top row, auto-filter, column sizing) and generated `outputs/top_30_mutual_funds.xlsx` and `outputs/mutual_fund_analysis_workbook.xlsx`.
- **Tools and Technologies Used:** Python, `openpyxl`, Microsoft Excel OpenXML format.
- **Practical Work Completed:** Exported and verified multi-worksheet Excel deliverables.
- **Output / Learning Outcome:** Clean, BI-ready Excel workbooks structured for direct import into Power BI Desktop.

### Day 14
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 14 (Week 3)
- **Topic of the Day:** Importing Processed Data into Power BI
- **Objective:** Define Power Query data-type rules, star-schema relationships, and DAX measure architecture for Power BI.
- **Detailed Activities Performed:** Authored `powerbi/POWER_BI_GUIDE.md` and `powerbi/dax_measures.dax` detailing Excel workbook import steps, `Processed_Dataset` relationships with summary tables, and 14 core DAX measures.
- **Tools and Technologies Used:** Power BI modeling concepts, DAX, Power Query, Markdown.
- **Practical Work Completed:** Complete Power BI data model specification and `.dax` script file.
- **Output / Learning Outcome:** Reproducible Power BI import and modeling blueprint ready for Power BI Desktop execution.

### Day 15
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 15 (Week 3)
- **Topic of the Day:** Creating KPIs, Charts, and Dashboard Filters
- **Objective:** Design the executive KPI strip, six interactive slicers, and primary comparison visuals.
- **Detailed Activities Performed:** Specified the 5 KPI cards (Total Schemes, Total AUM, Avg 1Y Return, Avg 3Y Return, Avg Expense Ratio), 6 slicers (Fund Type, Category, Sub-Category, AMC Name, Risk Level, Fund Rating), and built the Streamlit interactive dashboard (`src/dashboard_app.py`, `app.py`).
- **Tools and Technologies Used:** Power BI visual design, Streamlit, Python.
- **Practical Work Completed:** Implemented `src/dashboard_app.py` and rendered `screenshots/powerbi_dashboard_preview.png`.
- **Output / Learning Outcome:** Interactive analytical dashboard interface with working filter controls and KPI calculations.

---

## Week 4: Testing and Documentation

### Day 16
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 16 (Week 4)
- **Topic of the Day:** Creating Additional Dashboard Visuals
- **Objective:** Add AMC-wise performance, expense ratio scatter comparison, SIP vs Lumpsum comparison, and Fund Manager views.
- **Detailed Activities Performed:** Added Page 2 Power BI visual configurations in `POWER_BI_GUIDE.md`, implemented SIP (`sip_3yr_xirr`) vs Lumpsum (`return_3yr`) comparison charts, and updated Streamlit dashboard views.
- **Tools and Technologies Used:** Power BI visual specifications, Streamlit, Charting tools.
- **Practical Work Completed:** Completed multi-page dashboard design and SIP vs Lumpsum chart generation.
- **Output / Learning Outcome:** Comprehensive multi-perspective dashboard covering fund cost, risk, AMC, manager, and investment mode.

### Day 17
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 17 (Week 4)
- **Topic of the Day:** Testing and Validating Project Results
- **Objective:** Build automated unit and integration tests covering ingestion, cleaning, normalization, ranking, Excel export, and error handling.
- **Detailed Activities Performed:** Authored `tests/test_pipeline.py` using `pytest` covering 7 core test cases (missing file, bad extension, deduplication/imputation, ranking bounds, invalid weights, Excel export, and IQR outlier detection). Verified data transformations against sample dataset outputs.
- **Tools and Technologies Used:** Python, `pytest`, PowerShell verification scripts.
- **Practical Work Completed:** Created `tests/test_pipeline.py` and documented expected vs actual test results in the training report.
- **Output / Learning Outcome:** Verified boundary conditions, exception handling, and deterministic ranking math.

### Day 18
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 18 (Week 4)
- **Topic of the Day:** Improving the Interface and Correcting Errors
- **Objective:** Refactor code quality, remove unused imports, tighten validation, and refine dashboard/chart readability.
- **Detailed Activities Performed:** Audited `src/` modules for unused imports (removed unused `plotly` reference in `src/dashboard_app.py`), added tie-breaker sorting in `fund_ranking.py`, and improved chart axis labels and number formatting.
- **Tools and Technologies Used:** Python code review, CLI argument parsing (`argparse`).
- **Practical Work Completed:** Polished `main.py` CLI pipeline and Streamlit sidebar filtering edge cases (empty filter warning).
- **Output / Learning Outcome:** Cleaner, more resilient codebase free of dead imports and unhandled empty-filter states.

### Day 19
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 19 (Week 4)
- **Topic of the Day:** GitHub Documentation and Final Project Integration
- **Objective:** Finalize repository structure, `README.md`, `LICENSE`, architecture/ER/Gantt diagrams, and 20-day Git commit plan.
- **Detailed Activities Performed:** Authored complete `README.md` with attribution to the reference repository, generated System Architecture, Flowchart, ER Diagram, and Gantt Chart PNGs, and compiled `daily-diary/GIT_DAILY_WORKFLOW.md`.
- **Tools and Technologies Used:** Git, GitHub Markdown, Diagram rendering tools.
- **Practical Work Completed:** Repository documentation, diagrams, and Git workflow documentation finalized.
- **Output / Learning Outcome:** Submission-ready, well-documented GitHub repository structure.

### Day 20
- **Date:** `[DD-MM-YYYY]`
- **Day Number:** Day 20 (Week 4)
- **Topic of the Day:** Final Testing, Project Demonstration, and Report Preparation
- **Objective:** Compile the GNDEC industrial training report in DOCX and PDF formats, verify all deliverables, and package the final ZIP archive.
- **Detailed Activities Performed:** Assembled the GNDEC-formatted training report covering Front Matter, Chapters 1–6, References, Appendix (source code), and Annexures I–III; verified formatting (Times New Roman, 12 pt, double spacing, A4 margins) and created the final project ZIP archive.
- **Tools and Technologies Used:** OpenXML `.docx` generator, Microsoft Edge PDF export, ZIP archiver.
- **Practical Work Completed:** Finalized `reports/` DOCX & PDF deliverables and packaged the complete project archive.
- **Output / Learning Outcome:** Complete, verified academic and technical deliverable package ready for evaluation.
