# Bellabeat Case Study
## Google Data Analytics Professional Certificate Capstone

### Project Overview

This project analyzes Fitbit fitness tracker data to identify
patterns in physical activity, sedentary behavior, calories
burned, and sleep.

The analysis explores how these patterns could inform
Bellabeat's marketing strategy and opportunities for
improving user engagement.

### Business Task

Analyze Fitbit usage data to identify when and how sampled 
users are active, sedentary, and asleep, then translate those 
patterns into three high-level marketing recommendations for
the Bellabeat app.

### Tools Used

- RStudio / Posit Cloud
- tidyverse
- dplyr
- ggplot2
- lubridate

### Data Source

Fitbit Fitness Tracker Data

Source: Kaggle

The dataset includes activity and sleep observations
from a sample of Fitbit users.

### Data Limitations 
- Small, non-random sample.
- Fitbit users are not necessarily representative of Bellabeat customers or women generally.
- The observations cover a short period.
- Missingness and device non-wear may look like inactivity.
- The dataset does not include demographics, goals, marketing exposure, or purchase behavior.
- Correlations do not demonstrate causation.

### Data Analysis Process

The project follows the six phases of the
Google Data Analytics framework:

1. Ask
2. Prepare
3. Process
4. Analyze
5. Share
6. Act

### Analysis Performed

- Data cleaning and validation
- Duplicate record identification
- Date and time transformations
- Dataset joins
- Descriptive statistics
- Correlation analysis
- Sleep analysis
- Activity intensity analysis
- Data visualization

### Visualizations

#### 1. Daily Steps vs. Calories Burned

<img src="visualizations/steps_vs_calories.png" alt="Steps vs Calories" width="550" height="450">

#### 2. Average Steps by Hour

<img src="visualizations/average_steps_by_hour.png" alt="Average Steps by Hour" width="550" height="450">

#### 3. Average Steps by Weekday

<img src="visualizations/average_steps_by_weekday.png" alt="Average Steps by Weekday" width="550" height="450">

#### 4. Average Activity Intensity by Weekday and Time of Day

<img src="visualizations/activity_intensity_heatmap.png" alt="Activity Intensity Heatmap" width="550" height="450">

### Key Findings

The Fitbit fitness tracker data was analyzed to identify
patterns in daily physical activity, sedentary behavior,
calorie expenditure, sleep duration, and activity intensity.

The analysis included 35 unique participants and 457
participant-days of activity data collected between
March 12 and April 12, 2016.

#### 1. Daily Physical Activity

Participants averaged 6,547 steps per recorded day,
with a median of 5,986 steps.

The mean step count was approximately 9.4% higher than
the median, suggesting that higher-step observations
may be influencing the overall average.

Participants also averaged approximately 16.6 minutes
of very active movement per day.

These findings suggest that the sampled users exhibited
varying levels of daily physical activity.

**Business Implication:**
Bellabeat could explore personalized activity goals
and movement challenges that accommodate different
activity levels rather than relying on a single
step-count target.

#### 2. Sedentary Behavior

Participants averaged approximately 995 sedentary
minutes per recorded day, equivalent to 16.6 hours.

The Pearson correlation between sedentary minutes
and daily steps was -0.285, indicating a weak negative
linear association.

This suggests that participant-days with more
sedentary minutes tended to have somewhat fewer steps,
although the relationship was not particularly strong.

**Business Implication:**
Bellabeat could test movement reminders and short
activity challenges designed to encourage users
to incorporate movement throughout the day.

#### 3. Physical Activity and Calories Burned

The analysis identified positive correlations between
physical activity and estimated calorie expenditure.

- Daily steps and calories: r = 0.581
- Active minutes and calories: r = 0.522

Both relationships indicate moderate positive
linear associations.

Participant-days with more recorded steps or active
minutes generally had higher estimated calorie
expenditure.

These results support the value of monitoring
multiple activity measures rather than focusing
exclusively on daily step counts.

**Business Implication:**
Bellabeat could develop educational content and
activity-tracking features that emphasize overall
movement, active minutes, and daily activity trends.

These relationships are observational and do not
establish causation.

#### 4. Sleep and Daily Activity

The sleep analysis included 20 unique participants
and 172 participant-days with matching sleep and
activity records.

Average recorded sleep duration was approximately
435 minutes, equivalent to 7.25 hours.

The analysis identified the following correlations:

- Sleep duration and daily steps: r = -0.054
- Sleep duration and sedentary minutes: r = -0.382

The correlation between sleep duration and daily
steps was close to zero, indicating little evidence
of a linear relationship in the matched observations.

The relationship between sleep duration and sedentary
time was moderately negative, suggesting that
participant-days with longer recorded sleep duration
tended to have fewer sedentary minutes.

**Business Implication:**
Bellabeat could explore integrated activity and
sleep-tracking experiences that help users understand
their individual wellness patterns.

However, the results do not establish that changing
sleep duration causes changes in physical activity.

#### 5. Activity Patterns by Weekday and Time of Day

The activity intensity heatmap examined average
hourly intensity across weekdays and four time
periods: morning, afternoon, evening, and night.

The three highest average intensity periods were:

1. Wednesday evening: 0.319
2. Tuesday evening: 0.318
3. Sunday afternoon: 0.318

The three lowest average intensity periods were:

1. Monday night: 0.0498
2. Sunday night: 0.0503
3. Saturday night: 0.0578

These findings indicate that activity intensity
varied across weekdays and time periods.

Evening activity on Tuesday and Wednesday, along
with Sunday afternoon activity, showed the highest
average intensity among the analyzed combinations.

Nighttime periods showed the lowest average intensity,
which is consistent with typical overnight inactivity.

**Business Implication:**
Bellabeat could test personalized activity reminders
and wellness content based on observed activity
patterns, particularly during waking hours.

Reminder timing should be tested carefully rather
than assuming that low nighttime activity represents
an opportunity for increased engagement.


### Recommendations

1. Bellabeat should explore personalized activity goals and challenges within its mobile application.
   Rather than encouraging every user to achieve the same daily step target, the app could recommend achievable
   goals based on each user's historical activity patterns.
2. Bellabeat should test personalized movement reminders during waking hours when users typically demonstrate lower activity levels.
   Rather than sending notifications at fixed times, the app could use individual activity patterns to identify appropriate opportunities for movement.
3. Bellabeat should explore an integrated wellness experience that helps users monitor both sleep and daily physical activity. Marketing campaigns
   could emphasize Bellabeat's ability to support a broader understanding of personal wellness rather than focusing exclusively on individual fitness metrics.

### Project Files

- scripts/: R analysis code
- outputs/: Summary datasets
- visualizations/: Charts and heatmaps
- report/: Final case study

### Author

Amanda Laucks

Google Data Analytics Professional Certificate
