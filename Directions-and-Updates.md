The Py-Web-Tool follows the idea of Knuth's Web tool to combine source and publication-ready markup. There's a Tangle and a Weave mode. 

The idea of "any markup language" is partially implemented through a series of subclasses that handle some common aspects of the markup.

Currently, it's Python 2.+ with a `from __future__ import print_function` and explicit references to `object` in class definitions.

Some changes:

1. Add a section to create `.nojekyll` and `index.html` pages. It's part of "Additional Files" section. The tangler can create these and GitHub *should* honor them. See issue #1. 

2. Correct all code blocks to be purely Python 3. Also. Replace my old idiosyncratic spacing with proper black-style spacing so the resulting `.py` files have a respectable pylint score.

3. Correct the various locations the version number is placed to clearly say "3.1" everywhere. Note that this kind of various substitution doesn't work out will with `@d version @{3.1@}` and `@<version@>` because there's a bias toward "code block" and the resulting overheads when weaving.  A improvement is to put a `version` or `release` variable into the global context so `@{version@}` or `@{release@}` works.