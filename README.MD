# Recruitment Operations Data Analysis

## 📌 Project Overview
This project provides an in-depth analysis of our Talent Acquisition (TA) operations to uncover inefficiencies, identify successful hiring patterns, and deliver actionable recommendations. The goal is to optimize the recruitment funnel, improve time-to-fill for critical roles, and evaluate the ROI of various sourcing channels.
*please note synthetic data has been used in this project*

## 🎯 Business Problems Addressed
1.  **Sourcing Channel Effectiveness:** Evaluating which channels yield the highest quality candidates and fastest time-to-hire.
2.  **Funnel Bottleneck Analysis:** Identifying where delays occur, particularly for high-demand Engineering roles.
3.  **Rejection Reason Analysis:** Understanding why candidates are rejected to refine job descriptions and screening processes.
4.  **Offer Acceptance and Compensation:** Analyzing offer decline reasons to address potential compensation misalignment.

## 📊 Dashboards & Visualizations

### 1. Recruitment Funnel & Sourcing Performance

![Recruitment Funnel Dashboard](Asset/Dashboard.png)

### 2. Time-to-Fill & Bottleneck Analysis

![Time-to-Fill Chart](Asset/bottleneck_chart.png)

### 3. Rejection & Offer Analysis

![Rejection Analysis Chart](Asset/rejection_chart.png)

## 💡 Key Insights & Strategic Recommendations

*   **Sourcing:** Referrals and the Company Website offer the highest conversion rates, while Agencies contribute to the longest average time-to-fill.
    *   *Recommendation:* Prioritize investment in high-conversion channels and audit agency partnerships.
*   **Bottlenecks:** Significant delays occur in the screening and interview scheduling phases for Engineering roles.
    *   *Recommendation:* Streamline technical screening with automated assessments and expand the pool of trained technical interviewers.
*   **Rejections:** "Lack of Technical Skills" and "Experience Mismatch" are the top reasons for rejection across the board.
    *   *Recommendation:* Revamp job descriptions for clarity and introduce standardized knock-out questions during initial screening.
*   **Offer Declines:** Strong candidates, especially Software Engineers and Project Managers, frequently decline offers due to unmet salary expectations.
    *   *Recommendation:* Conduct immediate compensation reviews for targeted roles and move salary discussions to the initial screening call.

## 🛠️ Technical Implementation
*   **Python:** Used for data cleaning, preprocessing, feature engineering, and exploratory data analysis (EDA).
*   **Libraries:** `pandas` for data manipulation, `matplotlib` and `seaborn` (with custom themes) for visualizations.
*   **Power BI:** Utilized for building interactive BI dashboards.

## 📁 Repository Structure
*   `data/`: Contains the raw dataset (`recruitment_ops_dataset.csv`).
*   `Asset/`: Contains static asset of the project.
*   `analysis.ipynb`: Jupyter Notebook containing the full Python analysis, data cleaning, and visualization code.
*   `business_case.md`: Detailed breakdown of the business problems and project objectives.
*   `insights.md`: Comprehensive narrative of findings and strategic recommendations.
*   `report.md`: Project evaluation report.
*   `Prompt.md`: Initial project instructions.

## 🚀 How to Run
1. Clone this repository.
2. Ensure you have Python installed along with the required libraries (`pandas`, `matplotlib`, `seaborn`, `jupyter`).
3. Open `analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Run the cells sequentially to reproduce the analysis.
5. Open `TA Dashboard` to view power BI dashboard.

## 📬 Contact / About Me

* **Name:** Jecab Ramesh Yadav
* **LinkedIn:** www.linkedin.com/in/jecab-yadav

