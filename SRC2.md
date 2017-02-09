# Ignore diacriticts

## Description
when searchin negast search also negaśt

## Notes

before lucene parsing and sanitizion, add options and change mode to any

## Implementation

app:createquery

replaces at the moment
* (replace($query-string, 's', 'ś'), replace($query-string, 's', 'š'))
* (replace($query-string, 'a', 'ä'), replace($query-string, 'a', 'ā')) 
* replace($query-string, 'e', 'ǝ') 

it would be better to have a function that calculates the options each time
from any imput returning the alternatives.

## Prerequisites
list with all needed variants

[back to list](spec)