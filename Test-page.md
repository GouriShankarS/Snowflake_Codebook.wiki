import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error
import holidays
import matplotlib.pyplot as plt
import seaborn as sns

# Load datasets
appointments_df = pd.read_csv('appointments_data.csv')
employees_df = pd.read_csv('employees_data.csv')
bank_holidays = pd.read_csv('uk_holidays.csv')

# Merge datasets
merged_df = pd.merge(appointments_df, employees_df, 
                    on=['date', 'company_type'], 
                    how='inner')

# Create target variable
merged_df['appointments_per_eligible'] = merged_df['total_appointments'] / merged_df['total_eligible_employees']

# Convert to datetime
merged_df['date'] = pd.to_datetime(merged_df['date'])
bank_holidays['date'] = pd.to_datetime(bank_holidays['date'])

# Feature engineering
merged_df = merged_df.sort_values('date').set_index('date')

# Create time features
merged_df['year'] = merged_df.index.year
merged_df['month'] = merged_df.index.month
merged_df['day_of_week'] = merged_df.index.dayofweek
merged_df['day_of_month'] = merged_df.index.day
merged_df['is_month_end'] = merged_df.index.is_month_end

# Add bank holidays
merged_df = pd.merge_asof(merged_df, bank_holidays,
                         left_index=True,
                         right_on='date',
                         direction='nearest')

# Lag features
for lag in [1, 3, 6, 12]:
    merged_df[f'lag_{lag}_month'] = merged_df.groupby('company_type')['appointments_per_eligible'].shift(lag)
—————-***********
Holiday impact analysis

# Create holiday impact features
uk_holidays = holidays.UnitedKingdom()
merged_df['is_holiday'] = merged_df.index.to_series().apply(lambda x: x in uk_holidays).astype(int)
merged_df['days_since_holiday'] = (merged_df.index.to_series().diff() / np.timedelta64(1, 'D')).fillna(0)

*************
Time series split

# Split data - use last year for validation
train = merged_df[merged_df.index < '2024-01-01']
test = merged_df[merged_df.index >= '2024-01-01']

# Handle missing values
train = train.dropna()
*********
Boost example 

from xgboost import XGBRegressor

features = ['month', 'day_of_week', 'is_holiday', 'company_type',
           'lag_1_month', 'lag_3_month', 'lag_6_month']

# One-hot encode company type
model_df = pd.get_dummies(train, columns=['company_type'])

X_train = model_df[features]
y_train = model_df['appointments_per_eligible']

# Initialize and train model
model = XGBRegressor(objective='reg:squarederror',
                    n_estimators=1000,
                    learning_rate=0.05,
                    early_stopping_rounds=50)

model.fit(X_train, y_train)

****************

Forecast 2025

# Generate future dates
future_dates = pd.date_range(start='2025-01-01', end='2025-12-31', freq='D')

# Create future dataframe
future_df = pd.DataFrame(index=future_dates)
future_df = future_df.merge(bank_holidays, how='left', left_index=True, right_on='date')

# Add features to future data
future_df['month'] = future_df.index.month
future_df['day_of_week'] = future_df.index.dayofweek
future_df['is_holiday'] = future_df.index.isin(uk_holidays).astype(int)

# Add company types (repeat for each type)
future_df['company_type'] = 'TYPE_A'  # Repeat for all types

# Generate predictions
future_preds = model.predict(pd.get_dummies(future_df, columns=['company_type'])[features])

*****
Visualise

plt.figure(figsize=(15, 6))
sns.lineplot(data=merged_df, x='date', y='appointments_per_eligible', hue='company_type')
plt.title('Historical Trend')
plt.show()

