# 4617-Snowfall-Data-Project || Evan Bardinelli

## Research Question: 
In the 2025-2026 ski season, spanning from December 1st, 2025 to April 1st, 2026, did Vail, Copper, and Loveland report higher new snow measurements than corresponding SNOTEL stations? 

This project examines measured snow totals from three Colorado ski resorts, each one operated by a different parent company. Each mountain was paired with a nearby SNOTEL station, operated by the US Department of Agriculture. The scope of the project spans the 2025-2026 season, a notably low snow season. The results of this data are important to all skiers and riders, allowing for a better understanding of the true snow conditions. This project looked to back up the results of a 2016 study by Zinman and Zitzewitz.

See more about the 2016 study: https://www.aeaweb.org/research/when-do-ski-resorts-exaggerate-new-snowfall



## Data Collection 
1. SNOTEL API - Independent Snow Totals
- 366 Total Days of Data - 122 days from each individual resort
- Snowfall totals are not reported as daily totals, so I had to calculate the daily differences to find new snow totals
  - Vail Resort - Station 842

  - Copper Mountain - Station 415

  - Loveland Basin - Station 602
 
2. Wayback Machine CDX API - Resort Reported Totals
   - 28 Total Days of Report data across all three resorts
     - 12 Total Days of Reported New Snow
     - 16 Total Days of No New Snow Reported
   -  Used BeautifulSoup to parse data
   
    
- Ethical Collection and Personal Information
  - No data included any personal information or information that needed to be excluded from final submission
  - SNOTEL Data is public government data
 
## Methods
- SNOTEL depth calculation for each specified resort. 
- Searched archived resort pages and listed successful runs
- Extracted snow totals for each source and combined data sets on matching dates with new snow reported
- Ignored days with no new snow to find average gap between resorts' reported amounts and SNOTEL readings


## Findings & Limitations
  - Full report covers all findings
- SNOTEL Data provided all necessary data for snow, Wayback Machine gave very small amounts of captures. 
- On 10 out of 12 days with matching new snow reports, resorts overreported snow totals by an average of 2.6 inches.
- Results follow initial 2016 study findings
  - Results are not thorough enough to make any concrete conclusions
- Snow totals are taken at different times for each source, which may yield data that is not completely accurate
  

## AI Use Disclosure
- I used AI (Claude) to help write and debug the collection and cleaning of my data. I also used it to help enhance and strengthen my visualizations. I also used it for help with formatting both the data and the help with the Github repository. I also used Claude for help with adding On the Snow to my collection and for collecting metric Data information
