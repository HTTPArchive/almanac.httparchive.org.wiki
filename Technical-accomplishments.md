The Web Almanac [Development](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Developers'-Guide) team does more than just build a simple website to host the Almanac, and in fact they have built some pretty amazing things.

We aim to use the best of technology available to [lead by example](https://calendar.perfplanet.com/2019/helping-to-create-the-web-almanac/#leading_by_example) to showcase what is possible on the web. We want the Web Almanac to illustrate many of the suggestions and recommendations discussed in the chapters and with the code fully open sourced and available on our GitHub repository, it can serve as a good example for implementing many exciting new features available to the web platform.

The purpose of this page is to highlight some of the team's best work as an example of the kinds of challenges that there are to work on.

## Accessibility, translations and other best practices

An important principal we as a project team follow is to ensure the content is as accessible to anyone who wants access to it. That means paying special attention to accessibility, translating the content to as many languages as possible, and using progressive enhancement to give the best experience to those users on modern browsers, while ensuring the site is still usable on those on older browsers. Additionally we are obsessive about performance and adhering to other best practices in web development. This takes real effort from the development team, but we feel it is well worth it!

### Accessibility

More details of this is in our [Accessibility Statement](https://almanac.httparchive.org/en/accessibility-statement) but we spend a lot of time ensuring the site is built to the best accessibility standards we can with the appropriate use (but not overuse!) of ARIA atributes where necessary. We use various tools to achieve this including AXE, WAVE, Lighthouse and the Firefox Accessibility tester and attempt to address all issues which are not false positives.

![Accessibility Tools screenshot showing high pass rates for the web almanac website](https://user-images.githubusercontent.com/10931297/89058439-356a5d00-d357-11ea-9e29-050fd5bf077c.png)

We're not claiming we're perfect, but we make a genuine effort to address all [Accessibility issues](https://github.com/HTTPArchive/almanac.httparchive.org/labels/accessibility) that we are aware of.

### Translations

The site was built form the beginning as a multi-lingual site and we have separate [Translation Teams](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Translators'-Guide) continually working on back porting old content to various languages. That brings a number of technical changes on how to implement it, how to avoid duplicating code as much as possible to make maintenance easier and to ensure we handle SEO appropriately.

It also brings UX and testing challenges as the different languages will have [different content available at different times](https://github.com/HTTPArchive/almanac.httparchive.org/issues/671) and, in many cases, will not have pages available in each language.

### Progressive Enhancements

In line with our ethos, we do not assume that all our readers will be running the latest browsers and have access to all the most recently released features that we use on this site. This means that, although we encourage use of new features in JavaScript and CSS, we ensure the site is useable and content is readable even on browsers and devices that do not support these.

At the end of the day, the content is what is most important about the website and that should be easily rendered by even the most basic browser. Any nice features, for either our users, or to make development easier for ourselves on top of that, is secondary to that. So we encourage making use of the latest features, but not to be dependent on them.

At present the site works well on any of the currently commonly used browsers, right back to Internet Explorer 11 - though those browsers may miss out on some of the nicer features like our Fonts, our [fancy index sidebars](https://github.com/HTTPArchive/almanac.httparchive.org/issues/454), or our [contributor filters](https://almanac.httparchive.org/en/2019/contributors?teams=developers). Some of these would be possible to add even in older browsers, but we feel are not essential and this increases complexity and risk of errors. The important point is the main site and content is available.

This also means the Web Almanac is also available to any device capable of rendering HTML, is fully readable in reader modes of browsers and also can be used in smaller devices if you really desire 😀:

![Css chapter display on iWatch](https://user-images.githubusercontent.com/10931297/89068171-9cdcd880-d368-11ea-88a8-7e5788e94278.png) ![Css chapter display on iWatch](https://user-images.githubusercontent.com/10931297/89056786-7c0a8800-d354-11ea-80e3-1a8a6d05c3fa.png) ![Css chapter display on iWatch](https://user-images.githubusercontent.com/10931297/89068396-09f06e00-d369-11ea-8a20-3cb572e19e61.png) ![Css chapter display on iWatch](https://user-images.githubusercontent.com/10931297/89068253-c695ff80-d368-11ea-9ebc-34dd54756dde.png) ![Css chapter display on iWatch](https://user-images.githubusercontent.com/10931297/89068457-268ca600-d369-11ea-9d5f-162419f04750.png)

### Performance

Many of us involved in the Web Almanac are web performance advocates and so of course we ensure [the website is a performant as possible](https://github.com/HTTPArchive/almanac.httparchive.org/labels/performance) despite the wealth of rich data available.

We are pleased to have developed a highly performant and responsive website – despite the time pressures associated with the project and the fact it is developed by volunteers:

![Lighthouse scores for Web Almanac with 99% for Performance, 100% for Accessibility, 100% for Best Practices and 100% for SEO](https://user-images.githubusercontent.com/10931297/89048613-f8e33500-d347-11ea-9e95-fee0a4bd1c09.png)

The web development team carefully considers all new enhancements and ensure they are implemented as efficiently as possible, including ensuring [images are of the appropriate sized and format depending on the devices capabilities](https://github.com/HTTPArchive/almanac.httparchive.org/pull/603), serving [assets like fonts locally](https://www.tunetheweb.com/blog/should-you-self-host-google-fonts/), measuring our site performance using [Web Vitals](https://github.com/HTTPArchive/almanac.httparchive.org/issues/944)

### Other best practices

As well as all of the above, we ensure we use good semantic HTML, that our websites pass HTML and CSS validators, and that changes are peer reviewed. We also ensure we are developing using good [SEO practices](https://github.com/HTTPArchive/almanac.httparchive.org/labels/SEO) to ensure our content is easy to find. Having access to a wealth of web experts allows us to reach out to them on various issues where the answer is not obvious!

And despite being a static site, we still follow best security practices, including using Content-Security-Policy and privacy protecting features like [Feature-Policy](https://github.com/HTTPArchive/almanac.httparchive.org/issues/988):

![A+ rating on securityheaders.com](https://user-images.githubusercontent.com/10931297/89057440-8ed18c80-d355-11ea-98c5-c4cd5fcb8923.png)

## Ebook

The Web Almanac is available as both as [an online website](https://almanac.httparchive.org) but is also available to download as an Ebook: [2019 English Ebook](https://almanac.httparchive.org/static/pdfs/web_almanac_2019_en.pdf) and [2020 English Ebook](https://almanac.httparchive.org/static/pdfs/web_almanac_2019_en.pdf). Or course it is also available in any other completed translations too: [2019 Japanese Ebook](https://almanac.httparchive.org/static/pdfs/web_almanac_2019_ja.pdf).

The Ebook is generated via the website using the [CSS Paged Media Module](https://www.w3.org/TR/css-page-3/). This is not yet well supported in standard browsers, but specialist tools exist which allow you to [generate a PDF from the HTML, CSS and JavaScript we all know and love](https://www.smashingmagazine.com/2015/01/designing-for-print-with-css/).

As discussed in our [Accessibility Statement](https://almanac.httparchive.org/en/accessibility-statement) we also ensure this is an accessible Tagged PDF which meets the [PDF/UA-1 standard](https://en.wikipedia.org/wiki/PDF/UA). Again this [accessible PDF is generated directly from our website](https://medium.com/@bruce_39084/making-accessible-tagged-pdfs-with-prince-ad7fd7a48711).

The Ebook is also available in [print-ready format](https://github.com/HTTPArchive/almanac.httparchive.org/pull/1069), meaning you can send it to your local printers to get a physical book!:

![Printed Book cover](https://user-images.githubusercontent.com/10931297/89068596-78cdc700-d369-11ea-8646-b7348e7e82bc.png) ![TOC](https://user-images.githubusercontent.com/10931297/89068626-84b98900-d369-11ea-8665-083e86b1106d.png) ![Performance Chapter](https://user-images.githubusercontent.com/10931297/89068644-900cb480-d369-11ea-80e2-18aa00349f01.png) ![Colour Figures](https://user-images.githubusercontent.com/10931297/89068666-9dc23a00-d369-11ea-81d9-5317fc628ba1.png)


## Latest browser features

These are just some of the newer APIs, or more advanced techniques that we use on this website (in no particular order):

- [`IntersectionObserver`](https://github.com/HTTPArchive/almanac.httparchive.org/blob/2189e7b3d80b94a09c9a1c59926ea63b3fe17c34/src/static/js/chapter.js#L267)
- [`prefers-reduced-motion`](https://github.com/HTTPArchive/almanac.httparchive.org/blob/2189e7b3d80b94a09c9a1c59926ea63b3fe17c34/src/static/js/chapter.js#L281)
- [Effective Connection Type](https://github.com/HTTPArchive/almanac.httparchive.org/blob/2189e7b3d80b94a09c9a1c59926ea63b3fe17c34/src/static/js/chapter.js#L70) to decide whether to download expensive resources
- [Native lazy loading images and iframes](https://github.com/HTTPArchive/almanac.httparchive.org/pull/484)
- [Web Vitals](https://github.com/HTTPArchive/almanac.httparchive.org/pull/952) to measure performance.
- [Canvas](https://github.com/HTTPArchive/almanac.httparchive.org/blob/5c90285d41cfa83602447a375b40e7b97ffaea4c/src/static/js/chapter.js#L92)
- [CSS Paged Media Module](https://github.com/HTTPArchive/almanac.httparchive.org/blob/5c90285d41cfa83602447a375b40e7b97ffaea4c/src/static/css/ebook.css#L212)
- [Subsetting and using `unicode-ranges`](https://github.com/HTTPArchive/almanac.httparchive.org/blob/5c90285d41cfa83602447a375b40e7b97ffaea4c/src/static/css/2019.css#L3) for best font performance.
- [`<picture>`](https://github.com/HTTPArchive/almanac.httparchive.org/pull/603) element to serve larger image sizes on higher resolution screen, and WebP format to those that support it.
- [Embedded SVGs icon system](https://github.com/HTTPArchive/almanac.httparchive.org/pull/781)

## GitHub Actions

We make a lot of use of [GitHub Actions](https://github.com/HTTPArchive/almanac.httparchive.org/actions) to help with developing, testing, build and releasing the website, including:

### Chapter tracker

We created a [GitHub Action to automatically track chapter progress](https://github.com/HTTPArchive/almanac.httparchive.org/pull/990) which helps project manage such a large project with so many contributors based all across the world.

### Linting and Testing

Our actions automatically [lint all our code](https://github.com/HTTPArchive/almanac.httparchive.org/pull/939) to keep it bug free and enforce a consistency of style. We also perform [test code changes](https://github.com/HTTPArchive/almanac.httparchive.org/pull/1124), which again helps with the spread of the team and new team members joining all the time.

## Helping other projects

Using such a variety of technologies and having such high standards occasionally means we spot issues with some of the tools, and dependencies we use. Many of these are open source and we have committed improvements to the [Github Super linter](https://github.com/github/super-linter/issues/316), the [Calibre Image compressor](https://github.com/calibreapp/image-actions/pull/54), and the [Flask Talisman](https://github.com/GoogleCloudPlatform/flask-talisman/pulls?q=is%3Apr+bazzadp) security library to name but a few. These changes make our site and development practices better, and hopefully allow others to benefit as well.

Developing on the Web Almanac gives you a wealth of opportunities to work on a variety of interesting web development techniques!

