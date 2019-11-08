# Copyediting

The [Google Developer Documentation Style Guide](https://developers.google.com/style/) is an in-depth resource for technical writers. The Almanac will most closely follow the "General principles" section, specifically:

- [style-guide highlights](https://developers.google.com/style/highlights) (if nothing else, read this!)
- [style and tone](https://developers.google.com/style/tone)
- [accessible content](https://developers.google.com/style/accessibility)
- [writing for a global audience](https://developers.google.com/style/translation)
- [writing inclusive documentation](https://developers.google.com/style/inclusive-documentation)

The general tone of the Almanac is "work fun", where we get into the weeds of statistics but try to make it fun and approachable for the average web developer without becoming too silly.

## Meta

* When referring to the Web Almanac project, prefer "**the Web Almanac**" or "**the Almanac**" not "the almanac"
* Refer to the "**HTTP Archive**" as such, not "HttpArchive" or similar

## Non-technical

* Prefer EN-US spelling throughout: "**color**" not "colour"
* Prefer oxford comma: "**a, b, and c**" not "a, b and c"

## Technical

* Put a space between values and their units: "**10 MB**" not "10MB"
* Use two words for "**web page**" as opposed to "webpage", unless used in WebPageTest
* Use lowercase "**web**" and "**internet**", avoid "world wide Web"

## Suggested Process

* Open a new branch, and edit the Markdown for the chapter (NOT the HTML).
* Open the page (either in GitHub markdown or preferable by running the latest version of site).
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
* You can edit for conciseness, but be conscious that authors have spent considerably time on this and will likely question any large cuts. That's not to see they shouldn't be edited down.
* If in doubt on how a word is written, check out the [word list](https://developers.google.com/style/word-list)
* Acronyms should be written out in full first time they are used and be conscious of the table of contents generated for the chapter if it's full of acronyms as that may be the first thing the reader sees.
* Ensure they have the required meta data at the top (check a reviewed chapter for what that is)
* Check headings - should start with an H2 introduction (`## Introduction`, and not `## Intro`), as the chapter generator will add the H1 chapter title. All other headings should be H2 - H6. Look at the table of contents in generated version to ensure the headings are at correct level.
* Ensure there is a Conclusion (`## Conclusion`) and ask Author for one if not, for consistency.
* Check internal links. They should be of the form `[JavaScript](./javascript) chapter` with a `./` reference, and the link should be on the chapter text itself but not the word "chapter". It is also acceptable to link related text (e.g. `It is important for your website not to be [slow](./performance)`). Make sure no trailing slashed in chapter text (e.g. `./performance/`).
* Check if more internal links could be added - it's good to reference the other Almanac pages.
* Check all external links work.
* Add links to specifications, blog posts, wikipedia for terms, complex subjects or where more reading can be done.
* Check Graphics look good.
* Add `<figure>` tags around the figure with `<figcaption>` tags.

```
<figure markdown>
[![text that you want to go into the alt attribute for the image](/static/images/2019/20_HTTP_2/whatpushisusedfor.png)](/static/images/2019/20_HTTP_2/whatpushisusedfor.png)
<figcaption>Figure 12. What asset types is push used for?</figcaption>
</figure>
```

Note the image location is referenced twice - once to draw the image, and a second time to link to it when clicked so it can open the full sized image. 
* Tables of data should also have figure captions.
* If tables are written in HTML (e.g. to allow use of `colspan` and the like) then ensure headers use `th` tags.
* Merge paragraphs into single lines - do not try to use newlines to format the markdown to avoid word wrap as too difficult to maintain with edits.
* Regenerate the chapter and repeat the Word SpellCheck above (in a new Word document so any ignores are not ignored a second time).
* Maybe use an [HTML validator](https://validator.w3.org/nu/) to spot any bugs in the code by copying and pasting the HTML. Not these can report errors that are nothing to do wiht the chapter markdown (compare to an already edited chapter to see the common templating issues).
* Submit a PR with the author as a reviewer

