# Screentime, Stress and Sleep Dashboard

A Power BI report on screentime, sleep and wellbeing, rebuilt as a single interactive HTML page: how screentime moves with stress, mood, sleep and mental health, and how much of the screen hours a phone carries.

![Overview page of the report](tech-use-stress-wellness-overview.jpg)

*The report page, exported from Power BI.*

## The question

The file holds 5,000 respondents, each with a screentime figure, a stress level, a mental health score, sleep, activity, caffeine and a set of device-level hours. The question is which of those measures actually move with screentime, by how much, and whether the relationship has a threshold or simply climbs.

## Try it

`index.html` is an HTML adaptation of the report. Same figures, same questions, rebuilt so the filters work without Power BI installed. It is not a Power BI Service share: every counter and chart is recalculated in the browser from the same table, so one filter moves the whole page.

Filters: gender, age group, location type, wellness-app use and diet. The correlation panel is the one exception: it is computed across all 5,000 rows and says so.

The colours come from the report's own custom theme, Storm: a blue ramp from light to navy with a slate for the negative side of the correlation chart.

## What the numbers say

1. **Stress and screentime move together strongly.** r = 0.67 across all 5,000 rows, and social media hours sit just behind at 0.64. Anxiety is 0.56, depression 0.54.
2. **Mental health and mood fall as screentime rises.** r = -0.62 for the mental health score and -0.64 for mood rating.
3. **The climb is monotone, with no cliff edge.** Average stress runs 2.68, 4.50, 6.85, 8.46, 9.35 across the five screentime bands, and the mental health score falls 77.6, 69.8, 60.0, 53.4, 48.7 across the same bands.
4. **Sleep is the weakest of the measures.** Average sleep falls only from 7.71 to 6.84 hours across the bands, and its correlation with screentime is -0.41.
5. **A screentime total is mostly a phone total.** Phone hours are 35.3% of all device hours, laptop 27.5%, TV 25.4% and tablet 11.7%.
6. **Younger respondents report more screentime.** 6.28 hours in the 15 to 24 group against 4.65 in the 65 to 74 group.
7. **The worst sleepers are barely represented.** 2,898 respondents are recorded as Good sleepers and only 31 as Poor, so this file cannot support a claim about the worst sleep.

## Data

5,000 rows and 30 columns, one row per respondent: age, gender, age group, location type, daily screentime, hours split across phone, laptop, tablet and TV, social media, work and entertainment hours, sleep duration and quality, mood, stress level and stress group, anxiety and depression scores, mindfulness minutes, physical activity, caffeine, and a mental health score.

What this repository publishes is the page and its aggregates. The table carries a user identifier, an age and a mental health score for every row; no individual record, identifier or row-level extract is published, and the original workbook stays private.

## Source

The file gives no provenance, no collection method and no licence statement, and its distributions look generated rather than collected. It is presented as a teaching dataset about reading relationships in data, not as a study of real people, and the page says so in its notes. A correlation here describes the file; it does not show that screentime causes stress, or the reverse.

## Tools

Power BI Desktop for the model, the measures and the report pages (Opening, Details, Health, plus a fourth page that was left empty). The web adaptation is HTML, CSS and vanilla JavaScript, one file with no external requests.

## What I would add next

- A dose-response curve rather than five bands, to see whether the slope is steady across the whole range.
- The device split inside each screentime band, since phone and TV hours may not carry the same relationship.
- A caveat figure: what the same chart would look like on a dataset that was actually collected.

## Files

- `index.html` the interactive page
- `README.md` this file
- `tech-use-stress-wellness-overview.jpg` the original dashboard page, exported from the tool that built it
