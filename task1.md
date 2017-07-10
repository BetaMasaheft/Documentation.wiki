##short titles of works

source issue: https://github.com/SChAth/ScAthiop/issues/364

**Enter in each relevant WORK record in BM an element title with attribute type with value short and content matching the correct abbreviation used in the lexicon**

## set up requirements
the list of abbreviations is here: http://betamasaheft.aai.uni-hamburg.de/Dillmann/abbreviations
keep it open, beside the betamasaheft website.

## workflow
for each entry in the abbreviation list, either see the id or search the title in the bm database. 
- open the corresponding file in your editor
- add a title element as required containing the correct abbreviation without spaces, e.g. `<title type="short">1 Esr.</title>` in the file LIT1377Bookof.
- add a change element describing the change made
- validate and save the file
- commit to git repository

[back to workshop page](teiworkshop)