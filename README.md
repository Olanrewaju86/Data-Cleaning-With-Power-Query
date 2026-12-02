# Data-Cleaning-With-Power-Query
Cleaned Excel datasets and Power Query transformations—parsing jumbled customer records into structured columns and unpivoting cross-tabulated retail sales data into analysis-ready tables.

Project 1: Unstructured Customer Records Parsing & Cleaning
File: 5.-Jumbled-up-Customers-Details.xlsx (Sheets: Dirty 5, Guide, Clean )

Overview
Parsed 8 customer entries stored as a single text string per record into a structured, analysis-ready table across four clean columns (Name, Address, Age, Gender).

What Was Done

Text Extraction & Structuring: Separated inline labels (Name, Address, Age, Gender) from raw text strings into distinct columns while preserving street/city/state details (across locations such as Lagos, Abuja, Kaduna State, Abeokuta, Ugheli/Delta, Enugu, and Onitsha).

Data Type & Demographic Standardization: Converted Age into numeric values (ranging from 12 to 18, average 15.0) and standardized Gender categories (5 Female, 3 Male) with zero missing values in the cleaned output.

Project 2: Retail Sales Data Cleaning & Unpivoting with Power Query
File: Retail Sales Data Cleaning And Transformation Using Power Query.xlsx (Sheets: Dirty, Clean)

Overview
Transformed a wide, cross-tabulated retail sales sheet (825 rows x 16 columns) containing nested Segment (Consumer, Corporate, Home Office), Ship Mode (First Class, Same Day, Second Class, Standard Class), and subtotal columns into a clean tabular dataset (Order ID, Segment, Ship Mode, Sales).

What Was Done

Structural Unpivoting: Flattened multi-column segment and shipping mode headers into normalized rows (833 line-item records totaling $391,721.91 across Consumer (448), Corporate (251), and Home Office (134), led by Standard Class (497 entries)).

Cleanup Note: Before sharing publicly, filter out the trailing Grand Total summary rows ($391,721.91 in subtotal rows) from the Clean tab so summary aggregations don't double-count totals.

Skills Demonstrated

Excel Data Cleaning: Text-to-columns / string parsing, data type standardization, null/blank handling

Power Query: Unpivoting cross-tabulated matrices, normalizing hierarchical headers, preparing tabular data for Pivot Tables and dashboards
