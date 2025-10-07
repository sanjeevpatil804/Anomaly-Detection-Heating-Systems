# 🔍 DBSCAN-Based Anomaly Detection in Heating Data

## 📘 Project Overview
This script implements an **unsupervised anomaly detection pipeline** for heating system data using **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**.  
It identifies abnormal temperature or flow readings that deviate from expected patterns and returns the detected anomaly periods in a clear, time-based summary.

## ⚙️ Methodology

### 1️⃣ Data Preprocessing
- Converts the `timestamp` column to a proper datetime format and sorts the records chronologically.  
- Removes non-informative or NaN-heavy columns such as `stddev_v`.  
- Selects relevant numeric features (`avg`, `min_v`, `max_v`) for modeling.  
- Standardizes feature values with `StandardScaler` for balanced distance calculations.  

### 2️⃣ Model
- Uses **DBSCAN** with parameters `eps=0.5` and `min_samples=5`.  
- These values define the neighborhood radius and minimum points required to form a dense cluster.  
- DBSCAN naturally isolates sparse or irregular points as anomalies (`label = -1`).  

### 3️⃣ Post-Processing
- Marks all records labeled `-1` as anomalies.  
- Groups consecutive anomalies into **periods**, based on the median time difference between readings.  
- Outputs the anomaly periods in a structured dictionary format:  

```python
{
  "Period 1": ["Monday", "00:15:00", "Monday", "01:45:00"],
  "Period 2": ["Tuesday", "11:30:00", "Tuesday", "12:00:00"]
}
```

## 🧩 Example Usage

```python
import pandas as pd

# Load your dataset
df = pd.read_csv("heating_data.csv")

# Detect anomalies
anomalies = find_anomaly(df)

# View output
print(anomalies)
```

## 🧰 Tools and Libraries
| Category | Tools |
|-----------|--------|
| **Language** | Python 3.9 |
| **Libraries** | pandas · scikit-learn |
| **Algorithm** | DBSCAN (unsupervised clustering) |

## 📈 Key Insights
- DBSCAN efficiently separates normal vs. abnormal readings without requiring labeled data.  
- Feature standardization ensures equal contribution of all temperature and flow metrics.  
- The algorithm adapts to varying density patterns, making it suitable for day-night or seasonal heating variations.  
- Detected anomaly intervals can be easily integrated into monitoring dashboards or alert systems.  

## 👨‍💻 Author
**Sanjeev Anant Patil**  
📧 [sanjeevpatil804@aol.com](mailto:sanjeevpatil804@aol.com)  
🌐 [linkedin.com/in/sanjeevpatil804](https://linkedin.com/in/sanjeevpatil804)  
💻 [github.com/sanjeevpatil804](https://github.com/sanjeevpatil804)
