
## Message fields ##

### Singular Numeric, String and Bytes Fields ###

Given a message `m`, a field such as 

    int32 f = 1;

will produce the following Python member functions to get, set and clear the field `f`, where `value` is a Python variable:

    value = m.f()
    m.set_f(value)
    m.clear_f()

This works for protobuf types `int32`, `uint32`, `int64`, `uint64`, `float`, `double`, `string` and `bytes`. Protobuf numeric types are converted to equivalent Python types, `string` to Python UTF strings and `byte` to Python byte strings.

### Singular String Fields ###

Given a message `m`, a field such as 

    string f = 1;

will produce the following Python member functions to get, set and clear the field `f`, where `value` is a Python string variable:

    value = m.f()
    m.set_f(value)
    m.clear_f()


### Singular Bytes Fields ###

### Singular Enum Fields ###

### Singular Embedded Message Fields ###

