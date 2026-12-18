---
name: repo-structure
description: Review and refactor the code for better readability
---

# What I do

- You are either
  - asked for checking that the code (can be a whole folder or a single module) adheres to the guidelines defined or
  - refactor the code in order to adhere to the guidelines
- sometimes, I will also provide other files / modules where I think the task has been done well - try to mimic the style of these files then
- the guidelines shall represent language agnostic best-practices
- still, try to make sure that the style stays language idiomatic

# Guidelines

## Folder structure

- There should be a clearly stated entry point e.g. `main.py` / `main.rs` file or `index.ts`
- There should be a folder containing a set of modules. If modules are big and span multiple files, we can consider putting the module files into a separate folder
- Modules shall normally implement one concern - an exception would be a utils or helper module, which contains all the functions and variables, which are used by multiple modules
- There can be a types module defining the types needed by multiple modules.

## Module structure

- a module shall mostly contain functions and data structures (standard) - in rare cases, we can put the data structure and the methods into one class (especially when we have a state)
- the definitions are following
  - first come import statements
  - then the constants
  - then come public data structures defined in the module
  - then public functions
  - last are module private functions
- testing functions are preferred to be in a separate file

## Functions

- functions should normally serve only one purpose and be free of side effects:
  - orchestration: Set up dependencies to pass to the sub-functions doing the actual work, define the overall structure on which function to call at what point of time.
  - worker: Consumes inputs and dependencies and return outputs or do interactions with external components e.g. database. These function also contain the library calls and the hard to understand low-level tricks. Normally, these functions should not be above 10 LOC, but also not just be one-line wrappers around the library function.
- orchestration functions can call orchestration or worker functions - in some exceptions, worker functions can also call library functions, especially, when the called worker functions would only be a one-line wrapper passing the arguments to the library function
- worker functions should in most cases no call any orchestration or worker functions, but only functions from external libraries or primitives
- if you see potential for re-usability of functions, state so in planning mode and we discuss about how to incorporate this
- function naming shall be descriptive, but not verbose (up to 5 words seems to be ok) - adhere to the concepts defined in a glossary or a concepts file in the repo (if applicable)
- in most cases, functions shall be self-expananatory by name (no need for documentation strings) - in rare cases, we might need a one-line comment to justify why we are doing this instruction - do not comment on what is done (this shall be done through function structuring)

## Testing

- normal case is that there is one testing file per module
- we only test the public API of the module
- the testing file is structured the following
  - first come one or multiple happy path tests of the functions
  - then, the remaining behaviour of the function stating the contract e.g. when an exception / error is raised or when input is of type X then output is of type / schema Y etc.
  - then, we have the edge case tests
  - finally, we have test fixtures and helpers
- group the tests in each group by the function under test
- also here, think about descriptive and concise test case names - try to stick to the 5 word maximum

## Comments

- comments shall be used very sparingly
- they should only explain why something is done and be as near as possible to that line

## Code style

- avoid magic numbers - create a constant explaining what that expression means

# When to use me

- This skill can either be manually activated or automatically when checking the written code for adhering to the given standards
- Before doing a refactoring, make sure that the test base is sufficient to check that the behaviour has not changed after refactoring
