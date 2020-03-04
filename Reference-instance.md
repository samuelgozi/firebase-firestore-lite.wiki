## Properties

<dl>
<dt><a href="#parent">parent</a> ⇒ <code>Reference</code></dt>
<dd><p>Returns a reference to the parent document/collection.</p>
</dd>
<dt><a href="#parentCollection">parentCollection</a> ⇒ <code>Reference</code></dt>
<dd><p>Returns a reference to the parent collection.</p>
</dd>
<dt><a href="#isCollection">isCollection</a> ⇒ <code>boolean</code></dt>
<dd><p>Returns true if this reference is a collection.</p>
</dd>
</dl>

## Methods

<dl>
<dt><a href="#child">child()</a> ⇒ <code>Reference</code></dt>
<dd><p>Returns a reference to the specified child path.</p>
</dd>
<dt><a href="#get">get()</a> ⇒ <code>Document</code> | <code>List</code></dt>
<dd><p>Fetches the collection/document that this reference refers to.
Will return a Document instance if it is a document, and a List instance if it is a collection.</p>
</dd>
<dt><a href="#set">set()</a> ⇒ <code>Document</code></dt>
<dd><p>Create a new document or overwrites an existing one matching this reference.
Will throw is the reference points to a collection.</p>
</dd>
<dt><a href="#update">update()</a> ⇒ <code>Document</code></dt>
<dd><p>Updates a document.
Will throw is the reference points to a collection.</p>
</dd>
<dt><a href="#delete">delete()</a></dt>
<dd><p>Deletes the referenced document.</p>
</dd>
<dt><a href="#query">query()</a> ⇒ <code>List</code></dt>
<dd><p>Queries the child documents/collections of this reference.</p>
</dd>
</dl>

<a name="parent"></a>

## parent ⇒ <code>Reference</code>
Returns a reference to the parent document/collection.

**Kind**: global variable
<a name="parentCollection"></a>

## parentCollection ⇒ <code>Reference</code>
Returns a reference to the parent collection.

**Kind**: global variable
<a name="isCollection"></a>

## isCollection ⇒ <code>boolean</code>
Returns true if this reference is a collection.

**Kind**: global variable
<a name="child"></a>

## child() ⇒ <code>Reference</code>
Returns a reference to the specified child path.

**Kind**: global function
<a name="get"></a>

## get() ⇒ <code>Document</code> \| <code>List</code>
Fetches the collection/document that this reference refers to.
Will return a Document instance if it is a document, and a List instance if it is a collection.

**Kind**: global function
<a name="set"></a>

## set() ⇒ <code>Document</code>
Create a new document or overwrites an existing one matching this reference.
Will throw is the reference points to a collection.

**Kind**: global function
**Returns**: <code>Document</code> - The newly created/updated document.
<a name="update"></a>

## update() ⇒ <code>Document</code>
Updates a document.
Will throw is the reference points to a collection.

**Kind**: global function
**Returns**: <code>Document</code> - The updated document.
<a name="delete"></a>

## delete()
Deletes the referenced document.

**Kind**: global function
<a name="query"></a>

## query() ⇒ <code>List</code>
Queries the child documents/collections of this reference.

**Kind**: global function
**Returns**: <code>List</code> - The results of the query.