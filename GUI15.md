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
this task is under evaluation and will be deferred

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
