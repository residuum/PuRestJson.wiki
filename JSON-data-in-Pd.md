# JSON data in Pd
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
<tr><td>object</td><td>symbol</td><td>{"key": "value"}</td><td>symbol {"key": "value"}</td><tr>
<tr><td>array</td><td>symbol</td><td>[{"key": "value"}, {"other key": "other value"}]</td><td>symbol [{"key": "value"}, {"other key": "other value"}]</td><tr>
<tr><td>boolean</td><td>float</td><td>true</td><td>1</td><tr>
<tr><td>null</td><td>symbol</td><td>null</td><td>symbol</td><tr>
</tbody>
</table>

As you can infer from the table, values of `true`, `false`, or `null` cannot be constructed by ` [json-encode]`, but can be read by the objects.

## `[json-decode]`
Feeding a symbol or list to `[json-decode]` will parse the values and generate an output. If you use a list, then all elements of the list will be converted to symbols and concatenated using a space as separator, so `symbol my value` will generate the same output as `my value`.

You must feed a valid one JSON object or array in a symbol or list message to `[json-decode]`. Any other correct JSON data cannot be interpreted by the object.

(More about outputting data)

## `[json-encode]`
`[json-encode]` can hold one JSON object at a time in its memory. Therefore, if you read JSON data from a file using the `[read(` message, the file must contain exactly one JSON object. If you want to read an array, you can try to wrap the array with an object.

Example:
`[{"key": "value"}, {"another key", "another value"}]` cannot be read, but `{"wrapping": [{"key": "value"}, {"another key", "another value"}]}` can.

(More about storing data)