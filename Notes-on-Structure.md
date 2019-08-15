* title page
* abbreviations
* note
* principal variations of form or spelling
* glossary
* index of names
* trailer

## Entry Structure

### Example 1

#### Text

```
#Abandoune#, _v._ to abandon, resign, X 50. [OFr. _abandouner_.]
```

#### HTML

```html
<p class="indh"><b>Abandoune</b>, <i>v.</i> to abandon, resign,
<span class="smcap">X</span> 50. [OFr. <i>abandouner</i>.]</p>
```

Notice this consists of:

* headword
* part of speech
* gloss
* citation
* etymology

#### TEI

```xml
<entry>
  <form>
    <orth>Abandoune</orth>
  </form>
  <gramGrp>
    <pos>v</pos>
  </gramGrp>
  <def>to abandon, resign</def>
  <bibl>X 50</bibl>
  <etym>
    <lang>OFr</lang>
    <mentioned>abandouner</mentioned>
  </etym>
</entry>
```