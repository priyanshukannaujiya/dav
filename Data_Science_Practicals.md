# Data Science Practical Record File

---

## 1. **Title of Experiment**
Introduction to Data Analytics Libraries in Python

**Aim**
To import, understand, and perform basic operations using core data analytics libraries in Python.

**Theory**
Python relies on powerful external libraries for data analytics. **Pandas** is used for data manipulation and creating tables (DataFrames). **NumPy** provides support for fast mathematical operations and arrays. **Matplotlib** is used to create static, interactive, and animated visualizations in Python. Understanding these libraries is the first step in the data science pipeline.

**Dataset Used**
Small sample dataset representing Swiggy food delivery orders.

**Step-by-step Code with Comments**
```python
# Step 1: Import the required libraries
import pandas as pd      # Used for tabular data manipulation
import numpy as np       # Used for numerical calculations
import matplotlib.pyplot as plt # Used for data visualization

# Step 2: Create simple lists of data (Swiggy orders)
days = ['Monday', 'Tuesday', 'Wednesday']
total_orders = [150, 200, 310]

# Step 3: Convert the lists into a Pandas DataFrame (table format)
data = {'Day': days, 'Orders': total_orders}
df = pd.DataFrame(data)

# Step 4: Calculate the average orders using NumPy
mean_orders = np.mean(df['Orders'])

# Step 5: Print the table and the mean
print(df)
print("Average Orders:", mean_orders)
```

**Output Explanation**
The output displays a tabular format with two columns: 'Day' and 'Orders' representing the data perfectly. It also prints to the console the calculated average of the total orders (220.0).

**Conclusion**
We successfully imported Python libraries and used them to structure and perform basic numerical analysis on raw data.

**Applications**
- Cleaning and formatting raw user data from apps.
- Automating basic mathematical calculations on business metrics.

**Advantages**
- Fast execution speed.
- Very large, open-source community support.
- Short and readable syntax.

---

## 2. **Title of Experiment**
Introduction to Data Analytics Libraries in R

**Aim**
To import, understand, and use fundamental data analytics packages in the R programming language.

**Theory**
R uses specific packages to handle data. **dplyr** is the most popular package for data filtering, summarizing, and arrangement. **ggplot2** is an advanced package used for creating rich, declarative visualizations. These packages are part of the 'tidyverse', which is the standard toolkit for modern R programming.

**Dataset Used**
Small sample dataset representing a local Bank's daily customer visits.

**Step-by-step Code with Comments**
```R
# Step 1: Install and Load required libraries (Assume installed)
library(dplyr)    # For data manipulation
library(ggplot2)  # For data plotting

# Step 2: Create a simple data frame (Customer Visits)
days <- c("Mon", "Tue", "Wed", "Thu", "Fri")
visits <- c(45, 60, 55, 70, 85)
bank_data <- data.frame(days, visits)

# Step 3: Filter the data where visits are greater than 60 using dplyr
busy_days <- bank_data %>% filter(visits > 60)

# Step 4: Display the result
print("Filtered Data (Visits > 60):")
print(busy_days)
```

**Output Explanation**
The output shows a subset of the original `bank_data` where the days "Thu" and "Fri" are displayed because their visit counts (70 and 85) satisfy the condition of being greater than 60.

**Conclusion**
We successfully learned how to load R packages and utilize `dplyr` to functionally filter a dataset based on specific conditions.

**Applications**
- Summarizing massive datasets in healthcare.
- Filtering and segmenting customer databases in retail.

**Advantages**
- R is highly built for statistics.
- `dplyr` syntax is very intuitive and reads like English (using the %>% pipe).

---

## 3. **Title of Experiment**
Simple Linear Regression in Python and R

**Aim**
To implement a Simple Linear Regression model to predict a dependent variable based on a single independent variable.

**Theory**
Simple Linear Regression is a statistical method that allows us to summarize and study relationships between two continuous variables. It models the data by fitting a straight line ($Y = mX + c$) to the points, where $Y$ is the predicted value, $X$ is the input factor, $m$ is the slope, and $c$ is the intercept.

**Dataset Used**
Sample dataset of "E-commerce Advertising Spend vs. Sales Revenue".

**Step-by-step Code with Comments**

**Python Implementation:**
```python
# Import libraries
import pandas as pd
from sklearn.linear_model import LinearRegression

# 1. Provide the data (Ad Spend in thousands, Sales in thousands)
data = {'Ad_Spend': [10, 20, 30, 40, 50], 
        'Sales': [100, 200, 300, 400, 500]}
df = pd.DataFrame(data)

# 2. Separate features (X) and target (Y)
X = df[['Ad_Spend']] # Independent variable
Y = df['Sales']      # Dependent variable

# 3. Create the model and fit (train) it to the data
model = LinearRegression()
model.fit(X, Y)

# 4. Predict Sales for a new Ad Spend of 60
new_data = pd.DataFrame({'Ad_Spend': [60]})
predicted_sales = model.predict(new_data)
print("Predicted Sales for 60k Spend:", predicted_sales[0])
```

**R Implementation:**
```R
# 1. Provide the data
Ad_Spend <- c(10, 20, 30, 40, 50)
Sales <- c(100, 200, 300, 400, 500)
data <- data.frame(Ad_Spend, Sales)

# 2. Create the linear regression model using lm()
# Formula: Target ~ Predictor
model <- lm(Sales ~ Ad_Spend, data=data)

# 3. Predict Sales for a new Ad_Spend of 60
new_data <- data.frame(Ad_Spend = 60)
prediction <- predict(model, new_data)

# 4. Print the result
print(paste("Predicted Sales:", prediction))
```

**Output Explanation**
Both scripts fit a perfect linear trend to the data. Since passing $X=60$ follows the exact same growth rate as the original data, both Python and R will output `600` as the predicted sales.

**Conclusion**
We successfully trained a model to understand a linear relationship and used it to forecast an unknown future output based on new data.

**Applications**
- Forecasting sales based on marketing budgets.
- Estimating the fuel consumption of a car given its speed.

**Advantages**
- Extremely fast to train and easy to implement.
- Highly interpretable outputs (you know exactly why a prediction was made).

---

## 4. **Title of Experiment**
Multiple Linear Regression in Python and R

**Aim**
To predict a single target variable using two or more independent variables through Multiple Linear Regression.

**Theory**
Multiple Linear Regression extends simple regression by using multiple factors to predict the target. The formula expands to ($Y = m_1X_1 + m_2X_2 + ... + c$). This model assumes that there is a linear relationship between the multiple independent variables and the singular dependent target variable.

**Dataset Used**
Real Estate sample data: Predicting House Price based on 'Area' and 'Age of House'.

**Step-by-step Code with Comments**

**Python Implementation:**
```python
# Import library
import pandas as pd
from sklearn.linear_model import LinearRegression

# 1. Create dataset with multiple input features
data = {
    'Area_sqft': [1000, 1500, 2000, 2500],
    'Age_years': [10, 5, 20, 2],
    'Price_Lakhs': [50, 75, 80, 120]
}
df = pd.DataFrame(data)

# 2. Define X (multiple variables) and Y (Target)
X = df[['Area_sqft', 'Age_years']]
Y = df['Price_Lakhs']

# 3. Initialize and fit the model
model = LinearRegression()
model.fit(X, Y)

# 4. Predict price for a 1200 sqft house that is 8 years old
new_house = pd.DataFrame({'Area_sqft': [1200], 'Age_years': [8]})
prediction = model.predict(new_house)
print("Predicted Price (Lakhs):", round(prediction[0], 2))
```

**R Implementation:**
```R
# 1. Create dataset
Area_sqft <- c(1000, 1500, 2000, 2500)
Age_years <- c(10, 5, 20, 2)
Price_Lakhs <- c(50, 75, 80, 120)
house_data <- data.frame(Area_sqft, Age_years, Price_Lakhs)

# 2. Build model using multiple predictors
# '+' symbol adds multiple features to the formula
model <- lm(Price_Lakhs ~ Area_sqft + Age_years, data=house_data)

# 3. Predict new price
new_house <- data.frame(Area_sqft=1200, Age_years=8)
prediction <- predict(model, new_house)
print(paste("Predicted Price (Lakhs):", round(prediction, 2)))
```

**Output Explanation**
The program reads two features, weighs their combined effect on the price, and generates an estimated price for the new, unseen house data point.

**Conclusion**
We learned how to incorporate multiple variables to achieve a more accurate and realistic real-world prediction model.

**Applications**
- Predicting student grades using both study hours and attendance percentages.
- Predicting employee salary based on experience, age, and skill level.

**Advantages**
- Much more accurate than simple linear regression for complex real-world data.
- Capable of identifying the independent impact of individual variables on a target.

---

## 5. **Title of Experiment**
Time Series Analysis using Moving Average (MA) model in Python and R

**Aim**
To implement a Moving Average (MA) filter on time-series data to smooth out short-term fluctuations and highlight long-term trends.

**Theory**
Time Series Analysis tracks data over sequential time intervals. A Moving Average (MA) is a basic time-series technique that involves calculating the average of a fixed number of sequential points (a "window") as it moves through the series. This helps in visual smoothing and filtering out noise.

**Dataset Used**
Sample dataset of daily bank loan applications over 6 days.

**Step-by-step Code with Comments**

**Python Implementation:**
```python
import pandas as pd

# 1. Create Time Series data
data = {'Day': [1, 2, 3, 4, 5, 6], 
        'Applications': [10, 12, 11, 20, 19, 21]}
df = pd.DataFrame(data)

# 2. Calculate the 3-day Moving Average using the rolling() method
# This takes the current day and past 2 days, averages them.
df['3-Day_MA'] = df['Applications'].rolling(window=3).mean()

# 3. Display the result
print(df)
```

**R Implementation:**
```R
# 1. Install and load zoo library for moving averages (Assume installed)
library(zoo)

# 2. Create the data
applications <- c(10, 12, 11, 20, 19, 21)

# 3. Calculate 3-period moving average using rollmean()
# fill=NA ensures the output array matches original length
moving_average <- rollmean(applications, k = 3, fill = NA, align = "right")

# 4. View results
result <- data.frame(applications, moving_average)
print(result)
```

**Output Explanation**
The first two days result in 'NaN' (or missing) because a 3-day average requires at least 3 days of historical data. From Day 3 onwards, it prints the average of the previous 3 days, showing a smoothed upward metric compared to daily spikes.

**Conclusion**
We successfully implemented a moving average on sequence data to reduce immediate volatility and reveal a clearer underlying trend.

**Applications**
- Stock market technical analysis (like 50-day moving averages).
- Tracking smoothing of daily hospital admissions.

**Advantages**
- Effectively removes random noise from the data.
- Extremely simple to compute and easily understandable to stakeholders.

---

## 6. **Title of Experiment**
Implementation of ARIMA model in Python and R

**Aim**
To implement the ARIMA model on time series data to forecast future values accurately.

**Theory**
ARIMA stands for AutoRegressive Integrated Moving Average. It is a class of models that captures a suite of different standard temporal structures in time series data. It relies on three parameters: p (autoregression), d (differencing to make data stationary), and q (moving average).

**Dataset Used**
Synthetic monthly sales data (10 months) for an Amazon seller.

**Step-by-step Code with Comments**

**Python Implementation:**
```python
# Import libraries
import pandas as pd
from statsmodels.tsa.arima.model import ARIMA

# 1. Prepare time series data
data = [150, 155, 160, 168, 162, 175, 180, 185, 182, 190]
series = pd.Series(data)

# 2. Define and fit the ARIMA model
# order(p,d,q). order=(1,1,1) is a simple configuration
model = ARIMA(series, order=(1, 1, 1))
model_fit = model.fit()

# 3. Forecast the next 2 time periods (months)
forecast = model_fit.forecast(steps=2)
print("Forecasted Sales for Next 2 Months:")
print(forecast)
```

**R Implementation:**
```R
# 1. Load forecast package (Assume installed)
library(forecast)

# 2. Prepare time series data
data <- c(150, 155, 160, 168, 162, 175, 180, 185, 182, 190)
ts_data <- ts(data) # Convert to time-series object

# 3. Fit ARIMA using auto.arima()
# R automatically finds the best (p,d,q) parameters!
fit <- auto.arima(ts_data)

# 4. Forecast next 2 periods
future <- forecast(fit, h=2)
print("Forecasted Sales:")
print(future$mean)
```

**Output Explanation**
The output outputs new numerical values corresponding to periods 11 and 12. The model has deduced a slight upward trend based on previous behavior and forecasts correspondingly higher future numbers.

**Conclusion**
We utilized statistical ARIMA frameworks to automatically digest past seasonality and trend data to project future growth.

**Applications**
- Inventory demand forecasting for the next quarters.
- Predicting bandwidth or server load requirements.

**Advantages**
- Can handle both stationary and non-stationary time series data.
- Auto-ARIMA in R completely removes the guesswork of picking optimal model parameters.

---

## 7. **Title of Experiment**
Implementation of Sentiment Analysis in Python and R

**Aim**
To analyze string text data and classify the sentiment behind it as positive, negative, or neutral.

**Theory**
Sentiment Analysis falls under Natural Language Processing (NLP). It algorithms attempt to read text and systematically process its emotional tone. Lexicon-based sentiment analysis works by comparing words against a pre-loaded dictionary of words mapped to emotion scores.

**Dataset Used**
Sample Amazon Product Review text.

**Step-by-step Code with Comments**

**Python Implementation:**
*(Using `textblob` library - simple and beginner-friendly)*
```python
# Note: Requires 'pip install textblob'
from textblob import TextBlob

# 1. Define customer reviews
review1 = "The laptop is amazing, highly recommended and works perfectly!"
review2 = "Terrible experience. The battery drains too fast and it is broken."

# 2. Find sentiment polarity (range -1.0 to 1.0)
score1 = TextBlob(review1).sentiment.polarity
score2 = TextBlob(review2).sentiment.polarity

# 3. Print decisions
print("Review 1 Score:", score1, "(Positive)" if score1 > 0 else "")
print("Review 2 Score:", score2, "(Negative)" if score2 < 0 else "")
```

**R Implementation:**
*(Using `syuzhet` library)*
```R
# Note: Requires install.packages("syuzhet")
library(syuzhet)

# 1. Define customer reviews
reviews <- c("The laptop is amazing, highly recommended!", 
             "Terrible experience, it is broken.")

# 2. Extract sentiment scores using get_sentiment()
scores <- get_sentiment(reviews, method="syuzhet")

# 3. Print out the text and its corresponding score
print(data.frame(Review = reviews, Score = scores))
```

**Output Explanation**
The first review yields a positive numerical score (e.g., +0.6) because of words like "amazing" and "perfectly." The second review yields a negative score (e.g., -0.8) due to heavily negative vocabulary like "terrible" and "broken."

**Conclusion**
We successfully wrote a program to interpret and classify human text into mathematically quantifiable emotional states.

**Applications**
- Automatically routing angry customer support emails to managers.
- Finding user reactions to a new product launch on Twitter.

**Advantages**
- Extremely scalable; can read millions of reviews instantly.
- Removes human bias from feedback aggregation.

---

## 8. **Title of Experiment**
Perform Exploratory Data Analysis (EDA) in R

**Aim**
To perform EDA on a dataset using basic R functions like NA handling, `summary()`, `plot()`, `hist()`, and `boxplot()`.

**Theory**
Exploratory Data Analysis (EDA) is the process of examining datasets to summarize their main characteristics, often using statistical graphics. It includes identifying missing values (NAs), finding distributions, outliers, and seeing how data is structured prior to building machine learning models. 

**Dataset Used**
R's built-in `airquality` dataset (Daily air quality measurements in New York containing missing NA values).

**Step-by-step Code with Comments**
```R
# 1. Load built-in dataset
data <- airquality

# --- A) NA HANDLING ---
cat("Total Missing values in dataset: ", sum(is.na(data)), "\n")
# Remove all rows that contain missing NA values
clean_data <- na.omit(data) 
cat("Missing values after na.omit(): ", sum(is.na(clean_data)), "\n")

# --- B) SUMMARY ---
# Generates min, max, median, mean for all columns
print("Data Summary:")
summary(clean_data)

# --- C) PLOT ---
# Basic scatter plot to see relationship between Wind and Temperature
plot(clean_data$Wind, clean_data$Temp, 
     main="Wind vs Temperature", 
     xlab="Wind Speed", ylab="Temperature", col="blue")

# --- D) HISTOGRAM ---
# Shows the distribution of Ozone levels
hist(clean_data$Ozone, 
     main="Distribution of Ozone Levels", 
     xlab="Ozone Level", col="green", breaks=10)

# --- E) BOXPLOT ---
# Great for finding outliers in Temperature values
boxplot(clean_data$Temp, 
        main="Boxplot of Temperature", 
        ylab="Degrees (F)", col="orange")
```

**Output Explanation**
1. The code first removes rows with missing values (Ozone/Solar data often misrecorded).
2. The `summary()` output details core quartiles. 
3. Three different graphs are opened, detailing point relationships, frequency buckets (Histogram), and statistical spread/outliers (Boxplot).

**Conclusion**
A robust initial understanding of the dataset's distributions, anomalies, and overall shape was successfully gathered using R's built-in EDA functions.

**Applications**
- Verifying the health and integrity of a dataset prior to client delivery.
- Detecting fraudulent/outlier transactions in banking via boxplots.

**Advantages**
- `summary()` provides instant quantitative oversight of massive tables.
- Base R graphics are instantly deployable without requiring extra packages.

---

## 9. **Title of Experiment**
Analyze relationships between variables using correlation and visualization in R

**Aim**
To detect, calculate, and visualize the correlation between two numeric variables.

**Theory**
Correlation determines the degree to which two variables are associated. The correlation coefficient ranges from -1 to 1. A value of +1 signifies a perfect positive relationship, 0 means no relationship, and -1 indicates a perfect negative relationship. Visualization often uses scatter plots to map this relationship physically.

**Dataset Used**
R's built-in `mtcars` dataset (Specifically Weight vs Miles Per Gallon).

**Step-by-step Code with Comments**
```R
# 1. Load the built in dataset
data <- mtcars

# 2. Extract the two variables of interest
# wt = Weight of car (1000 lbs), mpg = Miles Per Gallon
weight <- data$wt
efficiency <- data$mpg

# 3. Calculate Pearson Correlation mathematically
cor_value <- cor(weight, efficiency)
cat("Correlation between Car Weight and MPG is:", cor_value, "\n")

# 4. Visualize the relationship using a scatter plot
plot(weight, efficiency, 
     main="Car Weight vs Fuel Efficiency (MPG)",
     xlab="Weight (1000 lbs)", 
     ylab="Miles Per Gallon (MPG)", 
     col="red", pch=19) # pch=19 makes points solid circles

# 5. Add a regression trend line on top of the plot to show direction
abline(lm(efficiency ~ weight), col="blue", lwd=2)
```

**Output Explanation**
The `cor` function outputs a value around `-0.86`, which indicates a strong *negative* correlation. In the plot, as the weight (X) goes up, the MPG (Y) distinctly goes down. The blue trend line emphasizes this downward slope.

**Conclusion**
We confirmed via both numbers and visualization that heavier cars consume more fuel and therefore get fewer miles per gallon, showing a strong negative correlation.

**Applications**
- Seeing if advertising spend correlates to direct web traffic.
- Understanding if resting heart rate correlates with overall patient age.

**Advantages**
- Protects against assuming relationships; provides exact statistical backing.
- Very easily understood by non-technical audiences visually.

---

## 10. **Title of Experiment**
Perform data analysis using Pandas and NumPy in Python (import, clean, summarize)

**Aim**
To demonstrate importing a mock dataset, cleaning missing values, and generating a quantitative statistical summary using Pandas and NumPy.

**Theory**
Real-world data is extremely messy. Pandas is designed to effortlessly read external data (like CSV or Excel files) and `NumPy` provides "NaN" (Not a Number) representations for missing values. Operations like `.fillna()` manage gaps, and `.describe()` produces holistic numeric summaries.

**Dataset Used**
Created mock dataset containing user Banking details with intentional missing data.

**Step-by-step Code with Comments**
```python
import pandas as pd
import numpy as np

# 1. IMPORT: Simulate importing a messy dataset with missing values
data = {
    'Customer_ID': [1, 2, 3, 4, 5],
    'Age': [25, np.nan, 30, 45, np.nan],         # Missing ages
    'Account_Balance': [5000, 7500, 1200, np.nan, 3000] # Missing balance
}
df = pd.DataFrame(data)

print("--- Original Messy Data ---")
print(df)

# 2. CLEAN: Handle missing (NaN) values
# Fill missing Age with the average (mean) age
mean_age = df['Age'].mean()
df['Age'].fillna(mean_age, inplace=True)

# Fill missing Balance with zero (assuming empty account)
df['Account_Balance'].fillna(0, inplace=True)

print("\n--- Cleaned Data ---")
print(df)

# 3. SUMMARIZE: Generate summary statistics
print("\n--- Data Summary ---")
# .describe() returns count, mean, standard dev, min and max
print(df.describe())
```

**Output Explanation**
The first print shows `NaN` values. The cleaning phase replaces missing ages with the mathematical average of the other present ages, and fills the balance with 0. Finally, `describe()` shows calculated bounds, quartiles, and averages of clean numeric columns.

**Conclusion**
We successfully enacted an end-to-end data pipeline: importing raw data, rectifying missing flaws with logical fallbacks, and generating descriptive stats.

**Applications**
- Standardizing messy user sign-up forms for applications.
- Preprocessing structured data before feeding it into a Machine Learning pipeline.

**Advantages**
- Fully programmable and repeatable.
- `.describe()` saves immense time by replacing dozens of manual mathematical steps in other languages.

---

## 11. **Title of Experiment**
Create Visualizations using Matplotlib (Histogram, Bar Chart, Pie Chart)

**Aim**
To utilize the Matplotlib library to create three distinct foundational visualizations for comparing categories and understanding distributions.

**Theory**
Different charts serve different purposes. A **Bar Chart** compares discrete categories. A **Pie Chart** shows part-to-whole categorical proportions. A **Histogram** looks like a bar chart but is used for showing the frequency distribution of a continuous numeric variable across "bins".

**Dataset Used**
Mock Retail store dataset (Electronics Sales).

**Step-by-step Code with Comments**
```python
import matplotlib.pyplot as plt

# --- 1. BAR CHART: Compare sales across different categories ---
categories = ['Phones', 'Laptops', 'Tablets']
sales = [150, 85, 40]

plt.figure(figsize=(6, 4))
plt.bar(categories, sales, color='skyblue')
plt.title("Total Sales by Product Category")
plt.xlabel("Category")
plt.ylabel("Units Sold")
plt.show() # Display the chart

# --- 2. PIE CHART: Market Share of Mobile OS ---
os = ['Android', 'iOS', 'Others']
market_share = [70, 28, 2]

plt.figure(figsize=(5, 5))
# autopct automatically calculates and displays the percentages
plt.pie(market_share, labels=os, autopct="%1.1f%%", colors=['green', 'grey', 'yellow'])
plt.title("Mobile OS Market Share")
plt.show()

# --- 3. HISTOGRAM: Distribution of Customer Ages ---
# Provide a list of continuous ages
ages = [22, 25, 23, 22, 35, 45, 42, 28, 30, 22, 31, 38, 40]

plt.figure(figsize=(6, 4))
# 'bins' divides the ages into grouped chunks
plt.hist(ages, bins=5, color='purple', edgecolor='black')
plt.title("Distribution of Customer Ages")
plt.xlabel("Age Group")
plt.ylabel("Number of Customers")
plt.show()
```

**Output Explanation**
Running this code produces three separate windows/plots. The Bar Chart clearly illustrates 'Phones' are superior to 'Tablets'. The Pie chart shows exact pie slices highlighting Android's 70% dominance. The Histogram clusters ages into buckets, demonstrating whether most users are in their early 20s or 40s.

**Conclusion**
We efficiently transformed standard list-based arrays into highly interpretive images to answer specialized business questions.

**Applications**
- Boardroom presentations defining KPI performance.
- Population demographics reports.

**Advantages**
- High customizability over colors, lines, and borders.
- Intuitive and integrates flawlessly into Jupyter Notebooks.

---

## 12. **Title of Experiment**
Create Visualizations using Seaborn (Box Plot, Violin Plot, Regression Plot)

**Aim**
To generate advanced, statistically-rich graphical representations using Python's Seaborn library.

**Theory**
Seaborn is built on top of Matplotlib, designed out-of-the-box to make beautiful statistical graphics. A **Box Plot** maps quartiles and explicitly highlights outliers. A **Violin Plot** does the same but also shows the kernel density (thickness) of data. A **Regression Plot** maps a scatter plot *and* structurally enforces a linear regression line simultaneously.

**Dataset Used**
Sample Restaurant Server Tipping dataset.

**Step-by-step Code with Comments**
```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

# 1. Create Mock Dataset 
data = {
    'Day': ['Thur', 'Thur', 'Fri', 'Fri', 'Sat', 'Sat', 'Sun', 'Sun'],
    'Total_Bill': [10, 15, 20, 25, 40, 45, 20, 50],
    'Tip': [2, 3, 3, 4, 8, 7, 4, 10]
}
df = pd.DataFrame(data)

# --- 1. BOX PLOT ---
plt.figure()
# Compares the bill distributions among the different days
sns.boxplot(x='Day', y='Total_Bill', data=df)
plt.title("Box Plot of Total Bills per Day")
plt.show()

# --- 2. VIOLIN PLOT ---
plt.figure()
# Similar to boxplot, but shows density curves instead of boxes
sns.violinplot(x='Day', y='Tip', data=df)
plt.title("Violin Plot of Tips per Day")
plt.show()

# --- 3. REGRESSION PLOT (regplot) ---
plt.figure()
# Plots the points AND calculates/draws the regression trend line
sns.regplot(x='Total_Bill', y='Tip', data=df, scatter_kws={'color': 'blue'}, line_kws={'color': 'red'})
plt.title("Regression Plot: Total Bill vs Tip")
plt.show()
```

**Output Explanation**
Seaborn automatically styles the plots elegantly with gray grid backgrounds. The Box Plot organizes the `Total_Bill` variance per day. The Violin plot reveals density distributions shaping like violins dynamically for tips. The `regplot` plots Bill against Tip and draws a clear red linear line showcasing that higher bills result in higher tips.

**Conclusion**
We utilized a high-level statistical library to combine rigorous math (regression calculation, quartile mapping) into aesthetic, one-line graphical functions.

**Applications**
- Finding salary outliers in HR analytics (Boxplots).
- Visualizing density peaks in peak-hour traffic (Violin).

**Advantages**
- Visually superior default aesthetics compared to Matplotlib.
- "One-line" capabilities for complex statistical representations (like `regplot` avoiding building an entire `scikit-learn` model just to visualize a line).
