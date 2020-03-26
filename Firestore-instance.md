## Functions

<dl>
<dt><a href="#reference">reference(path)</a> ⇒ <code>Reference</code></dt>
<dd><p>Returns a reference to a document or a collection.</p>
</dd>
<dt><a href="#batchGet">batchGet(refs)</a> ⇒ <code>Promise</code></dt>
<dd><p>Gets multiple documents.
Documents returned are not guaranteed to be in th same order as requested.</p>
</dd>
<dt><a href="#transaction">transaction()</a> ⇒ <code>Transaction</code></dt>
<dd><p>Returns a new transaction instance.</p>
</dd>
<dt><a href="#runTransaction">runTransaction(updateFunction, [attempts])</a></dt>
<dd><p>Executes the given <code>updateFunction</code> and attempts to commit
the changes applied within it as a Transaction. If any document
read within the transaction has changed, Cloud Firestore retries
the updateFunction. If it fails to commit after 5 attempts, the
transaction fails and throws.</p>
<p>Will not re-attempt if an error is thrown inside the <code>updateFunction</code>
or if any error that is not related to the transaction is received
like a network error etc.</p>
</dd>
</dl>

<a name="reference"></a>

## reference(path) ⇒ <code>Reference</code>
Returns a reference to a document or a collection.

**Kind**: global function
**Returns**: <code>Reference</code> - instance of a reference.

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> \| <code>Document</code> | Path to the collection or document. |

<a name="batchGet"></a>

## batchGet(refs) ⇒ <code>Promise</code>
Gets multiple documents.
Documents returned are not guaranteed to be in th same order as requested.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| refs | <code>Array.&lt;(Reference\|string)&gt;</code> | Array of references or string paths to retrieve. |

<a name="transaction"></a>

## transaction() ⇒ <code>Transaction</code>
Returns a new transaction instance.

**Kind**: global function
**Returns**: <code>Transaction</code> - A new transaction instance.
<a name="runTransaction"></a>

## runTransaction(updateFunction, [attempts])
Executes the given `updateFunction` and attempts to commit
the changes applied within it as a Transaction. If any document
read within the transaction has changed, Cloud Firestore retries
the updateFunction. If it fails to commit after 5 attempts, the
transaction fails and throws.

Will not re-attempt if an error is thrown inside the `updateFunction`
or if any error that is not related to the transaction is received
like a network error etc.

**Kind**: global function

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| updateFunction | <code>function</code> |  | A function that will receive an object with methods to describe the transaction. |
| [attempts] | <code>number</code> | <code>5</code> | The number of times to retry if the transaction fails. |