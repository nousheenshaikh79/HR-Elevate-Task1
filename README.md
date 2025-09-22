📌 Objective

This project is part of my internship at HR Elevate Labs. The task was
to clean and preprocess a raw dataset containing Netflix movies and TV
shows data to make it consistent and ready for analysis.

🛠️ Steps Performed

Handled Missing Values

Filled missing values in director, cast, and country with \"Unknown\".

Removed Duplicates

Dropped duplicate records to ensure unique entries.

Standardized Text Values

Cleaned type column → only \"Movie\" and \"TV Show\".

Fixed rating column inconsistencies → all values in uppercase (e.g.,
TV-14, PG).

Fixed Date Formats

Converted date_added column into dd-mm-yyyy format.

Renamed Column Headers

Made all headers lowercase and replaced spaces with underscores.

Example: Show ID → show_id, Release Year → release_year.

Split Duration Column

Separated duration into:

duration_value (numeric) → e.g., 90

duration_unit (text) → e.g., \"min\" or \"Seasons\"

Ensured Correct Data Types

release_year → number

date_added → date

duration_value → numeric

📂 Files in This Repo

netflix_titles.csv → Raw dataset (downloaded from Kaggle).

netflix_cleaned.xlsx → Final cleaned dataset.

README.md → Summary of the cleaning process.

💡 Learnings

Through this task, I practiced:

Identifying and handling missing values.

Removing duplicates.

Standardizing categorical values.

Formatting dates and renaming headers.

Splitting and restructuring columns.

Preparing a dataset for further analysis.
