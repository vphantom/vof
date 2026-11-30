# CONTRIBUTING

## Communication

- All our documentation, comments and symbol names are in English.

## Coding Style

- Design principles: KISS, YAGNI, DRY, Fail Fast, Postel's law
- Naming conventions:
  - The more local the scope, the shorter the symbols (i.e. single-letter variable names inside a 5-line function)
  - The more global the scope, the more obvious the symbols (i.e. a full verb-noun combo for a public API method)
- Dependencies: kept to standard libraries, use ubiquitous add-ons as necessary
- Use code formatting tools for languages where they are available

## Priorities

From most to least important:

1. Correctness
2. Readability
3. Performance
4. Feature completeness

## Automated Assistance

We welcome coding assistants as brainstorm and code review partners, but not for "vibe coding".  Always:

1. Clarify requirements: prompt the LLM to ask questions to avoid assumptions
2. Brainstorm potential solutions back and forth
3. Select the best solution
4. Master every single line you commit under your name!

## Git

All commits must reference GitHub issue number(s).

### Commit Messages

Summarize the work done and always refer to GitHub issue(s) involved, in 50 to 72 characters, like "OCaml: fix float16 decoding (#1234 #2345)"  See history for examples.  Exceptionally, a blank line and further details in Markdown may follow, wrapped to 72 characters.
