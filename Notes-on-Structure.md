* title page
* abbreviations
* note
* principal variations of form or spelling
* glossary
* index of names
* trailer

## Entry Structure

### Example 1

```
#Abandoune#, _v._ to abandon, resign, X 50. [OFr. _abandouner_.]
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

### Example 2

```
#Fo#. _See_ Foo.
```

#### TEI

```xml
<entry>
  <form>
    <orth>Fo</orth>
  </form>
  <xr>See <ref>Foo</ref></xr>
</entry>
```
