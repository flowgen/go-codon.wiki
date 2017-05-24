Apart from the jmespath functionality [documented on their site](http://jmespath.org/specification.html) some extensions had to be added:
1. Support for json.Number values as the current implementation does not support it.
2. Support for json meta tags in for struct objects. If Json has been unmarshaled into a struct instead of a map, you can use json meta tag of a child to refer to it in jmespath.
Implementation is O(n) for getting every tag. Needs improvement.
3. Added `$` to refer to root node. Sometimes you need to break out of local context (`@`) to refer to elements in the root node.
4. `dedup` function to "de-duplicate" elements of an array. This functions removes duplicate elements and returns an array with unique elements.
A function countmap() might be better as dedup() would be equivalent of countmap().keys(). But that isnt implemented yet.
5. Support for `&` expressions as key when performing [multi select hash](http://jmespath.org/specification.html#multiselect-hash)
6. Functions `zip`, `from_items` and `to_object` which are still being discussed upstream [here](https://github.com/jmespath/jmespath.site/pull/21).
7. Function `get` to dynamically get value from a key expressions.