# Step 1: Import Required Libraries
import pandas as pd
import numpy as np
import holidays
import matplotlib.pyplot as plt
import seaborn as sns
from statsmodels.tsa.statespace.sarimax import SARIMAX
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_absolute_error
from fbprophet import Prophet

# Step 2: Load Data
appointments_df = pd.read_csv("appointments.csv")  # Load appointments data
employees_df = pd.read_csv("employees.csv")  # Load employees data
bank_holidays_df = pd.read_csv("uk_bank_holidays.csv")  # Load UK Bank Holidays data

# Step 3: Merge Appointments & Employees Data
df = pd.merge(appointments_df, employees_df, on=["date", "company_type"], how="inner")

# Step 4: Compute Appointments per Eligible Employee
df["appointments_per_eligible_employee"] = df["total_appointments"] / df["total_eligible_employees"]

# Step 5: Convert 'date' column to datetime
df["date"] = pd.to_datetime(df["date"])
bank_holidays_df["date"] = pd.to_datetime(bank_holidays_df["date"])

# Step 6: Mark Bank Holidays
df["bank_holiday"] = df["date"].isin(bank_holidays_df["date"]).astype(int)

# Step 7: Create Date-Based Features
df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day_of_week"] = df["date"].dt.dayofweek

# Step 8: Lag & Rolling Features
df["rolling_avg_7"] = df.groupby("company_type")["appointments_per_eligible_employee"].transform(lambda x: x.rolling(7, min_periods=1).mean())
df["lag_1"] = df.groupby("company_type")["appointments_per_eligible_employee"].shift(1)

# Step 9: Train-Test Split
train = df[df["year"] < 2024]
test = df[df["year"] == 2024]

# Step 10: Train Time-Series Model (SARIMA)
sarima_model = SARIMAX(train["appointments_per_eligible_employee"], 
                        order=(2,1,2), seasonal_order=(1,1,1,12), 
                        exog=train[["bank_holiday", "day_of_week", "rolling_avg_7"]])
sarima_result = sarima_model.fit()

# Step 11: Forecast for 2025
future_dates = pd.date_range(start="2025-01-01", end="2025-12-31", freq="D")
future_df = pd.DataFrame({"date": future_dates})
future_df["bank_holiday"] = future_df["date"].isin(bank_holidays_df["date"]).astype(int)
future_df["day_of_week"] = future_df["date"].dt.dayofweek
future_df["rolling_avg_7"] = df["appointments_per_eligible_employee"].rolling(7, min_periods=1).mean().iloc[-1]

# Predict for 2025
future_df["forecast"] = sarima_result.predict(start=len(train), end=len(train)+len(future_df)-1, exog=future_df[["bank_holiday", "day_of_week", "rolling_avg_7"]])

# Step 12: Plot Forecast
plt.figure(figsize=(12,6))
plt.plot(df["date"], df["appointments_per_eligible_employee"], label="Actual")
plt.plot(future_df["date"], future_df["forecast"], label="Forecast (2025)", linestyle="dashed")
plt.axvline(pd.to_datetime("2025-01-01"), color="red", linestyle="--", label="Forecast Start")
plt.legend()
plt.title("Forecasted Appointments Per Eligible Employee for 2025")
plt.show()
