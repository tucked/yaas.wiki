# Development Considerations
Implement in Python 2 with interoperability with Python 3 in mind.
* Use `from __future__ import absolute_import` before any imports.
* Use `from __future__ import print_function` and `print()` instead of `print`.
* Use `.items()` instead of `.iteritems()`.