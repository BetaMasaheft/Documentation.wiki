# TEI encoding guidelines for cataloguers

TEI should always be referred to for definitions and use of elements and attributes.

However TEI is not a prescriptive system or a schema, and the present guidelines describe the declension of the TEI for this project and its purposes. Whenever possible the reason for a particular encoding decision is given. This shall help also to track bugs related to data entry.

## Named Entities

## Cross references

## locus

## id structure

## bibliographic references

Bibliographic references are marked up by a `bibl` element containing at least a `ptr` element with a `@target`, as in the following example:

    ` <bibl><ptr target="Villa"/></bibl>`

If need an indication of exact reference, it should be given in a `citedRange` element, as in the following example:

    ` <bibl><ptr target="Villa"/><citedRange unit="page">5-13</citedRange></bibl>`
