

### Netflix Data Analysis



##### Project Overview



This project performs exploratory data analysis on the Netflix Movies and TV Shows dataset to understand trends in content growth, genre distribution, country-wise production, and audience ratings.



The goal is to extract meaningful insights from the data using Python.



#### 

###### Dataset Details



\- Dataset: Netflix Movies and TV Shows

\- Total records: Approximately 8800

\- Features include type, title, country, date added, release year, rating, duration, and genre







###### Tools Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn







###### Data Cleaning



\- Converted the date\_added column to datetime format

\- Handled inconsistent date formats using safe conversion

\- Created a new column year\_added for analysis

\- Filled missing values in columns such as country, director, and rating

\- Removed rows with invalid or missing date values

\- Split and expanded the genre column (listed\_in) using explode for better analysis

\- Reset index after transformation to avoid duplicate index issues







###### Analysis Performed



\- Analyzed content growth over time

\- Compared distribution of Movies and TV Shows

\- Performed genre analysis after splitting multiple genres

\- Identified top countries producing content

\- Analyzed ratings distribution







###### Key Insights



\- Netflix content increased significantly after 2016

\- Movies are more common than TV Shows, but TV Shows are increasing

\- Drama is the most frequent genre, followed by Comedy and International content

\- The United States produces the highest amount of content

\- Most content is targeted toward mature audiences

\- International content has grown in recent years







###### Conclusion



Netflix is expanding globally with increasing focus on international content and diverse genres. The platform continues to grow rapidly with a strong presence of movie-based content.







###### Project Structure



Netflix-Data-Analysis/



\- netflix\_titles.csv

\- analysis.ipynb

\- README.md







###### Future Improvements



\- Create a dashboard using Power BI or Tableau

\- Apply machine learning for recommendation systems

\- Perform sentiment analysis on descriptions





###### Author



Gaurav Rajput









