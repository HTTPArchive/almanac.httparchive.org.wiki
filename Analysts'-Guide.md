# Analysts' Guide

Analysts are responsible for researching the stats and trends used throughout the Almanac. Analysts work closely with authors and reviewers during the planning phase to give direction on the types of stats that are possible from the dataset, and during the analyzing/writing phases to ensure that the stats are used correctly.

## Commitment summary

- Content planning: about 4 hours working with the [content team](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Chapter-Lifecycle#0-create-content-team) to identify metrics from the HTTP Archive that could be used to support the chapter. This time is also spent preparing queries and augmenting the testing infrastructure as needed (custom metrics). This phase typically occurs in June-July.
- Data validation: about 6 hours finalizing queries, running them against the dataset, and building a spreadsheet of results for the rest of the content team to review. This phase typically occurs in July-September.
- Content writing: about 2 hours reviewing the drafts to ensure that the results are being interpreted correctly. This phase typically occurs in September-October.

The total commitment is approximately **12 hours of work** per chapter, spread over 6 months.

### How to join

Browse the list of chapters below and if any topics seem especially interesting to you, simply leave a comment in the issue to be added to the team. Issues marked with the [Help Wanted: Analysts](https://github.com/HTTPArchive/almanac.httparchive.org/labels/help%20wanted%3A%20analysts) label are actively looking for new contributors, so don't be shy!

#### Page Content

- [JavaScript](https://github.com/HTTPArchive/almanac.httparchive.org/issues/897)
- [CSS](https://github.com/HTTPArchive/almanac.httparchive.org/issues/898)
- [Markup](https://github.com/HTTPArchive/almanac.httparchive.org/issues/899)
- [Media](https://github.com/HTTPArchive/almanac.httparchive.org/issues/900)
- [Third Parties](https://github.com/HTTPArchive/almanac.httparchive.org/issues/901)
- [Fonts](https://github.com/HTTPArchive/almanac.httparchive.org/issues/902)
- [Cookies  🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/903)
- [WebAssembly  🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/877)
- [JAMstack  🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/878)

#### User Experience

- [Performance](https://github.com/HTTPArchive/almanac.httparchive.org/issues/905)
- [Security](https://github.com/HTTPArchive/almanac.httparchive.org/issues/906)
- [Accessibility](https://github.com/HTTPArchive/almanac.httparchive.org/issues/907)
- [SEO](https://github.com/HTTPArchive/almanac.httparchive.org/issues/908)
- [PWA](https://github.com/HTTPArchive/almanac.httparchive.org/issues/909)
- [Mobile Web](https://github.com/HTTPArchive/almanac.httparchive.org/issues/910)
- [Design  🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/911)
- [Capabilities 🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/912)
- [Privacy  🆕](https://github.com/HTTPArchive/almanac.httparchive.org/issues/913)

#### Content Publishing

- [Ecommerce](https://github.com/HTTPArchive/almanac.httparchive.org/issues/914)
- [CMS](https://github.com/HTTPArchive/almanac.httparchive.org/issues/915)

#### Content Distribution

- [Compression](https://github.com/HTTPArchive/almanac.httparchive.org/issues/916)
- [Caching](https://github.com/HTTPArchive/almanac.httparchive.org/issues/917)
- [CDN](https://github.com/HTTPArchive/almanac.httparchive.org/issues/918)
- [Page Weight](https://github.com/HTTPArchive/almanac.httparchive.org/issues/919)
- [Resource Hints](https://github.com/HTTPArchive/almanac.httparchive.org/issues/920)
- [HTTP/2](https://github.com/HTTPArchive/almanac.httparchive.org/issues/921)

## Expensing queries

The Analysts team will be added to a whitelist so that any costs incurred to query the dataset are covered by HTTP Archive. Reach out to @rviscomi to get your coupon code.

## Query conventions

```sql
#standardSQL
# The number of unique websites in the July 2019 crawl.
SELECT
  _TABLE_SUFFIX AS client,
  COUNT(DISTINCT url) AS num_pages
FROM
  `httparchive.summary_pages.2019_07_01_*`
GROUP BY
  client
```

1. The first line should be `#standardSQL` so the query is interpreted as [Standard SQL](https://cloud.google.com/bigquery/docs/reference/standard-sql/enabling-standard-sql) syntax
2. The next line(s) should be a comment describing what the query is analyzing and the metric ID(s) if relevant
3. Use uppercase for all SQL keywords (SELECT, COUNT, AS, FROM, etc)
4. Fields are descriptively named in `snake_case` (lowercase and underscore-delimited)
5. Table names should always specify the project (`httparchive`) and include both desktop and mobile when possible by using a wildcard (`*`)
6. Separate the desktop and mobile results by grouping by client. When using a wildcard, this will be the `_TABLE_SUFFIX` special value.

## Formatting results
Results with decimal places should be rounded to the nearest hundreth.

When returning a percent value, ensure that the number is between 0 and 100, not 0 and 1, by multiplying the numerator by 100.

```sql
#standardSQL
# Take the average percent of external stylesheets over all requests.
SELECT
  _TABLE_SUFFIX AS client,
  ROUND(COUNTIF(type = 'css') * 100 / COUNT(0), 2) AS pct_stylesheets
FROM
  `httparchive.summary_requests.2019_07_01_*`
GROUP BY
  client
```

*Note*: If you sort by the rounded percent, also be sure to specify a secondary sort field (like the numerator) or more specifically the unrounded percentage. Otherwise you may get [unexpected results](https://docs.google.com/a/httparchive.org/spreadsheets/d/1WnDKLar_0Btlt9UgT53Giy2229bpV4IM2D_v6OM_WzA/edit?disco=AAAADZh4CYY) due to the loss of granularity. For example:

```sql
 SELECT
  _TABLE_SUFFIX AS client,
  element,
  COUNT(DISTINCT url) AS pages,
  total,
  ROUND(COUNT(DISTINCT url) * 100 / total, 2) AS pct
FROM
  `some_dataset`
GROUP BY
  client,
  total,
  element
ORDER BY
  # Sorting by the quotient of pages/total. This value is _not_ rounded.
  pages / total DESC,
  client
```

## Almanac custom metrics and UDFs
In the `pages` dataset, there is a payload property of `_almanac` containing an object with several custom metrics. See https://github.com/HTTPArchive/legacy.httparchive.org/blob/master/custom_metrics/almanac.js for the definitions of each metric.

```sql
#standardSQL
# 01_15: Percent of pages that include link[rel=modulepreload]
CREATE TEMP FUNCTION hasModulePreload(payload STRING)
RETURNS BOOLEAN LANGUAGE js AS '''
  try {
    var $ = JSON.parse(payload);
    var almanac = JSON.parse($._almanac);
    return !!almanac['link-nodes'].find(e => e.rel.toLowerCase() == 'modulepreload');
  } catch (e) {
    return false;
  }

''';

SELECT
  _TABLE_SUFFIX AS client,
  COUNTIF(hasModulePreload(payload)) AS num_pages,
  ROUND(COUNTIF(hasModulePreload(payload)) * 100 / COUNT(0), 2) AS pct_modulepreload
FROM
  `httparchive.pages.2019_07_01_*`
GROUP BY
  client
```

Sometimes the values in a custom metric are too complex to process using the `JSON_EXTRACT` functions in BigQuery, so you can do more complex analysis with a user-defined function (UDF). In the example above, the UDF parses both the payload JSON and the JSON-encoded `_almanac` custom metric.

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
  client,
  COUNTIF(REGEXP_CONTAINS(body, '(?i)almanac')) / COUNT(0) AS pct_almanac
FROM
  `httparchive.almanac.summary_response_bodies`
WHERE
  firstHtml
GROUP BY
  client
```

Note that `summary_response_bodies` is an 18 TB table, but thanks to the clustering, this query is limited to _only_ the response bodies that are marked as `firstHtml`. So the query actually completes in ~13 seconds and consumes only 850 GB.

![image](https://user-images.githubusercontent.com/1120896/62316499-9241e780-b465-11e9-9083-5c493c5c1a63.png)