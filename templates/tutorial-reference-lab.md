---
tags:
  - Lab
  - <LEVEL>
  - <TOPIC>
---

<!--
TEMPLATE: Tutorial Reference lab
See templates/README.md for how to use this file.

Replace every <PLACEHOLDER>. Delete HTML comments (like this one) and any
optional block you don't need before publishing.

Path variable used below (see README "Relative links"):
  <TUTORIAL_PATH>  relative path from this page to the tutorials folder,
                   for example ../../../containers

HOW TUTORIAL LINKS WORK
Links to tutorials go in ONE table at the top of the lab ("Tutorial
references"), one row per main tutorial page with the concepts it covers.
Do not link tutorial sections or steps in each step of the lab.

HOW A STEP IS WRITTEN
Every step starts with a GOAL and ends with a CHECK. In between, choose one
pattern depending on what the tutorials cover:

  A. Covered           -> Goal and Check only (add a Hint for what to change).
  B. Partly or not     -> Hint for what is covered, then the command with an
     covered              explanation (the "assisted" pattern).
  C. Manual step       -> No Hint and no command.
-->

# <TOPIC> Lab: Tutorial Reference

<span class="lab-badge"><MINUTES> min</span> <span class="lab-badge"><LEVEL></span>

<ONE_SENTENCE_LAB_SUMMARY: what the learner will build, run or deploy.>

This lab uses a **tutorial reference** format. Each step gives you a goal. **You build the command yourself** by adapting the examples in the tutorials below to this lab. When the tutorials don't cover something, the step gives you the command and explains what it does.

## Tutorial references

| Tutorial | Concepts it covers |
| --- | --- |
| [<TUTORIAL_TITLE>](<TUTORIAL_PATH>/<TUTORIAL_FILE>.md) | <CONCEPTS_THIS_LAB_USES, comma separated> |
| [<TUTORIAL_TITLE>](<TUTORIAL_PATH>/<TUTORIAL_FILE>.md) | <CONCEPTS_THIS_LAB_USES, comma separated> |

!!! tip "Keep the tutorials open"
    Open the [<TUTORIAL_TITLE>](<TUTORIAL_PATH>/<TUTORIAL_FILE>.md) in a second tab before you start. <ONE_SENTENCE_ON_HOW_TUTORIAL_EXAMPLES_DIFFER_FROM_THIS_LAB, for example: "This lab uses `greeting` where the tutorial uses `my-web-app`.">

## Prerequisites

- <PREREQUISITE_1>
- <PREREQUISITE_2>

## Part 1: <PART_TITLE>

<!--
PATTERN A: the tutorials cover the command.
Write the goal and the check. Add a Hint only if the learner must change
something from the tutorial's example. Do not include the command.
-->

1. <GOAL: what the learner must achieve, written as an instruction. Do not include the command.>
    - **Hint:** <OPTIONAL: what to change from the tutorial's example, for example "Use `-e` to set a variable".>
    - **Check:** <OBSERVABLE_RESULT the learner can verify, for example output text or state.>

<!--
PATTERN B: the tutorials do NOT cover the command, or cover only part of it.
This is the "assisted" pattern: give the command and explain it, so the
learner understands what they are running. Use it for the missing part only.

Include, in this order:
  1. Hint line: what the tutorials cover and what they don't.
  2. The command in a code block.
  3. An explanation. Use a "Part | What it does" table when the command has
     two or more parts to explain. Use one or two sentences when it has one.
  4. Expected output, if the learner can't tell from the Check whether the
     command worked. Omit it when the Check already says what to look for.
  5. Check.
-->

2. <GOAL>
    - **Hint:** the tutorials show <WHAT_IS_COVERED>. They don't cover <WHAT_IS_MISSING>, so use this command:

    ```bash
    <COMMAND>
    ```

    | Part | What it does |
    | --- | --- |
    | `<COMMAND_OR_SUBCOMMAND>` | <WHAT_IT_DOES> |
    | `<FLAG_OR_ARGUMENT>` | <WHAT_IT_DOES> |

    ```text title="Expected output"
    <EXAMPLE_OUTPUT>
    ```

    - **Check:** <OBSERVABLE_RESULT>

<!--
PATTERN B, shorter form: one flag missing from a covered command.
Use this when the learner only needs one extra piece.
-->

3. <GOAL>
    - **Hint:** the tutorials don't cover <WHAT_IS_MISSING>, so add this flag: `<FLAG>`
    - **Check:** <OBSERVABLE_RESULT>

<!--
PATTERN C: manual step (for example a click in a web console).
Leave out Hint. Keep Check if there is something to verify.
-->

4. <GOAL>
    - **Check:** <OBSERVABLE_RESULT>

## Part 2: <PART_TITLE>

<!--
FILES THE LEARNER MUST CREATE (assisted pattern).
Give the file, then explain it line by line or instruction by instruction.
Include a source file from the repo with the snippet syntax, so the page and
the file never drift apart:
-->

### Create <FILE_OR_RESOURCE_NAME>

<ONE_SENTENCE_ON_WHAT_THE_FILE_IS_FOR.>

```<LANG> title="<FILENAME>"
--8<-- "<PATH_FROM_REPO_ROOT_TO_FILE>"
```

<!--
Explain each instruction, key, or flag that the tutorials don't already cover.
Delete bullets for items the tutorials already explain.
-->

- `<INSTRUCTION_OR_KEY>` <WHAT_IT_DOES>
- `<INSTRUCTION_OR_KEY>` <WHAT_IT_DOES>

<!-- Optional: one paragraph on the concept the file demonstrates. -->

5. <GOAL>
    - **Check:** <OBSERVABLE_RESULT>

<!-- Repeat Parts and steps. Keep step numbers continuous across Parts. -->

<!--
OPTIONAL: tip and warning blocks. Put a tip before the steps it affects, and a
warning where a failure is likely. Both blocks can contain commands that the
tutorials don't cover, for example:

!!! tip "<TITLE>"
    <TEXT>

!!! warning "<TITLE>"
    <TEXT>

    ```bash
    <COMMAND>
    ```
-->

## Cleanup

<GOAL: what to remove or keep.>

<WHAT_TO_KEEP_FOR_THE_NEXT_LAB, with a link, or delete this line.>

## What you learned

- [x] <LEARNING_OUTCOME_1>
- [x] <LEARNING_OUTCOME_2>
- [x] <LEARNING_OUTCOME_3>
