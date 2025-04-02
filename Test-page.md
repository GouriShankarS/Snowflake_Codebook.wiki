import pandas as pd
import numpy as np
from prophet import Prophet
from sklearn.model_selection import TimeSeriesSplit

# Load datasets
appointments = pd.read_csv('appointments_data.csv')
employees = pd.read_csv('employees_data.csv')
holidays = pd.read_csv('uk_holidays.csv')

# Convert dates
for df in [appointments, employees, holidays]:
    df['date'] = pd.to_datetime(df['date'])

# Merge datasets
merged = pd.merge(appointments, employees, on=['date', 'company_type'])
merged['rate'] = merged['appointments'] / merged['eligible_employees']

# Add holiday information
holidays['is_holiday'] = 1
merged = pd.merge_ordered(merged, holidays[['date', 'is_holiday']], 
                         on='date', how='left')
merged['is_holiday'] = merged['is_holiday'].fillna(0)

Feature engineering 


# Temporal features
merged['day_of_week'] = merged['date'].dt.dayofweek
merged['month'] = merged['date'].dt.month
merged['year'] = merged['date'].dt.year

# Lag features (3-day rolling average example)
merged['rolling_rate'] = merged.groupby('company_type')['rate'].transform(
    lambda x: x.rolling(3, min_periods=1).mean()
)

