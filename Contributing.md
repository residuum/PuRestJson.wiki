If you want to contribute to the development of the software, every help is much appreciated. 

# Bugs And Wishes
If you found any bugs in the software or would like a feature implemented, please open a new issue on [the bug tracker](https://github.com/residuum/PuRestJson/issues) or send an email to [purest-json-bugs@ix.residuum.org](mailto:purest-json-bugs@ix.residuum.org).

# Delevopment
Feel free to fork the project and submit pull requests, if you want to implement some features or fix some bugs. If possible, please open a new issue on [the bug tracker](https://github.com/residuum/PuRestJson/issues), so that noone else tries to fix or implement the same issue.

## Code structure
The whole project in written in C99. Every object and the library itself has a .c and a corresponding .h file. `purest_json.c` is only used to setup the library.

Every object contains function with a structure of `<OBJECT>_<FUNCTION>`. Only necessary functions for interaction are exported, and only exported functions are declared in the .h file, all other functions are static.

If objects use utility functions, then the files are included as well, and the functions are prefixed with the name of the file, e.g. `ctw.c` includes functions named `ctw_<FUNCTION>`.

## Names of Exported Functions
Throughout the code, the following conventions are used. If an object has a hyphen (`-`) in its name, then this is replaced by an underscore (`_`)
* Setup functions: `<OBJECT>_setup`, e.g. `rest_setup`. 
* Creation functions: `<OBJECT>_new`, e.g. `rest_new`.
* Destruction functions: `<OBJECT>_free`, e.g. `rest_free`. Not every object needs to clean up on destruction, do not create this function then.
* Generic message functions: If the function should be called based on the type of content, then the corresponding function is `<OBJECT>_<TYPE>`, e.g. `json_decode_symbol`, `json_encode_bang`.
* Message functions: Every `[MESSAGE(` for the object has a corresponding function `<OBJECT>_<MESSAGE>`, e.g. `[cancel(` on `[oauth]` calls the function `oauth_cancel`. Exceptions to this are the HTTP request messages `[GET(`, `[POST(`, `[PUT(`, and `[DELETE(`, which all call `<OBJECT>_command`.

## Names of Static Functions
(TODO)
