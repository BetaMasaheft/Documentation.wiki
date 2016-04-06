A work file will mainly contain the edited text in the `body` element. It will not have instead a `msDesc`, although the view of the text will show manuscript which point to this work.

```
<titleStmt>
  <title xml:lang="gez">
   <date></date>
  </title>
  <title xml:lang="en"></title>
  <title xml:lang="gez" type="alt"></title>
  <author><persName/></author>
</titleStmt>
```

the `titleStmt` element will have slightly different contents. It will contain the title(s) of the work edited and the date, as well as the author(s) mainly. If there is a digital edition, a `editor` will be added.

At the moment there are no text to be entered. However there will be. The body of the Work entity will contain a series of `div`s for marked up text
```
 <text>
        <body>
        <div type="bibliography">
            <listBibl type="editions">
                <bibl></bibl>
            </listBibl>
            <listBibl type="text">
                <bibl></bibl>
            </listBibl>
            <listBibl type="otherLanguages">
                <bibl></bibl>
            </listBibl>
        </div>
            <div type="edition">
                <ab></ab>
            </div>
            <div type="translation" xml:lang="en">
                <ab></ab>
            </div>
        </body>
    </text>
```
different `listBibl` will be used for separate types of entries.