## 07/05
- [x] Create a stacked bar chart that demonstrates the number of people waiting to check in or to get food using Tableau
- [x] Write a Java program that will calculate the average waiting time in that specific minute
- [x] Use the output files to create a csv file depending on the day (MWF/TTH) combining waiting time to check in and get food
- [x] Use the two combined files to create a stacked bar chart, one for MWF and another for TTH
- [x] Combine it with the other stacked bar chart containing information on the number of people waiting at that minute 
- [x] Find the approximate maximum and minimum number of people waiting and average waiting time to create a poster that tells people when it would be the best time and worst time for them to come to the survival center

_Finished!!!_

## 06/30
- [x] Use the code from computing the number of people in the building to compute the number of people waiting to check in (`ppl_time_MWF_wait_check_in.csv` and `ppl_time_TTH_wait_check_in.csv`) and the number of people waiting to get food (`ppl_time_MWF_wait_food_computed.csv` and `ppl_time_TTH_wait_food_computed.csv`)
- [x] Use R to join the three different times (`ppl_time_combined_MWF.csv` and `ppl_time_combined_TTH.csv`)
- [x] Use Tableau to create a graph that compares the different times by minute

## 06/29
- [x] Make a subset of `NSC_MayDataUpdated(before:after).csv` to include only `id`, `date`, `weekday`, `time.arrived`, `intake.time`, `check_out_time`, `total.minutes.`, and `before.after_opentime` (file: `ppl_time_range.csv`)
- [x] Divide the table into two:
   * `weekday` is 1, 3, 5 (M/W/F) (file: `ppl_time_MWF.csv`)
   * `weekday` is 2, 4 (T/TH) (file: `ppl_time_TTH.csv`)
- [x] Write a java program to read the input csv file and output another csv file that states how many people were in the building every minute when the survival center is open (done with Yue)
- [x] Compute the average of the output value since it represents the number of people at that minute including all of the dates. 
   * For MWF, divide by 11 (output file: `time_range_MWF_computed.csv`)
   * For TTH, divide by 7 (output file: `time_range_TTH_computed.csv`)

_When we got the file, we made it by only having the column with the number of people at every minute, so we had to add the time column and the average column._ 

## 06/28
- [x] Calculate the average arrival_intake, average intake_checkout, and average total times, having the people who came the same amount of time before or after the opening time as one group. (`avg.arrival_intake`, `avg.intake_checkout`, `avg.total.time`)

We decided to have four different time ranges. 
1. People who came more than an hour before the opening time
2. People who came before the opening time by less than or equal to an hour
3. People who came after the opening time by less than or equal to an hour
4. People who came more than an hour after the opening time

## 06/14
We created a graph on tableau with `days of month` on the x-axis and `hours of day` on the y-axis. It was a scatterplot, but the circles had the darkness of color according to `waiting_time`, which was the difference between the arrival time and the intake time. We went to visit the survival center and generally, it was similar to what I had thought it would be like, but we were able to get some more detailed information about the process. After we came back, we wanted to create a timeline that had the arrival time, intake time, and check out time, but it was difficult both on R and Tableau. We were trying to use a library called timevis on R, but it was hard to have three different timestamps show up on one timeline. With Tableau, with three different variables, it would show on three different dimensions, but we wanted it to be combined into one. We ended up creating a graph with a different waiting time, one going from arrival time to checkout time and intake time to checkout time. 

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
