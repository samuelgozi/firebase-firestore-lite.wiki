## Methods

<dl>
<dt><a href="#isFilter">isFilter(filter)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a value is a valid filter array.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#FilterOption">FilterOption</a> : <code>array</code></dt>
<dd><p>Options object for a Query class.</p>
</dd>
<dt><a href="#OrderOption">OrderOption</a> : <code>Object</code></dt>
<dd><p>Options object for a Query class.</p>
</dd>
<dt><a href="#CursorOption">CursorOption</a> : <code>Object</code></dt>
<dd><p>Options object for a Query class.</p>
</dd>
<dt><a href="#QueryOptions">QueryOptions</a> : <code>Object</code></dt>
<dd><p>Options object for a Query class.</p>
</dd>
</dl>

<a name="isFilter"></a>

## isFilter(filter) ⇒ <code>boolean</code>
Checks if a value is a valid filter array.

**Kind**: global function
**Returns**: <code>boolean</code> - True if the value is a valid filter.

| Param | Type | Description |
| --- | --- | --- |
| filter | <code>\*</code> | A the value to check |

<a name="OrderOption"></a>

## OrderOption : <code>Object</code>
Options object for a Query class.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | The field path to use while ordering. |
| [direction] | <code>&#x27;ascending&#x27;</code> \| <code>&#x27;descending&#x27;</code> | The direction; ascending or descending. |

<a name="CursorOption"></a>

## CursorOption : <code>Object</code>
Options object for a Query class.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Reference | <code>Reference</code> | A reference to a document. |
| before | <code>boolean</code> | If the position is just before or just after the given values. |

<a name="QueryOptions"></a>

## QueryOptions : <code>Object</code>
Options object for a Query class.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| select | <code>Array.&lt;string&gt;</code> | The fields to return, leave empty to return the whole doc. |
| from | <code>Reference</code> | The collection to query. |
| [where] | [<code>Array.&lt;FilterOption&gt;</code>](#FilterOption) | Filter used to select matching documents. |
| [orderBy] | <code>string</code> \| [<code>OrderOption</code>](#OrderOption) | The field to use while ordering the results and direction. |
| [startAt] | <code>Reference</code> \| [<code>CursorOption</code>](#CursorOption) | Reference to a document from which to start the query. |
| [endAt] | <code>Reference</code> \| [<code>CursorOption</code>](#CursorOption) | Reference to a document at which to end the query. |
| [offset] | <code>number</code> | The number of results to skip. |
| [limit] | <code>number</code> | The max amount of documents to return. |