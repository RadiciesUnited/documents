# Radicies United code docs
## file header
```c
/* <file name> - last modified date
 * <file brief>
 *  Understood by: <initial or most prominent contributor>
 *
 * License: <license SPDX ID>
 * <copyright notice>
 *
 * <file-level markings>
 */
```
* update during merging of changes
## function header
```c
/*
 * <function brief>
 *
 * <param 1>: <param 1 brief>
 * <param 2>: <param 2 brief>
 * ...
 * returns: <what it returns or "nothing">
 * error states: <what it does on error or "none">
 *
 * <function-level markings>
 */
```
## markings
* always refers to the following code
    - scope is hinted at by what kind of comment it's in
* `NOTE` is useful information
* `SAFETY` is a note relating to safety
    - required on all Rust unsafe blocks
* `WARNING` is a non-obvious fact that may cause errors
* `ASSUMPTION` is a known assumption
* `HACK` is a benign corner cut
* `HACK HACK` is a mild corner cut
     - may cause a performance or style error
* `HACK HACK HACK` is a severe corner cut
    - may cause a functionality error
* `BUG` is a known functionality error
* `TODO` is deferred work