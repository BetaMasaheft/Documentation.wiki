Each Person’s record contains a simple TEI header as the [Manuscript Descriptio](guidelines) which can be filled accordingly.

This record contains information about a single individual, including names, occupation, nationality, birth, death, residence, etc. 

It can be expanded with much more information, following TEI guidelines for [`person`](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-person.html)

```
<text>
      <body>
         <listPerson>
            <person sex="1">
               <persName>
                  <forename/>
                  <surname>Abäkäräzun</surname>
               </persName>
               <persName type="alt">Abäkǝräzun</persName>
               <nationality>Christian Ethiopia</nationality>
               <faith>EOTC</faith>
               <occupation> abba</occupation>
               <residence>
                  <placeName>Däbrä Qäʿat</placeName>
               </residence>
            </person>
         </listPerson>
      </body>
   </text>
```