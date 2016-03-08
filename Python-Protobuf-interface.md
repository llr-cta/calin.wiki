## Package ##

## Enumerations ##

An protobuf enumeration such as

```` protobuf
enum EnumType {
  UNKNOWN = 0,
  STARTED = 1,
  RUNNING = 2
};
````

will produce functions

```` python
var_bool = EnumType_IsValid(var_int)
var_string = EnumType_Name(var_int)
[var_bool, value] = EnumType_Parse(var_string)
````

which respectively:

- check whether an integer `var_int` represents a valid enumerated value,
- convert integer values to the stringified name of the enumerated value, and
- convert stringified names back to integer values.

Where `var_bool` is a Python boolean value (`True` or `False`), `var_int` is an Python integer variable and `var_string` is a Python string variable. In addition two package or class constants are defined giving the minimum and maximum integer values in the enum.

```` python
var_int = EnumType_MIN
var_int = EnumType_MAX
````

For the example given above we would have,

```` python
>>> print(EnumType_MIN)
0
>>> print(EnumType_MAX)
2
>>> print(EnumType_IsValid(1))
True
>>> print(EnumType_IsValid(3))
False
>>> print(EnumType_Name(1))
STARTED
>>> print(EnumType_Name(3))

>>> print(EnumType_Parse('RUNNING'))
[True, 2]
>>> print(EnumType_Parse('BLAHBLAHBLAH'))
[False, 0]
````

If an enum is defined within a *containing* message, rather than in the global space, these functions and constants are part of the containing message (i.e. they are class functions and class variables).

## Messages ##

Protobuf messages produce Python classes that wrap the underlying C++ code. Messages are all derived from the base class `google.Message` from which they inherit the following member functions:

```` python
m.CopyFrom(m_from)
m.MergeFrom(m_from)
var_int = m.SpaceUsed()

var_string = m.DebugString()
var_string = m.ShortDebugString()
var_string = m.GetTypeName()
m.Clear()
var_bool = m.IsInitialized()
var_int = m.ByteSize()
var_bool = m.ParseFromString(var_bytes)
var_bool = m.ParsePartialFromString(var_bytes)
var_bytes = m.SerializeAsString()
var_bytes = m.SerializePartialAsString()
````

The meanings of these functions can be deduced from the Google [Protobuf documentation site](https://developers.google.com/protocol-buffers/docs/reference/cpp/google.protobuf.message_lite).

### Message fields ###

#### Singular Numeric, String and Bytes Fields ####

Given a message `m`, a field such as 

    int32 f = 1;

will produce the following Python member functions to get, set and clear the field `f`:

    value = m.f()
    m.set_f(value)
    m.clear_f()

where `value` is a Python variable. This applies to protobuf types `bool`, `int32`, `uint32`, `int64`, `uint64`, `float`, `double`, `string` and `bytes`. Protobuf numeric types are converted to equivalent Python types, `string` to a Python UTF string and `byte` to Python byte string.

#### Singular Enum Fields ####

An enum field of type `EnumType`, such as

```` protobuf
EnumType e = 1;
````

produces Python member functions to get, set, and clear `e`,

```` python
var_int = m.e()
m.set_e(var_int)
m.clear_e()
````

In this case `var_int` is an integer type.

#### Singular Message Fields ####

As in the C++ implementation embedded message fields work differently to the data simple types above. They do not have traditional *setter* functions that take an Message as an input, but rather there is a mutable accessor that returns a proxy that can be use manipulate the sub-message.

Singular message fields such as:

```` protobuf
message SubMessageType {
  int32 i = 1;
}    
message MessageType {
  SubMessageType sm = 1;
}
````

the Python code for the `MessageType` class will have the following member functions:

```` python
bool has_sm()
var_proxy const_sm()
var_proxy mutable_sm()
var_proxy sm()
clear_sm()
````

where `var_proxy` is a Python *proxy* for the C++ instance of the SubMessageType. The function `has_sm()` can be used to test whether the field `sm` is set or not.
