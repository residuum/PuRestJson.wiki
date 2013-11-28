Pd does not have boolean values, and no notion of a NULL object, only lists, symbols (=strings) and floats (=numbers).

To use the definitions from [json.org](http://json.org/) this leads to the following mapping of JSON data to Pd:

<table>
<colgroup><col span="4"></colgroup>
<thead>
<tr><th>JSON type</th><th>Pd type</th><th>JSON example</th><th>Pd example</th><tr>
</thead>
<tbody>
<tr><td>string</td><td>symbol</td><td>"my string, containing a comma"</td><td>symbol my string\, containing a comma</td><tr>
<tr><td>number</td><td>float</td><td>1.01</td><td>1.01</td><tr>
<tr><td>object</td><td>see below</td><td>{"key": "value"}</td><td></td><tr>
<tr><td>array</td><td>see below</td><td>[{"key": "value"}, {"other key": "other value"}]</td><td></td><tr>
<tr><td>boolean</td><td>float</td><td>true</td><td>1</td><tr>
<tr><td>null</td><td>symbol</td><td>null</td><td>symbol</td><tr>
</tbody>
</table>

As you can infer from the table, values of `true`, `false`, or `null` cannot be constructed by ` [json-encode]`, but can be read by the objects. A value of null yields a Pd value of an empty symbol.

## `[json-decode]`
Feeding a symbol or list to `[json-decode]` will parse the values and generate an output. If you use a list, then all elements of the list will be converted to symbols and concatenated using a space as separator, so `symbol my value` will generate the same output as `my value`.

You must feed a valid one JSON object or array in a symbol or list message to `[json-decode]`. Any other correct JSON data cannot be interpreted by the object.

(More about outputting data)

## `[json-encode]`

### Reading and Writing JSON files
`[json-encode]` can hold one JSON object at a time in its memory. Therefore, if you read JSON data from a file using the `[read(` message. The message needs exactly one additional parameter, the path to the file to read.

The file must contain exactly one JSON object. If you want to read an array, you must wrap the array in an object. 

Example:

`[{"key": "value"}, {"another key": "another value"}]` cannot be read, but `{"wrapping": [{"key": "value"}, {"another key": "another value"}]}` can.

To write data to a file, use the `[write(` message. This message needs exactly one additional parameter, the path to the file to write the JSON object as string. It will overwrite existing content without asking for confirmation.

### Storing Data with `[add(` And `[array(`
There are two messages for adding values to the JSON object stored in `[json-encode]`, `[add(` and `[array(`. Both need at least two additional values. The first parameter must be a symbol and represents the key. As Pd currently has no way to escape whitespace, there is no simple way to generate keys with space in it, a workaround is possible using `[makefilename]` from [zexy](http://puredata.info/downloads/zexy).

If the message has exactly two additional parameters, and the second parameter is a float, then the value will be stored as a number. Otherwise all additional parameters will be concatenated with a space.

If the additional parameters can be converted to a JSON object, then the resulting string will be converted thusly, otherwise, a string is stored.

Adding a value with an already stored key will result in overwriting the existing value.

Examples: 
- `[add key 1(` will store `{"key":1}`.
- `[add key first second third(` will store `{"key":"first second third"}`.
- `[add key {"first":"second third"}(` will store `{"key":{first: "second third"}}`.

`[array(` will add data to an array with the name of the key. The members of the array will be sorted in the specified order. If a value with the same key exists, that already exists, but was stored with `[add(`, the value will be discarded. A new `[add(` message with the same key will discard the stored array.

Example:

1. `[add id 1(` => `{"id": 1}`.
1. `[array id 2(` => `{"id": [2]}`.
1. `[array id 3(` => `{"id": [2, 3]}`.
1. `[add id 4(` => `{"id": 4}`.

### Outputting And Clearing Data
Issuing a `[bang(` message to `[json-encode]` will output the JSON object as string on its only outlet. If no data is stored, an empty symbol is sent.

You can clear the stored object with the `[clear(` method. 