This page is kind of an FAQ or list of best practices for chapter authors. Better organization to follow.

## General principles for technical writing

The [Google Developer Documentation Style Guide](https://developers.google.com/style/) is an in-depth resource for technical writers. Familiarize yourselves with the "General principles" section, specifically:

- [style-guide highlights](https://developers.google.com/style/highlights) (if nothing else, read this!)
- [style and tone](https://developers.google.com/style/tone)
- [accessible content](https://developers.google.com/style/accessibility)
- [writing for a global audience](https://developers.google.com/style/translation)
- [writing inclusive documentation](https://developers.google.com/style/inclusive-documentation)

If all chapter authors and reviewers follow these guidelines, the Almanac will have a consistent style and unified voice.


## Choosing metrics

**Use "percent of websites/requests" rather than "percent of traffic" when measuring adoption.** The HTTP Archive dataset has no concept of site popularity, so we should use metrics relative to the sample size.

**Prefer HTTP Archive stats but don't feel limited.** If your chapter requires a particular metric that the HTTP Archive dataset is unable to quantify, let's make a note of it and try to find another data source that includes it. For example, lab data is notoriously unrepresentative of real user perceived performance. So in the Performance chapter of the UX section, it makes more sense to use the Chrome UX Report dataset. When possible, do your own research on public datasets.

**The glass is half-full.** Sometimes we're drawn to shine a light on the fires burning in the tail of the web, but let's not forget about all the good stuff done by folks who are making active efforts to improve their UX. For example, we should highlight the [positive adoption rate of HTTPS](https://httparchive.org/reports/state-of-the-web#pctHttps) and not just dwell on the 20% of websites without it.

**Look for country-level insights.** The HTTP Archive dataset itself does not distinguish by country, but it's possible to join with the Chrome UX Report's country-level datasets. Ask yourself if there are any trends in emerging markets that would be worth investigating. Would country-specific conditions like slow connectivity be an interesting angle to explore? Or maybe there are [country-specific factors that affect things like web font usage](https://discuss.httparchive.org/t/how-does-web-font-usage-vary-by-country/1649).