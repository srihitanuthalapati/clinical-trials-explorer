# Clinical Trials Explorer

A dashboard for comparing pharma pipelines and exploring clinical trials, using live data from [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/api).

**[Try the live demo](https://clinical-trials-explorer.streamlit.app/)**

*If the app is asleep, click "Yes, get this app back up!" and give it a minute.*

![Dashboard comparing lung cancer trials at Johnson & Johnson, Pfizer, and Merck](screenshot.png)

## What it does

**Competitive Landscape:** pick a condition and compare 2 to 4 of 10 pharma companies.

- Scorecards with active trials, late-stage trials, 3-year growth, and number of countries
- Auto-generated takeaways, like who has the deepest late-stage pipeline
- Charts for pipeline by phase, trials started per year, and top countries

**Explore Trials:** search by condition, sponsor, or keyword.

- Filter by status and phase
- See trends over time, top sponsors, and a world map of trial locations
- Open any trial on ClinicalTrials.gov or download the results as a CSV

## How it works

The app pulls up to 5,000 trials per search from the ClinicalTrials.gov v2 API, following page tokens until it reaches the limit you set or runs out of results. It flattens each study's nested JSON into a pandas DataFrame and caches results for an hour so repeat searches load fast.

Big companies often run trials under other names, so the app matches some of them to their main entities. For example, Johnson & Johnson also includes Janssen.

## Built with

Python, Streamlit, pandas, Plotly

## Run it locally

```bash
git clone https://github.com/srihitanuthalapati/clinical-trials-explorer.git
cd clinical-trials-explorer
pip install -r requirements.txt
streamlit run app.py
```

## What's next

- Compare how long trials take by phase
- Group similar trials by topic using their titles
