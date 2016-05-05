This record contains information about a single place, at whatever granularity. It is thus important to state relationships with other places when possible and typologies.

Coordinates are used to display the place on a map and can be obtained from openstreetmap for example, adding a pointer for a place there.

It can be expanded with much more information, following TEI guidelines for [`place`](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-person.html)

```
<text>
      <body>
         <listPlace>
            <place type="monastery">
               <placeName>Asir Mätira</placeName>
               <placeName type="alt">Asira Mätira; Asǝr Mätira</placeName>
               <placeName type="alt">Ašǝr Mätira</placeName>
               <location>
                   <geo>51.969604 -2.893146</geo>
               </location>
            </place>
            <relation name="contains" active=“#LOC00000sssss”
               passive="#LOC1111sssss #LOC2222ggggg”/>
         </listPlace>
      </body>
   </text>
```
`type`contains a value from the [controlled list of Qualifiers](https://docs.google.com/spreadsheets/d/1a0LtliOVuXoRcDhgj3p5V1Z2i-M5k5_MkT6YgPgh04s/edit#gid=1295787771)
in `relation` allowed values of `@name` are
* contains
* nearBy
* partOf

***
For Institutions where manuscripts are preserved, some more information is required.
Please, note the `@subtype=‘institution’`.
```
<listPlace>
            <place type="church" subtype="institution">
               <placeName>
                  ˀAgärhǝse ˀAbunä Mamas </placeName>
               <placeName type="alt">Däbrä Qǝddusan ˀAbunä Mamas ˀAgärhǝse</placeName>
               <country>Ethiopia</country>
               <region>Tǝgray</region>
               <settlement>wäräda Gulo Mäkäda, ṭabiya Šäwit Lämläm, qušät ˀAgärhǝse</settlement>
               <location>
                  <geo>39.342167 14.44875</geo>
                  <height>2312.0</height>
               </location>
               <note>
                  <date type="foundation" notAfter="1400" notBefore="1300">The date provided by the local tradition is 1295 year of mercy.</date>
                  <desc type="foundation">According to local tradition, the founder was <persName corresp="PRS99999mamas">ˀabunä Mamas</persName> 
                     (from the time of <persName corresp="PRS12831AdmaS">King ˁAmdä Ṣəyon</persName> I, r. 1314-44).</desc>
                  <ab type="history">Gätär. According to the <ref type="work" target="LIT1231Vita">Vita of saint Bä-ṣälotä Mikaˀel of Däbrä Gol</ref> (ˀAmhara), 
                     he was exiled to <placeName corresp="#LOC9999Gulo">Gulo Mäkäda</placeName> and died at Gwədgwəde, which seems to have been a name of the area around ˀAgärhǝse. 
                     Local tradition remembers him and confirms that his burial place is in the vicinity. 
                     Tabots (4): Mary, Michael, Mamas, Raphael.</ab>
                  <ab type="description">25 Mss.; 10 Mss. photographed: <ref target="ES888">AQM-001</ref> "Vita of Mamas";<ref target="ES888"> AQM-002</ref> "Vita of Mamas" ...</ab>
               </note>
               <listBibl>
                  <bibl></bibl>
               </listBibl>
            </place>
            <relation name="contains" active="MASC"
               passive="LOC1453 MRU REN"/>
         </listPlace>
```

for tabots please use an ab[@type='tabot'] including the number of the tabots and persNames[@type='tabot'] for each of the dedicatory persons. Avoid using @type for other persons mentioned in the texts.
````
<ab type="tabot">
   <measure quantity="4"/>
   Tabots of <persName corresp="PRS3249Cyriacus" type="tabot">Qirqos</persName>, <persName 
   corresp="PRS9684Uriel" type="tabot">Urael</persName>, <persName corresp="PRS6819Mary" type="tabot">Mary</persName>, <persName         
   corresp="PRS10777Madhane" type="tabot">Madḫane ʿĀlam</persName>
</ab>
````

Please, markup entities referred to in the text of the fields into `note` as described in the [guidelines](guidelines)
A template with comments for a place description is available [here](https://github.com/SChAth/schema/blob/master/modelfilePlace.xml)

A template with comments for an Institution description is available [here](https://github.com/SChAth/schema/blob/master/modelfileInstitution.xml)