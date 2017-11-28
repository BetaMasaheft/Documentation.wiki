## Getting Started
Each Art Theme gets a file with an ID assigned (= `ATID`). Before creating a new `ATID` make sure it does not already exist, 
if you create the file on the app make sure you: **a)** add the ID to the taxonomy in the Art Themes section;** b)** create a new file and save it in new; **c)** commit the newly created file.

The ID Should be concise, and should ideally allow identification of Theme/Object:

  Art Theme ID (ATID) = AT1005Crucifixion (AT + incremental number + first word of Art Theme)

## Title
For the title of the work, when possible: **a)** include most common definition in British English; **b)** include Ge'ez title; **c)** consider including alternative titles used in principal art projects (e.g. ICONCLASS, Artstor, Index of Christian Art).

Ex. 1
```xml
<titleStmt>
  <title xml:lang="gez" xml:id="t1">ስቅለት</title>
  <title xml:lang="gez" corresp="#t1" type="normalized">sǝqǝlat</title>
  <title xml:lang="en" corresp="#t1">Crucifixion</title>
  <title xml:lang="gez" type="alt" xml:id="t2">ሥዕለ፡ ሥቅለት</title>
  <title xml:lang="gez" corresp="#t2" type="normalized">śǝʿǝla sǝqǝlat</title>
  <title xml:lang="en" corresp="#t2">Image of the Crucifixion</title>
</titleStmt>
```
## Description
Each `ATID` should contain a brief description outlining its subject-matter and principal recurring features. If more than one typology is attested for a particular art theme in the Ethiopian tradition, provide a brief description of the features of each typology. 

Ex. 2
```xml
<p> 
A miniature showing the Crucifixion of <persName ref="PRS5684JesusCh">Jesus</persName>.
The scene may include a number of additional figures, such as the
<persName ref="PRS6819Mary">Virgin Mary</persName> or <persName ref="PRS5695John">John
</persName>, the scene typically follows the account of the 
<title ref="LIT1560Gospel">Gospels</title>. The three main typologies attested 
in the Ethiopian tradition are:
  <list>
    <item>Type 1 <desc>There is an <term>Empty Cross</term> and there are figures 
    associated with it (i.e. it is not just an interlaced cross).</desc></item>
    <item>Type 2 <desc>The body of <term>Living Jesus</term> is nailed to the 
    cross.</desc></item>
    <item>Type 3 <desc>The body of the <term>Dead Jesus</term> is nailed to 
    the cross .</desc></item>
  </list>
</p>
```
 



