## Methods

<dl>
<dt><a href="#fetch">fetch(resource, init)</a></dt>
<dd><p>For internal use only.
Uses native fetch, but adds authorization headers
if the Reference was instantiated with an auth instance.
The API is exactly the same as native fetch.</p>
</dd>
<dt><a href="#batchGet">batchGet(references)</a> ⇒ <code>Promise</code></dt>
<dd><p>Gets multiple documents.
Documents returned are not guaranteed to be in th same order as requested.</p>
</dd>
<dt><a href="#reference">reference(path)</a> ⇒ <code>Reference</code></dt>
<dd><p>Returns a reference to a document or a collection.</p>
</dd>
</dl>

<a name="fetch"></a>

## fetch(resource, init)
For internal use only.
Uses native fetch, but adds authorization headers
if the Reference was instantiated with an auth instance.
The API is exactly the same as native fetch.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| resource | <code>Request</code> \| <code>Object</code> \| <code>string</code> | the resource to send the request to, or an options object. |
| init | <code>Object</code> | an options object. |

<a name="batchGet"></a>

## batchGet(references) ⇒ <code>Promise</code>
Gets multiple documents.
Documents returned are not guaranteed to be in th same order as requested.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| references | <code>Array.&lt;Reference&gt;</code> | Array of references to retrieve. |

<a name="reference"></a>

## reference(path) ⇒ <code>Reference</code>
Returns a reference to a document or a collection.

**Kind**: global function
**Returns**: <code>Reference</code> - instance of a reference.

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> \| <code>Document</code> | Path to the collection or document. |