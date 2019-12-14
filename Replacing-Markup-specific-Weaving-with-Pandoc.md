Replacing the weave with Pandoc changes the core output in a fundamental way.

Rather than emit text, the Weaver builds an AST. There are two follow-on processes:
- The AST is serialized in form that pandoc can use it. 
- The AST is used to emit default RST for folks who want "simple" documentation. 

In a sense, the Tangler could *also* build an AST. The nuance here is that Python's AST historically didn't seem to properly emit code from the AST. A project like https://pypi.org/project/ast-decompiler/ may be useful for emitting Python code from the Tangler.

Dependencies
------------

The project would become dependent on Python libraries that support Pandoc.  The following is a list of possible libraries and pros/cons of using them:

* pypandoc
  builds ast from native pandoc and other formats
* panflute
  helps builds custom filters (like perhaps for .w files) for pandoc in python
