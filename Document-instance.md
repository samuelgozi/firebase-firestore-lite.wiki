## Methods

<dl>
<dt><a href="#isRawDocument">isRawDocument(document)</a> ⇒ <code>boolean</code></dt>
<dd><p>Returns true if an object is a &quot;raw&quot; firebase document.</p>
</dd>
<dt><a href="#decode">decode(map)</a> ⇒ <code>Object</code></dt>
<dd><p>Decodes a map into a JS object</p>
</dd>
<dt><a href="#decodeValue">decodeValue(value)</a> ⇒ <code>any</code></dt>
<dd><p>Decodes a Firebase Value into a JS one.</p>
</dd>
<dt><a href="#encode">encode(object)</a> ⇒ <code>Object</code></dt>
<dd><p>Converts an object into a Firebase Map Value.</p>
</dd>
<dt><a href="#encodeValue">encodeValue(value)</a> ⇒ <code>object</code></dt>
<dd><p>Encodes a JS variable into a Firebase Value.</p>
</dd>
</dl>

<a name="isRawDocument"></a>

## isRawDocument(document) ⇒ <code>boolean</code>
Returns true if an object is a "raw" firebase document.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| document | <code>Object</code> | the object/document to test |

<a name="decode"></a>

## decode(map) ⇒ <code>Object</code>
Decodes a map into a JS object

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| map | <code>Object</code> | The map value to decode |

<a name="decodeValue"></a>

## decodeValue(value) ⇒ <code>any</code>
Decodes a Firebase Value into a JS one.

**Kind**: global function
**Returns**: <code>any</code> - JS representation of the value

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | Raw Firestore value |

<a name="encode"></a>

## encode(object) ⇒ <code>Object</code>
Converts an object into a Firebase Map Value.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | The object to encode |

<a name="encodeValue"></a>

## encodeValue(value) ⇒ <code>object</code>
Encodes a JS variable into a Firebase Value.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| value | <code>any</code> | The variable to encode |