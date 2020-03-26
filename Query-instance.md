## Functions

<dl>
<dt><a href="#isFilter">isFilter(filter)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a value is a valid filter array.</p>
</dd>
<dt><a href="#from">from()</a></dt>
<dd><p>Adds a collection to query.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#FromOption">FromOption</a> : <code>Object</code></dt>
<dd><p>Allowed types for the &quot;from&quot; option.</p>
</dd>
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

<a name="from"></a>

## from()
Adds a collection to query.

**Kind**: global function
<a name="FromOption"></a>

## FromOption : <code>Object</code>
Allowed types for the "from" option.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| collection | <code>Reference</code> | the collection reference. |
| allDescendants | <code>boolean</code> | whether to make a compound query or not. |

<a name="FilterOption"></a>

## FilterOption : <code>array</code>
Options object for a Query class.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| 0 | <code>string</code> | property name |
| 1 | <code>string</code> | operator |
| 2 | <code>string</code> | value to compare |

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