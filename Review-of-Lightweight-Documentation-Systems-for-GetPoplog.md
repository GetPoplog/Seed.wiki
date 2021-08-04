Lightweight documentation systems strive to allow developers to document their code and products in readable, plain text with relatively unobtrusive decoration to guide styling and structuring. There are the following considerations:

1. What is the markup language? How is the language kept simple whilst making it capable of more advanced styling?
2. What out-of-the-box themes are available and suitable?
2. How are pages rendered for interactive review?
3. How does a git push trigger a deployment?
4. Where are the pages hosted?

We are currently using Jekyll on GitHub pages with a [read-the-docs](https://github.com/rundocs/jekyll-rtd-theme). The shortcoming that triggered this review was a lack of control over the auto-generated sidebar. A subsequent check showed that the sort order was controllable through the [YAML 'frontmatter'](https://jekyllrb.com/docs/front-matter/). e.g. 
```
---
sort: 2
---
```

I reviewed a series of alternatives - ReadTheDocs, Docusaurus, MkDocs and Sphinx. The summary was that all of them had some surprisingly unpleasant quality that made them hard to live with. TO BE CONTINUED.
