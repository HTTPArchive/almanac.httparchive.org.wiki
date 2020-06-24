# Chapter Lifecycle

This doc describes the end-to-end process of a Web Almanac chapter, from planning to publishing.

0. Create content team (project owners)
    - create tracking issues for the chapter
    - assign [authors](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Authors'-Guide)
        - put out a call for nominations for authors
        - vet the nominees and gauge interest
        - select authors for the chapter
    - assign [peer reviewers](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Reviewers'-Guide)
    - assign [data analysts](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Analysts'-Guide)
1. Plan content (content team)
    - decide on the scope of the chapter
    - decide on what metrics would be needed/feasible
    - brainstorm a chapter outline
    - divide author responsibilities
2. Testing (analysts)
    - prepare for testing
        - instrument custom metrics to assist analysis
        - write queries
    - run test on HTTP Archive
    - analyze HTTP Archive dataset
        - run queries
        - save data to a spreadsheet
3. Validate results (content team)
    - review data for comprehension
    - prototype data visualizations
    - resolve bad data
4. Draft content (content team)
    - write first draft
    - embed data visualizations
    - iterate with technical review feedback
    - submit for publication
6. Publication ([editors](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Editors'-Wiki), [developers](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Developers'-Guide))
    - enforce writing style guide
    - enforce data visualization style guide
    - cross-link chapters
    - generate markup
    - update project config
7. Translation ([translators](https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Translators'-Guide))
    - draft, review, and publish translation