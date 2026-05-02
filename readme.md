# Beijing Housing Market Analysis

The present project analyzes **a real-world dataset of housing trades in Beijing**. The dataset contains property characteristics such as area, number of rooms, floors, renovation condition, elevator access, subway access, timing details of the trade, prices, and geographic coordinates.

Following the assignment requirements, the analysis is broken down into four distinct Jupyter Notebooks to ensure modularity and clarity:

## Project Structure

### 1. `1_EDA_and_Cleaning.ipynb`
**Exploratory Data Analysis and Cleaning:** 
This notebook handles the initial ingestion and sanitization of the raw dataset. Key tasks included dealing with missing values, dropping negligible rows with 'unknown' values (e.g., in building structures), and converting data types (such as transforming binary variables like `elevator` and `subway` into integers, and parsing `tradeTime` into datetime objects). We also conducted preliminary statistical summaries to understand the spread and skewness of continuous variables like `totalPrice`.

### 2. `2_Data_Visualization.ipynb`
**Comprehensive Data Visualization:**
This notebook visually explores the relationships between housing features and prices. We utilized static plots (correlation heatmaps, boxplots) and interactive visualizations (Plotly maps, 3D scatter plots, and bubble charts). This stage was crucial for visually identifying non-obvious patterns in the spatial and temporal distribution of Beijing real estate.

### 3. `3_Feature_Engineering.ipynb`
**Feature Engineering and Dimensionality Reduction:**
In this notebook, we created derived metrics to better capture the underlying market dynamics. New features included `Property_Age`, `Distance_to_Center` (using the Haversine formula based on coordinates), and a `Convenience_Score`. We also applied rigorous Feature Selection (using Random Forest feature importance and Mutual Information scoring to capture non-linear dependencies) and utilized Principal Component Analysis (PCA) to reduce dimensionality while retaining maximum dataset variance.

### 4. `4_Web_Scraping.ipynb`
**Web Scraping (Bonus):**
The last part is not related to the housing dataset and serves as a bonus, introductory task demonstrating general web scraping techniques and data collection methodologies.

---

## Key Findings and Conclusions

Throughout our exploratory analysis and feature engineering processes, several fascinating insights regarding the Beijing housing market emerged:

*   **The "Location Premium":** Our interactive spatial analyses confirmed that geographical location heavily outweighs property size in determining value. Even the smallest properties command top-tier prices (highest quantiles) if they are situated in highly desirable, central districts.
*   **The "Historic/Vintage Premium":** Contrary to the assumption that newer is always better, our analysis revealed a "historic premium." Houses constructed between 1950 and 1980 often fall into the highest price brackets. This is likely due to older constructions occupying the most prime, highly developed central locations with established infrastructure.
*   **Market Stratification by Convenience:** During our PCA dimensionality reduction, we discovered that discrete convenience factors (like elevator and subway access) create distinct "bands" or stratifications within the market. Removing these discrete features from the PCA revealed a smooth, underlying continuous price gradient driven primarily by size, age, and location.
*   **Feature Redundancy:** Through Mutual Information and correlation analyses, we found that highly specific variables (like individual room counts) often introduce multicollinearity without adding significant predictive power over aggregated metrics like total area or total rooms.
