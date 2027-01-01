# Cybersecurity Incident Dashboard — Power BI

A Power BI dashboard for security operations reporting: incident types, severity, sources, response times, and trends over time.

> Created as part of my transition from IT help desk into cybersecurity while studying for CompTIA Security+. The dataset in `data/` is synthetic sample data — it does not contain any real incident, employer, or customer data.

## Business questions
- Which incident types occur most often — phishing, malware, failed logins?
- How quickly are high-severity incidents responded to?
- Which sources (email, endpoint, network, identity, cloud) generate the most alerts?
- Are incident volumes trending up or down month over month?

## Tools
Power BI Desktop · Power Query · DAX · Excel/CSV

## Data model
- `security_incidents_sample.csv` — one row per incident: date, type, severity, source, status, response hours
- Add a separate **Date** table in Power BI and relate it to `date`

## Key DAX measures
```DAX
Total Incidents = COUNTROWS ( Incidents )

High Severity Incidents =
CALCULATE ( [Total Incidents], Incidents[severity] IN { "High", "Critical" } )

Avg Response Hours = AVERAGE ( Incidents[response_hours] )

Resolved % =
DIVIDE (
    CALCULATE ( [Total Incidents], Incidents[status] IN { "Resolved", "Contained" } ),
    [Total Incidents]
)

Phishing Incidents =
CALCULATE ( [Total Incidents], Incidents[incident_type] = "Phishing" )
```

## Dashboard pages
1. **Security Overview** — KPI cards, incidents by month, incidents by type and severity
2. **Response Performance** — response time by severity, open vs contained/resolved
3. **Threat Sources** — incidents by source, phishing trend, severity heatmap by type

## How to build it
1. Open Power BI Desktop → Get Data → Text/CSV → `data/security_incidents_sample.csv`
2. In Power Query, set `date` to Date and `response_hours` to Decimal
3. Create a Date table and the measures above
4. Build the three pages, add slicers for month, severity, and source
5. Save as `cybersecurity-incident-dashboard.pbix` and add screenshots to this repo

## Skills shown
Security reporting · DAX · Trend analysis · SOC-style operational dashboards
