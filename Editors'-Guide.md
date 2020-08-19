# Editors' Guide

Web Almanac editors are technical writers with a keen eye for content quality who help authors polish their final draft.

## Commitment summary

The editing process starts late in the [chapter lifecycle](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Chapter-Lifecycle#5-publication). Authors and reviewers will first iterate on the chapter draft for technical correctness, then editors will iterate on it for content quality. This phase typically occurs in October-November.

There are 20+ chapters and, depending on their length, editing may take up to **2 hours** each.

### How to join

Leave a comment on the [Call for Editors](https://github.com/HTTPArchive/almanac.httparchive.org/issues/922) issue.

## Copyediting

The [Google Developer Documentation Style Guide](https://developers.google.com/style/) is an in-depth resource for technical writers. The Almanac will most closely follow the "General principles" section, specifically:

- [style-guide highlights](https://developers.google.com/style/highlights) (if nothing else, read this!)
- [style and tone](https://developers.google.com/style/tone)
- [accessible content](https://developers.google.com/style/accessibility)
- [writing for a global audience](https://developers.google.com/style/translation)
- [writing inclusive documentation](https://developers.google.com/style/inclusive-documentation)

The general tone of the Almanac is "work fun", where we get into the weeds of statistics but try to make it fun and approachable for the average web developer without becoming too silly.

### Meta

* When referring to the Web Almanac project, prefer "**the Web Almanac**" or "**the Almanac**" not "the almanac"
* Refer to the "**HTTP Archive**" as such, not "HttpArchive" or similar

### Non-technical

* Prefer EN-US spelling throughout: "**color**" not "colour"
* Prefer oxford comma: "**a, b, and c**" not "a, b and c"

### Technical

* Put a space between values and their units: "**10 MB**" not "10MB"
* Thousands are written as "10k" (lowercase for kilo and no space as part of number)
* Use two words for "**web page**" as opposed to "webpage", unless used in WebPageTest
* Use lowercase "**web**" and "**internet**", avoid "world wide Web"
* It’s [Jamstack](https://github.com/jamstack/jamstack.org/issues/279) not JAMstack, JAMStack or JAM stack
* [Filename extensions should be avoided](https://developers.google.com/style/filenames#file-type-names)

### Suggested Process

* Open a new branch, and edit the Markdown for the chapter (NOT the HTML).
* Open the page (either in GitHub markdown or preferable by running the latest version of site as per the src/README.md).
* Copy and paste the body of the chapter into Word
* Select the whole text and set Language to US English
* Run a spell and grammar check, and make any necessary changes in Markdown
* Do a global search any change smart quote to standard quotes (“ -> ", ” -> ", ‘ -> ', ’ -> ')
* Check all instances of "it's" to ensure they mean "it is", and if not it should be "its" without apostrophe. In fact I find it better to explicitly change this to "it is" where appropriate.
* Actually read the chapter now and make the edits
* Split up large paragraphs.
* Split up long sentences.
* If it takes you several re-reads to understand a sentence/paragraph, then it is probably not clear. Reword.
* Authors may be used to writing for their area of expertise - the Almanac will likely attract readers from vary levels of expertise in each subject so bring it up a level. You may need to explain things that may be obvious to that particularly community (e.g. performance, security, SEO etc.) but are not to those less familiar with that.
* You can edit for conciseness, but be conscious that authors have spent considerably time on this and will likely question any large cuts. That's not to say they shouldn't be edited down.
* If in doubt on how a word is written, check out the [word list](https://developers.google.com/style/word-list)
* Acronyms should be written out in full first time they are used and be conscious of the table of contents generated for the chapter if it's full of acronyms as that may be the first thing the reader sees.
* Check for common typos: javascript should be JavaScript, webpage should be web page, webserver should be web server.
* Check for proper hyphenation of [third-party](https://github.com/HTTPArchive/almanac.httparchive.org/issues/339) and first-party: with hyphen for adjective (e.g. third-party performance, third-party assets) and without for noun ("The biggest third party...").
* Ensure the required meta data is at the top (check a reviewed chapter for what that is)
* Check headings - should start with an H2 introduction (`## Introduction`, and not `## Intro`), as the chapter generator will add the H1 chapter title. All other headings should be H2 - H6. Look at the table of contents in generated version to ensure the headings are at correct level.
* Headings should be sentence case, that is only have first word, proper nouns and acronyms capitalized (e.g. `## How do cache TTLs compare to resource age?`).
* Ensure there is a Conclusion (`## Conclusion`) and ask Author for one if not, for consistency.
* Check internal links. They should be of the form `[JavaScript](./javascript) chapter` with a `./` reference, and the link should be on the chapter text itself but not the word "chapter". It is also acceptable to link related text (e.g. `It is important for your website not to be [slow](./performance)`). Make sure no trailing slashed in chapter text (e.g. `./performance/`).
* Check if more internal links could be added - it is good to reference the other Almanac pages.
* Check all external links work.
* Add links to specifications, blog posts, wikipedia for terms, complex subjects or where more reading can be done.
* Check Graphics look good.
* Consider adding some [callout quote figures](https://almanac.httparchive.org/en/2019/css#fig-6) to break up long periods of text without graphics
* Check graphic numbering is correct in generated HTML
* Images should have descriptive names rather than fig5.png for example for SEO benefits and to allow for easier renumbering.
* Add `<figure>` tags around images with `<figcaption>` tags.

```
<figure id="fig-2">
    <a href="/static/images/2019/20_HTTP_2/ch20_fig2_http2_usage_by_request.png">
        <img alt="Figure 2. HTTP/2 usage by request." aria-labelledby="fig2-caption" aria-describedby="fig2-description" src="/static/images/2019/20_HTTP_2/ch20_fig2_http2_usage_by_request.png" width="600" loading="lazy" />
    </a>
    <div id="fig2-description" class="visually-hidden">Timeseries chart of HTTP/2 usage showing adoption at 55% for both desktop and mobile as of July 2019. The trend is growing steadily at about 15 points per year.</div>
    <figcaption id="fig2-caption">Figure 2. HTTP/2 usage by request. (Source: <a href="https://httparchive.org/reports/state-of-the-web#h2">HTTP Archive</a>)</figcaption>
</figure>
```

Note the very descriptive `alt` text, `aria-labelledby` and `aria-describedby`. There is admittedly a bit of duplication here, but are several attempts this seems to be the best way to label these figures for Accessibility and SEO benefits. But happy to hear any suggestions for better ways to do this!
Note the image location is referenced twice - once to draw the image, and a second time to link to it when clicked so it can open the full sized image.
Note that `figcaptions` should be in sentence case and end with a period or other punctuation mark like a question mark.
* Google embedded data sheets should be created with `data-` added to the fallback image (JavaScript will automatically convert these to iFrames if the client supports it):

```
<figure id="fig1">
    <a href="/static/images/2019/07_Performance/fig1.png">
        <img src="/static/images/2019/07_Performance/fig1.png" alt="Figure 1. Distribution of websites' fast, moderate, and slow FCP performance." aria-labelledby="fig1-caption" aria-describedby="fig1-description" width="600" data-width="600" data-height="371" data-seamless="" data-frameborder="0" data-scrolling="no" data-src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSQlf3_ySLPB5322aTumUZhbVGdaUdkmi1Hs4bYuO3Z1kqM4xspx7REbwXukwPd_tsOSg6oImzpYLM9/pubchart?oid=115935793&amp;format=interactive" loading="lazy" />
    </a>
    <div id="fig1-description" class="visually-hidden">Distribution of 1,000 websites' fast, moderate, and slow FCP. The distribution of fast FCP appears to be linear from 100% to 0%.</div>
    <figcaption id="fig1-caption">Figure 1. Distribution of websites' fast, moderate, and slow FCP performance.</figcaption>
</figure>
```

* Tables of data should also have have `<figure>` tags with `<figcaption>` tags, and no `alt` text is required:

```
<figure markdown>
| CDN               | Prioritizes Correctly? | Desktop | Mobile | Both   |
| ----------------- | -----------------------| ------- | ------ | ------ |
| Not using CDN     | Unknown                | 57.81%  | 60.41% | 59.21% |
| Cloudflare        | Pass                   | 23.15%  | 21.77% | 22.40% |
| Google            | Fail                   |  6.67%  |  7.11% |  6.90% |
| Amazon CloudFront | Fail                   |  2.83%  |  2.38% |  2.59% |
| Fastly            | Pass                   |  2.40%  |  1.77% |  2.06% |
| Akamai            | Pass                   |  1.79%  |  1.50% |  1.64% |
|                   | Unknown                |  1.32%  |  1.58% |  1.46% |
| WordPress         | Pass                   |  1.12%  |  0.99% |  1.05% |
| Sucuri Firewall   | Fail                   |  0.88%  |  0.75% |  0.81% |
| Incapsula         | Fail                   |  0.39%  |  0.34% |  0.36% |
| Netlify           | Fail                   |  0.23%  |  0.15% |  0.19% |
| OVH CDN           | Unknown                |  0.19%  |  0.18% |  0.18% |

<figcaption>Figure 14. HTTP/2 prioritization support in common CDNs.</figcaption>
</figure>
```

* If tables are written in HTML (e.g. to allow use of `colspan` and the like) then ensure headers use `th` tags, and add `scope="row"`/`scope="col"` attributes (especially for complex tables).
* Merge paragraphs into single lines - do not try to use newlines to format the markdown to avoid word wrap as too difficult to maintain with edits.
* Numbers less than ten should be written ("ten" not "10") except for percentages.
* Code format code and technical items (e.g. HTTP Header names)
* Regenerate the chapter and repeat the Word SpellCheck above (in a new Word document so any ignores are not ignored a second time).
* Ensure there are no inline styles (`<p style="...">`) - use classes instead to abide by our [Content Security Policy](https://github.com/HTTPArchive/almanac.httparchive.org/issues/984).
* Use an [HTML validator](https://validator.w3.org/nu/) to spot any bugs in the code by copying and pasting the HTML. Note these can report errors that are nothing to do with the chapter markdown but we try to keep them clean to avoid this (compare to an already edited chapter to see the common templating issues).
* Submit a PR with the author as a reviewer

