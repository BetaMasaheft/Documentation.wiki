# Mouse Over Named Entity popups

## Description

## Notes

## Implementation

The XQuery function looks at every call for all persName, placeNames and titles with a @ref and creates hidden div with an id containing the popover content.

the XSLT transformation produces beside the link to the entity the icon with id equal to that of the hidden div and also a script that attaches the popover with the hidden content to the icon. 

## Prerequisites


[back to list](spec)