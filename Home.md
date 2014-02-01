WootzJs is a C# to Javascript cross-compiler.  You write your code in C#, and the result is
Javascript that can be run in any browser (or other host).  It's built on top of [Microsoft Roslyn](http://msdn.microsoft.com/en-us/vstudio/roslyn.aspx), which handles the complex process of converting your C# code into syntax trees with symbol information.

The design is focused on facilitating [single-page applications](http://en.wikipedia.org/wiki/Single-page_application).  While it is possible to build standard web sites where each URL resolves to a different page, you will be fighting WootzJs in order to achieve this.   The goal is to produce a single `.js` file for the entire site (or at least for every "sub site").  To a large extent, it is far simpler to bind HTML elements to your C# code than vice-versa.  That being said, any metaphor is workable.

* [Getting Started](Getting-Started)