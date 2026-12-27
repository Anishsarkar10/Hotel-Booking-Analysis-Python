# Hotel Booking Analysis using Python

## Project Overview

This project focuses on analyzing hotel booking data using Python to understand booking patterns, customer behavior, revenue trends, and cancellation behavior.

The analysis explores different factors influencing hotel bookings, including lead time, customer type, market segment, deposit type, special requests, and guest origin. The objective is to identify meaningful patterns and derive actionable insights that can help hotels improve operational efficiency, pricing strategies, and customer satisfaction.

## Project Objectives

- Perform data cleaning and preprocessing.
- Generate descriptive statistics for numerical and categorical variables.
- Analyze booking patterns through data visualization.
- Identify monthly booking and cancellation trends.
- Perform customer and geographic segmentation.
- Examine factors influencing booking cancellations and Average Daily Rate (ADR).
- Answer objective and subjective business questions.
- Develop actionable recommendations based on the findings.

## Tools & Technologies

- **Python**
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## Dataset Overview

The dataset contains hotel booking records for City Hotels and Resort Hotels.

The original dataset consists of **119,390 records and 32 columns**.

Some important variables include:

- `hotel` – Type of hotel
- `is_canceled` – Booking cancellation status
- `lead_time` – Number of days between booking and arrival
- `arrival_date` – Guest arrival date
- `adults`, `children`, `babies` – Guest composition
- `customer_type` – Type of customer
- `market_segment` – Market segment associated with the booking
- `distribution_channel` – Booking distribution channel
- `adr` – Average Daily Rate
- `total_of_special_requests` – Number of special requests
- `deposit_type` – Deposit category

**Note:** The dataset is not included in this repository.

## Project Workflow

### 1. Data Acquisition and Cleaning
- Imported the dataset using Pandas.
- Inspected dataset dimensions, columns, and data types.
- Identified and handled missing values.
- Corrected data types.
- Identified and removed duplicate records.

### 2. Descriptive Statistics
- Generated summary statistics for numerical variables.
- Analyzed categorical variables using frequency distributions.
- Examined booking and customer characteristics.

### 3. Exploratory Data Analysis (EDA)
- Analyzed booking and cancellation distributions.
- Studied lead time and ADR distributions.
- Examined relationships between hotel type, deposit type, market segment, and cancellation status.
- Used count plots, histograms, box plots, scatter plots, and correlation heatmaps.

### 4. Time Series Analysis
- Created an arrival date column.
- Analyzed monthly booking trends.
- Examined monthly cancellation trends.
- Compared cancellation counts and cancellation rates across months.

### 5. Customer Segmentation
- Analyzed different customer types.
- Compared new guests and repeated guests.
- Performed geographic segmentation.
- Examined booking patterns across hotel types and market segments.

### 6. Booking and Cancellation Analysis
- Investigated the relationship between deposit type and cancellations.
- Analyzed the impact of special requests on cancellation rates.
- Compared ADR across hotel types and market segments.
- Examined the relationship between lead time and ADR.

### 7. Business Questions and Insights
The project also addresses 10 objective questions and 5 subjective questions covering booking trends, cancellations, customer behavior, lead time, special requests, and guest origin.

## Key Findings

Some important observations from the analysis include:

1. **Lead Time and Cancellations:** Cancelled bookings generally have a higher median lead time (approximately 80 days) compared with non-cancelled bookings (approximately 40 days).

2. **Special Requests:** Bookings with no special requests show a cancellation rate of approximately 33%, while bookings with at least one special request have a considerably lower rate of around 22%.

3. **Domestic vs International Guests:** International bookings have a lower cancellation rate (approximately 23.86%) compared with domestic bookings (approximately 35.23%).

4. **Booking Lead Time:** International guests tend to book earlier, with an average lead time of approximately 87 days compared with 64 days for domestic guests.

5. **Average Daily Rate:** International guests have a higher average ADR (approximately 111.52) compared with domestic guests (approximately 95.29).

*Note: Domestic guest classification in this analysis is based on Portugal (PRT) as the domestic country.*

## Actionable Business Recommendations

Based on the analysis, the following recommendations can help improve hotel operations:

- Encourage guests to communicate special requests to improve engagement with their reservations.
- Develop differentiated pricing and promotional strategies based on customer segments.
- Monitor customer segments with relatively high cancellation rates.
- Send confirmation reminders for bookings made well in advance.
- Review deposit policies and consider suitable advance-payment options for higher-risk bookings.

## Repository Structure

```text
Hotel-Booking-Analysis-Python/
│
├── README.md
├── Hotel_Booking_Analysis_Tasks.docx
└── Hotel_Booking_Analysis.ipynb
```

## Conclusion

This project demonstrates the application of Python for exploratory data analysis, data visualization, time series analysis, and customer segmentation.

The findings highlight how booking lead time, special requests, customer origin, deposit policies, and market segments are associated with hotel booking and cancellation behavior.

The analysis translates raw booking data into meaningful business insights that can support better decision-making in the hospitality industry.
