## A minimal manuscript record
If you are referencing an external catalogue record for which we do not have a entry, you will need to type in the id and also create a minimal record in our catalogue to point to, which will contain the link to such resource.

[In the schema repo a template can be found.](https://github.com/SChAth/schema/blob/master/minimanuscript.xml)

The required informations are:
* The `@xml:id`in `TEI`
* the `title` with a `@ref` containing the url to the record
* the `msIdentifier/idno`
* `origDate`
* at least one entry in listBibl[@type='catalogue']