# Air Pollution Analysis: A Study of Air Quality Patterns in India Using KNIME and Power BI

**Institution:** K.R. Mangalam University, Gurugram (School of Engineering and Technology)  
**Program:** Master of Computer Applications (MCA) – Semester I  
**Course:** Data Analysis with Power BI & KNIME  

## 📌 Project Overview
This project analyses the Global Air Pollution dataset (`23,463` records across `175` countries, `12` columns) with a focused study on **India (`2,488` records)**[cite: 17]. Data ingestion, cleaning, outlier detection, statistical profiling, and correlation analysis were performed using **KNIME Analytics Platform**, followed by an interactive **Power BI** dashboard to visualize global and Indian air quality patterns[cite: 17].

## 🛠️ Tools & KNIME Workflow Nodes Used
- **Data Ingestion & Export:** `CSV Reader`, `CSV Writer`[cite: 17]
- **Data Cleaning & Preprocessing:** `Missing Value`, `Duplicate Row Filter`, `String Manipulation`, `Row Filter`, `Numeric Outliers` (IQR rule)[cite: 17]
- **Statistical & Correlation Analysis:** `Statistics`, `GroupBy`, `Sorter`, `Linear Correlation`[cite: 17]
- **Visualizations:** KNIME Interactive Charts (`Pie Chart`, `Histogram`, `Bar Chart`, `Scatter Plot`, `Heatmap`) & **Microsoft Power BI**[cite: 17]
- **AI-Assisted Exploration:** KNIME `Data Explorer` & `K-AI` Assistant[cite: 17]

## 📊 Key Findings (India Subset – 2,488 Records)
- **Overall AQI:** Mean AQI is **152.96** and Median is **153** (range: `21` to `500`), placing typical records in the *Unhealthy* category[cite: 17].
- **Category Breakdown:** *Unhealthy* accounts for **44.3%** (`1,101` records), *Moderate* **23.5%** (`585`), *Unhealthy for Sensitive Groups* **15.4%** (`383`), while only **5.2%** (`130`) fall under *Good*[cite: 17].
- **Dominant Pollutant:** **PM2.5** shows a **0.99** Pearson correlation with overall AQI, confirming it as the primary driver of air pollution in India[cite: 17].

## 👥 Group Members
| S. No. | Student Name | Roll Number |
| :--- | :--- | :--- |
| 1 | Shivam Patel | `2601560025` |
| 2 | Uplaksha Rai | `2601560026` |
| 3 | Rishabh Singh | `2601560027` |
| 4 | Saurabh Singh | `2601560028` |

## 📂 Repository Contents
- `PBL_Final_Report_KRMangalam_MCA_KNIME-v2.docx` – Complete Capstone / PBL Project Report[cite: 17]
- `Front_Page_KRMU_Air_Pollution_Analysis.docx` – Formatted Cover Page[cite: 27]
