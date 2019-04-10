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
title: 
word-class:
tags:
synonyms:
related-terms:
read-more:
---

```

Example:
```
---
title: product
word-class: noun
tags: Product
synonyms:
related-terms: simple-product, configurable-product, bundled-product, virtual-product
read-more: [Inventory Management](https://docs.magento.com/m2/ee/user_guide/catalog/inventory-management.html)
---
Products are the items and services you sell through your store front. These product types include simple, configuration, 
```

## Tag Reference

To ensure all terms correctly group together without variations of a tag spelling, etc, we have a curated list of tags to use. All tags are saved to `tag-list.json` in the repository. 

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
