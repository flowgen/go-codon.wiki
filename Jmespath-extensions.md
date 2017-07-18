Apart from the jmespath functionality [documented on their site](http://jmespath.org/specification.html) some extensions had to be added:
1. Support for json.Number values as the current implementation does not support it.

2. Support for json meta tags in for struct objects. If Json has been unmarshaled into a struct instead of a map, you can use json meta tag of a child to refer to it in jmespath.
Implementation is O(n) for getting every tag. Needs improvement.

3. Added `$` to refer to root node. Sometimes you need to break out of local context (`@`) to refer to elements in the root node.

4. `dedup` and `dedup_by` function to "de-duplicate" elements of an array. This functions removes duplicate elements and returns an array with unique elements.
A function countmap() might be better as dedup() would be equivalent of countmap().keys(). But that isnt implemented yet.

5. Support for `&` expressions as key when performing [multi select hash](http://jmespath.org/specification.html#multiselect-hash).

6. Functions `zip`, `from_items` and `to_object` which are still being discussed upstream [here](https://github.com/jmespath/jmespath.site/pull/21).

7. Function `get` to dynamically get value from a key expressions.

8. `shuffle` function which takes in an array and randomly shuffles the elements of the array and returns it.

9. Custom functions: A layer on top of internal function caller of go-jmespath which allows the user of the library to add their own functions.

To use custom jmespath function inside a workflow the function must be registered with the library before the server is started itself. In any file in package `restapi` of your project, write your function:
```go
import (
	jmespath "github.com/jmespath/go-jmespath"
	"errors"
)

func multiply(input []jmespath.Value, executor *jmespath.Executor) (interface{}, error) {
	if len(input) != 2 {
		return nil, errors.New("Incorrect number of arguments in multiply")
	}
	for i := 0; i < 2; i++ {
		if !input[i].IsNumber() {
			return nil, errors.New("Only numbers should be sent to multiply")
		}
	}

	return input[0].Float() * input[1].Float(), nil
}
```

`input` contains the list of arguments passed to the function. `jmespath.Value` is a struct type which is a wrapper on top of `interface{}` and `reflect.Value` and has some helper functions to validate and convert argument types. Since the addition of this function is dynamic, all the arguments will need to be validated and converted inside the function. `len(input) != 2` asserts that the number of arguments is always 2. `input[i].IsNumber()` asserts that the argument is type number. `input[i].Float()` converts the input argument to `float64`.

The function should be registered before creating a compiler for an expression which uses the function. In go-codon we handle it by registering the function like:

```go
var _ = jmespath.RegisterFunction("multiply", multiply)
```
during variable declaration phase.

`go-codon` makes sure that all the jmespath expressions are compiled after this call. It does so by creating the compiler object in `init()`. So do not register your function in an `init()` function. After registering this function, `multiply` should be available for use in any `jmespath` expression in the project.