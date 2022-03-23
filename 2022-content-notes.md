Use this page to jot notes for content to include in the 2022 edition. This page can be useful for 2021 content teams to leave notes for future stewards of their chapter or for any contributors to preserve ideas based on noteworthy developments throughout the year.

**How to add a new note:**
* Add the chapter corresponding to the note, if it's not already listed.
  * Chapters should be in their [2021 order](https://almanac.httparchive.org/en/2021/table-of-contents#part-1).
  * If the content doesn't correspond to an existing chapter, come up with a chapter name and add it to the section that best fits.
* Add the note below its respective chapter.
* Annotate the note with your username.

# Part I. Page Content

## Chapter 1: CSS

- [rviscomi] Container queries
- [rviscomi] `:has`
- [rviscomi] `accent-color`

## Chapter 3: Markup

- [bgrins] `dialog` element (support added in 2022 to Firefox 98 and Safari 15.4)

## Chapter X: Interop

- [bgrins] Potential new chapter, covering [Interop 2022](https://hacks.mozilla.org/2022/03/interop-2022/) along with notable web compat topics & data
  - [pmeenan, rviscomi] Combine Blink feature usage data with interop data to paint a picture of how well-supported the most popular web platform features are.
  - [robnyman] Talk about milestones reached in 2022, and show score and implementation trends

# Part II. User Experience

## Chapter 9: Accessibility

- [rviscomi] inert

## Chapter 10: Performance

- [rviscomi] Chrome's back/forward cache
  - Chrome released a change in January that made more sites eligible for bfcache, which explains the [improvement](https://twitter.com/anniesullie/status/1491399685961293828) to the percent of origins with good CLS
  - Possible new areas of exploration: how many sites are ineligible for bfcache? why? what are the most prevalent 3Ps that disqualify sites from bfcache? (see [`no-unload-listeners`](https://github.com/GoogleChrome/lighthouse/pull/11085) Lighthouse audit)
- [rviscomi] priority hints

## Chapter 11: Privacy

- [cqueern] Adoption of Onion-Location Header 
  - Just learned there's an [HTTP header](https://community.torproject.org/onion-services/advanced/onion-location/) a site can use to advertise that it's got a corresponding site available as a tor onion site. Optionally this functionality is also available via an HTML meta tag as well. In any case, could be interesting to see how many times that header is found in HTTPArchive crawls over time.

# Part III. Content Publishing

# Part IV. Content Distribution