# ClinicalTrials.gov Scraper

This Actor handles ClinicalTrials.gov data export through the registry's official API v2. Search by condition, intervention, sponsor, location, status, phase, study type and update date, or pass NCT IDs to fetch specific studies, and get one flat, spreadsheet-friendly record per study.

It is built for CROs, sponsors, site-selection and patient-recruitment teams, medical affairs, investors and researchers. Each record has status and dates, sponsor, conditions, design, enrollment, interventions, arms, outcomes, eligibility, FDA flags, contacts, officials and every listed site with coordinates, plus a `scrapedAt` timestamp. No login or API key is needed.

**Where it runs:** [https://apify.com/graphphd/clinical-trials-scraper](https://apify.com/graphphd/clinical-trials-scraper) on the Apify platform. **Price:** $2 per 1,000 studies, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/clinical-trials-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/clinical-trials-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "condition": "type 2 diabetes",
  "statuses": [
    "RECRUITING"
  ],
  "phases": [
    "PHASE3"
  ],
  "maxResults": 100
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `condition` | string | prefilled: `"type 2 diabetes"` | Disease or condition, e.g. diabetes, breast cancer. |
| `intervention` | string |  | Drug, device or procedure name. |
| `searchTerm` | string |  | Free text searched across the study record. |
| `sponsor` | string |  | Sponsor or collaborator name. |
| `location` | string |  | City, state or country text, e.g. Berlin or Germany. |
| `geoFilter` | string |  | distance(lat,lon,radius), e.g. distance(40.7128,-74.0060,50mi) |
| `title` | string |  | Words that must appear in the study title. |
| `outcome` | string |  | Words in the primary or secondary outcome measures. |
| `statuses` | list | prefilled: `["RECRUITING"]` | Recruitment statuses to keep; leave empty for all. |
| `phases` | list |  | Trial phases to keep; leave empty for all. |
| `studyType` | choice | `""` | Study type: Any, Interventional, Observational, Expanded access. |
| `updatedSince` | string |  | Only records updated on or after this date (YYYY-MM-DD). |
| `nctIds` | list |  | Specific studies by NCT number; the search filters are ignored for these. |
| `sort` | choice | `"LastUpdatePostDate:desc"` | Order of results. |
| `maxResults` | integer | `1000` | Stop after saving this many rows in total. You pay per row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per study. Fields in the sample: `acronym`, `allocation`, `armGroups`, `briefSummary`, `briefTitle`, `centralContacts`, `collaborators`, `completionDate`, `conditions`, `countries`, `detailedDescription`, `eligibilityCriteria`, `enrollmentCount`, `enrollmentType`, `firstPostedDate`, `hasDmc`, `hasResults`, `healthyVolunteers`, `interventionModel`, `interventions`, `isFdaRegulatedDevice`, `isFdaRegulatedDrug`, `keywords`, `lastUpdatePostedDate`, `leadSponsor`, `leadSponsorClass`, `locations`, `locationsCount`, `masking`, `maximumAge`, `minimumAge`, `nctId`, `officialTitle`, `organization`, `overallOfficials`, `overallStatus`, `phases`, `primaryCompletionDate`, `primaryOutcomes`, `primaryPurpose`, `query`, `responsibleParty`, `resultsFirstPostedDate`, `secondaryOutcomes`, `sex`, `startDate`, `studyType`, `url`, `whyStopped`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the official ClinicalTrials.gov API v2. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
