# Elevate-Labs-Internship-Task-1
## Overview

This task focuses on cleaning and preprocessing the Medical Appointment No Shows dataset using Python in a Kaggle environment. The dataset records patient information, appointment details, and whether a patient showed up for their scheduled medical appointment. The goal of this task was to prepare the dataset for analysis by ensuring accuracy, consistency, and proper data formatting.

## Tools and Libraries used

Python

Pandas

Kaggle Notebook

## Steps Performed 

### Dataset Loading

- Imported the dataset using pandas.read_csv() and explored its structure .head()

### Data Inspection

- Reviewed columns such as PatientId, AppointmentID, ScheduledDay, AppointmentDay, and Hipertension.
- Identified that PatientId appeared in scientific notation (e+12).
- Hipertension was misspelled.
- PatientId, AppointmentID, ScheduledDay, and AppointmentDay were missing spaces.

### Data Type Conversion

- Converted ScheduledDay and AppointmentDay into datetime format using pd.to_datetime().
- Converted PatientId to string format for accuracy and then to integer for future mathematical operations. *PatientId was read as a float, showing in scientific notation and risking loss of precision. Converting it first to a string preserved all digits, and then to an integer restored accurate, usable IDs.*

### Duplicate and Missing Value Handling

- Detected duplicate rows using df.duplicated().sum(). (No duplicates were present)
- Checked for missing values using df.isnull().sum(). (No missing values were found)

### Column Renaming and Formatting

- Standardized column names using df.rename().
- Ensured correct data types for key columns such as PatientId, ScheduledDay and AppointmentDay.

### Exporting Cleaned Data

- Saved the cleaned dataset in the current kaggle environment for further analysis and usage.
