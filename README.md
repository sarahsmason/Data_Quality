# Data Quality: Sample Patient Records Data Quality Monitor
 
A Power BI work sample that shows which patient records need review, which department to look at first, and what to fix.
 
**[View the project page](https://sarahsmason.github.io/Data_Quality/)**
 
> **Sample data.** The 50 records are made up for practice. They are not real patients.
 
![Dashboard with a summary line, four cards, three filters, and a chart of records for review against total records by month](dashboard.png)
 
## Key findings
 
- **10 of 50 records need review (20%).** Half have an invalid visit date, and half are missing a date of birth.
- **Primary Care is the place to start.** It has the most records needing review (4) and the highest rate (31%).
- **The quality score is 80%,** 18 points under the 98% benchmark.
 
## Report pages
 
| Page | What it answers |
|---|---|
| **Data Quality Monitor** | How many records need review, where they are, and how quality compares with the benchmark |
| **Action Report** | What to fix, by visit month and department, with record IDs |
 
![Action report table with counts for each issue and a required action](action-report.png)
 
## Data quality rules
 
A record needs review if it fails by not meeting quality rules due to a defines issue. The record would check off at least one:
 
| Issue | Rule |
|---|---|
| **Missing DOB** | The date of birth is blank |
| **Invalid date** | The visit date is not a real date, is before the date of birth, or is after 12/28/2026 |
| **Repeat ID** | The patient ID and visit date both match an earlier record |
 
A different visit date makes an entry unique and valid, not a duplicate record. Counting every repeated ID as an error would have flagged 14 records instead of 10, and pointed to Dermatology instead of Primary Care.
 
## How it was built
 
1. **Power Query** cleans the data and keeps the original text of each visit date, so bad values can still be traced.
2. **DAX** labels each record with one issue type, then calculates the review rate, validity and quality score.
3. **Report pages** show the results, with filters for department, visit month and issue type.
 
The project page includes the main DAX formulas.
 
## Limits
 
- Fifty records is a small sample, so one or two records can change a department's rate.
- Valid visit dates in this report only run from 1/1/2026 to 12/28/2026.
- The 98% benchmark was chosen for this sample. 
 
## Files
 
| File | Purpose |
|---|---|
| `index.html` | Project page, published with GitHub Pages |
| `dashboard.png` | Image of the Data Quality Monitor page |
| `action-report.png` | Image of the Action Report page |
 
## Credits and use
 
Built in Power BI Desktop with help from Claude, an AI assistant, for testing and build the pages.
 
© 2026 Sarah Mason. All rights reserved. This project is shared as a work sample. You may view it, but please ask before copying or reusing any part of it.
 
