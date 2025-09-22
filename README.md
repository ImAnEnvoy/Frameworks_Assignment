# 📊 CORD-19 Metadata Analysis
## 📝 Project Overview

This project explores the COVID-19 Open Research Dataset (CORD-19) metadata, focusing on data cleaning, exploration, visualization, and interactive analysis.
The dataset (metadata.csv) contains bibliographic information about research papers related to COVID-19 and related coronaviruses, including details such as titles, authors, journals, publication dates, abstracts, and sources.

This is poject is a partial fulfilment of the Power Learn Project (PLP) requirement after the eight (8) week comprehensive class session of the July Cohort, moving into the specalization phase.

## 📂 Dataset Information
✅ Source: CORD-19 Dataset

✅ File used: metadata.csv

## 🧑‍💻Libraries Used
- Pandas
- Matplotlib
- streamlit

## 🔧 Data Preparation & Cleaning
- Loaded data using pandas.
- Checked dimensions → shape of the dataset (rows × columns).

#### Identified missing values:
- Some columns (e.g., abstract, doi, journal) had significant missing values.
#### Strategy:
- Drop columns with more than 70% missing values.
- Fill missing values in journal and publish_time with "Unknown".
- Drop rows missing title (critical field).
#### Converted date columns:
- publish_time → converted to datetime format.
- Extracted publish_year for time-based analysis.
#### Feature engineering:
- Created abstract_word_count = word count of abstract text.

## 📈 Data Analysis and Visualization
### Basic analysis
- Count papers by publication year
- Identify top journals publishing COVID-19 research
- Find most frequent words in titles (using simple word frequency)

## 🖼️ Visualizations
- Bar charts: Paper counts by source, year, and journals.
- Distribution plots: Abstract word counts.

## 🚀 Interactive Streamlit App
Built a Streamlit web app for interactive exploration.

#### Features:
- Filter by source (source_x or journal).
- Filter by publication year (via slider).
- Visualize paper counts by year for the selected source.
- View sample metadata in a clean table.

## ⚠️ Limitations
- Some papers lack abstracts or publication dates.
- Metadata only — does not include full-text analysis.
- Cleaning decisions (e.g., dropping vs. filling missing data) may affect results.

## 🗨️Contact
2TechDev Community Team

Email: envoytechhub@gmail.com

GitHub: [https://github.com/ImAnEnvoy]

WhatsApp: +234 8179 264 472
