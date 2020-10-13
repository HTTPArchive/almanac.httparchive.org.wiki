# Authors' Guide

Web Almanac authors are subject matter experts from the web community who write about the state of the web within the scope of the chapter.

## Commitment summary

If you're considering becoming an author of a Web Almanac chapter, you're probably wondering what the level of commitment is. Authors' responsibilities are all different depending on the complexity of the topic, number of coauthors, and how much you have to say. Generally though, you should expect to spend your time in the following way:

- Content planning: about 3 hours working with coauthors and peer reviewers to brainstorm the scope of the chapter and what stats/metrics you'd need from the HTTP Archive dataset. The planning phase may vary year to year but will typically occur during May-June.
- Data validation: about 2 hours working with data analysts to validate that the results pulled from the dataset align with your expectations. This phase is meant to catch analysis bugs early so we can rerun queries and ensure that your chapter is methodologically valid. This phase typically occurs in August-September.
- Content writing: about 15 hours working with coauthors, peer reviewers, data analysts, and editors to write and revise the contents of the chapter. This phase typically occurs in October-November.

The total commitment is approximately **20 hours of work** over 6 months.

### How to join

Nominations for 2020 authors are [currently closed](https://github.com/HTTPArchive/almanac.httparchive.org/issues/876). We'll be selecting the 2020 lead authors and assigning them to the respective chapter tracking issues by **July 6**.

## Principles

**Use "percent of websites/requests" rather than "percent of traffic" when measuring adoption.** The HTTP Archive dataset has no concept of site popularity, so we should use metrics relative to the sample size.

**Prefer HTTP Archive stats but don't feel limited.** If your chapter requires a particular metric that the HTTP Archive dataset is unable to quantify, let's make a note of it and try to find another data source that includes it. For example, lab data is notoriously unrepresentative of real user perceived performance. So in the Performance chapter of the UX section, it makes more sense to use the Chrome UX Report dataset. When possible, do your own research on public datasets.

**The glass is half-full.** Sometimes we're drawn to shine a light on the fires burning in the tail of the web, but let's not forget about all the good stuff done by folks who are making active efforts to improve their UX. For example, we should highlight the [positive adoption rate of HTTPS](https://httparchive.org/reports/state-of-the-web#pctHttps) and not just dwell on the 20% of websites without it.

**Look for country-level insights.** The HTTP Archive dataset itself does not distinguish by country, but it's possible to join with the Chrome UX Report's country-level datasets. Ask yourself if there are any trends in emerging markets that would be worth investigating. Would country-specific conditions like slow connectivity be an interesting angle to explore? Or maybe there are [country-specific factors that affect things like web font usage](https://discuss.httparchive.org/t/how-does-web-font-usage-vary-by-country/1649).

## Writing the chapter

You can think of your chapter as a research-based blog post about the state of "X" in this year, where X is the topic of your chapter. You are the subject matter expert providing an interpretation of the HTTP Archive results so readers can make sense of the data and learn about how X is used in the wild.

Like any blog post, the number of words or pages depends mostly on how much you have to say. If you have a lot to talk about, feel free to make it longer. If your chapter only has a few metrics and the analysis is cut and dry, it's ok for it to be shorter than average. We're not writing a book (despite the terminology) so don't feel like you need to be prosaic or longwinded for the sake of filling the page.

### Narrating the results

What makes the Web Almanac different from the data we're already showing on [httparchive.org](httparchive.org) is that this project has the ability to put the data in a personal context. By framing the results in experts' interpretations and experience, readers are better able to understand what the results mean for the state of the web and why it matters. For example, it's one thing to read a stat that the 90th percentile of JS bytes served to websites is over 1 MB.  It's so much more insightful to have JS experts explaining what it means for 1+ MB of JS to be served to users: how that might affect the UX, how it might hurt mobile users' data plans, etc. And anecdotally, what are developers doing to allow JS payloads to get so big? Having authors share their experience and give an interpretation of the results allows for a richer experience beyond the data.

### Show and tell: visualizing data
In addition to explaining what the results mean, leave placeholders for visualizing the results so readers can see it for themselves. Make a note of what kind of data viz would help tell the story and designers/developers/analysts will help build it. For example: `<insert a bar chart of metric 10.01 here>`. Or if you know how you want it to look, you can drop in a placeholder image. The final versions of the data visualizations will be designed from a common theme so all Almanac charts have a unified and consistent style.

### Explaining the research methodology

We will have a site-wide Methodology page that discusses our analytical approach, including the sample population and tools used. If your chapter has any methodological edge cases or exceptions, for example having to query the September 2020 dataset rather than the standard August dataset, that would be important to mention. But don't feel that you need to reintroduce every tool or process used if readers will have already seen it in other chapters or if it's covered in the Methodology.


### General principles for technical writing

The [Google Developer Documentation Style Guide](https://developers.google.com/style/) is an in-depth resource for technical writers. Familiarize yourselves with the "General principles" section, specifically:

- [style-guide highlights](https://developers.google.com/style/highlights) (if nothing else, read this!)
- [style and tone](https://developers.google.com/style/tone)
- [accessible content](https://developers.google.com/style/accessibility)
- [writing for a global audience](https://developers.google.com/style/translation)
- [writing inclusive documentation](https://developers.google.com/style/inclusive-documentation)

If all chapter authors and reviewers follow these guidelines, the Almanac will have a consistent style and unified voice.