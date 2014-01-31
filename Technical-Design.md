WootzJs is built using [Roslyn](http://msdn.microsoft.com/en-us/vstudio/roslyn.aspx), Microsoft's managed compiler that represents the future of the C# compiler.  This means we get to enjoy an always up-to-date parser that performs what is by far the most difficult task for creating a C# to Javascript cross-compiler -- converting a C# project into a fully symbolicated suite of syntax trees.  

###Transformation###
The transformation process is multiphase.  

1. All methods with `yield` statements are compiled into iterator classes that implement `IEnumerable` and `IEnumerator` (and their generic versions if that's what the method returns).  This is implemented using a state machine roughly similar to the output of the normal C# compiler.

2. All expressions that instantiate new anonymous types are discovered.  Their (distinct) types are compiled into Javascript.

3. Each type in the assembly is compiled using a visitor that knows how to convert every (applicable) C# syntax type into Javascript.

###Javascript Composition###

Each C# project is compiled into a single output .js file.  The file is composed of several key parts:

* Strict Mode - The first line of the file is always:

        "use strict";

    Strict mode makes errors easier to reason about, if for no other reason than that you never want `this` to spontaneously be the `window` object.
