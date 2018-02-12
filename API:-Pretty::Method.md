`Pretty::Method` invokes crystal methods by string.

## `call(name : String)`

This invokes method represented by given string and returns the result `T` if the method exists.
Otherwise, it raises `Pretty::Method::NotFound`.

```crystal
method = Pretty::Method(String).new("UserName")
method.call("underscore") # => "user_name"
method.call("upcase")     # raises Pretty::Method::NotFound
```

Although `String#upcase` exists, it raises `NotFound`.
Because `Pretty::Method` currently supports only following methods.
1. **public methods**
2. **no arguments** (include optional)
3. **no blocks**
4. **defined in the class not in ancestors**

## `call?(name : String)`

This is same as `call` except it returns `nil` rather than raising errors when method doesn't exist.

```crystal
method = Pretty::Method(Array(Int32)).new([1,2])
method.call?("size")   # => 2
method.call?("upcase") # => nil
```


