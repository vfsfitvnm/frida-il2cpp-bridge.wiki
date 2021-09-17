## Overloads handling
There's not a nice way to handle overloading yet: methods get just renamed. \
Consider the following `System.String` methods:

```cs
// => Equals
System.Boolean Equals(System.Object obj);

// => Equals_
System.Boolean Equals(System.String value);

// => Equals__
System.Boolean Equals(System.String value, System.StringComparison comparisonType); 
```

Basically, an underscore is appended to the method name until no other methods have the same name.

## Dump parsing
The following Ghidra script parses the dumped methods (e.g. `Il2Cpp.perform(() => Il2Cpp.dump().methods().build())`) and renames the library functions.

```py
from ghidra.program.model.address import AddressFactory
from ghidra.program.model.symbol.SourceType import USER_DEFINED

addressFactory = getAddressFactory()

with open("/path/to/dump.ms", "r") as file:
    for line in file:
        function = getFunctionAt(addressFactory.getAddress(line[:10]))
        if function:
            function.setName(line[11:-1], USER_DEFINED)
```