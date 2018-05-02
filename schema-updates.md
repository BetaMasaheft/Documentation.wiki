# THIS VERSION OF THE GUIDELINES IS SOON TO BE DISMISSED. PLEASE DON'T EDIT.
[NEW version of the GUIDELINES](http://betamasaheft.eu/Guidelines/)


In the Schema repository there should be four file and the README.md

The `.xml` files are the ODD (One Document Does it all) and the `.rng` are the actual RelaxNG schema files used for validation.

To update the schema **start always from the ODD** (`tei-betamesaheft.xml` and `tei-betamesaheft-expanded.xml`). 

Please, remember to update _**both**_ the standard and the expanded schema if needed. The expanded schema contains much less in terms of rules. Please do not add rules or entries there, only update when relevant.

once you edited the ODD, you can use [Roma tool](http://www.tei-c.org/Roma/) or the ODD to RNG transformation shipped with the TEI package in oXygen XML. 

**_Please, before submitting the new schema, check that it works._**

The oXygen method works just as a transformation, but will produce a directory "out" inside the schema repo.  
You need to copy the result .rng file to the schema directory and possibly remove the empty out directory. 

If you used Roma, upload the ODD, then save the .rng output into the schema directory. in both cases you will overwrite the previous schema pitilessly. 

The schema repository is hooked to the live app, changes will be reflected immediately live. i.e. if the new schema is broken you will not be anymore able to validate the results and thus to produce expanded xml, pdf, new files, etc. 

**BE VERY CAREFULL!** 