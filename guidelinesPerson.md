# THIS VERSION OF THE GUIDELINES IS SOON TO BE DISMISSED. PLEASE DON'T EDIT.
[NEW version of the GUIDELINES](http://betamasaheft.eu/Guidelines/)



Each Person’s record contains a simple TEI header as the [Manuscript Description](guidelines) which can be filled accordingly.

This record contains information about a single individual, including names, occupation, nationality, birth, death, residence, etc. 

It can be expanded with much more information, following TEI guidelines for [`person`](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-person.html)

```xml
<text>
      <body>
         <listPerson>
            <person sex="1">
               <persName xml:lang="gez" xml:id="n1">አበከራዙን</persName>
               <persName xml:lang="gez" type="normalized" corresp="#n1">ʾAbakarazun</persName>
               <persName type="alt"><roleName type="title">abba</roleName> ʾAbakǝrazun</persName>
               <nationality>Christian Ethiopia</nationality>
               <faith>EOTC</faith>
               
               <occupation type="ecclesiastic">monk</occupation>
               <birth></birth>
               <death>1471</death>
               <floruit notBefore="1390" notAfter="1471">1390-1471</floruit>
               <residence>
                  <placeName ref="LOC2331DabraQ">Dabra Qaʿat</placeName>
               </residence>
            </person>

         <listRelation>
               <relation name="bm:fatherOf" active="PRS1009Abakaraz" passive=“PRS1000Abakaraz PRS1020Abakaraz"/>
               <relation name="bm:husbandOf" active="PRS1009Abakaraz" passive=“PRS1030Abakaraz">
                    <desc>It is always a nice idea to provide a description of this relations with a sentence or two.         
                   </desc>
            </relation>
</listRelation>

         </listPerson>
        

      </body>
   </text>
```

If you want to add a typical spelling which is used to search a name, like in https://github.com/SChAth/ScAthiop/issues/506, the safest place to add it so that it is indexed without affecting the actual content of the entry is in a new teiHeader//titleStmt/title

## surname forename
Use surname and forename only for european names. for other names you can use `addName` `genName` (e.g. for the ordinal in the name of a king) or simply `name`. To `persName` you can give a `@type` with one of the following values:

* given
* birth
* baptismal
* regnal
* monastic
* horse 
* nick 
* war 
* horse
* hypocoristic 
* patronymic  

For international saints and biblical figures, the English name should be used. "Saint" as a title should be spelled with a capital and can be abbreviated St (without dot)

## Role
If the name contains a role, please tag it as `roleName` and add a @type from the following list

* function
* title
* office
* rank
* other

Please note that `roleName` always has to be encoded within `persName` and see the mark up guidelines for its proper use.

## Commemoration

For Saints you might wish to record the commemoration dates. Please follow this example

````
<note type="commemoration"><date type="diesNatalis">5 Maskaram</date></note>
````


## Epithet
Epithet should be recorded as `addName[@type='epithet']` and should have their `@xml:id` with a chosen value. The assuming the xml:id is in this case "SaviourOfTheWorld" id to be copied there will be the like PRS5684JesusCh#SaviourOfTheWorld 

````xml
<persName xml:lang="gez" xml:id="n1">ኢየሱስ፡ ክርስቶስ፡</persName>
<persName xml:lang="gez" type="normalized" corresp="#n1">ʾIyasus Krǝstos</persName>
<persName xml:lang="gez" type="alt" xml:id="n2">ክርስቶስ፡</persName>
<persName xml:lang="gez" corresp="#n2">Krǝstos</persName> 
<persName xml:lang="gez" xml:id="MadhaneAlam"><addName type="epithet">መድኃኔ፡ ዓለም</addName> </persName>
<persName xml:lang="gez" corresp="#MadhaneAlam">Madḫāne ʿĀlam</persName>
````
## Unknown or incomplete names

If the name of a person is only partly attested in a manuscript, the `<persName>` in the person record should only contain the attested part of the name or be normalized. It should not be marked up in any way. Mark up should instead be carried out in the text of the manuscript which contains this name.
Note that it is not necessary to create a record if there is not enough information available on the person to ensure the record's correctness.

## Information about this person
`occupation` can take `@type` attribute with one of the following values.

* ruler
* military
* academic
* political
* literary
* ecclesiastic
* medical
* art
* other
you can also use multiple `occupation` elements and add @from and @to attributes to assign the occupation to a period. Also only one of the two is ok.
The use of `<occupation type="academic">` should be restricted to scholars involved in the study of Ethiopian manuscripts. All persons whose records contain `<occupation type="academic">` are displayed on the homepage.
Try to limit the use of `<occupation>` to actual occupations. If you are unsure about whether some information on a person should be added in `<occupation>`, open a new issue. "Angel", for instance, is not an occupation, but can be added to the record as a keyword:

```xml
<textClass>
<keywords>
<term key="angel"/>
</keywords>
</textClass>
```
also for `faith`you will find a list of values for `@type`
* EOTC
* Christianity
* Catholicism
* Protestantism
* Anglican
* Coptic
* Orthodox
* Syriac
* Greek
* Russian
* Armenian
* Islam
* Sunni
* Shia
* Judaism
* Ethiopian
* Traditional
* Aksumite
* Oromo
* Gurage
* Church
* notSpecified

## Wikidata
Use @sameAs inside person to declare the authority file. prefer Wikidata if an item is present, otherways use viaf.

````xml
<person sex="1" sameAs="Q302">
<persName xml:lang="gez" xml:id="n1">ኢየሱስ፡ ክርስቶስ፡</persName>
````

## Dates
If you want to give extremes of the date also in `@when` `@notBefore` `@notAfter` please follow [TEI guidelines for date](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#CONADA). When the date is given as a value and no further information is provided, it is not necessary to repeat the dating in the content of the element:
 ```xml
<death when="1636" evidence="internal"/>
``` 
is sufficient.
However, if the element contains text, the value will not be visualized. The date should therefore be included explicitly in the content:
```xml
<floruit when="1605" evidence="internal">He  refused to side with his brother 
<persName ref="PRS9038Susenyos"><roleName type="title">ʾaṣe</roleName></persName> 
<persName ref="PRS9038Susenyos">Susǝnyos</persName>
in a struggle against the young <persName ref="PRS10198Yaeqob"><roleName type="title">ʾaṣe</roleName></persName>
<persName ref="PRS10198Yaeqob">Yāʿqob</persName> in <date>1605</date>.
</floruit>
```

## Relationships
Each relationship should be listed separately in a `relation`, even if the same relationship exists between this and more than one other entity. 
`@name` contains the name of the relation. Allowed values are those in the [SNAP Ontology](http://snap.dighum.kcl.ac.uk/ontology/). you can filter them out in oXygen typing snap: in the value list.

`@active` should contain the xml:id of the current person.
`@passive` should contain the ids of the related persons, separated by a space

As usual all elements can take a `@xml:lang`.

The relationship between a work and its subject is expressed in the person record:

```xml
<relation name="ecrm:P129i_is_subject_of"
active="PRS4585Georgeo"
passive="LIT1455GadlaG"/>
```

A template with comments for a person description is available [here](https://github.com/SChAth/schema/blob/master/modelfilePerson.xml)

## Groups
For distinct groups of people as an abstract notion (so a "specific group of monks", but not "friary" or "family") we use a record in TEI which is the same as that for a person, but contains a `persongrp` in the listPerson, with the persNames of the group. Relations should then be used to provide evidence for members of this group, which can be fixed or flexible. The members of the group can be indicated in the group record by using snap:Group, however, it is sufficient to include the relation saws:isMemberOf in each individual person record of members of the group.

```xml
<listPerson>
            <personGrp>
               <persName xml:lang="gez" xml:id="n1">ደቂቀ፡ ኤዎስጣቴዎስ፡</persName>
               <persName xml:lang="gez" type="normalized" corresp="#n1">daqiqa ʾEwosṭātewos</persName>
               <persName xml:lang="en">ʾEwosṭāteans</persName>
               <floruit notBefore="1300" precision="medium">The ʾEwostāteans are a religious movement and network of monasteries going back to <persName ref="PRS3932Ewostate"/>. They originated
                  in Eastern <placeName ref="LOC6569Tegray"/> and were widely involved in the Christianization of the Northern Ethiopian provinces in the <date>14th and 15th century</date>.
               </floruit>
            </personGrp>
         </listPerson>
```

```xml
 <relation name="saws:isMemberOf"
                         active="PRS11228Yaeqob"
                         passive="PRS11207Ewostateans"/>
```
Members of the group should have a relation saws:isMemberOf linking to the group record. This is valid for example for monks belonging to the orders of Takla Hāymānot, Sāmuʾel of Waldəbbā or ʾEwosṭātewos.
In a similar way, various bodies of military regiments are also be represented as
```xml
<listPerson>
            <personGrp>

     <persName xml:lang="gez" xml:id="n1">ቊርባን፡</persName>
  <persName xml:lang="gez" corresp="#n1" type="normalized">Qʷurbān</persName>
                    
                    
                    <occupation type="military">guarding the king</occupation>
                   <floruit notBefore="1563" notAfter="1607">They were a distinct household troops of King 
                  <persName ref="Śarḍa Dǝngǝl">Śarḍa Dǝngǝl</persName>.</floruit>
               
                 
                    <floruit/>
                </personGrp>
                <listRelation>
                    <relation name="lawd:hasAttestation"
                        active="PRS11801Qurban"
                        passive="LIT3951ChronSusenyos"/>
                </listRelation>
            </listPerson>
</body>
    </text>
</TEI>

         
     


                

[guidelines](guidelines)