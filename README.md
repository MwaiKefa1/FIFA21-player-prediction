# ⚽ FIFA 21 Data Cleaning & Analysis Pipeline

### 🎯 Project Overview
This project transforms a notoriously "dirty" scraped dataset of 18,000+ FIFA 21 players into a clean, analysis-ready master file.

### 🧹 The "Serious" Cleaning Challenges
- **Mixed Units:** Standardized `Height` (cm/inches) and `Weight` (kg/lbs) into uniform metric integers.
- **Currency Conversion:** Parsed financial strings (e.g., €110.5M) into pure numerical floats for `Value`, `Wage`, and `Release Clause`.
- **String Sanitation:** Removed newline characters (`\n`) from `Club` names and sanitized special characters (★) from rating columns.
- **Feature Engineering:** Extracted `Contract Start`, `End`, and `Status` from messy text blocks.

### 📊 Key Insights
- **Age Peak:** Player value tends to peak between ages **24-29**.
- **The Elite Gap:** Market value follows an exponential curve after an **85 OVA** rating.
- **Loyalty:** Identified long-term "Club Legends" using cleaned `Joined` date data.

### 🧰 Tech Stack
- **Python / Pandas** (Data Wrangling)
- **Matplotlib / Seaborn** (EDA & Visualization)
- **Regex** (Pattern Matching)