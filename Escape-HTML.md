_It's simple, you write Aromatic inserts_


**Sometimes you may have html in data**

**example** :


```
let data = {
one : '<p>one string</p>',
two : '<h2>two string</h2>'
}
```
if you want to html escape, it is necessary in the line

```
<div id="test">
<div>{{ !!one!! }}</div>
<div>{{ !!two!! }}</div>
</div>
```