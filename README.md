# Capstone: Python Data Wrangling & Analysis

This project demonstrates **Python fundamentals** using real-world data cleaning and analysis tasks.  
It was completed as a capstone to practice core **NumPy** and **Pandas** skills, covering everything from data creation to transformation and aggregation.

---

## 📋 Project Overview
The project simulates a scenario where a company manages multiple projects and employees.  
Three different datasets (Employee, Seniority Level, Project) were combined and analyzed to uncover insights such as project costs, employee designations, and performance-based promotions/demotions.

---

## 🗂️ Datasets
The capstone uses three small but interrelated tables:

1. **Employee Data**  
   - `id`, `name`, `gender`, `city`, `age`
2. **Seniority Level Data**  
   - `id`, `designation_level`
  3. **Project Data**  
   - `id`, `project_cost`, `status`

These were initially created as Pandas DataFrames and saved as separate `.csv` files.

---

## 🏁 Key Tasks & Implementation
| Task | Description | Techniques Used |
|------|-------------|------------------|
| **1** | Create three DataFrames and save them as `.csv` files | `pandas.DataFrame`, `to_csv` |
| **2** | Handle missing `project_cost` values using a **running average** | `for` loops, conditional logic |
| **3** | Split `name` column into **First Name** and **Last Name** | `str.split`, `drop` |
| **4** | Join all three DataFrames into a single **Final DataFrame** | `merge`, multi-key joins |
| **5** | Add a **bonus** column (5% of project cost) for finished projects | `apply`, `numpy.where` |
| **6** | **Demote** designation level by 1 for failed projects and remove employees with level > 4 | conditional updates |
| **7** | Add **Mr./Mrs.** prefix to first names and drop gender column | `apply`, `drop` |
| **8** | **Promote** employees with age > 29 by 1 level | `np.where`, conditional indexing |
| **9** | Calculate **total project cost** per employee | `groupby`, `agg`, `sum` |
| **10** | Filter employees whose city name contains letter **“o”** | `str.contains` |

---

## 💡 Skills Demonstrated
- Data Cleaning: handling missing values, column transformations.
- Data Integration: joining multiple tables into a unified dataset.
- Conditional Logic: promotions, demotions, and bonus calculations.
- Aggregations: computing project cost totals and custom groupings.
- Pandas & NumPy functions for efficient data manipulation.

## 🔧 Tech Stack
- **Python 3**
- **Pandas**
- **NumPy**
- Jupyter Notebook (`.ipynb`)
