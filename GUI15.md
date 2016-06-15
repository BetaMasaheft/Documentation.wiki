# Collation Viewer

Collation needs to be visualizied with graph views of the structure of the quires.
* http://www.digipal.eu/media/uploads/PDFs/stokes_tei_(compressed).pdf
* http://dorpdev.library.upenn.edu/collation/
* http://www.digipal.eu/digipal/manuscripts/1629/
* https://github.com/demery/collation-modeling/
* https://github.com/leoba/VisColl/
* http://cds.library.brown.edu/resources/stg/monographs/ohco.html#sec13

analyze and implement Dot Porter work for the app. The graph visualization is simply perfect, data structure also nice.

## progress
the collation viewer does a very nice job indeed. but in several separated steps

https://github.com/SChAth/ScAthiop/issues/80

the template Collation in preview calls variable after variable first a template to convert our input, especially the `dim` and the string content

````
<item xml:id="q6">
    <dim unit="leaf">8</dim>
    <locus from="35r" to="42v"/> 
    ፭VI(8; s.l.: 3, stub after 6; 6 stub  3/fols. 35r-42v) 
</item>

````
 into Collation structure input, 

````
<quire n="7"  xml:id="q7">
        <leaf single="false" mode="original" n="1" folio_number="43" conjoin="8" position="1"/>
        <leaf conjoin="7" position="2"/>
        <leaf single="true" mode="original" n="2" folio_number="43" position="3"/>
        <leaf single="false" mode="original" n="3" folio_number="44" conjoin="6" position="4"/>
        <leaf single="false" mode="original" n="4" folio_number="45" conjoin="5" position="5"/>
        <leaf single="false" mode="original" n="5" folio_number="46" conjoin="4" position="6"/>
        <leaf single="true" mode="original" n="6" folio_number="48" position="7"/>
        <leaf conjoin="2" position="8"/>
        <leaf single="false" mode="original" n="7" folio_number="49" conjoin="1" position="9"/>
        <leaf single="false" mode="original" n="8" folio_number="50" conjoin="0" position="10"/>   
    </quire>
````
and than passes that to VisCol templates with minor changes to the display to allow toggling with bootstrap.




1. add the possibility to use also this quire/leaf notation to the collation element within the schema
1. attempt parsing and restructuring the list/item information in the element collation
    1. evaluate number of leaves
    1. store values from parsed string within variables (especially position of stubs and singletons)
    1. assign attributes to each leaf
1. if attempt succede to a significant extent, than add to the preview the templates for visCol so that the preview also generate the graphic output
    1. add to main preview file the 
    1. use named templates to perform the steps
1. the visualization now reproduces the singleton actually without stub and ends the leaf exactly in the middle. Denis asked to visualize the stub as a shorter line when it is present.

## notes
https://github.com/SChAth/ScAthiop/issues/79#issuecomment-222537444
