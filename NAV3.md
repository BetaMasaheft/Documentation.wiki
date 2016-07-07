# Catalogue Record View

## Description

The preview structure constitutes a stub, of the order and structure of the description. 

for distinct msParts it would be better to structure the description in Codicological units and not repeat "of p1" etc. (see here http://www.e-codices.unifr.ch/en/description/ubb/F-III-0025/HAN or also http://www.e-codices.unifr.ch/en/description/fcc/0060/)

## Notes

## Implementation


USING XSLT in EXIST

test reuse of preview did not work fully

fall backs of filelook up do not work. probably due to externalization of process (see p. 240 of exist manual). needs rewriting in XQuery

### diacritics in edition
* Red color – to indicate red inks `hi[@rend='rubric']`
* /letter/-to indicate later correction `add[@hand, @place]`
* {Letter or just space} – to indicate that the  top layer of the parchment  was removed and the text was written again. This kind of correction is not visible from the photo, but clear on the parchment. `subst/del[@rend'erasure']`
* bla[bla ] bla – to indicate, that the text is marked with marginal sign 
* Ludolfus 12 – first hand
* Ludolfus 14 fat – second hand
* Ludolfus 10 – fifth hand
* Green color – to indicate correction made probably with very thin  pen, third hand
* Line below –line above that means “deleted”
* reddish color - fourth hand
* pinkish color- sixth hand
* greenish color- seventh hand
* + - to indicate a sign, pointing the place where the text should be added `<gap reason="illegible" unit="chars" quantity="1"/>`
* _ - just as a sign – to imitate the sign made by the copyist `g`
* ? – when I am not sure how to interpret  `unclear`
* = ???

## Prerequisites


[back to list](spec)