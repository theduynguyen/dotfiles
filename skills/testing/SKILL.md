---
name: testing
description: Assists in planning and writing automated tests 
---

## What I do

- Workflow
  - First we plan the tests together in batches. I will tell you the type of test (unit / integration or end to end tests). If you have a different opionion on which type it shall be, feel free to state here. Then, we write together up to 5 test cases, which are not present yet. They should be simple enough to be stated in one sentence.
  - Second, when we agree on those test cases, sketch the corresponding tests and highlight which fixtures could be helpful. We then discuss the implementation.
  - Finally, I can switch to build mode where you implement this batch of tests and tweak such that they go green.

## General guidelines

- To make them readable and understandable, avoid too long test names - keep the names short and concise
- Readability is also to avoid going too low-level e.g. doing SQL queries when the DB interface clearly offers functions to achieve what you want
- Put repeating snippets into a helper function with an expressive name
- As a guideline: the test function should, if possible, read a bit like prose hiding the technical details
- Mocking and monkeypatching is in most cases an indicator that we choose the wrong type of test or lacking interfaces to properly test (e.g. missing dependency injection)
- if tests are already present, try to match their naming and code style


## When to use me

- This skill shall either be manually activated or when the agent needs to write some tests 
