## Package ##

## Enumerations ##

An protobuf enumeration such as

    enum EnumType {
      UNKNOWN = 0,
      STARTED = 1,
      RUNNING = 2
    };

will produce functions

    bool = EnumType_IsValid(value)
    string = EnumType_Name(value)
    [bool, value] = EnumType_Parse(string)

which respectively:

- check whether an integer value represents a valid enumerated value,
- convert integer values to the stringified name of the enumerated value, and
- convert stringified names back to integer values.

Where `bool` is a Python boolean value (`True` or `False`), `value` is an Python integer variable and `string` is a Python string variable. In addition two package or class constants are defined giving the minimum and maximum integer values in the enum.

    EnumType_MIN
    EnumType_MAX

For the example given above we would have,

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

If an enum is defined within a *containing* message, rather than in the global space, these functions and constants are part of the containing message (i.e. they are class functions and class variables).

## Messages ##

Protobuf messages produce Python classes that wrap the underlying C++ code. Messages are all derived from the base class `google.Message` from which they inherit the following member functions:

    m.CopyFrom(m_from)
    m.MergeFrom(m_from)
    m.SpaceUsed()

    string = m.DebugString()
    string = m.ShortDebugString()
    string = m.GetTypeName()
    m.Clear()
    bool = m.IsInitialized()
    value = m.ByteSize()

    bool = m.ParseFromString(bytes)
    bool = m.ParsePartialFromString(bytes)
    bytes = m.SerializeAsString()
    bytes = m.SerializePartialAsString()

The meanings of these functions can be deduced from the Google [Protobuf documentation site](https://developers.google.com/protocol-buffers/docs/reference/cpp/google.protobuf.message_lite).

## Message fields ##

### Singular Numeric, String and Bytes Fields ###

Given a message `m`, a field such as 

    int32 f = 1;

will produce the following Python member functions to get, set and clear the field `f`:

    value = m.f()
    m.set_f(value)
    m.clear_f()

where `value` is a Python variable. This applies to protobuf types `bool`, `int32`, `uint32`, `int64`, `uint64`, `float`, `double`, `string` and `bytes`. Protobuf numeric types are converted to equivalent Python types, `string` to a Python UTF string and `byte` to Python byte string.

### Singular Enum Fields ###

An enum field of type `EnumType`, such as

    EnumType e = 1;

produces Python member functions to get, set, and clear `f`,

    value = m.f()
    m.set_f(value)
    m.clear_f()

In this case value will be an integer type.

### Singular Embedded Message Fields ###
