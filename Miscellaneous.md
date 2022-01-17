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

## Private things
This is just a spaghetti script that finds the differences among Unity [headers](https://github.com/nneonneo/Il2CppVersions):
```py
import os
import sys
from warnings import filterwarnings
filterwarnings("ignore")

import re
from pyastyle import format
from shutil import rmtree
from functools import cmp_to_key
from distutils.version import LooseVersion

def grep_struct(file, struct):
    with open(file, "r") as header:
        matches = re.findall(f"typedef struct {struct}\n\{{.*\}} {struct};", header.read(), re.DOTALL)
        
        if matches:
            return format(matches[0], '--style=allman')
        else:
            print(f"{struct} is missing in {file}")
            return None

src_folder = "./headers/"

dst_folder = "adjusted"

struct = sys.argv[1]

rmtree(f"./{dst_folder}/{struct}", ignore_errors=True)
os.makedirs(f"./{dst_folder}/{struct}")

values = [(file, grep_struct(src_folder + file, struct)) for file in sorted(os.listdir(src_folder), key=cmp_to_key(lambda f1, f2: LooseVersion(f1)._cmp(LooseVersion(f2)))) if file.endswith('.h')]

first_file = None
last_file = None
last_def = None

for (file, typedef) in values:
    if typedef == None:
        continue
    
    if last_file == None:
        first_file = file
        last_file = file
        last_def = typedef
        with open(f"./{dst_folder}/{struct}/{file}", "w") as file:
            file.write(typedef)
        
    if typedef != last_def:
        #os.rename(f"./{struct}/{first_file}", f"./{struct}/{first_file}-{last_file}")
        with open(f"./{dst_folder}/{struct}/{file}", "w") as file:
            file.write(typedef)
    
    last_file = file
    last_def = typedef

```