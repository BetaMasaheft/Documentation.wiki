# Full Text Search

## Description

## Notes
for (some are already mapped by unicode some not)

h finds h ḥ ḫ ḵ

p finds p ṗ

s finds s ś ṣ ḍ š

d finds d ḍ ḏ

k finds k ḵ

n finds n ñ

c finds c č č̣

g finds g ǧ ġ

t finds t ṯ ṭ

z finds z ž ẓ

' finds ʾ ʿ

e finds e ə ē

o finds o ō

u finds u ū

q finds q q̱
## Implementation

this has been done with Wolfgang Meier Analyzer, thus adding diacritics='no' to the lucene index definition.

## Prerequisites
some of the conversions cannot be done simply ignoring the diacritics and are thus done passing OR queries to the engine

[back to list](spec)