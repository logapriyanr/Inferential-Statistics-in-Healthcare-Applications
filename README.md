# Inferential-Statistics-in-Healthcare-Applications

This repository contains the code and analysis for a case study on inferential statistics and predictive analytics. The project focuses on performing hypothesis tests on a healthcare dataset to investigate key factors influencing the onset of diabetes.

### The primary objectives were to:
- Determine if selected health metrics deviate from established medical standards.
- Compare health metrics between different patient groups.
- Analyze variations in health metrics across distinct age demographics.
The analysis was performed using Python, leveraging the pandas, scipy.stats, and statsmodels libraries. The dataset used is health care diabetes.csv.

### Files in this Repository
- ispa_casestudy_hypothesis_testing.py: A Python script containing the complete code for data loading, cleaning, and performing the three hypothesis tests.
- ISPA_Casestudy_Hypothesis_Testing.ipynb: A Jupyter Notebook version of the analysis, including code, outputs, and descriptive markdown.
- ISPA Case Study 144.pdf: A formal report of the case study, detailing the abstract, introduction, methods, results, discussion, and conclusion.

### Hypothesis Tests Performed
1. One-Sample Hypothesis Test
This test was conducted to determine if the mean BloodPressure of the patient population is significantly different from a reference value of 75 mmHg.

Hypotheses:

- H_0: The mean blood pressure of the population is equal to 75 mmHg.
- H_1: The mean blood pressure of the population is not equal to 75 mmHg.
- Result: The analysis yielded a p-value of 0.0000, which is less than the significance level of 0.05.
- Conclusion: We reject the null hypothesis. The mean blood pressure of the patient population is significantly different from 75 mmHg.

2. Two-Sample Hypothesis Test
This test compared the mean BMI between individuals with a diabetes outcome (Outcome = 1) and those without (Outcome = 0).

Hypotheses:

- H_0: The mean BMI is the same for both diabetic and non-diabetic groups.
- H_1: The mean BMI is different between the two groups.
- Result: The analysis yielded a p-value of 0.0000, which is less than the significance level of 0.05.
- Conclusion: We reject the null hypothesis. There is a significant difference in mean BMI between the two groups.

3. One-Way ANOVA & Post-Hoc Test
This test was performed to check for significant differences in mean Glucose levels across three age groups: 'young', 'middle-aged', and 'senior'.

Hypotheses:

- H_0: The mean glucose levels are the same across all age groups.
- H_1: At least one of the age groups has a different mean glucose level.
- Result: The ANOVA test yielded a p-value of 0.0000. Since this was significant, a Tukey's HSD post-hoc test was performed.
- Conclusion: The post-hoc test results confirmed that the mean glucose levels of all three age groups are significantly different from each other.
