<a name="module_bencodec"></a>

## bencodec : <code>Object</code>
Bencodec

**Example**  
```js
const bencodec = require('bencodec');

// decode example
const decoded = bencodec.decode('d3:bar4:spam3:fooi42ee');

// encode number
const encoded = bencodec.encode(42);
// encode string
const encoded = bencodec.encode('spam');
// encode Array
const encoded = bencodec.encode(['spam', 42]);
// encode Object
const encoded = bencodec.encode({ bar: 'spam', foo: 42 });
```

* [bencodec](#module_bencodec) : <code>Object</code>
    * [~encode(data)](#module_bencodec..encode) ⇒ <code>Buffer</code>
    * [~decode(data, [stringify])](#module_bencodec..decode) ⇒ <code>Buffer</code> \| <code>string</code> \| <code>number</code> \| <code>Array</code> \| <code>Object</code>

<a name="module_bencodec..encode"></a>

### bencodec~encode(data) ⇒ <code>Buffer</code>
Encode data

**Kind**: inner method of [<code>bencodec</code>](#module_bencodec)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> \| <code>number</code> \| <code>Array</code> \| <code>Object</code> | Data to encode. |

<a name="module_bencodec..decode"></a>

### bencodec~decode(data, [stringify]) ⇒ <code>Buffer</code> \| <code>string</code> \| <code>number</code> \| <code>Array</code> \| <code>Object</code>
Decode data

**Kind**: inner method of [<code>bencodec</code>](#module_bencodec)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| data | <code>Buffer</code> \| <code>string</code> |  | Data to decode. |
| stringify | <code>boolean</code> | <code>false</code> | Convert byte array to string? |
