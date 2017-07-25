## Fixing Nested senses in Dillmann

source: https://github.com/SChAth/dillmann/issues/76

**fix wrongly nested divs in Lexicon app**

## set up requirements
You will need oxygen connected via Webdav to the exist server. 

## workflow
- starting from this http://betamasaheft.aai.uni-hamburg.de/Dillmann/lemma/Lfd98ecc24e5d4b2ca3c09117cdbc12f2 and using the arrows browse the lexicon record by record.
- when you meet a record with the wrong nesting of senses (e.g. ሀለወ, http://betamasaheft.aai.uni-hamburg.de/Dillmann/lemma/L5de5861916074716a3aeac07398d35fd) then update it. for long entries it will be better to open the file in oxygen from the webdav connection, searching it via id. otherways you can hit the update button and fix the nesting of the divs there.
- save

[back to workshop page](teiworkshop)