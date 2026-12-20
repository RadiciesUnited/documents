# Radicies United semantic guidelines
## Units of code organization
* `project`: developed together
* `branch`: a stream of commits in a project
    - basically a timeline
* `commit`: one point in time in a branch
* `tree`: a collection of files, it can be at a commit
* `src directory`: sources for one executable or linkable file
    - it's a directory named `src`
    - an executable has exactly one entry point, in the `entry` file of the `misc` domain
* `domain`: a collection of source files working closely together
    - represented by directories in `src`
    - may also be called a `subsystem`
* `file`: a singular source file on disk
    - encapsulates private (`static` in C) variables
    - a block of code that can be described without the word "and"
        - (or umbrella terms, broad shit, you get it)

## Ordering
* Function ordering:
    - Dependency ordering(leaves first, roots last)
    - Alphabetical ordering(for mutual recursion and tie breaking)

* switch/match case ordering
    - Functional ordering(by shadowing)
    - Case ordering(for equivalently ranked cases)
        - Numbers ordered numerically
        - strings, variables and constants ordered alphabetically
        - complex types ordered lexicographically
        - if the language allows dynamic typing, group by types alphabetically