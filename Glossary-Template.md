## Glossary Markdown Template

The Magento Glossary uses a markdown template for term definitions and frontmatter that controls the display, tags, and specifics for the term.

| Frontmatter | Description | Required? |
| :--- |  :--- | :--- |
| `title:` | The glossary term. | Yes |
| `word-class` | Type for the term: adjective, noun, verb. One or more. | Yes |
| `tags:` | Taxonomy through grouping by tag. Use tags provided in the Tags Reference to ensure all terms correctly group together. | Yes |
| `synonyms:` | List of synonyms (comma delimited) to aid with searches (Algolia). This does not display in the output. | No |
| `related-terms:` | The markdown file name for another term in this glossary. For example 'magento-admin` adds a link to `magento-admin.md` to this term. A term .md file must be in the repo to link. | No |
| `read-more:` | Full URL links to matching Documentation, Wiki pages, Repos, etc.  | No |

Template:
```
---
title: "Term Name"
word-class:
  - "noun"
  - "verb"
  - "adjective"
tags:
  - "tag-name"
synonyms:
  - "Another Word"
related-terms:
  - "name-of-term-file"
read-more:
  - label: "Name of doc page"
    url: https://devdocs.magento.com
---
Definition.
```

Example for Magento Admin:
```
---
  title: "Magento Admin"
  wordClasses: 
    - "noun"
  tags: 
    - "magento-software"
  synonyms: 
    - "Admin"
    - "Admin Panel"
    - "backend"
    - "Administration Interface"
    - "Admin UI"
  relatedTerms: 
    - "admin"
  readMore: 
    - label: Magento User Guide
      url: https://docs.magento.com/m2/ce/user_guide/getting-started.html
---
The password-protected back office of your store where orders, catalog, content, 
and configurations are managed. Users access the Magento Admin to manage the store, 
including products, orders, shipments, CMS content, design of the storefront, 
customer information, etc. Magento users have an associated role with permissions 
that controls access to features, options, and capabilities.
```

## Tag Reference

To ensure all terms correctly group together without variations of a tag spelling, etc, we have a curated list of tags to use. All tags are saved to [`tag-list.json`](https://github.com/jcalcaben/gatsby-glossary-app/blob/master/src/static/tag-list.json). Request tag additions before editing and adding to this file.

:exclamation: Every term should have at least 1 tag. Terms can support multiple tags.

Example:

```
  tags: 
    - "magento-software"
```

```
  tags: 
    - "magento-software"
    - "product"
``` 

List of tags:

| Tag in glossary | Tag in markdown | 
| :--- |  :--- |
| Business | `business` |
| Cloud | `cloud` |
| Customer | `customer` |
| Design | `design` |
| Inventory | `inventory` |
| Magento Software | `magento-software` | 
| Marketing | `marketing` |
| Order | `order` |
| Pricing | `pricing` |
| Product | `product` | 
| Programming | `programming` |