# mapping

|IHA field | xpath|note|
|----|----|---|
|record id|TEI/@xml:id| should be the exact same of the filename |
|repository|TEI//msDesc/msIdentifier/repository/@ref| only the id of the collection/repository goes here|
|shelfmark|TEI//msDesc/msIdentifier/idno| |
|msPart|TEI//msDesc//msPart| one for each msPart with msIdentifier, same for msFrag|
|title|TEI//msContents/msItem/title/@ref| id of the work (the stable numeric value in the url is ok) |
|incipit|TEI//msItem/incipit| |
|explicit|TEI//msItem/explicit | |
|paratext|TEI//additions/list/item[@xml:id][@corresp] | @xml:id according to guidelines, @corresp is the msPart|
|colophon|| as paratexts with type colophon|
|entities related to text|//relation[@active][@name][@passive]| relations can be used instead of markup in the text, the subject should go in active, object in passive and the name should be one of those available in the schema|

other parts according to guidelines.

# example 

````xml

<?xml version="1.0" encoding="UTF-8"?>
<?xml-model
href="https://raw.githubusercontent.com/SChAth/schema/master/tei-betamesaheft.rng" 
schematypens="http://relaxng.org/ns/structure/1.0"
?>
<?xml-model href="https://raw.githubusercontent.com/SChAth/schema/master/tei-betamesaheft.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:lang="en" xml:id="" type="mss">
  <teiHeader>
    <fileDesc>
      <titleStmt>
        <title/>
        <editor key=""/>
        <editor role="generalEditor" key=""/>
        <funder>Akademie der Wissenschaften in Hamburg</funder>
      </titleStmt>
      <publicationStmt>
        <authority></authority>
        <publisher></publisher>
        <pubPlace></pubPlace>
        <availability>
          <licence target=""> </licence>
        </availability>
      </publicationStmt>
      <sourceDesc>
        <msDesc xml:id="ms">
          <msIdentifier>
            <repository/>
            <collection/>
            <idno/>
          </msIdentifier>
          <msContents>
            <summary> </summary>
            <msItem xml:id="ms_i1">
              <locus target="#00"/>
              <rubric/>
              <incipit> </incipit>
              <explicit> </explicit>
              <title/>
              <textLang mainLang="gez">Ge'ez</textLang>
              <listBibl type="mss">
                <bibl><ptr/><citedRange unit="fol"/></bibl>
                
              </listBibl>
              <note/>
            </msItem>
            <msItem xml:id="p1.3_i2">
              
              <title/>
              <textLang mainLang="gez">Ge'ez</textLang>
            </msItem>
            <msItem xml:id="coloph">
              <colophon>
                
              </colophon>
              <note> </note>
            </msItem>
          </msContents>
          <physDesc>
            <objectDesc>
              <supportDesc>
                <support>
                  <watermark/>
                  <material key="parchment"/>
                  <objectType form="Codex">Codex</objectType>
</support>
                <extent>
                  <measure unit="leaf"/>
                  <measure unit="leaf" type="blank"/>
                  <measure unit="quire"/>
                  <dimensions type="outer" unit="mm">
                    <height/>
                    <width/>
                    <depth/>
                  </dimensions>
                </extent>
                <foliation/>
                <collation>
                  <list>
                    <item xml:id="q1">
                      <dim unit="leaf"/>
                      <locus/>
                    </item>
                  </list>
                </collation>
                <condition key="deficient"/>
              </supportDesc>
              <layoutDesc>
                <layout columns="0" writtenLines="0">
                  <dimensions unit="mm" rend="pricked ruled">
                    <height/>
                    <width/>
                    <dim type="intercolumn"/>
                  </dimensions>
                  <dimensions type="margin">
                    <dim type="top"/>
                    <dim type="bottom"/>
                    <dim type="right"/>
                    <dim type="left"/>
                  </dimensions>
                  <ab type="pricking" subtype="pattern"/>
                  <ab type="punctuation" subtype="dividers">
                    <list>
                      <item xml:id="div1"/>
                      <item xml:id="div2">
                        <locus/>
                      </item>
                    </list>
                  </ab>
                </layout>
              </layoutDesc>
            </objectDesc>
            <handDesc>
              <handNote xml:id="h1" script="Ethiopic">
                <ab type="script"/>
                <seg type="ink">Black, red</seg>
                <persName role="scribe"/>
                <date/>
                <desc/>
                <ab type="rubrication"/>
              </handNote>
            </handDesc>
            <decoDesc>
              <decoNote type="miniature" xml:id="d0">
                <locus/>
                <desc/>
              </decoNote>
              <decoNote type="frame" xml:id="d2">
                <locus/>
                <desc/>
              </decoNote>
            </decoDesc>
            <additions>
              <list>
                <item rend="marginal"> </item>
                <item rend="guardLeaf"> </item>
                <item xml:id="a1">
                  <desc/>
                  <locus/>
                  <q xml:lang="gez"/>
                  <q xml:lang="en"/>
                  <p/>
                </item>
                <item xml:id="e1">
                  <desc/>
                </item>
              </list>
            </additions>
            <bindingDesc>
              <binding contemporary="false" xml:id="binding">
                <decoNote xml:id="b0"/>
                <decoNote xml:id="b1" type="bindingMaterial">
                  <material key="wood"> </material>
                </decoNote>
                <decoNote xml:id="b2" type="Endbands">
                  <desc type="Headband"/>
                  <desc type="Tailband"/>
                </decoNote>
                <decoNote xml:id="b3" type="Other"> </decoNote>
              </binding>
            </bindingDesc>
          </physDesc>
          <history>
            <origin>
              <origDate/>
              <origPlace><placeName/></origPlace>
            </origin>
          </history>
          <additional>
            <adminInfo>
              <recordHist>
                <source>
                  <listBibl type="catalogue">
                    <bibl/>
                  </listBibl>
                </source>
              </recordHist>
              <custodialHist>
                <custEvent type="restoration" subtype="ancient"/>
              </custodialHist>
            </adminInfo>
            <surrogates>
              <bibl/>
            </surrogates>
            <listBibl type="secondary">
              <bibl/>
            </listBibl>
          </additional>
        </msDesc>
      </sourceDesc>
    </fileDesc>
    <encodingDesc>
      <projectDesc>
        <p>Encoded according to TEI P5 Guidelines.</p>
      </projectDesc>
    </encodingDesc>
    <profileDesc>
      <particDesc>
        <listPerson>
          <person role="donor"/>
          <person role="scribe"/>
          <person role="other"/>
        </listPerson>
      </particDesc>
      <textClass>
        <keywords>
          <term key="Bible"/>
        </keywords>
      </textClass>
      <langUsage>
        <language ident="gez">Gǝʿǝz</language>
      </langUsage>
    </profileDesc>
    <revisionDesc>
      <change who="" when="">Created catalogue entry</change>
    </revisionDesc>
  </teiHeader>
  <text>
    <body>
      <ab/>
    </body>
  </text>
</TEI>

````

[back](DAT29)