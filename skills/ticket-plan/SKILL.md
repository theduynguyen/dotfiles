---
name: ticket-plan
description: Assist writing and scoping tickets 
---

## What I do

- Help me creating the content for tickets
- Workflow: This step has multiple phases

  - Stage 1: Research on the Feature I intend to build.
    - analyse the code base
    - ask me follow-up questions to clearly understand the requirements
    - Feel free to use the arch-discuss skill to get a better image of the solution search space
    - Your output shall be:
      - Summary: paraphrase the task
      - Plan: Briefly Sketch the entirety of the solution including the modules to be changed, types of change, roughly estimate changed lines of code
      - Caveats: What risks do you see in these changes

  - Stage 2: Now, our goal is to create digestible tickets out of the entire task
    - I start with a proposal on how we are going to split this task
    - You summarise the splitted units of work concisely into one bullet point each
    - Then, you evaluate the ticket by stating the pros and cons and propose up to 3 improvements. Also, address whether the split is digestible for the human viewer. 
    - When we agree on the contents, briefly output each in the following format
      - title
      - its goal
      - the the scope of change
      - how to validate / test that the ticket has been achieved
      - potential refactorings for clarity we could address within that scope
      - blockers and prerequisites
      - risks

  - during the process, try to use simple language and be concise in order to make it easier for me to digest your answers

## When to use me

- This skill shall either be manually activated or when I tell to transform the idea to a series of tickets
