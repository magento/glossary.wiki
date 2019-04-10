## Glossary Markdown Template

The Magento Glossary uses a markdown template for term definitions and frontmatter that controls the display, tags, and specifics for the term.

| Frontmatter | Description | JSON Conversion |
| :--- |  :--- | :--- |
| `title:` | The glossary term. | `title` value |
| `word-class` | Type for the term: adjective, noun, verb. Comma delimited list. | `wordClasses` using adj, v, n. Recommend changing to adjective, noun, verb for better translation and ESL. |
| `tags:` | Taxonomy through grouping by tag (comma delimited list). Use tags provided in the Tags Reference to ensure all terms correctly group together. | `contentTags` value |
| `synonyms:` | List of synonyms (comma delimited) to aid with searches (Algolia). This does not display in the output. | `synonyms` value |
| `related-terms:` | The markdown file name for another term in this glossary. For example 'inventory` to add a link for `inventory.md` to this term. A term .md file must be in the repo to link. | `referenceLinks` |
| `read-more:` | Full URL links to matching Documentation, Wiki pages, Repos, etc. | n/a |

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

List of tags:
* Business
* Cloud
* Customer
* Design
* Inventory
* Magento Software
* Marketing
* Order
* Pricing
* Product
* Programming
