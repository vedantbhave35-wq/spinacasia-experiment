# SPINACASIA: Statistical Analysis of Spinach & Colocasia Growth

A full statistical study of the growth of **spinach (palak)** and **colocasia (aaloo)** under different cultivation conditions, using **designed experiments, ANOVA, EDA, classification models, time series, and ARIMA**.  
The project was carried out as part of the **B.Sc. Statistics** programme at MES Abasaheb Garware College, Pune (Autonomous). :contentReference[oaicite:0]{index=0}

---

## 🌱 Project Motivation

Agriculture is a backbone of the Indian economy and a natural playground for applied statistics.  
In this project, we wanted to:

- Study how **cultivation factors** affect yield of two important leafy crops.
- See how **statistical design of experiments (DoE)** can guide better farming decisions.
- Practice **real data collection**, analysis, modelling, and interpretation — not just theory.

We focused on two crops:

- **Spinach** – nutrient-dense, low-calorie, rich in fibre, vitamins and antioxidants.
- **Colocasia** – rich in carbohydrates and micronutrients, useful for weight management and immunity.

---

## 🧪 Experiment Design

We used a **2³ full factorial design** with the following factors:

- **Fertilizer type (Factor A)**
  - Level 0: Organic (e.g., cow dung & leaf compost)  
  - Level 1: Inorganic (NPK 19-19-19)

- **Sowing depth (Factor B)**
  - Level 0: 1 inch  
  - Level 1: 3 inches

- **Water intake (Factor C)**
  - Level 0: 1 litre per day  
  - Level 1: 2 litres per day

This gives **8 treatment combinations**:  
`A0B0C0, A0B1C0, A0B0C1, A0B1C1, A1B0C0, A1B1C0, A1B0C1, A1B1C1`.

For each combination, we:

- Grew **spinach** and **colocasia** in labelled grow-bags.
- Kept **soil type and environment** as similar as possible.
- Recorded, on alternate days:
  - **Average plant height (cm)**
  - **Average leaf length (cm)**
  - **Days since sowing**

---

## 📊 Data & Variables

For each crop and treatment, the dataset includes:

- `day` – days since sowing
- `fertilizer` – organic / inorganic
- `depth` – 1 inch / 3 inch
- `water` – 1 L / 2 L
- `avg_height` – average plant height (cm)
- `avg_leaf_length` – average leaf length (cm)
- (Optionally) derived variables/labels for classification

Raw data was first managed in **Excel** and analysed in **R**. :contentReference[oaicite:1]{index=1}

---

## 📐 Statistical Methods Used

### 1. ANOVA (2³ Factorial Design)

- Full **factorial ANOVA model** with:
  - Main effects: A, B, C
  - Two-way interactions: AB, AC, BC
  - Three-way interaction: ABC
  - Block/replicate effect
- Checked **normality** (Shapiro–Wilk test).
- Used F-tests to determine which factors and interactions are significant.

### 2. Exploratory Data Analysis (EDA)

- **Interaction plots**:
  - Fertilizer × Depth
  - Fertilizer × Water
  - Depth × Water
  - Separate plots for spinach and colocasia.
- **Bubble plots**:
  - X-axis: Days  
  - Y-axis: Average height  
  - Bubble size: Average leaf length  
  - Visualises joint behaviour of growth over time.

### 3. Comparison of Classifiers

For methodology prediction (e.g., classifying cultivation strategy), we compared:

- K-Nearest Neighbours (KNN)
- Decision Tree
- Naive Bayes
- Logistic Regression

For both spinach and colocasia, **logistic regression** achieved the best accuracy among the models evaluated. :contentReference[oaicite:2]{index=2}

### 4. Time Series Analysis

- Built **time series of plant height** for each treatment combination.
- Visualised growth trajectories over time for both crops.
- Compared organic vs inorganic performance visually.

### 5. ARIMA Modelling

- Fitted **ARIMA models** on leaf-length series for each treatment:
  - e.g. ARIMA(0,1,0), ARIMA(1,1,0), ARIMA(0,2,1), etc.
- Generated short-term forecasts of leaf length for future days.
- Used this to understand projected behaviour of each combination. :contentReference[oaicite:3]{index=3}

---

## 🧾 Key Findings (Short Summary)

### Colocasia

- The **best overall growth (height + leaf size)** was observed for:
  - **Inorganic fertilizer**
  - **3 inch depth**
  - **2 L water**  
- Organic methods showed growth, but **inorganic** gave **faster and taller growth** for colocasia.
- Plant height and leaf length were **strongly correlated** across combinations.

### Spinach

- The **best overall growth and leaf size** was observed for:
  - **Organic fertilizer**
  - **1 inch depth**
  - **2 L water**
- For spinach, **organic** performed better than inorganic in the best setting.
- Plant height and leaf length were again **highly correlated**, and at harvest time they were often numerically close.



