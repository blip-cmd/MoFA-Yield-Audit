# 🕹️ MoFA Yield Audit: Leveling Up the Harvest

> **Strategic Analysis:** Improving Ghana's agricultural output through detailed data analysis, finding investment hotspots, and using AI tools for areas that need help.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0)

---

## 🚀 The Mission

**MoFA Yield Audit** uses raw yield data from the **Ministry of Food and Agriculture (MoFA) Ghana** to find great investment opportunities. By using **statistical analysis** and **T-Tests**, this project finds "Investment-Ready" crops that grow much faster than the national average. It also identifies areas that need immediate technological support (AI-driven tools) to stabilize their harvest.

## 💡 Strategic Insights (2023 Audit)

Based on the [Investment Analysis](investment-ready.ipynb), we found several key points:

- **🔥 Investment Hotspots:** **Onion** and **Tomato** are high-growth outliers. Their 5-year growth rates are over 100%, which is statistically much better than the national average.
- **🛡️ Stable Performers:** **Plantain** and **Cassava** are the most stable crops with the lowest risk. They provide a safe foundation for the agricultural sector.
- **🎯 Actionable Targets:** Crops with high growth but high risk are flagged for AI support. This helps stabilize their harvest without losing growth.

## 📊 Methodology

- **Statistical Tests:** We use a One-sample T-test to confirm "Very High Growth" compared to the national average.
- **Risk Analysis (CV):** We measure how stable each crop is over 5 years (2019-2023).
- **Growth vs. Risk Map:** A strategy to group crops based on how ready they are for investment.
- **Data Source:** MoFA SRID 2023 (Statistics, Research and Information Directorate).

## 🛠️ Repository Map

- **[investment-ready.ipynb](investment-ready.ipynb):** The main analysis file. It contains data cleaning, statistical tests, and professional charts.
- **[yield.csv](yield.csv):** The source data. It includes 5 years of crop yield data (2019-2023) from Ghana.

## 🏷️ Topics

`data-science` `agriculture` `ghana` `statistics` `investment-analysis` `yield-optimization`

---

### Data Source

Official yield statistics provided by the [MoFA SRID Portal](https://srid.mofa.gov.gh/node/31).

### 👨‍💻 Author

**Ryan Nii Akwei Brown**  
_"Working with data consistently improves recall, strengthens active learning, and keeps technical skills sharp."_

### 📄 License

This project is licensed under the **GNU GPL v3 (Copyleft)** License.

---

> **⌛ The "Aesthetic Ratio" Log:** 
> It took 60 minutes to find the data and solve the statistical mysteries of Ghana's harvest... and exactly 60 more minutes to make the README and Notebook look this professional. Perfectly balanced, as all things should be. ⚖️
