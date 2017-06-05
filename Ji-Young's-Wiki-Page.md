## 05/30/2017 - 05/31/2017
- [x] Write what we found from the data as an analysis report

## 05/26/2017
We added new columns: `English.speaker`, `car`, `level.of.num.of.ppl`, and `Northampton` using R. `English.speaker` categorizes the data into English speaker or not (TRUE/FALSE) using `language.spoken.at.home`. `car` categorizes the data into people driving a car or not (TRUE/FALSE). `level.of.num.of.ppl` uses the total average of number of people who came that day to compare `num.of.people.that.day` per date (Less/Average/Above). `Northampton` categorizes the data into living in Northampton or not, using `town....Temp..means.homeless.` (TRUE/FALSE). We tried to create some kind of visualization using `English.speaker`, and `Northampton`. We tried both stacked bar chart and the side-by-side bar chart using ggplot in R. We could clearly see that there is a significant number of English speakers, both in Northampton population and outside of Northampton population. We tried to add percentage labels to the stacked bar chart, but we had trouble with it with having count in the y-axis in R. 

## 05/25/2017 
We added `open_time`, `wait_open`, and `arrive_before_after` columns to the May dataset. `open_time` refers to the time that the survival center opened that day depending on the day of the week. `wait_open` refers to the waiting time in minutes, calculated by subtracting `open_time` from `time.arrived`. In the combined dataset, we calculated `income.per.person` by dividing `monthly.household.income` by `household_size`. We used that `income.per.person` to categorize the level of income into Low, LowMed, Med, MedHigh, and High, depending on the 20%, 40%, 60%, and 80% quartile of the values. We removed any pieces of data that seemed strange, such as Florence misspelled as Flonrece and a date value being in the `language.spoken.at.home` column. 
We have cleaned up all the data in May and April and upload it in R for qda test. Due to the limited data we have, the recent model only predicts about 48% of test conditions. Because almost all people use cars and speak English, the qda does not apply for "transportation" and "language". (Error message: Error in qda.default(x, grouping, ...) : rank deficiency in group 0) 
Some of concerns we have: 
1. Please rain more often. 
Only two days in May are rainy days. When we have more data of rainy days, we can do linear regression of #people come each day and how much they wait. (groups="rain","no_rain")
2. Ways to deal with the small groups of data. 
Even more data comes, this problem still cannot be solved. Maybe we need more data and analyze the data belong to these specific groups. (e.g only analyze the group of people who speak Spanish, Latino...)
3. More data& More data
The percentage of the prediction would probably increase if we have more data. 
So, dear Professor Crouser, when can we get all the data in May? :) 
After discussing with Jordan, we decided to make some changes to the columns which have groups under-represented( such as "Languages","Location",and "Transportation"). For example, for languages, we altered languages other than English all as "Non-English", and therefore the factor can be used in the QDA. Also, through calculating the average number of people coming everyday, we added a column to specify whether less people are coming on that day or more people are coming.

## 05/24/2017
There were some rows of data in the May dataset that the values of `time.arrived` and `intake.time` were switched, so we fixed those specific rows with Excel. We divided the combined data file into two different data sets, one for April and the other for May. For April, we got rid of the two columns `time.arrived` and `time_waited_minutes` because those values were not given in the dataset. 
