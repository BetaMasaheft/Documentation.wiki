This record contains information about a single place, at whatever granularity. It is thus important to state relationships with other places when possible and typologies.

Coordinates are used to display the place on a map and can be obtained from openstreetmap for example, adding a pointer for a place there.

It can be expanded with much more information, following TEI guidelines for [`place`](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-person.html)

```
<text>
      <body>
         <listPlace>
            <place type="mon.">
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
`type`contains a value from the [controlled list of Qualifiers]()