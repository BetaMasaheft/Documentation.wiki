currently entries use a basic format from the exit business terms example. the data format should use

http://www.tei-c.org/release/doc/tei-p5-doc/de/html/DI.html

checking for citations usage, and linking the citations to the works in BM.

foreign should be used for different languages

This will need a list of correspondencies between Dillmann abbreviations and BM.


Dillmann schema to allow @loc in ref[@cRef], 

the visualization takes <i></i> <i></i> and prints the content without space in between. same for foreign

<foreign  xml:lang="grc">εὐφραίνεσθαι,</foreign> 
               <foreign  xml:lang="grc">χαίρειν </foreign>

becomes

εὐφραίνεσθαι,χαίρειν

<cit  type="translation" xml:lang="la">laetum</cit> 
               <cit  type="translation" xml:lang="la">esse</cit>

becomes

<i>laetum</i><i>esse</i>

visualizied
laetumesse


make all the VIDE... references into internal links to other record based on form look up