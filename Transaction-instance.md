## Functions

<dl>
<dt><a href="#get">get(refs)</a></dt>
<dd><p>Wraps batch get with additional functionality needed in transactions.
Transactions need to be atomic. So in order to know that the document
wasn&#39;t changed concurrently then we save the updateTime of each document.</p>
<p>Later we tell the database to use that as a precondition for the write.
In other words, if the update time of a document changed, then abort
the transaction. However, if a document didn&#39;t exist, then we use that
as a precondition, telling the database that if it was created concurrently
then it should abort the operation.</p>
</dd>
<dt><a href="#set">set(ref, data)</a></dt>
<dd><p>Adds a write operation to the transaction, will create a document if
it didn&#39;t exist before, and overwrite all fo the data if it did.</p>
</dd>
<dt><a href="#update">update(ref, data)</a></dt>
<dd><p>Adds a write operation to the transaction, will create a document if
it didn&#39;t exist before, and merge the data if it does exist.</p>
</dd>
<dt><a href="#delete">delete(ref)</a></dt>
<dd><p>Adds a delete operation to the transaction.</p>
</dd>
<dt><a href="#commit">commit()</a></dt>
<dd><p>Commits the transaction.
Will throw if the transaction failed.</p>
</dd>
</dl>

<a name="get"></a>

## get(refs)
Wraps batch get with additional functionality needed in transactions.
Transactions need to be atomic. So in order to know that the document
wasn't changed concurrently then we save the updateTime of each document.

Later we tell the database to use that as a precondition for the write.
In other words, if the update time of a document changed, then abort
the transaction. However, if a document didn't exist, then we use that
as a precondition, telling the database that if it was created concurrently
then it should abort the operation.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| refs | <code>Array.&lt;(Reference\|string)&gt;</code> | Array of references or string paths to retrieve. |

<a name="set"></a>

## set(ref, data)
Adds a write operation to the transaction, will create a document if
it didn't exist before, and overwrite all fo the data if it did.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| ref | <code>Reference</code> \| <code>Document</code> \| <code>string</code> | Reference, Document instance or a string path to the document. |
| data | <code>object</code> | An object with the data. |

<a name="update"></a>

## update(ref, data)
Adds a write operation to the transaction, will create a document if
it didn't exist before, and merge the data if it does exist.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| ref | <code>Reference</code> \| <code>Document</code> \| <code>string</code> | Reference, Document instance or a string path to the document. |
| data | <code>object</code> | An object with the data. |

<a name="delete"></a>

## delete(ref)
Adds a delete operation to the transaction.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| ref | <code>Reference</code> \| <code>Document</code> \| <code>string</code> | Reference, Document instance or a string path to the document. |

<a name="commit"></a>

## commit()
Commits the transaction.
Will throw if the transaction failed.

**Kind**: global function