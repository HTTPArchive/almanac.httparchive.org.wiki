## Expensing queries

The Analysts team will be added to a whitelist so that any costs incurred to query the dataset are covered by HTTP Archive. Reach out to @rviscomi to get your coupon code.

## Query conventions

```sql
#standardSQL
# The number of unique websites in the July 2019 crawl.
SELECT
  COUNT(DISTINCT url) AS num_pages
FROM
  `httparchive.summary_pages.2019_07_01_*`
```

1. The first line should be `#standardSQL` so the query is interpreted as [Standard SQL](https://cloud.google.com/bigquery/docs/reference/standard-sql/enabling-standard-sql) syntax
2. The next line(s) should be a comment describing what the query is analyzing and the metric ID(s) if relevant
3. Use uppercase for all SQL keywords (SELECT, COUNT, AS, FROM, etc)
4. Fields are descriptively named in `snake_case` (lowercase and underscore-delimited)
5. Table names should always specify the project (`httparchive`) and include both desktop and mobile when possible by using a wildcard (`*`)

## Almanac dataset
`httparchive.almanac` is a dataset containing 1k subset tables for all standard datasets (lighthouse, pages, requests, response_bodies, summary_pages, summary_requests, technologies)

There are also several preprocessed tables to make querying more convenient and cost-effective:

- [response_bodies](https://bigquery.cloud.google.com/table/httparchive:almanac.response_bodies): combination of desktop/mobile response bodies clustered by `client`, `page`, and `url` fields
- [summary_requests](https://bigquery.cloud.google.com/table/httparchive:almanac.summary_requests): combination of desktop/mobile summary requests clustered by `client`, `page`, and `url` fields. Note that `page` is the URL of the corresponding `pageid` in the summary_pages table.
- [summary_response_bodies](https://bigquery.cloud.google.com/table/httparchive:almanac.summary_response_bodies): combination of desktop/mobile response bodies and summary requests data joined by `page` and `url` fields, clustered by `client`, `firstHtml`, and `type` fields. This is the preferred table for querying response bodies of a certain type, for example:

```sql
#standardSQL
# Calculates the percent of pages that reference the word "almanac" (case-insensitive).
SELECT
  COUNTIF(REGEXP_CONTAINS(body, '(?i)almanac')) / COUNT(0) AS pct_almanac
FROM
  `httparchive.almanac.summary_response_bodies`
WHERE
  firstHtml
```

Note that `summary_response_bodies` is an 18 TB table, but thanks to the clustering, this query is limited to _only_ the response bodies that are marked as `firstHtml`. So the query actually completes in ~13 seconds and consumes only 850 GB.

![image](https://user-images.githubusercontent.com/1120896/62316499-9241e780-b465-11e9-9083-5c493c5c1a63.png)