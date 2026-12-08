# Do Ski Resorts Accurately Report New Snow Totals? 
Evan Bardinelli, Info 4617

Final Project Report, December 7, 2026

# 1. Question and Audience
Every morning of each day during the ski season, resorts update their snow report, announcing how much new snow fell each day and overnight. These numbers are reported independently by resort and not by a regulated group, allowing the possibility of inflated numbers. 

**Research Question:** During the 2025-2026 ski season, did Vail, Copper, and Loveland accurately report new snow totals compared to corresponding SNOTEL stations? 

This project has been inspired by Zinman and Zitzewitz's study, which compared snow reports to alternative government weather readings. They found that resorts report 15 to 20% higher snow totals than nearby snow measurements. My project follows up on these findings, looking to see if the results of my research back up these findings. I chose the 2025-2026 season because it was a year with notably low snowfall totals around the country. 
Before conducting my research, my initial hypothesis was that resorts do, in fact, raise their snow totals. I chose to look at Vail, Copper, and Loveland for two main reasons. The first reason for this choice was that there are nearby SNOTEL stations that would give me a more accurate comparison between the two rather than resorts that are farther from SNOTEL stations. The second reason that I chose these locations is that they are all managed by different parent companies, giving an incentive to inflate their reports to attract more visitors. While these three companies were not my main goal for my research, I found it was an interesting question to try to find the answer to. 

The findings of this question matter most to skiers. Oftentimes, the traffic to go skiing is heavy, especially if snow reports show large amounts of new snow. If reports are inflated, guests are affected and can be underwhelmed by the true conditions. This data is also relevant to understand how resorts make claims about conditions. Resorts have an understandable incentive to boost their snow totals, trying to edge out other resorts and maximise ticket sales and daily visitors. A strong snow report is one of the strongest factors in an increase in guests. In a season with little snowfall, resorts face even more pressure to report higher snow totals. On the other hand, a resort found to give inaccurate snow totals can face strong backlash or greater overall doubt. 

# 2. Background

SNOTEL (Snowpack Telemetry) stations are automated reading stations located throughout the United States, with over 900 reading stations. In Colorado specifically, there are 96 active stations. These stations measure Snow Water Equivalent, how much actual water is in the snow; Snow Depth, measuring the snow height and total snowfall; and other weather and soil related measurements.  Stations report their measurements and readings, published on the USDA website. Due to the government operation and regulation of the SNOTEL stations, the data is reputable and consistently measured and tracked. 
One downside and challenge to SNOTEL data is that snow is measured differently than at resorts. SNOTEL measurements are read at midnight instead of in the morning as resorts report theirs. Another difficulty of the SNOTEL data is that new snow is not directly reported. Instead, the new snow needs to be calculated as the difference between daily readings. This offers another limitation to the accuracy of the data and comparisons. Compacting snow over time can give lower snow totals than immediately measured snow. 
The Wayback Machine is a digital archive that snapshots webpages to be able to go back in time to look at. This was necessary for this project because resorts do not post previous snow reports or totals, and that information would most likely be impossible to get retroactively. 

# 3. Data & Methods

To answer the research question, I compared two sources of snow reports: the 24 hour resort report and the snowfall reported by the closest SNOTEL station. The scope of this research is from December 1st, 2025 to April 1st, 2026, a total of 122 days of snow reports. I paired each resort with the nearby SNOTEL station:   [Vail : 842] [Copper : 415] [Loveland : 602]

I collected the SNOTEL data through the SNOTEL API. For each resort, the station ID was identified and then requests for snow depth (SNWD) and Snow Water Equivalent (WTEQ). Each request was sent with a user agent, identifying myself and what I was using the data for. The recorded data was then saved as a JSON file. To clean the data, I first had to make a data frame that held each date and reading. I calculated the new snow totals based on increases from the previous day's readings. On days where the change was negative, I set the new snow to zero instead of having negative values. I needed to include an extra day in my collection in order to gather a complete data set including December 1st. The result of this data returned 122 days of snow totals per location, 366 days of data in total.  

For the Wayback Machine, I searched each resort's snow total from their respective website, as well as the OnTheSnow account of reported snow totals, in an attempt to gather as much data as possible. For each page, I used the CDX API to return status codes of 200, only capturing data where it was a success. In order to responsibly request from the Wayback Machine, I had a 3 second pause after each request. Each capture was then converted into Mountain Time to give more accurate results. Resorts post snow reports in the morning, and when multiple captures existed for the same day, I kept only the latest one. When there was overlap between resorts' websites and OnTheSnow, I used the resort’s site so no data was miscounted. 

I used BeautifulSoup to get the 24 hour snow total. OnTheSnow and Vail returned the data as JSON; however, Loveland’s site showed the numbers as text next to the 24 hour title. To resolve this, I collected the number next to the title to gather Loveland snow data. 
The Wayback Machine returned only 28 days of usable data between the three resorts. 17 days for Vail, 9 days for Loveland, and 2 days for Copper. None of the days for Copper included any new snow totals. Across all the webpages I looked at, I was only able to capture a small portion of the entire season. This major limitation is covered in the findings and limitations sections. 

# 4. Ethics
Both data sources were collected with responsibility and ethics in mind. SNOTEL is publicly published data that is free to use and access. For the snow reports, I requested archived copies and did not access the live website. Each request included an identifying user agent, identifying me and the class information. Each request also had a brief pause between requests to not overload or exceed requests. All data only included snow statistics and did not contain any identifying or personal information. I only kept snow data, dates of collection, and location names. 

# 5. Findings
The results were very thin, with the Wayback Machine returning 28/366 days, 7.6% of all available days. Additionally, resort data between the three did not return as an even spread, with Vail returning about 60% of all resort data. The lack of reported data strongly limits what conclusions can be drawn.  

Data suggests higher resort reporting numbers
On 10 out of 12 days with recorded snow, resorts overreported compared to SNOTEL measurements by an average of 2.6 inches. This difference is shown in the visualization below, with each dot above the grey line representing an overreported total. 
(![Reported Snow Totals Vs SNOTEL Totals](Visualizations/Reported_Totals_vs_SNOTEL.png) 
Many of the points on the graph above show new snow reported on days where SNOTEL stations measure at or close to zero. This trend does suggest that snowfall is overreported, especially on days or even seasons where snowfall is minimal. 

## Differences Between Resort Reporting

Due to the minimal available resort data, it is difficult to pinpoint if one resort is consistently above the SNOTEL measurements. Loveland was the only resort to report higher snow totals on every day with snow recorded. As seen in the visualization below, each green dot above the dashed line represents days where snow was either recorded as the same or greater than SNOTEL measurements. The black line represents the resort's average difference on days where higher totals were recorded. The largest difference came from Loveland, reporting 8 inches of new snow when SNOTEL measured 0 inches. Vail also showed a similar trend to Loveland, reporting higher on 4 out of 5 snowy days. 
(![Reported Snow Averages Vs SNOTEL Measurements](Visualizations//Ave_dif_report.png) 

## Do the 

# 6. Limitations
## Small Sample 
The biggest limitation holding back stronger conclusions is the sample size. Out of the 122 day season, I was able to only record 28 days of reported resort totals. With such a small sample, it is impossible to accurately and confidently conclude a noticeable difference. The SNOTEL API yielded useful data, but unfortunately there was not much that could be done due to the lack of Wayback Machine data. 
The lack of useful data raises more questions about why, out of an entire season, those specific days are archived. Archived pages are only saved when an automated crawler captures the site or when a person requests a capture. 

## Timing and Collection Differences
SNOTEL stations' daily readings are collected at midnight each day, while resorts account for new snowfall in the morning around 8 am, before the mountain opens for the day. These differences can provide different total measurements and readings, possibly further skewing the data. SNOTEL stations are measured in close but separate locations from resort snow stake meters. This slight difference can allow for discrepancies in actual snowfall, and both readings could possibly be accurate. 
Weather is another variable that could affect snow readings. Warmer or colder temperatures could allow the snow to melt or settle, changing the readings. SNOTEL stations record SWE, which would be a more accurate total of actual snow volume. However, resorts do not record this data, so it would be very difficult to get the matching SWE data. 


## How do the results compare with the original study? 
While the results and conclusions from my research are thin, the data that I was able to collect follows the same trend that the Zinman and Zitzewitz study found. It is important to note that the findings are similar, even with a different scope, more than ten years after the initial study. The main finding of the 2016 study showed a specific positive increase in snow totals on the weekend. With limited data, I was not able to specifically test if this trend was still true. 

# 7. Conclusion 
Snow report data from the 2025-2026 season points towards resorts reporting higher snow totals than independent measurements show. Snow totals from Vail, Copper, and Loveland reported more new snow by an average of 2.6 inches. These results agree with the findings of the 2016 Zinman and Zitzewitz study. This suggests that resorts could possibly be inflating their snow totals. However, due to the lack of Wayback Machine data, the data is not strong enough to be able to confidently conclude that this effect is true. Even with the lack of accessible data, the data shows a higher total about 85% of the time. Unfortunately, I was not able to formulate any conclusion on whether the parent companies make a difference in reporting differences. 

A realistic takeaway from the data is to take resorts' new snow totals with a grain of salt. It can be useful to keep this in mind before committing to go to the mountain for a ski day. While it is likely that resorts do inflate their totals, cross-referencing and consciously checking different snow and news reports can help. 

## How can this be reproduced for more accurate findings? 
The main weakness of this research was the data source. Relying on the Wayback Machine meant that I was relying on whatever was accessible. Due to the time constraints and limitations of this project, I was not able to do this, but daily scraping of the entire season would give a much more accurate and thorough data set. This would yield a full season of snow data without the missing gaps. Additionally, including a larger data set with more mountains would produce enough data to measure the effect. This would allow you to confidently conclude the actual accuracy of resorts' snow readings. 

## AI Use
I used AI to help with writing and debugging data collection and cleaning code, compiling my data in a clean and organized manner. I checked any suggestions or revisions, running all blocks myself. I reviewed and edited all notebooks that I used, as well as the report. 
