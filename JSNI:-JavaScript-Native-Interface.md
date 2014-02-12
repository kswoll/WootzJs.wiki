Occasionally you may have need to have stricter control of some of the cross-compilation process.  In particular, there are various Javascript constructs that are not expressible in C#.  Using a helper class called `Jsni` (located in `System.Runtime.WootzJs`) it is possible to generate Javascript code that would otherwise be impossible using just normal C# syntax.  These helpers are grouped into the following kinds:

* **Syntax Helper**: An expression type has no analog in C#.  Examples include `delete`, `for..in`, `.apply()`, `.call()`, `arguments`, regex literals, etc.
* **Javascript Overrides**: The expression type exists in Javascript, but the syntax has been co-opted to represent the vagaries of the expression type in terms of C#.  For example, `new` usually calls the generated `$ctor` constructor on the prototype  A Javascript override will allow you to use the same syntax but have it expressed as though you were writing Javascript.  For the case of `new`, that means you can generate a naked `new Foo(...)` expression for any expression type representing `Foo`.
* **Global Functions**: Javascript allows global functions; C# does not.  Therefore, some global functions such as `parseInt` are accessible here.  While these native Javascript implementations of global functions are available to you, they are generally surfaced elsewhere in the BCL.  For example, `parseInt` is how `int.Parse` is implemented.  For obvious portability reasons, you should use the BCL version whenever possilble, as it makes it more likely your C# code can be used elsewhere.

####Syntax Helpers####

* `Jsni.regex(pattern[, suffix])`: This allows you to create a Javascript regular expression literal.  The result of invoking this method will be the javascript `/pattern` (or `/pattern/suffix`).  
* `Jsni.reference(stringliteral)`: Used to reference any arbitary Javascript identifier.  The specified identifier is compiled directly into Javascript as an identifier.  The specified string MUST be a C# string-literal as the reference must be determined at compile-time.  If the expression is not a string literal, the build will fail.

####Javascript Overrides####

* `Jsni.new(expression)`: Normally when you `new` a class in C#, it will go through several hops, assuming it to be a C# class with a constructor.  Using `Jsni.new` you can simply generate Javascript that will apply the `new` operator to any 'ol expression.  The result of `Jsni.new(Jsni.reference("Date"))` would be `new Date()`.

####Global Functions####

* `Jsni.parseInt(integerString)`: Standin for the parseInt() global Javascript function.
* `Jsni.parseFloat(floatString)`: Standin for the parseFloat() global Javascript function.
* `Jsni.isNaN(number)`: Standin for the isNan() global Javascript function.
