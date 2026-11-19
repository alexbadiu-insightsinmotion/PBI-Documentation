<img width="1280" height="720" alt="220 - Image - Title - Period Comparison" src="https://github.com/user-attachments/assets/61370f67-13db-4599-ad9c-c01e3139b9c4" />

## Period Comparison

*November 19, 2026*

Deneb/Vega-Lite can be used to present time series data in a ***Period Comparison*** visual. While two such visuals (one for months; one for quarters) were released publicly about 2 1/2 years ago on the *Deneb Showcase* section of the *Enterprise DNA Support Forum* (now retired), the updated version presented here has additional features, including:
- runtime user-selection of period granularity (or view) (months; quarters)
- runtime user-selection of year
- runtime user-selection of main period (P1) and comparison period (P2) (months; quarters)
- line chart with daily value, 7-day running average, full-height coloured rectangles to highlight the selected periods
- 2 separate sections for period statistics and variance between periods
- the addition of a -100% to +100% bar chart to the metrics section to help visualize the variance
- a ***custom tooltip*** presenting daily value, 7-day running average value, period (or year) average, and daily rank within the period (or year)

<br>

https://github.com/user-attachments/assets/add5ccc0-e0f4-4fa3-91fc-f74a2a29f906

<br>

> [!NOTE]
> *There remains a minor display issue with the layering of axis Y-axis gridlines and X-axis labels; the issue is left for future development.*

> [!NOTE]
> *I'd like to give special mention and thanks to my co-contributor [Alex Badiu](linkedin.com/in/alexandru-badiu) who took my initial historic visual and greatly enhanced the design (both content and layout) ... his ideas made for a much more effective (and attractive) visual ... thanks Alex!*

> [!NOTE]
> *This is by far the largest template I've worked on to date ... over 2,500 lines of code, over 70 layered marks in the specification section, and over 45 named styles in the config section; the performance of the template remains impressive ... kudos (again, as always) to [Daniel Marsh-Patrick](https://nz.linkedin.com/in/daniel-m-p) for his incredible work providing such a wonderful tool ... thanks Daniel!*

<details closed>
<summary>Supporting Power BI Artifacts</summary>
    
Outside of the existing [Dates] and [Sales] tables, the implementation depends on 3 supporting period tables, 5 supporting measures, and 4 native Power BI slicers.

Here's the data model of the dates, sales, period, and measure tables:

<img width="1149" height="409" alt="220 - Image - Period Comparison - Data Model" src="https://github.com/user-attachments/assets/c11abd06-164c-41af-88ed-2d77b2a8831b" />

Here's the measure code:

``` dax
Selected Granularity = COALESCE( SELECTEDVALUE( 'Period Granularity'[Granularity] ), 1 )
```

``` dax
Selected Period 1 = COALESCE( SELECTEDVALUE( 'Period Items 1'[Period Number] ), 1 )
```

``` dax
Selected Period 2 = COALESCE( SELECTEDVALUE( 'Period Items 2'[Period Number] ), 2 )
```

*NOTE: Adjust the [Selected Year] and [Total Sales] measures to suit the dataset*

``` dax
Selected Year = SELECTEDVALUE( Dates[Year] )
```

``` dax
Total Sales = SUM( Sales[Sales])
```

A TMDL script file is linked below that can be used to create these supporting Power BI artifacts.

</details>

<hr>

This template uses the latest Deneb version (2.0.1; October 2026) and illustrates a number of Deneb/Vega-Lite features, including:

<br>

0 - General:
- a standard Power BI dataset
- a shared ***transform*** block with:
    - an ***aggregate*** transform to ensure the dataset (moving forward) contains only a single value for each day
    - 2x ***calculate*** transforms to assign internal names to the Power BI dataset fields
    - 3x ***calculate*** transforms to extract date components (year, quarter, and month)
    - 2x ***calculate*** transforms to determine the start and end of each day (00:00:00.000 and 23:59:59.999)
    - a ***filter*** transform to ensure there that dataset contains only dates within the selected year (likely not necessary, but included to deal with possible dataset model incompleteness)
    - a ***window/mean*** transforms to determine the 7-day rolling average
    - 4x ***calculate*** transforms to determine period identifiers and membership
    - 2x ***joinaggregate*** transform to determine the year statistics (average; count)
    - 5x ***joinaggregate*** transform to determine the period statistics (average; sum; max; min; count)
- a shared ***params*** block with:
    - 4x ***expr*** parameters to extract the Power BI slicer selections from the dataset (granularity; year; period 1; period 2)
    - an ***expr*** parameter to determine the period months (3; 1)
    - 2x ***expr*** parameters to compose the period labels
    - 2x ***expr*** parameters to determine the start and end of the year (yyyy-01-01T00:00:00.000 and yyyy-12-31T23:59:59.999)
    - 4x ***expr*** parameters to determine the start and end of ear selected period (yyyy-mm-01T00:00:00.000 and yyyy-mm-ddT23:59:59.999)
    - an ***expr*** parameter to determine the max value for the Y-axis
        - uses ***ceil/extent/pluck*** to get the maximum dataset value then rounds-up to the nearest 100,000 (user to adjust to suit dataset)
    - 4x ***expr*** parameters to set the main colours (daily line; rolling average line; period 1, period 2)
    - 4x ***value*** parameters to set the chart positions (x1, x2, y1, y2)
    - 3x ***value*** parameters to set the custom tooltip characteristics (width; height; row height)
    - a ***value*** parameter to set the legend Y position
- a shared ***encoding*** block with:
    - a ***temporal*** X-axis with:
        - a ***scale/domain/range*** block with ***domain*** set to a 2-member array of the start and end date of the selected year and ***range*** set to a 2-member array of start and end pixels
        - an ***axis*** block with:
            - ***tickCount*** set to [month] (resolves the ***temporal*** scale to a monthly grid)
            - ***labelOffset*** set to an expression to display the label at the mid-point of each month band (in pixels)
            - ***labelExpr*** set to an expression to display the month using Power BI formatting as enabled by Deneb
            - ***zindex*** set to 1 (to display the axis above all marks)
            - ***offset*** set to align the X-axis with the Y-axis zero-value
    - a ***quantitative*** Y-axis with:
        - a ***scale/domain/range*** block with ***domain*** set to a 2-member array of zer and the max Y value calculated above and ***range*** set to a 2-member array of start and end pixels
        - an ***axis*** block with:
            - ***offset*** set to align the Y-axis directly abovve the X-axis start date value
            - ***zindex*** set to 1 (to display the axis above all marks) 
            - ***labelOffset*** set to an expression to display the label at the mid-point of each month band (in pixels)
            - ***formatType/format*** key:value pairs to format the Y-axis values using a 3-part Power BI format string as enabled by Deneb
- a ***layer*** block for the page, background card, chart title, legend, period background rectangles, line chart, period summary, period variance, and period metrics)

<br>

1 - Page:
- a single-record dataset
- a nested ***transform*** block with:
    - 3x ***calculate*** transforms to set the eyebrow, title, and subtitle values
    - a ***calculate*** transform to add "hair spaces" (non-printing characters) between the eyebrow characters (to expand the display)
- 3x ***text*** marks to display the eyebrow, title, and subtitle labels (each using a ***named style***)
- 2x ***rect*** marks to display the P1 and P2 chips (each using a ***named style***)
- 4x ***text*** marks to display the granularity, year, P1, and P2 labels (each using a ***named style***)

<br>

2 - Background Cards:
- a 5-record hard-coded dataset (1 record for the coordinates for each background rectangles [x1, x2, y1, y2])
- a ***rect*** mark using a custom style to render the 5 background rectangles
- a ***named style***

<br>

3 - Chart Title:
- a single-record dataset
- a ***text*** mark to display the chart title
- a ***named style***

<br>

4 - Legend:
- a 5-record hard-coded dataset (1 record for each legend item)
- an ***arc*** mark with ***radius=0*** (to display the legend only) and ***filled=false*** (to prevent filling of the legend item symbols)
- ***color*** encoding with:
    - a ***scale/domain/range*** block with legend items and expressions for the item colours
    - a ***legend*** block with expressions for:
        - ***symbolType***: stroke (lines), circle (max), square (min)
        - ***symbolSize***: 100 (max; min)
        - ***symbolDash***: [4, 3] (average)

<br>

5 - Period Background Rectangles:
- a ***layer*** block for the period 1 highlight and period 2 highlight

<br>

5a - Period 1 Highlight:
- a nested ***transform*** block with:
    - a ***filter*** transform to restrict the dataset to those records in period 1
    - 2x ***calculate*** transforms to convert the period 1 start and end date parameters into fields
    - a ***window/rank*** transform to rank the records ascending by date (so earliest is ranked 1)
    - a ***filter*** transform to restrict the dataset to a single record for the earliest date in period 1
- a nested ***layer*** block for the period 1 background rectangle and top bar

<br>

5a1 - Period 1 Background Rectangle:
- a ***rect*** mark with:
    - X1 and X2 set to the period 1 start and end dates
    - Y1 and Y2 set to zero and the maximum Y value (as calculated in the shared ***params*** section above)
    - a ***named style***

<br>

5a2 - Period 1 Top Bar:
- a ***line*** mark with:
    - X1 and X2 set to the period 1 start and end dates
    - Y set to the maximum Y value (as calculated in the shared ***params*** section above)
    - a ***named style***

<br>

5b - Period 2 Highlight:
- a nested ***transform*** block with:
    - a ***filter*** transform to restrict the dataset to those records in period 2 and only if the selected periods are different
    - 2x ***calculate*** transforms to convert the period 2 start and end date parameters into fields
    - a ***window/rank*** transform to rank the records ascending by date (so earliest is ranked 1)
    - a ***filter*** transform to restrict the dataset to a single record for the earliest date in period 2
- a nested ***layer*** block for the period 2 background rectangle and top bar

<br>

5b1 - Period 2 Background Rectangle:
- a ***rect*** mark with:
    - X1 and X2 set to the period 2 start and end dates
    - Y1 and Y2 set to zero and the maximum Y value (as calculated in the shared ***params*** section above)
    - a ***named style***

<br>

5b2 - Period 2 Top Bar:
- a ***line*** mark with:
    - X1 and X2 set to the period 2 start and end dates
    - Y set to the maximum Y value (as calculated in the shared ***params*** section above)
    - a ***named style***

<br>

6 - Line Chart: 
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - (no filter as all daily records for the selected year are required)
- a ***layer*** block for the daily line, period peaks (max and min), 7-day rolling average, 7-day rolling average for period 1, period 1 average line, 7-day rolling average for period 2, period 2 average line, custom tooltip position, custom tooltip content, and hover columns

<br>

6a - Daily Line:
- a ***line*** mark with:
    - X set to the date and Y set to the value
    - linear ***interpolation*** (no smoothing)
    - a ***named style***

<br>

6b - Period Peaks:
- a nested shared ***encoding*** block with X set to the date and Y set to the value
- a ***layer*** block for the period 1 maximum, period 2 maximum, period 1 minimum, and period 2 minimum

<br>

6b1 - Period 1 Maximum:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the record(s) with the maximum value in period 1
- a ***point/circle*** mark using the period 1 colour (set in the shared ***params*** section above)
- a ***named style***

<br>

6b2 - Period 2 Maximum:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the record(s) with the maximum value in period 2
- a ***point/circle*** mark using the period 2 colour (set in the shared ***params*** section above)
- a ***named style***

<br>

6b3 - Period 1 Minimum:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the record(s) with the minimum value in period 1
- a ***point/square*** mark using the period 1 colour (set in the shared ***params*** section above)
- a ***named style***

<br>

6b4 - Period 2 Minimum:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the record(s) with the minimum value in period 2
- a ***point/square*** mark using the period 2 colour (set in the shared ***params*** section above)
- a ***named style***

<br>

6c - 7-day Rolling Average Line:
- a ***line*** mark with:
    - X set to the date and Y set to the 7-day rolling average value
    - monotone ***interpolation*** (smoothing)
    - a ***named style***

<br>

6d - 7-day Rolling Average for Period 1:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the records in period 1
- a ***line*** mark with:
    - X set to the date and Y set to the 7-day rolling average value
    - monotone ***interpolation*** (smoothing)
    - a ***named style*** (using the period 1 colour)

<br>

6e - Average for Period 1:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the records in period 1
- a ***line*** mark with:
    - X set to the date and Y set to the average value for period 1
    - a ***named style*** (using the period 1 colour)

<br>

6f - 7-day Rolling Average for Period 2:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the records in period 2
- a ***line*** mark with:
    - X set to the date and Y set to the 7-day rolling average value
    - monotone ***interpolation*** (smoothing)
    - a ***named style*** (using the period 1 colour)

<br>

6g - Average for Period 2:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the records in period 2
- a ***line*** mark with:
    - X set to the date and Y set to the average value for period 2
    - a ***named style*** (using the period 1 colour)

<br>

6h - Custom Tooltip Position:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to the "hovered" day
- a ***layer*** block for the full-height vertical rule, the hovered day background "pill", and the day text

<br>

6h1 - Hover Day Vertical Rule:
- a ***rule*** mark using a ***named style***

<br>

6h2 - Hover Day Pill:
- a ***rect*** mark with:
    - hard-coded Y position below the X-axis domain (so below Y=0)
    - a ***named style***

<br>

6h3 - Hover Day Text:
- a ***text*** mark with:
    - the hovered day using a ***Power BI format string*** as enabled by Deneb
    - a ***named style***

<br>

6h4 - Hover Day Daily Point:
- a ***point/circle*** mark with:
    - Y = daily value
    - on-mark ***fill colour*** set to match the chart background
    - a ***named style***

<br>

6h5 - Hover Day Average Point:
- a nested ***transform*** block with:
    - a ***calculate*** transform to determine point fill colour
- a ***point/circle*** mark with:
    - Y = 7-day rolling average value
    - on-mark ***fill colour*** as determined in the nested ***transform*** block above
    - on-mark ***stroke colour*** set match the background colour (to simulate a "halo" thus enhancing the point display)
    - a ***named style***

<br>

6j - Custom Tooltip Content:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - 2x ***window/rank*** transforms to determine the yearly and period ranking
    - a ***filter*** transform to restrict the dataset to the "hovered" day
    - a ***calculate*** transform to determine the tooltip eyebrow text
    - a ***calculate*** transform to add "hair spaces" (non-printing characters) between the eyebrow characters (to expand the display)
    - a ***calculate*** transform to determine the tooltip headline (date) text using a ***Power BI format string*** as enabled by Deneb
    - a ***calculate*** transform to determine the array of tooltip labels (dates displayed using ***Power BI format strings*** as enabled by Deneb)
    - a ***calculate*** transform to determine the difference (compared to the period or year [depending on the "hovered" date])
    - a ***calculate*** transform to format the difference as a percentage (using a 3-part ***Power BI format string*** as enabled by Deneb) and replacing the hyphen with an "em dash" to enhance the display
    - a ***calculate*** transform to determine the rank (within year or period)
    - a ***calculate*** transform to determine the array of tooltip values (daily value and 7-day rolling average value only; percent and rank are calculated separately below)
- a nested ***shared encoding*** block with:
    - X = the hovered date
    - Y = the 7-day rolling average
- a ***layer*** block for the tooltip card, accent top bar, chip, eyebrow, headline, divider, labels, and values

6j1 - Tooltip Card:
- a ***rect*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +130 px and Oct-Dec: -130 px)
    - a ***named style***
<br>

6j2 - Tooltip Accent Top Bar:
- a ***rect*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +130 px and Oct-Dec: -130 px)
    - conditional ***colour*** (in P1 = period 1 colour; in P2 = period 2 colour; else rolling average colour)
    - a ***named style***

<br>

6j3 - Tooltip Chip:
- a ***rect*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +28 px and Oct-Dec: -232 px)
    - conditional ***colour*** (in P1 = period 1 colour; in P2 = period 2 colour; else rolling average colour)
    - a ***named style***

<br>

6j4 - Tooltip Eyebrow:
- a ***text*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +40 px and Oct-Dec: -220 px)
    - a ***named style***

<br>

6j5 - Tooltip Headline:
- a ***text*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +20 px and Oct-Dec: -240 px)
    - a ***named style***

<br>

6j6 - Tooltip Divider:
- a ***rect*** mark with:
    - static ***width*** (220 px)
    - conditional ***xOffset*** (Jan-Sep: +130 px and Oct-Dec: -130 px)
    - a ***named style***

<br>

6j7 - Tooltip Labels:
- a ***text*** mark with:
    - conditional ***xOffset*** (Jan-Sep: +20 px and Oct-Dec: -240 px)
    - a ***named style***

<br>

6j8 - Tooltip Values (1-2) [daily; 7-day rolling average]:
- a ***text*** mark with:
    - right ***alignment***
    - conditional ***xOffset*** (Jan-Sep: +240 px and Oct-Dec: -20 px)
    - a ***named style***

<br>

6j9 - Tooltip Values (3) [difference]:
- a ***text*** mark with:
    - right ***alignment***
    - conditional ***xOffset*** (Jan-Sep: +240 px and Oct-Dec: -20 px)
    - conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral) 
    - a ***named style***

<br>

6j10 - Tooltip Values (4) [rank]:
- a ***text*** mark with:
    - right ***alignment***
    - conditional ***xOffset*** (Jan-Sep: +240 px and Oct-Dec: -20 px)
    - a ***named style***

<br>

6k - Hover Columns:
- a nested ***params*** block with:
	- a ***point*** selection to respond to the pointerover event (clear on pointerout) and a ***resolve/global*** key:value pair to make the hovered date parameter available globally so it can be instantiated and used as needed by other marks
- a ***rect*** mark with:
    - X = hovered date
    - Y = full-height
    - ***transparent*** colour (to respond to the hover event without affecting the display of the marks beneath it)
    - a ***named style***

<br>

7 - Period Summary:
- a ***layer*** block for the period 1 and period 2 containers

<br>

7a - Period 1 Container:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to records in period 1
    - an ***aggregate/mean*** transform to reduce the dataset to a single record (9 fields are passed-through via the ***groupby** modifier)
    - 3x ***calculate*** transforms to determine the period, period and year, and count of days labels
- a ***layer*** block for the period 1 chip, chip label, period and year label, total, and footnote

<br>

7a1 - Period 1 Chip:
- a ***rect*** mark with:
	- period 1 ***colour***
    - a ***named style***

<br>

7a2 - Period 1 Chip Label:
- a ***text*** mark with:
	- center ***alignment***
 	- text = period label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

7a3 - Period 1 Period and Year Label:
- a ***text*** mark with:
	- left ***alignment***
 	- text = period and year label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

7a4 - Period 1 Total Label:
- a ***text*** mark with:
	- left ***alignment***
 	- text = total value (formatted with a ***Power BI format string*** as enabled by Deneb)
    - a ***named style***

<br>

7a5 - Period 1 Footnote:
- a ***text*** mark with:
	- left ***alignment***
 	- text = period count of days label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

7b - Period 2 Container:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to records in period 2 (or if the period 1 and period 2 selections are the same)
    - an ***aggregate/mean*** transform to reduce the dataset to a single record (9 fields are passed-through via the ***groupby** modifier)
    - 3x ***calculate*** transforms to determine the period, period and year, and count of days labels
- a ***layer*** block for the period 2 chip, chip label, period and year label, total, and footnote

<br>

7b1 - Period 2 Chip:
- a ***rect*** mark with:
	- period 2 ***colour***
    - a ***named style***

<br>

7b2 - Period 2 Chip Label:
- a ***text*** mark with:
	- center ***alignment***
 	- text = period label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

7b3 - Period 2 Period and Year Label:
- a ***text*** mark with:
	- left ***alignment***
 	- text = period and year label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

7b4 - Period 2 Total Label:
- a ***text*** mark with:
	- left ***alignment***
 	- text = total value (formatted with a ***Power BI format string*** as enabled by Deneb)
    - a ***named style***

<br>

7b5 - Period 2 Footnote:
- a ***text*** mark with:
	- left ***alignment***
 	- text = period count of days label (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

8 - Variance:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to only records in period 1 and period 2
    - 2x ***aggregate*** transforms to reduce the dataset to 2 records (one for each period)
    - 6x ***calculate*** transforms to determine the period 1 & 2 values for period, total, and count of days
    - 6x ***aggregate*** transforms to reduce the dataset to a single record
    - 2x ***calculate*** transforms to determine the variance and variance percent
    - 2x ***calculate*** transforms to determine the period 1 and period 2 daily averages
    - a ***calculate*** transform to determine the variance title
    - a ***calculate*** transform to add "hair spaces" (non-printing characters) between the variance title characters (to expand the display)
    - a ***calculate*** transform to determine the variance footnote (using an array to allow a multi-line display)
- a ***layer*** block for the variance title, arrow, value, variance percent pill, label, and variance footnote

<br>

8a - Variance Title:
- a ***text*** mark with:
	- left ***alignment***
 	- text = variance title (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

8b - Variance Arrow:
- a ***point*** mark with:
	- conditional ***shape*** ((if > 0 then triangle-up if < 0 then triangle-down else stroke)
    - conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)

<br>

8c - Variance Value:
- a ***text*** mark with:
	- left ***alignment***
 	- conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)
 	- text = variance value (formatted with a 3-part ***Power BI format string*** as enabled by Deneb)
    - a ***named style***

<br>

8d - Variance Percent Pill Rectangle:
- a ***rect*** mark with:
	- left ***alignment***
  	- conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)
  	- conditional ***opacity*** (if = 0 then 10% else 50%)
 	- text = variance title (as calculated in the ***transform*** block above)
    - a ***named style***

<br>

8e - Variance Percent Pill Text:
- a ***text*** mark with:
	- center ***alignment***
  	- conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)
  	- conditional ***opacity*** (if = 0 then 100% else 75%)
   	- text = variance percent value (formatted with a 3-part ***Power BI format string*** as enabled by Deneb)
    - a ***named style***

<br>

8f - Variance Footnote:
- a ***text*** mark with:
	- left ***alignment***
 	- conditional ***yOffset*** (if 2 lines then 120 elseif 1 line then 110)
 	- text = variance footnote array (as calculated in the ***transform*** block above)
  		- *(Vega-Lite inherently displays an array on multiple lines)*
    - a ***named style***

<br>

9 - Metrics:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to only records in period 1 and period 2
    - 4x ***aggregate*** transforms to reduce the dataset to 8 records (4 for each period; min, mean, max, sum)
		- *(3 fields are passed-through via the ***groupby** modifier)*
    - a ***fold*** transform to restructure the dataset by period (so [key] and [value] properties for each period), 2 each for min, mean, max, and sum
    - 5x ***calculate*** transforms to determine period 1 value, period 2 value, metric composite label, metric 1-character ID, and metric 2-character ID
    - a ***window/lead*** transform get the period 2 value for each metric and copy into the associated period 1 record
    - a ***filter*** transform to reduce the dataset to 4 records (one for each metric)
    - a ***calculate*** transform to handle the case when P1 and P2 are the same value
    - 2x ***calculate*** transforms to determine the variance and variance percent
    - a ***calculate*** transform to set an array of static X position values (in pixels) [table column positions]
    - a ***calculate*** transform to determine the dynamic Y position values (in pixels) [table row positions]
- a ***layer*** block for the metrics title, metric headers, and metric values

<br>

9a - Metric Title:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***calculate*** transform to set the metric title
    - a ***calculate*** transform to add "hair spaces" (non-printing characters) between the metric title characters (to expand the display)
- a ***text*** mark using a ***named style***

<br>

9b - Metric Headers:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to a single record
    - a ***calculate*** transform to determine the metrics footnote array
- a ***layer*** block for the metric, P1 value, P2 value, variance, and variance percent headers, and the footnote text

<br>

9b1 - Metric Name Header:
- a ***text*** mark with:
	- left ***alignment***
 	- X position extracted by index [0] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9b2 - Period 1 Header:
- a ***text*** mark with:
	- right ***alignment***
 	- X position extracted by index [1] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9b3 - Period 2 Header:
- a ***text*** mark with:
	- right ***alignment***
 	- X position extracted by index [2] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9b4 - Variance Header:
- a ***text*** mark with:
	- right ***alignment***
 	- X position extracted by index [3] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9b5 - Variance Percent Header:
- a ***text*** mark with:
	- left ***alignment***
 	- X position extracted by index [4] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9b6 - Metrics Footnote:
- a ***text*** mark with:
	- left ***alignment***
    - a ***named style***

<br>

9c - Metric Values:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - 5x ***calculate*** transforms to determine the X positions (in pixels) for the variance percent bar chart
- a ***layer*** block for the metric names, dividers, P1 values, P2 values, variances, variance percents, variance percent bar chart background bar, variance percent bar chart foreground bar, variance percent bar chart [under -100% or over +100%] triangle

<br>

9c1 - Metric Name:
- a ***text*** mark with:
	- left ***alignment***
 	- conditional ***fontWeight*** (if total then bold else normal)
   	- X position extracted by index [0] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9c2 - Metric Dividers:
- a ***rule*** mark with:
 	- conditional ***strokeWidth*** (if 1 or 4 then 3 else 1)
    - X position extracted by index [0] from the static array (as set in the ***transform*** block above)
    - X2 position extracted by index [4] from the static array (as set in the ***transform*** block above)
    - a ***named style***

<br>

9c3 - Period 1 Values:
- a ***text*** mark with:
	- right ***alignment***
 	- conditional ***fontWeight*** (if total then bold else normal)
  	- X position extracted by index [1] from the static array (as set in the ***transform*** block above)
    - text formatted with a ***Power BI format string*** as enabled by Deneb
    - a ***named style***

<br>

9c4 - Period 2 Values:
- a ***text*** mark with:
	- right ***alignment***
 	- conditional ***fontWeight*** (if total then bold else normal)
  	- X position extracted by index [2] from the static array (as set in the ***transform*** block above)
  	- text formatted with a ***Power BI format string*** as enabled by Deneb
    - a ***named style***

<br>

9c5 - Variance:
- a ***text*** mark with:
	- right ***alignment***
 	- conditional ***fontWeight*** (if total then bold else normal)
  	- conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)
  	- X position extracted by index [3] from the static array (as set in the ***transform*** block above) 
    - text formatted with a 3-part ***Power BI format string*** as enabled by Deneb 
    - a ***named style***

<br>

9c6 - Variance Percent:
- a ***text*** mark with:
	- right ***alignment***
 	- conditional ***fontWeight*** (if total then bold else normal)
    - conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral)
  	- X position extracted by index [4] from the static array (as set in the ***transform*** block above) 
    - text formatted with a 3-part ***Power BI format string*** as enabled by Deneb - 
    - a ***named style***

<br>

9c7 - Variance Percent Bar Chart Background Bar:
- a ***bar*** mark with:
   	- X position extracted by index [4] from the static array (as set in the ***transform*** block above) - 60 pixels
  	- X2 position extracted by index [4] from the static array (as set in the ***transform*** block above)  
    - a ***named style***

<br>

9c8 - Variance Percent Bar Chart Foreground Bar:
- a ***bar*** mark with:
	- conditional ***cornerRadiusXX*** (if positive then TopRight and BottomRight = 4 if negative then TopLeft and BottomLeft = 4 else 0)
    - conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral) 
    - a ***named style***

<br>

9c9 - Variance Percent Bar Chart Triangle:
- a nested ***transform*** block with:
    - a _DEV_ID to help identify the dataset in the Deneb ***data pane***
    - a ***filter*** transform to restrict the dataset to those records with variance percent < -1 or variance percent > +100)
- a ***point*** mark with:
	- conditional ***shape*** (if variance percent < -1 triangle-down else if variance percent > +1 then triangle-up else null)
    - conditional ***colour*** using ***Power BI theme sentiment colours*** as enabled by Deneb (if > 0 then positive if < 0 then negative else neutral) 
    - a ***named style***

<br>

10 - Config:
- configuration values set for:
    - border colour ([stroke] set to transparent [null])
    - background colour (#F3EFE8)
    - global font family (Segoe UI)
	- X axis attributes (title [off], ticks [on; #C9C9C9], domain [on; #C9C9C9], grid [off], and labels (font size, weight, style, colour)
    - Y axis attributes (title [off], ticks [on; #C9C9C9], tickCount [5], domain [on; #C9C9C9], grid [on; #E3E3E3], and labels (font size, weight, style, colour)
    - legend attributes (title [off], direction [horizontal], symbolStrokeWidth [1], and labels (font size, colour, offset)
- named styles:
	- page font attributes [eyebrow, title, subtitle] (family, size, weight, style, colour)
 	- slicer chip attributes (cornerRadius)
	- slicer font attributes (family, size, weight, style, colour)
	- card attributes (cornerRadius; fill colour; stroke width, colour, and opacity) *** CONFIRM ***
 	- background rectangle attributes (colour, opacity)
 	- background rectangle top bar attributes (strokeWidth, colour, opacity)
	- chart title font attributes (family, size, weight, style, colour)
 	- chart line attributes [daily, rolling average, P1 rolling average, P2 rolling average, P1 average, P2 average] (strokeWidth, colour)
	- peak point attributes (size, strokeWidth, colour)
	- tooltip hover column attributes (colour = transparent)
 	- tooltip hover vertical rule attributes (stroke width, dash, colour)
  	- tooltip hover date pill rectangle attributes (cornerRadius, colour)
  	- tooltip hover date pill text attributes (font family, size, weight, style, colour)
  	- tooltip hover point style [daily, rolling average] (size, stroke width, colour, opacity)
    - tooltip card rectangle (colour, opacity, stroke colour, stroke width, corner radius)
    - tooltip accent top bar and chip attributes (corner radius)
    - tooltip text font attributes [eyebrow, headline, labels, values] (family, size, weight, style, colour)
    - tooltip divider rectangle attributes (height, colour, opacity)
    - kpi period chip rectangle attributes (corner radius)
    - kpi period text attributes [chip, period-and-year, total, footnote] (font family, size, weight, style, colour)
    - variance text attributes [title, value, percent, footnote] (font family, size, weight, style, colour)
    - variance percent pill rectangle attributes (corner radius, opacity)
    - metrics text attributes [title, header, value, footnote] (font family, size, weight, style, colour)
    - metrics divider rule attributes (colour)
    - metrics variance percent bar attributes [background, foreground] (corner radius, colour))
 
<hr>
 
<details closed>
<summary>Here's the template JSON code:</summary>

``` json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "usermeta": {
    "information": {
      "uuid": "f8e72c53-dec2-4964-9f99-df284ceafa1f",
      "generated": "2026-11-19T16:07:52.225Z",
      "previewImageBase64PNG": "data:image/png;base64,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",
      "name": "Period Comparison",
      "description": "A simple smoothed line chart with 7-day rolling average and two background periods (either quarters or months; user-selectable via Power BI button slicer) highlighted with rectangles, period summaries, variance between periods, and a comparison metrics section",
      "author": "Greg Philps"
    },
    "deneb": {
      "build": "2.0.0",
      "metaVersion": 2,
      "provider": "vegaLite",
      "providerVersion": "6.4.3"
    },
    "interactivity": {
      "tooltip": true,
      "contextMenu": true,
      "contextMenuSelector": true,
      "selection": false,
      "selectionMode": "simple",
      "highlight": false,
      "dataPointLimit": 50
    },
    "config": "{\r\n  \"view\": {\r\n    \"stroke\": null\r\n  },\r\n  \"background\": \"#F3EFE8\",\r\n    // \"background\": \"transparent\",\r\n  \"autosize\": {\r\n    \"type\": \"fit\",\r\n    \"contains\": \"padding\"\r\n  },\r\n  \"font\": \"Segoe UI\", // global font\r\n  \"axisX\": {\r\n    \"title\": null,\r\n    \"ticks\": true,\r\n    \"tickColor\": \"#C9C9C9\",\r\n    // number of ticks controlled by [timeunit-month] (12)\r\n    \"domain\": true,\r\n    \"domainColor\": \"#C9C9C9\",\r\n    \"grid\": false,\r\n    \"labels\": true,\r\n    // \"labelFlush\": 2, // align the first and last axis labels flush with the scale range\r\n    \"labelFontSize\": 12,\r\n    \"labelFontWeight\": \"normal\",\r\n    \"labelFontStyle\": \"italic\",\r\n    \"labelColor\": \"#969696\"\r\n  },\r\n  \"axisY\": {\r\n    \"title\": null,\r\n    \"ticks\": true,\r\n    \"tickColor\": \"#C9C9C9\",\r\n    // adjust number of ticks to suit dataset\r\n    \"tickCount\": 5,\r\n    \"domain\": true,\r\n    \"domainColor\": \"#C9C9C9\",\r\n    \"grid\": true,\r\n    \"gridColor\": \"#E3E3E3\",\r\n    \"labels\": true,\r\n    \"labelFontSize\": 12,\r\n    \"labelFontWeight\": \"normal\",\r\n    \"labelFontStyle\": \"italic\",\r\n    \"labelColor\": \"#969696\"\r\n  },\r\n  \"legend\": {\r\n    \"title\": null,\r\n    \"direction\": \"horizontal\",\r\n    \"labelFontSize\": 12,\r\n    \"labelColor\": \"#5A4A38\",\r\n    \"symbolStrokeWidth\": 1,\r\n    \"labelOffset\": 4 // horizontal\r\n  },\r\n  \"style\": {\r\n    // page\r\n    \"_page_eyebrow_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"color\": \"#5A4A38\"\r\n    },\r\n    \"_page_title_text_style\": {\r\n      \"font\": \"Georgia, 'Segoe UI'\", // specific font (c/w fallback)\r\n      \"fontSize\": 32,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#2B2622\"\r\n    },\r\n    \"_page_subtitle_text_style\": {\r\n      \"fontSize\": 12,\r\n      \"color\": \"#5A4A38\"\r\n    },\r\n    \"_slicer_chip_rect_style\": {\r\n      \"cornerRadius\": 4\r\n    },\r\n    \"_slicer_chip_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 11,\r\n      \"fontWeight\": \"normal\",\r\n      \"color\": \"#FFFFFF\"\r\n    },\r\n    // cards\r\n    \"_card_rect_style\": {\r\n      \"cornerRadius\": 8,\r\n      \"stroke\": \"#ECE6DC\",\r\n      \"strokeWidth\": 4,\r\n      \"strokeOpacity\": 0.25,\r\n      \"color\": \"white\"\r\n    },\r\n    // background rectangles\r\n    \"_period_1_rect_style\": {\r\n      \"color\": {\r\n        \"expr\": \"_period_1_colour\"\r\n      },\r\n      \"opacity\": 0.1\r\n    },\r\n    \"_period_2_rect_style\": {\r\n      \"color\": {\r\n        \"expr\": \"_period_2_colour\"\r\n      },\r\n      \"opacity\": 0.1\r\n    },\r\n    \"_period_1_top_bar_line_style\": {\r\n      \"strokeWidth\": 5,\r\n      \"color\": {\r\n        \"expr\": \"_period_1_colour\"\r\n      },\r\n      \"opacity\": 1\r\n    },\r\n    \"_period_2_top_bar_line_style\": {\r\n      \"strokeWidth\": 5,\r\n      \"color\": {\r\n        \"expr\": \"_period_2_colour\"\r\n      },\r\n      \"opacity\": 1\r\n    },\r\n    // chart\r\n    \"_chart_title_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#2B2622\"\r\n    },\r\n    \"_daily_line_style\": {\r\n      \"strokeWidth\": 1,\r\n      \"color\": {\r\n        \"expr\": \"_daily_line_colour\"\r\n      },\r\n      \"opacity\": 0.6\r\n    },\r\n    \"_peak_point_style\": {\r\n      \"size\": 100,\r\n      \"strokeWidth\": 1,\r\n      \"opacity\": 1\r\n    },\r\n    \"_rolling_average_line_style\": {\r\n      \"strokeWidth\": 2,\r\n      \"color\": {\r\n        \"expr\": \"_rolling_average_line_colour\"\r\n      },\r\n      \"opacity\": 1\r\n    },\r\n    \"_period_1_line_style\": {\r\n      \"strokeWidth\": 3,\r\n      \"color\": {\r\n        \"expr\": \"_period_1_colour\"\r\n      },\r\n      \"opacity\": 1\r\n    },\r\n    \"_period_2_line_style\": {\r\n      \"strokeWidth\": 3,\r\n      \"color\": {\r\n        \"expr\": \"_period_2_colour\"\r\n      },\r\n      \"opacity\": 1\r\n    },\r\n    \"_period_1_average_line_style\": {\r\n      \"strokeWidth\": 1,\r\n      \"strokeDash\": [\r\n        4,\r\n        3\r\n      ],\r\n      \"color\": {\r\n        \"expr\": \"_period_1_colour\"\r\n      }\r\n    },\r\n    \"_period_2_average_line_style\": {\r\n      \"strokeWidth\": 1,\r\n      \"strokeDash\": [\r\n        4,\r\n        3\r\n      ],\r\n      \"color\": {\r\n        \"expr\": \"_period_2_colour\"\r\n      }\r\n    },\r\n    // tooltip\r\n    \"_tooltip_column_rect_style\": {\r\n      \"color\": \"transparent\"\r\n    },\r\n    \"_hover_date_vertical_rule_style\": {\r\n      \"strokeWidth\": 1,\r\n      \"strokeDash\": [\r\n        3,\r\n        3\r\n      ],\r\n      \"color\": \"#8C7F6D\"\r\n    },\r\n    \"_hover_date_pill_rect_style\": {\r\n      \"cornerRadius\": 10, // >= to 1/2 the pill height\r\n      \"color\": \"#3D3A36\"\r\n    },\r\n    \"_hover_date_pill_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 10,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#FFFFFF\"\r\n    },\r\n    \"_hover_daily_point_style\": {\r\n      \"strokeWidth\": 2,\r\n      \"stroke\": \"#8C7F6D\"\r\n    },\r\n    \"_hover_average_point_style\": {\r\n      \"size\": 64,\r\n      \"strokeWidth\": 2,\r\n      \"opacity\": 1\r\n    },\r\n    \"_tooltip_card_rect_style\": {\r\n      \"cornerRadius\": 8,\r\n      \"stroke\": \"#ECE6DC\",\r\n      \"strokeWidth\": 2,\r\n      \"color\": \"#FFFFFF\",\r\n      \"opacity\": 1\r\n    },\r\n    \"_tooltip_accent_rect_style\": {\r\n      \"cornerRadius\": 2\r\n    },\r\n    \"_tooltip_chip_rect_style\": {\r\n      \"cornerRadius\": 2\r\n    },\r\n    \"_tooltip_eyebrow_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 10,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#76695A\"\r\n    },\r\n    \"_tooltip_headline_text_style\": {\r\n      \"font\": \"Georgia, 'Segoe UI'\", // specific font (c/w fallback)\r\n      \"fontSize\": 17,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"italic\",\r\n      \"color\": \"#3D3A36\"\r\n    },\r\n    \"_tooltip_divider_rect_style\": {\r\n      \"height\": 2,\r\n      \"color\": \"#E6E0D6\",\r\n      \"opacity\": 1\r\n    },\r\n    \"_tooltip_labels_text_style\": {\r\n      \"font\": \"'Segoe UI', Tahoma\", // specific font (c/w fallback)\r\n      \"fontSize\": 12,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#5A4A38\"\r\n    },\r\n    \"_tooltip_values_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 12,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#3D3A36\"\r\n    },\r\n    // kpi's\r\n    \"_kpi_period_chip_rect_style\": {\r\n      \"cornerRadius\": 4\r\n    },\r\n    \"_kpi_period_chip_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#FFFFFF\"\r\n    },\r\n    \"_kpi_period_and_year_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 12,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#3D3A36\"\r\n    },\r\n    \"_kpi_total_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 27,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#2B2622\"\r\n    },\r\n    \"_kpi_footnote_text_style\": {\r\n      \"fontSize\": 11,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#76695A\"\r\n    },\r\n    // variance\r\n    \"_variance_title_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 18,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",      \r\n      \"color\": \"#5A4A38\"\r\n    },\r\n    \"_variance_value_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 36,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\"\r\n    },\r\n    \"_variance_percent_pill_rect_style\": {\r\n      \"cornerRadius\": 20,\r\n      \"opacity\": 0.5\r\n    },\r\n    \"_variance_percent_pill_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 16,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\"\r\n    },\r\n    \"_variance_footnote_text_style\": {\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#707070\"\r\n    },\r\n    // metrics\r\n    \"_metrics_title_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 18,\r\n      \"fontWeight\": \"bold\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#5A4A38\"\r\n    },\r\n    \"_metrics_header_text_style\": {\r\n      \"font\": \"Segoe UI Semibold\",\r\n      \"fontSize\": 12,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#76695A\"\r\n    },\r\n    \"_metrics_text_style\": {\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#3D3A36\"\r\n    },\r\n    \"_metrics_variance_percent_background_bar_style\": {\r\n      \"cornerRadius\": 4,\r\n      \"color\": \"#E3E3E3\"\r\n    },\r\n    \"_metrics_variance_percent_foreground_bar_style\": {\r\n      \"cornerRadiusEnd\": 0\r\n    },\r\n    \"_metrics_divider_rule_style\": {\r\n      \"color\": \"#EFEAE2\"\r\n    },\r\n    \"_metrics_footnote_text_style\": {\r\n      \"fontSize\": 14,\r\n      \"fontWeight\": \"normal\",\r\n      \"fontStyle\": \"normal\",\r\n      \"color\": \"#707070\"\r\n    }\r\n  }\r\n}",
    "datasets": {
      "dataset": [
        {
          "key": "__dataset.0__",
          "name": "Date",
          "description": "",
          "kind": "column",
          "type": "dateTime",
          "supportFieldConfiguration": {
            "highlight": false,
            "highlightStatus": false,
            "highlightComparator": false,
            "format": false,
            "formatted": false,
            "names": false
          }
        },
        {
          "key": "__dataset.1__",
          "name": "Total Sales",
          "description": "The Value",
          "kind": "measure",
          "type": "numeric",
          "supportFieldConfiguration": {
            "highlight": false,
            "highlightStatus": false,
            "highlightComparator": false,
            "format": false,
            "formatted": false,
            "names": false
          }
        },
        {
          "key": "__dataset.2__",
          "name": "Selected Granularity",
          "description": "Quarters or Years",
          "kind": "measure",
          "type": "numeric"
        },
        {
          "key": "__dataset.3__",
          "name": "Selected Year",
          "description": "",
          "kind": "measure",
          "type": "numeric"
        },
        {
          "key": "__dataset.4__",
          "name": "Selected Period 1",
          "description": "Q1-Q4 or January-December",
          "kind": "measure",
          "type": "numeric"
        },
        {
          "key": "__dataset.5__",
          "name": "Selected Period 2",
          "description": "Q1-Q4 or January-December",
          "kind": "measure",
          "type": "numeric"
        }
      ]
    }
  },
  /*
  "usermeta": {
    "title": "Deneb Period Comparison",
    "author": "Greg Philps",
    "date": "2026-11-19",
    "deneb version": "2.0.1",
    "power bi desktop version": "2.159.1231.0",
    "description": "A simple smoothed line chart with 7-day rolling average and two background periods (either quarters or months; user-selectable via Power BI button slicer) highlighted with rectangles, period summaries, variance between periods, and a comparison metrics section. The period 1 background rectangle is coloured with the Power BI theme colour 1, while the period 2 background rectangle is coloured with a separate but related colour",
    "notes": "",
    "template notes": "usermeta object is used by the Deneb template generation process and is thus overwritten, hence added here as a comment"
  },
  */
  // standard Power BI dataset
  "data": {
    "name": "dataset"
  },
  "transform": [
    // assign dev id to help identify dataset in data pane
    {
      "calculate": "100",
      "as": "_DEV_ID"
    },
    // aggregate by day to ensure only 1 record per day
    {
      "aggregate": [
        {
          "op": "sum",
          "field": "__dataset.1__",
          "as": "__dataset.1__"
        }
      ],
      "groupby": [
        "__dataset.0__",
        "__dataset.1__", // additional pass-through field
        "__dataset.2__", // additional pass-through field
        "__dataset.3__", // additional pass-through field
        "__dataset.4__", // additional pass-through field
        "__dataset.5__", // additional pass-through field
        "_DEV_ID" // additional pass-through field
      ]
    },
    // assign internal names to dataset fields
    {
      "calculate": "datum['__dataset.0__']",
      "as": "_date"
    },
    {
      "calculate": "datum['__dataset.1__']",
      "as": "_value"
    },
    // calculate date values
    {
      "calculate": "year( datum['_date'] )",
      "as": "_year"
    },
    {
      "calculate": "quarter( datum['_date'] )",
      "as": "_quarter"
    },
    {
      "calculate": "month( datum['_date'] ) + 1", // 1-12 (1-based instead of default zero-based)
      "as": "_month"
    },
    // start and end of the day (used by the tooltip columns)
    {
      "calculate": "timeOffset( 'day', time( datum['_date'] ), 0 )",
      "as": "_date_start"
    },
    {
      "calculate": "timeOffset( 'milliseconds', timeOffset( 'day', datum['_date_start'], 1 ), -1 )",
      "as": "_date_end"
    },
    // restrict the dataset to only the selected year
    {
      "filter": "datum['_year'] == _year_parameter"
    },
    // rolling average (adjust frame as desired: [-6, 0] = current day + 6 previous days)
    {
      "window": [
        {
          "op": "mean",
          "field": "_value",
          "as": "_rolling_average"
        }
      ],
      "frame": [
        -6,
        0
      ],
      "sort": [
        {
          "field": "_date",
          "order": "ascending"
        }
      ]
    },
    // periods
    {
      "calculate": "datum['_date'] >= _period_1_start_date && datum['_date'] <= _period_1_end_date ? 1 : datum['_date'] >= _period_2_start_date && datum['_date'] <= _period_2_end_date ? 2 : 0",
      "as": "_period"
    },
    // period membership (a day can belong to both when P1 and P2 are the same)
    // used in [Metrics] section
    {
      "calculate": "_granularity_parameter == 'Quarters' ? quarter( datum['_date'] ) : month( datum['_date'] ) + 1",
      "as": "_period_index"
    },
    {
      "calculate": "datum['_period_index'] == _period_1_parameter",
      "as": "_in_p1"
    },
    {
      "calculate": "datum['_period_index'] == _period_2_parameter",
      "as": "_in_p2"
    },
    // year statistics
    {
      "joinaggregate": [
        {
          "op": "mean",
          "field": "_value",
          "as": "_mean_year_value"
        },
        {
          "op": "count",
          "field": "_date",
          "as": "_count_of_year_days"
        }
      ]
    },
    // period statistics
    {
      "joinaggregate": [
        {
          "op": "mean",
          "field": "_value",
          "as": "_mean_period_value"
        },
        {
          "op": "sum",
          "field": "_value",
          "as": "_sum_period_value"
        },
        {
          "op": "min",
          "field": "_value",
          "as": "_min_period_value"
        },
        {
          "op": "max",
          "field": "_value",
          "as": "_max_period_value"
        },
        {
          "op": "count",
          "field": "_date",
          "as": "_count_of_period_days"
        }
      ],
      "groupby": [
        "_period"
      ]
    }
  ],
  "params": [
    // user-selected parameters from the Power BI slicers (via measures)
    {
      "name": "_year_parameter",
      "expr": "data('dataset')[0]['__dataset.3__']"
    },
    {
      "name": "_granularity_parameter",
      "expr": "data('dataset')[0]['__dataset.2__']"
    },
    {
      "name": "_period_1_parameter",
      // clamped to the active granularity (guards a stale or blank selection)
      "expr": "clamp( isValid( data('dataset')[0]['__dataset.4__'] ) ? floor( data('dataset')[0]['__dataset.4__'] ) : 1, 1, _granularity_parameter == 'Quarters' ? 4 : 12 )"
    },
    {
      "name": "_period_2_parameter",
      // clamped to the active granularity (guards a stale or blank selection)
      "expr": "clamp( isValid( data('dataset')[0]['__dataset.5__'] ) ? floor( data('dataset')[0]['__dataset.5__'] ) : 2, 1, _granularity_parameter == 'Quarters' ? 4 : 12 )"
    },
    // general
    // months per period and period wording
    {
      "name": "_period_months",
      "expr": "_granularity_parameter == 'Quarters' ? 3 : 1"
    },
    // period labels: Q1-Q4 or Jan-Dec
    {
      "name": "_period_1_label",
      "expr": "_granularity_parameter == 'Quarters' ? 'Q' + _period_1_parameter : timeFormat( datetime( 2000, _period_1_parameter - 1, 1 ), '%b' )"
    },
    {
      "name": "_period_2_label",
      "expr": "_granularity_parameter == 'Quarters' ? 'Q' + _period_2_parameter : timeFormat( datetime( 2000, _period_2_parameter - 1, 1 ), '%b' )"
    },
    // get the 1st and last datetime of the selected year
    {
      "name": "_year_start",
      "expr": "timeOffset( 'month', utc( _year_parameter, 0, 1 ), 0 )"
    },
    {
      "name": "_year_end",
      "expr": "timeOffset( 'milliseconds', utc( _year_parameter + 1, 0, 1 ), -1 )"
    },
    // get the start and end days of the selected periods
    {
      "name": "_period_1_start_date",
      "expr": "timeOffset( 'month', utc( _year_parameter, ( _period_1_parameter - 1 ) * _period_months, 1 ), 0 )"
    },
    {
      "name": "_period_1_end_date",
      "expr": "timeOffset( 'milliseconds', utc( _year_parameter, _period_1_parameter * _period_months, 1 ), -1 )"
    },
    {
      "name": "_period_2_start_date",
      "expr": "timeOffset( 'month', utc( _year_parameter, ( _period_2_parameter - 1 ) * _period_months, 1 ), 0 )"
    },
    {
      "name": "_period_2_end_date",
      "expr": "timeOffset( 'milliseconds', utc( _year_parameter, _period_2_parameter * _period_months, 1 ), -1 )"
    },
    // y scale maximum: rounded up to the next 100 K over all years, so the scale is stable when the year changes
    // adjust to suit dataset
    {
      "name": "_y_max",
      "expr": "ceil( extent( pluck( data('dataset'), '__dataset.1__' ) )[1] / 100000 ) * 100000"
    },
    // colours
    {
      "name": "_daily_line_colour",
      "expr": "pbiColor('neutral')"
    },
    {
      "name": "_rolling_average_line_colour",
      "expr": "pbiColor('neutral')"
    },
    {
      "name": "_period_1_colour",
      "expr": "pbiColor(0)"
    },
    {
      "name": "_period_2_colour",
      "value": "#9A6528"
    },
    // chart
    {
      "name": "_chart_x1",
      "value": 10
    },
    {
      "name": "_chart_x2",
      "value": 920
    },
    {
      "name": "_chart_y1",
      "value": 120
    },
    {
      "name": "_chart_y2",
      "value": 760
    },
    // tooltip
    {
      "name": "_tt_width",
      "value": 240
    },
    {
      "name": "_tt_height",
      "value": 160
    },
    {
      "name": "_tt_row_height",
      "value": 24
    },
    // legend
    {
      "name": "_legend_y",
      "value": 150
    }
  ],
  "encoding": {
    "x": {
      "type": "temporal",
      "scale": {
        "domain": [
          {
            "expr": "_year_start"
          },
          {
            "expr": "_year_end"
          }
        ],
        // set the X-axis start-and-end (in pixels)
        "range": [
          60,
          910
        ]
      },
      "axis": {
        "tickCount": "month",
        "labelFlush": false,
        "labelOffset": "0.5 * (scale('x', timeOffset('month', datum.value)) - scale('x', datum.value))", // display the label at the center of the band
        // https://github.com/vega/vega-lite/issues/9025
        "labelExpr": "pbiFormat( datum.value, 'MMMM' )",
        "zindex": 1, // display axis above marks
        "offset": -43 // adjust to align the X-axis domain with the Y-axis zero value
      }
    },
    "y": {
      "type": "quantitative",
      // adjust scale to suit dataset
      "scale": {
        "domain": [
          0,
          {
            "expr": "_y_max"
          }
        ],
        // set the Y-axis start-and-end (in pixels [bottom first])
        "range": [
          730,
          180 // adjust to create desired space for title & legend
        ]
      },
      "axis": {
        // adjust offset and format to suit dataset
        "zindex": 1, // display axis above marks
        "domain": true,
        "labels": true,
        "offset": -60,
        "formatType": "pbiFormat",
        // adjust 3-part Power BI format string as desired
        // (part 3 set to not-include units specifier)
        "format": ",0,. K;,0,. K;0"
      }
    }
  },
  "layer": [
    {
      "name": "PAGE",
      // single record
      "data": {
        "values": [
          {
            "_id": 1
          }
        ]
      },
      "transform": [
        // assign dev id to help identify dataset in data pane
        {
          "calculate": "201",
          "as": "_DEV_ID"
        },
        {
          "calculate": "'SYNTHETIC SALES - FY' + _year_parameter",
          "as": "_page_eyebrow"
        },
        // add hair spaces between the eyebrow letters
        {
          "calculate": "join( split( datum['_page_eyebrow'], '' ), ' ' )",
          "as": "_page_eyebrow"
        },
        {
          "calculate": "_granularity_parameter == 'Quarters' ? 'Quarter comparison' : 'Month comparison'",
          "as": "_page_title"
        },
        {
          "calculate": "_period_1_label + ' ' + _year_parameter + ' compared with ' + _period_2_label + ' ' + _year_parameter",
          "as": "_page_subtitle"
        }
      ],
      "layer": [
        {
          "name": "PAGE_EYEBROW",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 10,
            "y": 30,
            "style": "_page_eyebrow_text_style"
          },
          "encoding": {
            "text": {
              "field": "_page_eyebrow",
              "type": "nominal"
            }
          }
        },
        {
          "name": "PAGE_TITLE",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 10,
            "y": 60,
            "style": "_page_title_text_style"
          },
          "encoding": {
            "text": {
              "field": "_page_title",
              "type": "nominal"
            }
          }
        },
        {
          "name": "PAGE_SUBTITLE",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 10,
            "y": 90,
            "style": "_page_subtitle_text_style"
          },
          "encoding": {
            "text": {
              "field": "_page_subtitle",
              "type": "nominal"
            }
          }
        },
        // labels for the slicers placed over the header
        {
          "name": "YEAR_LABEL",
          "mark": {
            "type": "text",
            "align": "right",
            "baseline": "middle",
            "x": 738,
            "y": 85,
            "text": {
              "expr": "join( split( 'YEAR', '' ), ' ' )"
            },
            "style": "_page_eyebrow_text_style"
          }
        },
        {
          "name": "GRANULARITY_LABEL",
          "mark": {
            "type": "text",
            "align": "right",
            "baseline": "middle",
            "x": 508,
            "y": 85,
            "text": {
              "expr": "join( split( 'VIEW', '' ), ' ' )"
            },
            "style": "_page_eyebrow_text_style"
          }
        },
        {
          "name": "SLICER_P1_CHIP",
          "mark": {
            "type": "rect",
            "x": 950,
            "x2": 970,
            "y": 75,
            "y2": 95,
            "color": {
              "expr": "_period_1_colour"
            },
            "style": "_slicer_chip_rect_style"
          }
        },
        {
          "name": "SLICER_P1_CHIP_LABEL",
          "mark": {
            "type": "text",
            "align": "center",
            "baseline": "middle",
            "x": 960,
            "y": 85,
            "text": "P1",
            "style": "_slicer_chip_text_style"
          }
        },
        {
          "name": "SLICER_P2_CHIP",
          "mark": {
            "type": "rect",
            "x": 1180,
            "x2": 1200,
            "y": 75,
            "y2": 95,
            "color": {
              "expr": "_period_2_colour"
            },
            "style": "_slicer_chip_rect_style"
          }
        },
        {
          "name": "SLICER_P2_CHIP_LABEL",
          "mark": {
            "type": "text",
            "align": "center",
            "baseline": "middle",
            "x": 1190,
            "y": 85,
            "text": "P2",
            "style": "_slicer_chip_text_style"
          }
        }
      ]
    },
    {
      "name": "BACKGROUND_CARDS",
      // one record per card (pixel positions)
      "data": {
        "values": [
          {
            "_card": "CHART",
            "_x1": 10,
            "_x2": 920,
            "_y1": 120,
            "_y2": 760
          },
          {
            "_card": "P1",
            "_x1": 940,
            "_x2": 1140,
            "_y1": 120,
            "_y2": 220
          },
          {
            "_card": "P2",
            "_x1": 1160,
            "_x2": 1360,
            "_y1": 120,
            "_y2": 220
          },
          {
            "_card": "VARIANCE",
            "_x1": 940,
            "_x2": 1360,
            "_y1": 240,
            "_y2": 380
          },
          {
            "_card": "METRICS",
            "_x1": 940,
            "_x2": 1360,
            "_y1": 400,
            "_y2": 760
          }
        ]
      },
      "mark": {
        "type": "rect",
        "x": {
          "expr": "datum['_x1']"
        },
        "x2": {
          "expr": "datum['_x2']"
        },
        "y": {
          "expr": "datum['_y1']"
        },
        "y2": {
          "expr": "datum['_y2']"
        },
        "style": "_card_rect_style"
      }
    },
    {
      "name": "CHART_TITLE",
      // single record
      "data": {
        "values": [
          {
            "_id": 1
          }
        ]
      },
      "mark": {
        "type": "text",
        "align": "left",
        "baseline": "middle",
        "x": 20,
        "y": {
          "expr": "_legend_y"
        },
        "text": "Daily sales",
        "style": "_chart_title_text_style"
      }
    },
    {
      "name": "LEGEND",
      // 5 records
      "data": {
        "values": [
          {
            "_id": 1,
            "_label": "7-day rolling average"
          },
          {
            "_id": 2,
            "_label": "Daily sales"
          },
          {
            "_id": 3,
            "_label": "Period average"
          },
          {
            "_id": 4,
            "_label": "Period maximum"
          },
          {
            "_id": 5,
            "_label": "Period minimum"
          }
        ]
      },
      "mark": {
        "type": "arc",
        "filled": false, // prevent filling of the legend symbols
        "radius": 0 // use zero radius to "only" render the legend and not the visual
      },
      "encoding": {
        "theta": {
          "field": "_size",
          "type": "quantitative"
        },
        "color": {
          "field": "_label",
          "type": "nominal",
          "scale": {
            "domain": [
              "7-day rolling average",
              "Daily sales",
              "Period average",
              "Period maximum",
              "Period minimum"
            ],
            "range": [
              {
                "expr": "_period_1_colour"
              },
              {
                "expr": "_daily_line_colour"
              },
              {
                "expr": "_period_1_colour"
              },
              {
                "expr": "_period_1_colour"
              },
              {
                "expr": "_period_2_colour"
              }
            ]
          },
          "legend": {
            "orient": "none",
            "legendX": 324,
            "legendY": {
              "expr": "_legend_y"
            },
            // use conditional symbol type, size (longer lines), dash pattern
            "symbolType": {
              "expr": "datum.value == '7-day rolling average' ? 'stroke' : datum.value == 'Daily sales' ? 'stroke' : datum.value == 'Period average' ? 'stroke' : datum.value == 'Period maximum' ? 'circle' : datum.value == 'Period minimum' ? 'square' : null"
            },
            "symbolSize": {
              "expr": "datum.value == 'Period maximum' ? 100 : datum.value == 'Period minimum' ? 100 : 300"
            },
            "symbolDash": {
              "expr": "datum.value == 'Period average' ? [4,3] : null"
            }
          }
        }
      }
    },
    {
      "name": "PERIOD_BACKGROUND_RECTANGLES",
      "layer": [
        {
          "name": "PERIOD_1_HIGHLIGHT",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "401",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 1"
            },
            // convert the period 1 start and end date parameters into fields
            {
              "calculate": "timeOffset( 'day', _period_1_start_date, 0 )",
              "as": "_period_1_start_date"
            },
            {
              "calculate": "timeOffset( 'day', _period_1_end_date, 0 )",
              "as": "_period_1_end_date"
            },
            {
              "window": [
                {
                  "op": "rank",
                  "as": "_date_rank"
                }
              ],
              "sort": [
                {
                  "field": "_date",
                  "order": "ascending"
                }
              ]
            },
            {
              "filter": "datum['_date_rank'] == 1"
            }
          ],
          "layer": [
            {
              "name": "PERIOD_1_BACKGROUND_RECTANGLE",
              "mark": {
                "type": "rect",
                "style": "_period_1_rect_style"
              },
              "encoding": {
                "x": {
                  "field": "_period_1_start_date",
                  "type": "temporal"
                },
                "x2": {
                  "field": "_period_1_end_date"
                },
                "y": {
                  "datum": 0
                },
                "y2": {
                  "datum": {
                    "expr": "_y_max"
                  }
                }
              }
            },
            {
              "name": "PERIOD_1_TOP_BAR",
              "mark": {
                "type": "line",
                "yOffset": 3,
                "style": "_period_1_top_bar_line_style"
              },
              "encoding": {
                "x": {
                  "field": "_period_1_start_date",
                  "type": "temporal"
                },
                "x2": {
                  "field": "_period_1_end_date"
                },
                "y": {
                  "datum": {
                    "expr": "_y_max"
                  }
                }
              }
            }
          ]
        },
        {
          "name": "PERIOD_2_HIGHLIGHT",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "402",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 2 && _period_2_parameter != _period_1_parameter"
            },
            // convert the period 2 start and end date parameters into fields
            {
              "calculate": "timeOffset( 'day', _period_2_start_date, 0 )",
              "as": "_period_2_start_date"
            },
            {
              "calculate": "timeOffset( 'day', _period_2_end_date, 0 )",
              "as": "_period_2_end_date"
            },
            {
              "window": [
                {
                  "op": "rank",
                  "as": "_date_rank"
                }
              ],
              "sort": [
                {
                  "field": "_date",
                  "order": "ascending"
                }
              ]
            },
            {
              "filter": "datum['_date_rank'] == 1"
            }
          ],
          "layer": [
            {
              "name": "PERIOD_2_BACKGROUND_RECTANGLE",
              "mark": {
                "type": "rect",
                "style": "_period_2_rect_style"
              },
              "encoding": {
                "x": {
                  "field": "_period_2_start_date",
                  "type": "temporal"
                },
                "x2": {
                  "field": "_period_2_end_date"
                },
                "y": {
                  "datum": 0
                },
                "y2": {
                  "datum": {
                    "expr": "_y_max"
                  }
                }
              }
            },
            {
              "name": "PERIOD_2_TOP_BAR",
              "mark": {
                "type": "line",
                "yOffset": 3,
                "style": "_period_2_top_bar_line_style"
              },
              "encoding": {
                "x": {
                  "field": "_period_2_start_date",
                  "type": "temporal"
                },
                "x2": {
                  "field": "_period_2_end_date"
                },
                "y": {
                  "datum": {
                    "expr": "_y_max"
                  }
                }
              }
            }
          ]
        }
      ]
    },
    {
      "name": "LINE_CHART",
      "transform": [
        // assign dev id to help identify dataset in data pane
        {
          "calculate": "501",
          "as": "_DEV_ID"
        }
        // no filter, as want to display the full year of data
      ],
      "layer": [
        {
          "name": "DAILY_LINE",
          "mark": {
            "type": "line",
            "interpolate": "linear",
            // https://vega.github.io/vega-lite/docs/line.html
            "style": "_daily_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_value"
            }
          }
        },
        {
          "name": "PERIOD_PEAKS",
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_value"
            }
          },
          "layer": [
            {
              "name": "MAX_1",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "502",
                  "as": "_DEV_ID"
                },
                {
                  "filter": "datum['_period'] == 1 && datum['_value'] == datum['_max_period_value']"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "circle", // circle, square, diamond, triangle-up, cross, etc.
                "stroke": {
                  "expr": "_period_1_colour"
                },
                "style": "_peak_point_style"
              }
            },
            {
              "name": "MAX_2",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "503",
                  "as": "_DEV_ID"
                },
                {
                  "filter": "datum['_period'] == 2 && datum['_value'] == datum['_max_period_value']"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "circle", // circle, square, diamond, triangle-up, cross, etc.
                "stroke": {
                  "expr": "_period_2_colour"
                },
                "style": "_peak_point_style"
              }
            },
            {
              "name": "MIN_1",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "504",
                  "as": "_DEV_ID"
                },
                {
                  "filter": "datum['_period'] == 1 && datum['_value'] == datum['_min_period_value']"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "square", // circle, square, diamond, triangle-up, cross, etc.
                "stroke": {
                  "expr": "_period_1_colour"
                },
                "style": "_peak_point_style"
              }
            },
            {
              "name": "MIN_2",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "505",
                  "as": "_DEV_ID"
                },
                {
                  "filter": "datum['_period'] == 2 && datum['_value'] == datum['_min_period_value']"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "square", // circle, square, diamond, triangle-up, cross, etc.
                "stroke": {
                  "expr": "_period_2_colour"
                },
                "style": "_peak_point_style"
              }
            }
          ]
        },
        {
          "name": "ROLLING_AVERAGE_LINE",
          "mark": {
            "type": "line",
            "interpolate": "monotone",
            // https://vega.github.io/vega-lite/docs/line.html
            "style": "_rolling_average_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_rolling_average"
            }
          }
        },
        {
          "name": "PERIOD_1_ROLLING_AVERAGE_LINE",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "506",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 1"
            }
          ],
          "mark": {
            "type": "line",
            "interpolate": "monotone",
            // https://vega.github.io/vega-lite/docs/line.html
            "style": "_period_1_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_rolling_average"
            }
          }
        },
        {
          "name": "PERIOD_1_AVERAGE_LINE",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "507",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 1"
            }
          ],
          "mark": {
            "type": "line",
            "style": "_period_1_average_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_mean_period_value"
            }
          }
        },
        {
          "name": "PERIOD_2_ROLLING_AVERAGE_LINE",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "508",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 2"
            }
          ],
          "mark": {
            "type": "line",
            "interpolate": "monotone",
            // https://vega.github.io/vega-lite/docs/line.html
            "style": "_period_2_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_rolling_average"
            }
          }
        },
        {
          "name": "PERIOD_2_AVERAGE_LINE",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "509",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 2"
            }
          ],
          "mark": {
            "type": "line",
            "style": "_period_2_average_line_style"
          },
          "encoding": {
            "x": {
              "field": "_date"
            },
            "y": {
              "field": "_mean_period_value"
            }
          }
        },
        {
          "name": "CUSTOM_TOOLTIP_POSITION",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "510",
              "as": "_DEV_ID"
            },
            {
              // restrict the dataset to the parameter selection hovered date
              "filter": "month( datum['_date'] ) == month( _tt_hover._date ) && date( datum['_date'] ) == date( _tt_hover._date )"
            }
          ],
          "layer": [
            {
              "name": "HOVER_DATE_VERTICAL_RULE",
              "mark": {
                "type": "rule",
                "y": 180,
                "y2": 730,
                "style": "_hover_date_vertical_rule_style"
              },
              "encoding": {
                "x": {
                  "field": "_date"
                }
              }
            },
            {
              "name": "HOVER_DATE_PILL",
              "mark": {
                "type": "rect",
                "width": 60,
                "y": 735,
                "y2": 755,
                "opacity": 1, // *** FIX - HOW TO PUT PILL ABOVE AXIS ?? ***
                "style": "_hover_date_pill_rect_style"
              },
              "encoding": {
                "x": {
                  "field": "_date",
                  "axis": {
                    "zindex": 20
                  }
                }
              }
            },
            {
              "name": "HOVER_DATE_PILL_TEXT",
              "mark": {
                "type": "text",
                "align": "center",
                "baseline": "middle",
                "y": 745,
                "style": "_hover_date_pill_text_style"
              },
              "encoding": {
                "text": {
                  "value": {
                    "expr": "pbiFormat( datum['_date'], 'd MMM' )"
                  }
                },
                "x": {
                  "field": "_date"
                }
              }
            },
            {
              "name": "HOVER_DAILY_POINT",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "511",
                  "as": "_DEV_ID"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "circle", // circle, square, diamond, triangle-up, cross, etc.
                // point fill colour set directly on the mark
                "size": 100,
                "filled": true,
                "fill": "white",
                "style": "_hover_daily_point_style"
              },
              "encoding": {
                "x": {
                  "field": "_date"
                },
                "y": {
                  "field": "_value"
                }
              }
            },
            {
              "name": "HOVER_AVERAGE_POINT",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "512",
                  "as": "_DEV_ID"
                },
                {
                  "calculate": "datum['_period'] == 1 ? _period_1_colour : datum['_period'] == 2 ? _period_2_colour : _rolling_average_line_colour",
                  "as": "_group_colour"
                }
              ],
              "mark": {
                "type": "point",
                "shape": "circle", // circle, square, diamond, triangle-up, cross, etc.
                // point fill colour set directly on the mark
                "size": 100,
                "filled": true,
                "fill": {
                  "expr": "datum['_group_colour']"
                },
                "stroke": "white",
                "style": "_hover_average_point_style"
              },
              "encoding": {
                "x": {
                  "field": "_date"
                },
                "y": {
                  "field": "_rolling_average"
                }
              }
            }
          ]
        },
        {
          "name": "CUSTOM_TOOLTIP_CONTENT",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "513",
              "as": "_DEV_ID"
            },
            // year rank
            {
              "window": [
                {
                  "op": "rank",
                  "as": "_year_rank"
                }
              ],
              "sort": [
                {
                  "field": "_value",
                  "order": "descending"
                }
              ]
            },
            // period rank
            {
              "window": [
                {
                  "op": "rank",
                  "as": "_period_rank"
                }
              ],
              "groupby": [
                "_period"
              ],
              "sort": [
                {
                  "field": "_value",
                  "order": "descending"
                }
              ]
            },
            // restrict the dataset to the parameter selection hovered date
            {
              "filter": "month( datum['_date'] ) == month( _tt_hover._date ) && date( datum['_date'] ) == date( _tt_hover._date )"
            },
            {
              "calculate": "datum['_period'] == 0 ? 'Outside the periods · ' + datum['_year'] : 'P' + datum['_period'] + ' · ' + ( _granularity_parameter == 'Quarters' ? 'Q' + datum['_quarter'] : _granularity_parameter == 'Months' ? pbiFormat( datum['_date'], 'MMM' ) : 'JUNK' ) + ' ' + datum['_year']",
              "as": "_tt_eyebrow"
            },
            // add hair spaces between characters
            {
              "calculate": "join( split( datum['_tt_eyebrow'], '' ), ' ' )",
              "as": "_tt_eyebrow"
            },
            {
              "calculate": "pbiFormat( datum['_date'], 'dddd d MMMM' ) ",
              "as": "_tt_headline"
            },
            {
              "calculate": "['Daily sales', '7-day average', datum['_period'] == 0 ? 'vs ' + datum['_year'] + ' average' : ( _granularity_parameter == 'Quarters' ? 'vs Q' + datum['_quarter'] + ' average' : _granularity_parameter == 'Months' ? 'vs. ' + pbiFormat( datum['_date'], 'MMMM' ) + ' average' : 'JUNK' ), datum['_period'] == 0 ? 'Rank in ' + datum['_year'] : ( _granularity_parameter == 'Quarters' ? 'Rank in Q' + datum['_quarter'] : _granularity_parameter == 'Months' ? 'Rank in ' + pbiFormat( datum['_date'], 'MMMM' ) : 'JUNK' )]",
              "as": "_tt_labels"
            },
            {
              "calculate": "datum['_period'] == 0 ? datum['_value'] / datum['_mean_year_value'] - 1 : datum['_value'] / datum['_mean_period_value'] - 1",
              "as": "_tt_difference"
            },
            // adjust Power BI format string as desired
            // make minus sign bigger by replacing hyphen (minus sign) with em dash
            {
              "calculate": "replace( pbiFormat( datum['_tt_difference'], '+0.0 %;-0.0 %;0.0 %' ), '-', '−' )",
              "as": "_tt_difference_text"
            },
            {
              "calculate": "datum['_period'] == 0 ? '#' + datum['_year_rank'] + ' of ' + datum['_count_of_year_days'] : '#' + datum['_period_rank'] + ' of ' + datum['_count_of_period_days']",
              "as": "_tt_rank_text"
            },
            {
              "calculate": "[ pbiFormat( datum['_value'], '#,0' ), pbiFormat( datum['_rolling_average'], '#,0' ) ]",
              "as": "_tt_values"
            }
          ],
          "encoding": {
            "x": {
              "field": "_date",
              "type": "temporal"
            },
            "y": {
              "field": "_rolling_average",
              "type": "quantitative"
            }
          },
          "layer": [
            {
              "name": "TOOLTIP_CARD",
              "mark": {
                "type": "rect",
                "width": {
                  "expr": "_tt_width"
                },
                "height": {
                  "expr": "_tt_height"
                },
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -130 : 130"
                },
                "style": "_tooltip_card_rect_style"
              }
            },
            {
              "name": "TOOLTIP_ACCENT_TOP_BAR",
              "mark": {
                "type": "rect",
                "width": {
                  "expr": "_tt_width - 12"
                },
                "height": 2,
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -130 : 130"
                },
                "yOffset": {
                  "expr": "-1 * (_tt_height / 2 ) + 2"
                },
                "color": {
                  "expr": "datum['_period'] == 1 ? _period_1_colour : datum['_period'] == 2 ? _period_2_colour : _rolling_average_line_colour"
                },
                "style": "_tooltip_accent_rect_style"
              }
            },
            {
              "name": "TOOLTIP_CHIP",
              "mark": {
                "type": "rect",
                "width": 12,
                "height": 12,
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -232 : 28"
                },
                "yOffset": -60,
                "color": {
                  "expr": "datum['_period'] == 1 ? _period_1_colour : datum['_period'] == 2 ? _period_2_colour : _rolling_average_line_colour"
                },
                "style": "_tooltip_chip_rect_style"
              }
            },
            {
              "name": "TOOLTIP_EYEBROW",
              "mark": {
                "type": "text",
                "align": "left",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -220 : 40"
                },
                "yOffset": -60,
                "style": "_tooltip_eyebrow_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_eyebrow",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "TOOLTIP_HEADLINE",
              "mark": {
                "type": "text",
                "align": "left",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -240 : 20"
                },
                "yOffset": -40,
                "style": "_tooltip_headline_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_headline",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "TOOLTIP_DIVIDER",
              "mark": {
                "type": "rect",
                "width": 220,
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -130 : 130"
                },
                "yOffset": -24,
                "style": "_tooltip_divider_rect_style"
              }
            },
            {
              "name": "TOOLTIP_LABELS",
              "mark": {
                "type": "text",
                "align": "left",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -240 : 20"
                },
                "yOffset": -10,
                "lineHeight": {
                  "expr": "_tt_row_height"
                },
                "style": "_tooltip_labels_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_labels",
                  "type": "nominal"
                }
              }
            },
            {
              // rows 1 & 2 only
              "name": "TOOLTIP_VALUES",
              "mark": {
                "type": "text",
                "align": "right",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -20 : _tt_width"
                },
                "yOffset": -10,
                "lineHeight": {
                  "expr": "_tt_row_height"
                },
                "style": "_tooltip_values_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_values",
                  "type": "nominal"
                }
              }
            },
            {
              // row 3 only
              "name": "TOOLTIP_DIFFERENCE",
              "mark": {
                "type": "text",
                "align": "right",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -20 : _tt_width"
                },
                "yOffset": {
                  "expr": "-10 + 2 * _tt_row_height"
                },
                "color": {
                  "expr": "datum['_tt_difference'] < 0 ? pbiColor('negative') : datum['_tt_difference'] > 0 ? pbiColor('positive') : pbiColor('neutral')"
                },
                "style": "_tooltip_values_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_difference_text"
                }
              }
            },
            {
              // row 4 only
              "name": "TOOLTIP_RANK",
              "mark": {
                "type": "text",
                "align": "right",
                "xOffset": {
                  "expr": "datum['_month'] > 9 ? -20 : _tt_width"
                },
                "yOffset": {
                  "expr": "-10 + 3 * _tt_row_height"
                },
                "style": "_tooltip_values_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_tt_rank_text"
                }
              }
            }
          ]
        },
        {
          "name": "HOVER_COLUMNS",
          // transparent full-height column per day; drives the custom tooltip
          // NOTE: must stay the LAST chart layer so it receives the pointer events
          // a plain Vega-Lite point selection, NOT Power BI cross-filtering; Deneb's selection interactivity stays off, so this is purely local view state.
          "params": [
            {
              "name": "_tt_hover",
              "select": {
                "type": "point",
                "fields": [
                  "_date"
                ],
                "on": "pointerover", // pointerover (card follows the pointer), click (card pinned until the next click)
                "clear": "pointerout", // pointerout (with pointerover), dblclick (with click)
                // no shift + hover multi-selection: the hovered key must stay a single value
                "toggle": false,
                "resolve": "global"
              }
            }
          ],
          "mark": {
            "type": "rect",
            // repeat Y data values here
            "y": 140,
            "y2": 760,
            "style": "_tooltip_column_rect_style"
            // native Power BI tooltip removed: the custom card (CUSTOM_TOOLTIP) replaces it
          },
          "encoding": {
            "x": {
              "field": "_date_start"
            },
            "x2": {
              "field": "_date_end"
            }
          }
        }
      ]
    },
    {
      "name": "PERIOD_SUMMARY",
      "layer": [
        {
          "name": "PERIOD_1",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "601",
              "as": "_DEV_ID"
            },
            {
              "filter": "datum['_period'] == 1"
            },
            // use a [mean] aggregate transform with [groupby] fields to reduce the dataset to a single row
            {
              "aggregate": [
                {
                  "op": "mean",
                  "field": "null",
                  "as": "_junk_1" // not needed; simply an aggregate target
                }
              ],
              "groupby": [
                "_DEV_ID",
                "_mean_period_value",
                "_sum_period_value",
                "_min_period_value",
                "_max_period_value",
                "_period",
                "_quarter",
                "_year",
                "_count_of_period_days"
              ]
            },
            {
              "calculate": "'P' + datum['_period']",
              "as": "_period_label"
            },
            {
              "calculate": "_granularity_parameter == 'Quarters' ? 'Q' + datum['_quarter'] + ' ' + datum['_year'] : _granularity_parameter == 'Months' ? _period_1_label + ' ' + datum['_year'] : 'JUNK'",
              "as": "_period_and_year_label"
            },
            {
              "calculate": "'Total sales · ' + datum['_count_of_period_days'] + ' days'",
              "as": "_count_of_days_label"
            }
          ],
          "layer": [
            {
              "name": "KPI_P1_CHIP_RECTANGLE",
              "mark": {
                "type": "rect",
                "x": 940,
                "x2": 980,
                "y": 120,
                "y2": 160,
                "xOffset": 10,
                "yOffset": 10,
                "color": {
                  "expr": "_period_1_colour"
                },
                "style": "_kpi_period_chip_rect_style"
              }
            },
            {
              "name": "KPI_P1_CHIP_LABEL",
              "mark": {
                "type": "text",
                "align": "center",
                "x": 940,
                "y": 120,
                "xOffset": 25,
                "yOffset": 26,
                "style": "_kpi_period_chip_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_label",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "KPI_P1_PERIOD_AND_YEAR_LABEL",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 940,
                "y": 120,
                "xOffset": 50,
                "yOffset": 25,
                "style": "_kpi_period_and_year_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_and_year_label",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "KPI_P1_TOTAL",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 940,
                "y": 120,
                "xOffset": 10,
                "yOffset": 65,
                "style": "_kpi_total_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_sum_period_value",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust Power BI format string as desired to suit dataset
                  "format": "#,0"
                }
              }
            },
            {
              "name": "KPI_P1_FOOTNOTE",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 940,
                "y": 120,
                "xOffset": 10,
                "yOffset": 92,
                "style": "_kpi_footnote_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_count_of_days_label",
                  "type": "nominal"
                }
              }
            }
          ]
        },
        {
          "name": "PERIOD_2",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "602",
              "as": "_DEV_ID"
            },
            {
              "filter": "_period_2_parameter != _period_1_parameter ? datum['_period'] == 2 : datum['_period'] == 1"
            },
            // use a [mean] aggregate transform with [groupby] fields to reduce the dataset to a single row
            {
              "aggregate": [
                {
                  "op": "mean",
                  "field": "null",
                  "as": "_junk_2" // not needed; simply an aggregate target
                }
              ],
              "groupby": [
                "_DEV_ID",
                "_mean_period_value",
                "_sum_period_value",
                "_min_period_value",
                "_max_period_value",
                "_period",
                "_quarter",
                "_year",
                "_count_of_period_days"
              ]
            },
            {
              "calculate": "_period_2_parameter != _period_1_parameter ? 'P' + datum['_period'] : 'P2'",
              "as": "_period_label"
            },
            {
              "calculate": "_granularity_parameter == 'Quarters' ? 'Q' + datum['_quarter'] + ' ' + datum['_year'] : _granularity_parameter == 'Months' ? _period_2_label + ' ' + datum['_year'] : 'JUNK'",
              "as": "_period_and_year_label"
            },
            {
              "calculate": "'Total sales · ' + datum['_count_of_period_days'] + ' days'",
              "as": "_count_of_days_label"
            }
          ],
          "layer": [
            {
              "name": "KPI_P2_PERIOD_CHIP_RECTANGLE",
              "mark": {
                "type": "rect",
                "x": 1160,
                "x2": 1200,
                "y": 120,
                "y2": 160,
                "xOffset": 10,
                "yOffset": 10,
                "color": {
                  "expr": "_period_2_colour"
                },
                "style": "_kpi_period_chip_rect_style"
              }
            },
            {
              "name": "KPI_P2_PERIOD_CHIP_LABEL",
              "mark": {
                "type": "text",
                "align": "center",
                "x": 1160,
                "y": 120,
                "xOffset": 25,
                "yOffset": 26,
                "style": "_kpi_period_chip_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_label",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "KPI_P2_PERIOD_AND_YEAR_LABEL",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 1160,
                "y": 120,
                "xOffset": 50,
                "yOffset": 25,
                "style": "_kpi_period_and_year_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_and_year_label",
                  "type": "nominal"
                }
              }
            },
            {
              "name": "KPI_P2_TOTAL",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 1160,
                "y": 120,
                "xOffset": 10,
                "yOffset": 65,
                "style": "_kpi_total_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_sum_period_value",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust Power BI format string as desired to suit dataset
                  "format": "#,0"
                }
              }
            },
            {
              "name": "KPI_P2_FOOTNOTE",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 1160,
                "y": 120,
                "xOffset": 10,
                "yOffset": 92,
                "style": "_kpi_footnote_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_count_of_days_label",
                  "type": "nominal"
                }
              }
            }
          ]
        }
      ]
    },
    {
      "name": "VARIANCE",
      "transform": [
        // assign dev id to help identify dataset in data pane
        {
          "calculate": "701",
          "as": "_DEV_ID"
        },
        {
          "filter": "datum['_period'] != 0"
        },
        // reduce the dataset to 2 rows, 1 for each period
        {
          "aggregate": [
            {
              "op": "sum",
              "field": "_value",
              "as": "_sum_period_value"
            },
            {
              "op": "count",
              "field": "_date",
              "as": "_count_of_period_days"
            }
          ],
          "groupby": [
            "_DEV_ID",
            "_period"
          ]
        },
        {
          "calculate": "datum['_period'] == 1 ? datum['_period'] : null",
          "as": "_period1"
        },
        {
          "calculate": "datum['_period'] == 2 ? datum['_period'] : null",
          "as": "_period2"
        },
        {
          "calculate": "datum['_period'] == 1 ? datum['_sum_period_value'] : null",
          "as": "_sum_period_value1"
        },
        {
          "calculate": "datum['_period'] == 2 ? datum['_sum_period_value'] : null",
          "as": "_sum_period_value2"
        },
        {
          "calculate": "datum['_period'] == 1 ? datum['_count_of_period_days'] : null",
          "as": "_count_of_period_days1"
        },
        {
          "calculate": "datum['_period'] == 2 ? datum['_count_of_period_days'] : null",
          "as": "_count_of_period_days2"
        },
        // reduce the dataset to a single row
        {
          "aggregate": [
            {
              "op": "average",
              "field": "_period1",
              "as": "_p1"
            },
            {
              "op": "average",
              "field": "_period2",
              "as": "_p2"
            },
            {
              "op": "sum",
              "field": "_sum_period_value1",
              "as": "_total1"
            },
            {
              "op": "sum",
              "field": "_sum_period_value2",
              "as": "_total2"
            },
            {
              "op": "sum",
              "field": "_count_of_period_days1",
              "as": "_days1"
            },
            {
              "op": "sum",
              "field": "_count_of_period_days2",
              "as": "_days2"
            }
          ]
        },
        {
          // handle when period 1 = period 2
          "calculate": "if( _period_1_parameter == _period_2_parameter, 0, ( datum['_total1'] - datum['_total2'] ) )",
          "as": "_variance"
        },
        {
          "calculate": "( datum['_variance'] / datum['_total1'] ) + 0",
          "as": "_variance_percent"
        },
        {
          "calculate": "datum['_total1'] / datum['_days1']",
          "as": "_daily_average1"
        },
        {
          "calculate": "datum['_total2'] / datum['_days2']",
          "as": "_daily_average2"
        },
        {
          "calculate": "upper( 'VARIANCE - ' + ( _granularity_parameter == 'Quarters' ? 'Q' + _period_1_parameter + ' vs Q' + _period_2_parameter : _granularity_parameter == 'Months' ? _period_1_label + ' vs ' + _period_2_label : 'JUNK' ) )",
          "as": "_variance_title_label"
        },
        // add hair spaces between the eyebrow letters
        {
          "calculate": "join( split( datum['_variance_title_label'], '' ), ' ' )",
          "as": "_variance_title_label"
        },
        {
          // use an array to "simulate" multi-line display
          "calculate": "[ datum['_variance'] == 0 ? _period_2_label + ' closed level with ' + _period_1_label + ', with an average of ' + pbiFormat( datum['_daily_average1'], '#,0' ) + ' per day.' : ( _granularity_parameter == 'Quarters' ? 'Q' + _period_1_parameter + ' closed ' + pbiFormat( abs( datum['_variance_percent'] ), '#.#%' ) + ' ' + if( datum['_variance'] > 0, 'above', 'below') + ' Q' + _period_2_parameter : _granularity_parameter == 'Months' ? _period_1_label  + ' closed ' + pbiFormat( abs( datum['_variance_percent'] ), '#.#%' ) + ' ' + if( datum['_variance'] > 0, 'above', 'below') + ' ' + _period_2_label : 'JUNK' ), datum['_variance'] == 0 ? null : 'with average sales of ' + pbiFormat( datum['_daily_average1'], '#,#') + ' per day against ' + pbiFormat( datum['_daily_average2'], '#,#') + ' per day']",
          "as": "_variance_footnote_label"
        }
      ],
      "layer": [
        {
          "name": "VARIANCE_TITLE",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 940,
            "y": 240,
            "xOffset": 10,
            "yOffset": 26,
            "style": "_variance_title_text_style"
          },
          "encoding": {
            "text": {
              "field": "_variance_title_label",
              "type": "nominal"
            }
          }
        },
        {
          "name": "VARIANCE_ARROW",
          "mark": {
            "type": "point",
            "size": 700,
            "filled": true,
            "opacity": 1,
            "shape": {
              "expr": "datum['_variance'] > 0 ? 'triangle-up' : datum['_variance'] < 0 ? 'triangle-down' : 'stroke'"
            },
            "color": {
              "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
            },
            "x": 940,
            "y": 240,
            "xOffset": 30,
            "yOffset": 70
          }
        },
        {
          "name": "VARIANCE_VALUE",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 940,
            "y": 240,
            "xOffset": 50,
            "yOffset": 70,
            "color": {
              "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
            },
            "style": "_variance_value_text_style"
          },
          "encoding": {
            "text": {
              "field": "_variance",
              "type": "quantitative",
              "formatType": "pbiFormat",
              // adjust 3-part Power BI format string as desired
              "format": "+#,#; -#,#; 0"
            }
          }
        },
        {
          "name": "VARIANCE_PERCENT_PILL_RECTANGLE",
          "mark": {
            "type": "rect",
            "align": "left",
            "x": 1220,
            "x2": 1320,
            "y": 295,
            "y2": 325,
            "color": {
              "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
            },
            "opacity": {
              "expr": "datum['_variance_percent'] == 0 ? 0.1 : 0.5"
            },
            "style": "_variance_percent_pill_rect_style"
          }
        },
        {
          "name": "VARIANCE_PERCENT_PILL_TEXT",
          "mark": {
            "type": "text",
            "align": "center",
            "x": 940,
            "y": 240,
            "xOffset": 330,
            "yOffset": 71,
            "color": {
              "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
            },
            "opacity": {
              "expr": "datum['_variance_percent'] == 0 ? 1 : 0.75"
            },
            "style": "_variance_percent_pill_text_style"
          },
          "encoding": {
            "text": {
              "field": "_variance_percent",
              "type": "quantitative",
              "formatType": "pbiFormat",
              // adjust 3-part Power BI format string as desired
              "format": "+#.0%; -#.0%; #0.0%"
            }
          }
        },
        {
          "name": "VARIANCE_FOOTNOTE",
          "mark": {
            "type": "text",
            "align": "left",
            "x": 940,
            "y": 240,
            "xOffset": 10,
            "yOffset": {
              "expr": "datum['_variance'] == 0 ? 120 : 110 "
            },
            "style": "_variance_footnote_text_style"
          },
          "encoding": {
            "text": {
              "field": "_variance_footnote_label",
              "type": "nominal"
            }
          }
        }
      ]
    },
    {
      "name": "METRICS",
      "transform": [
        //assign dev id to help identify dataset in data pane
        {
          "calculate": "801",
          "as": "_DEV_ID"
        },
        // restrict the dataset to the selected periods only
        {
          "filter": "datum['_in_p1'] == true || datum['_in_p2'] == true"
        },
        {
          "aggregate": [
            {
              "op": "min",
              "field": "_value",
              "as": "_period_min"
            },
            {
              "op": "mean",
              "field": "_value",
              "as": "_period_avg"
            },
            {
              "op": "max",
              "field": "_value",
              "as": "_period_max"
            },
            {
              "op": "sum",
              "field": "_value",
              "as": "_period_sum"
            }
          ],
          "groupby": [
            "_period",
            "_DEV_ID", // additional pass-through field
            "_in_p1", // additional pass-through field
            "_in_p2" // additional pass-through field
          ]
        },
        {
          // collapses the data fields into [key] and [value] properties
          // https://vega.github.io/vega-lite/docs/fold.html
          "fold": [
            "_period_min",
            "_period_avg",
            "_period_max",
            "_period_sum"
          ],
          "as": [
            "_fold_key",
            "_fold_value"
          ]
        },
        {
          "calculate": "datum['_in_p1'] == true ? datum['_fold_value'] : null",
          "as": "_period_1_value"
        },
        {
          "calculate": "datum['_in_p2'] == true ? datum['_fold_value'] : null",
          "as": "_period_2_value"
        },
        {
          "calculate": "datum['_in_p1'] == true && datum['_fold_key'] == '_period_min' ? '11-Minimum' : datum['_in_p1'] == true && datum['_fold_key'] == '_period_avg' ? '12-Average' : datum['_in_p1'] == true && datum['_fold_key'] == '_period_max' ? '13-Maximum' : datum['_in_p1'] == true && datum['_fold_key'] == '_period_sum' ? '14-Total' : datum['_in_p2'] == true && datum['_fold_key'] == '_period_min' ? '21-Minimum' : datum['_in_p2'] == true && datum['_fold_key'] == '_period_avg' ? '22-Average' : datum['_in_p2'] == true && datum['_fold_key'] == '_period_max' ? '23-Maximum' : datum['_in_p2'] == true && datum['_fold_key'] == '_period_sum' ? '24-Total' : null",
          "as": "_composite_metric"
        },
        {
          "calculate": "slice( datum['_composite_metric'], 1, 2 )",
          "as": "_id1"
        },
        {
          "calculate": "slice( datum['_composite_metric'], 0, 2 )",
          "as": "_id2"
        },
        // get the period 2 values from the 5th-8th records
        {
          "window": [
            {
              "op": "lead",
              "param": 4, // get the 4th lead record (when sorted by [_id])
              "field": "_period_2_value",
              "as": "_period_2_value"
            }
          ],
          "sort": [
            {
              "field": "_id2",
              "order": "ascending"
            }
          ]
        },
        {
          "filter": "datum['_in_p1'] == true"
        },
        // handle case when P1 = P2
        {
          "calculate": "_period_1_parameter == _period_2_parameter ? datum['_period_1_value'] : datum['_period_2_value']",
          "as": "_period_2_value"
        },
        {
          "calculate": "datum['_period_1_value'] - datum['_period_2_value']",
          "as": "_variance"
        },
        {
          "calculate": "datum['_variance'] / datum['_period_1_value']",
          "as": "_variance_percent"
        },
        // adjust column positions as desired
        {
          "calculate": "[ 950, 1100, 1180, 1260, 1340 ]",
          "as": "_x_array"
        },
        // row position (adjust first row and row height as desired)
        {
          "calculate": "460 + ( datum['_id1'] * 50 )",
          "as": "_y"
        }
      ],
      "layer": [
        {
          "name": "METRIC_TITLE",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "802",
              "as": "_DEV_ID"
            },
            {
              "calculate": "'METRICS'",
              "as": "_metrics_title_label"
            },
            // add hair spaces between the eyebrow letters
            {
              "calculate": "join( split( datum['_metrics_title_label'], '' ), ' ' )",
              "as": "_metrics_title_label"
            }
          ],
          "mark": {
            "type": "text",
            "align": "left",
            "x": 940,
            "y": 400,
            "xOffset": 10,
            "yOffset": 20,
            "style": "_metrics_title_text_style"
          },
          "encoding": {
            "text": {
              "field": "_metrics_title_label",
              "type": "nominal"
            }
          }
        },
        {
          "name": "METRIC_HEADERS",
          "transform": [
            //assign dev id to help identify dataset in data pane
            {
              "calculate": "803",
              "as": "_DEV_ID"
            },
            {
              // restrict the dataset to a single row
              "filter": "datum['_id1'] == 1"
            },
            {
              // use an array to "simulate" multi-line display
              "calculate": "[ 'Computed on daily sales within each ' + ( _granularity_parameter == 'Quarters' ? 'quarter' : _granularity_parameter == 'Months' ? 'month' : 'JUNK' ), 'Δ = P1 − P2; Δ % relative to P2' ]",
              "as": "_metrics_footnote_label"
            }
          ],
          "layer": [
            {
              "name": "METRIC_HEADER",
              "mark": {
                "type": "text",
                "align": "left",
                "y": 400,
                "yOffset": 60,
                "style": "_metrics_header_text_style"
              },
              "encoding": {
                "text": {
                  "value": "Metric"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][0]"
                  }
                }
              }
            },
            {
              "name": "PERIOD_1_HEADER",
              "mark": {
                "type": "text",
                "align": "right",
                "y": 400,
                "yOffset": 60,
                "style": "_metrics_header_text_style"
              },
              "encoding": {
                "text": {
                  "value": "P1"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][1]"
                  }
                }
              }
            },
            {
              "name": "PERIOD_2_HEADER",
              "mark": {
                "type": "text",
                "align": "right",
                "y": 400,
                "yOffset": 60,
                "style": "_metrics_header_text_style"
              },
              "encoding": {
                "text": {
                  "value": "P2"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][2]"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_HEADER",
              "mark": {
                "type": "text",
                "align": "right",
                "y": 400,
                "yOffset": 60,
                "style": "_metrics_header_text_style"
              },
              "encoding": {
                "text": {
                  "value": "Δ"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][3]"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_PERCENT_HEADER",
              "mark": {
                "type": "text",
                "align": "right",
                "y": 400,
                "yOffset": 60,
                "style": "_metrics_header_text_style"
              },
              "encoding": {
                "text": {
                  "value": "Δ %"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][4]"
                  }
                }
              }
            },
            {
              "name": "METRICS_FOOTNOTE",
              "mark": {
                "type": "text",
                "align": "left",
                "x": 940,
                "y": 400,
                "xOffset": 10,
                "yOffset": 330,
                "style": "_metrics_footnote_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_metrics_footnote_label",
                  "type": "nominal"
                }
              }
            }
          ]
        },
        {
          "name": "METRIC_VALUES",
          "transform": [
            // assign dev id to help identify dataset in data pane
            {
              "calculate": "804",
              "as": "_DEV_ID"
            },
            {
              "calculate": "datum['_x_array'][4] - 30",
              "as": "_x1"
            },
            {
              "calculate": "(datum['_x_array'][4] - 30 ) + ( clamp( datum['_variance_percent'], -1, 1 ) * 30 )",
              "as": "_x2"
            },
            // make thin vertical bar around zero when zero-variance
            {
              "calculate": "datum['_variance'] == 0 ? datum['_x1'] - 1 : datum['_x1']",
              "as": "_x1"
            },
            {
              "calculate": "datum['_variance'] == 0 ? datum['_x2'] + 1 : datum['_x2']",
              "as": "_x2"
            },
            // if variance < -100% or variance > +100% then set X coordinate for left-or-right "over 100%" triangle
            {
              "calculate": "datum['_variance_percent'] < -1 || datum['_variance_percent'] > 1 ? ( datum['_x2'] + ( ( datum['_variance_percent'] + 1 ) < 0 ? -10 : ( datum['_variance_percent'] - 1 ) > 0 ? 10 : 0 ) ) : null",
              "as": "_x3"
            }
          ],
          "layer": [
            {
              "name": "METRIC_NAMES",
              "mark": {
                "type": "text",
                "align": "left",
                "fontWeight": {
                  "expr": "if( datum['_composite_metric'] == '14-Total', 'bold', 'normal' )"
                },
                "style": "_metrics_text_style"
              },
              "encoding": {
                "text": {
                  "value": {
                    "expr": "slice( datum['_composite_metric'], 3, 100 )"
                  }
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][0]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "METRIC_DIVIDERS",
              "mark": {
                "type": "rule",
                "yOffset": -30, // adjust position as desired
                "strokeWidth": {
                  "expr": "( datum['_id'] == 1 || datum['_id'] == 4 ) ? 3 : 1"
                },
                "style": "_metrics_divider_rule_style"
              },
              "encoding": {
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][0]"
                  }
                },
                "x2": {
                  "value": {
                    "expr": "datum['_x_array'][4]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "PERIOD_1",
              "mark": {
                "type": "text",
                "align": "right",
                "fontWeight": {
                  "expr": "if( datum['_composite_metric'] == '14-Total', 'bold', 'normal' )"
                },
                "style": "_metrics_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_1_value",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust Power BI format string as desired
                  "format": "0,###"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][1]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "PERIOD_2",
              "mark": {
                "type": "text",
                "align": "right",
                "fontWeight": {
                  "expr": "if( datum['_composite_metric'] == '14-Total', 'bold', 'normal' )"
                },
                "style": "_metrics_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_period_2_value",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust Power BI format string as desired
                  "format": "0,###"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][2]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "VARIANCE",
              "mark": {
                "type": "text",
                "align": "right",
                // use Power BI sentiment colours
                "color": {
                  "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
                },
                "fontWeight": {
                  "expr": "if( datum['_composite_metric'] == '14-Total', 'bold', 'normal' )"
                },
                "style": "_metrics_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_variance",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust 3-part Power BI format string as desired
                  "format": "+0,###; -0,###; 0"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][3]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_PERCENT",
              "mark": {
                "type": "text",
                "align": "right",
                "yOffset": -10,
                // use Power BI sentiment colours
                "color": {
                  "expr": "datum['_variance'] > 0 ? pbiColor('positive') : datum['_variance'] < 0 ? pbiColor('negative') : pbiColor('neutral')"
                },
                "fontWeight": {
                  "expr": "if( datum['_composite_metric'] == '14-Total', 'bold', 'normal' )"
                },
                "style": "_metrics_text_style"
              },
              "encoding": {
                "text": {
                  "field": "_variance_percent",
                  "type": "quantitative",
                  "formatType": "pbiFormat",
                  // adjust 3-part Power BI format string as desired
                  "format": "+#.0%; -#.0%; 0.0%"
                },
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][4]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_PERCENT_BACKGROUND_BAR",
              "mark": {
                "type": "bar",
                "yOffset": 5,
                "height": 12,
                "style": "_metrics_variance_percent_background_bar_style"
              },
              "encoding": {
                "x": {
                  "value": {
                    "expr": "datum['_x_array'][4] - 60"
                  }
                },
                "x2": {
                  "value": {
                    "expr": "datum['_x_array'][4]"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_PERCENT_FOREGROUND_BAR",
              "mark": {
                "type": "bar",
                "yOffset": 5,
                "height": 12,
                "cornerRadiusTopLeft": {
                  "expr": "datum['_variance_percent'] < 0 ? 4 : 0"
                },
                "cornerRadiusBottomLeft": {
                  "expr": "datum['_variance_percent'] < 0 ? 4 : 0"
                },
                "cornerRadiusTopRight": {
                  "expr": "datum['_variance_percent'] > 0 ? 4 : 0"
                },
                "cornerRadiusBottomRight": {
                  "expr": "datum['_variance_percent'] > 0 ? 4 : 0"
                },
                "color": {
                  "expr": "datum['_variance_percent'] < 0 ? pbiColor('negative') : datum['_variance_percent'] > 0 ? pbiColor('positive') : '#3D3A36'"
                },
                "style": "_metrics_variance_percent_foreground_bar_style"
              },
              "encoding": {
                "x": {
                  "value": {
                    "expr": "datum['_x1']"
                  }
                },
                "x2": {
                  "value": {
                    "expr": "datum['_x2']"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            },
            {
              "name": "VARIANCE_PERCENT_TRIANGLE",
              "transform": [
                // assign dev id to help identify dataset in data pane
                {
                  "calculate": "805",
                  "as": "_DEV_ID"
                },
                // restrict the dataset to only those with "over 100%" values
                {
                  "filter": "isValid( datum['_x3'] )"
                }
              ],
              "mark": {
                "type": "point",
                "shape": {
                  "expr": "datum['_variance_percent'] < -1 ? 'triangle-left' : datum['_variance_percent'] > 1 ? 'triangle-right' : null"
                },
                "filled": true,
                "size": 100,
                "yOffset": 5,
                "color": {
                  "expr": "datum['_variance_percent'] < 0 ? pbiColor('negative') : datum['_variance_percent'] > 0 ? pbiColor('positive') : pbiColor('neutral')"
                }
              },
              "encoding": {
                "x": {
                  "value": {
                    "expr": "datum['_x3']"
                  }
                },
                "y": {
                  "value": {
                    "expr": "datum['_y']"
                  }
                }
              }
            }
          ]
        }
      ]
    }
  ]
}
```

</details>

<hr>

### Links:

Here's the Deneb template:

[920.1 - JSON - Deneb Template - Period Comparison](https://github.com/alexbadiu-insightsinmotion/PBI-Documentation/blob/main/Components/Deneb/919.1%20-%20deneb_template.sentiment_analysis.v2.0.0.json) *** FIX *** <br> 

<br>

Hers's the TMDL script:

[920.2 - TMDL - Supporting Power BI Artifacts - Period Comparison](https://github.com/alexbadiu-insightsinmotion/Documentation/blob/main/Components/Deneb/920.3%20-%20BEFORE%20RELEASE%20-%20TMDL%20-%20Supporting%20Power%20BI%20Artifacts%20-%20Period%20Comparison.txt) *** FIX *** <br>
<br>

Here's an example Power BI file using the template:

[920.3 - PBIX - Deneb Example - Period Comparison](https://github.com/alexbadiu-insightsinmotion/PBI-Documentation/blob/main/Components/Deneb/919.2%20-%20Deneb%20Reuseable%20Components%20-%20Sentiment%20Analysis%20-%20v2.0.0.pbix) *** FIX *** <br>

*- eof*
