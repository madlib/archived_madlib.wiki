Open for discussion
-------------------

- Do we optimize for readability in the code or for the generated documentation? For instance, do we use LaTeX formulas or rather ASCII art?


General
-------

- When in doubt, stick to the best practices of the language you are using.  E.g., Python gives the following advice for its docstrings: <http://www.python.org/dev/peps/pep-0257>


Example code in Python
----------------------

    import sys

    """@namespace doxygenExample
    One-line description of module/namespace, e.g., "Placebo module".

    Extensive description of module/namespace.

    @verbatim
    This will show as a separate paragraph in non-proportional font.
    No interpretation of markup will occur in verbatim blocks.
    @endverbatim

    Typing <tt>several words in typewrite font</tt> is also possible using HTML
    tags.

    Lists are easy and automatic:
    - First item
    - Second item

    Also:
    1. First item
    2. Second item

    For a complete reference of all doxygen commands, see: http://www.stack.nl/~dimitri/doxygen/commands.html
    The whole manual can be found at: http://www.stack.nl/~dimitri/doxygen/manual.html

    @internal
    These notes will only appear in the developer documentation. Add implementation notes here.
    @endinternal
    """

    def doNothing(ignored):
        """
        One-line description of function, e.g., "Do nothing."
        
        Extensive description of function.
        
        @param ignored Whatever is passed here, it will be ignored.
        @return Nothing, nada, rien, nichts.
        
        """
        
        return


Wish List
---------

- Automatically document aggregate functions in SQL. Hint: The return type has to inferred from the final function.
- Automatically document type definitions.
- Support for all PostgreSQL types.
