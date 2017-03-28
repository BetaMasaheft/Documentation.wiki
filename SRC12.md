## details
from https://github.com/SChAth/ScAthiop/issues/316
search Naʾakkʷǝtaka ʾǝgziʾo [ba-fǝqur waldǝka ʾǝgziʾǝna ʾIyasus] and find 

 ነአኵተከ፡ እግዚኦ፡ [በፍቁር፡ ወልድከ፡ እግዚእነ፡ ኢየሱስ፡] ዘበደኃሪ፡ መዋዕል፡ 

## implementation

from Claudius

Hi, Pietro,

Do you have a sort of "pivotal format" for Ethiopic, as there is SLP1
(https://en.wikipedia.org/wiki/SLP1) for Devanagari and Roman
transliteration?

SLP1 is an ASCII transliteration scheme, which I found to be a very clever
idea. It can stand in the middle so that one can have, for instance,
transcoding from Devanagari to Roman transliteration or to Telugu or to
Bengali.

If you have a proper analyzer, which have to index the documents in a
convenient format, you can simply use it in the collection.xconf file, and
you will have the index.

For searching, when the two ft:query options will be made available in
eXist, you will be able to use them. Until then, if you want, I can send you
a modified java class that will implement them after rebuilding eXist.

For an example of analyzer, see
https://github.com/claudius108/lucene-transcoding-analyzer.