/html-plan

- _Create a thorough implementation plan in a HTML file, be sure to make some mockups, show data flow and add important code snippets I might want to review. Make it easy to read and digest. Place any questions/decisions regarding the plan at the bottom of the HTML file. Provide a link to HTML file in the response of this prompt._

/html-pr-review

- _Help me review this PR by creating an HTML artifact that describes it. Render the actual diff with inline margin annotations, color-code findings by severity and whatever else might be needed to convey the concept well. Provide a link to HTML file in the response of this prompt._

/html-flow-explain

- Explain the flow/topic using using HTML artifact that describes it. Add a summary, depict the flow using box diagram, callstack walkthrough, key files, gotchas, render the code snippets where ever applicable. _Provide a link to HTML file in the response of this prompt._

/friday-1-create-data-structures

- This is step 1 of friday workflow. Add data structure’s (structs, db schema tables, types) if applicable for the given change/feature/plan. Add multiline comment on top of each code chunk added or modified:
  - Comment line 1: FRIDAY-WORKFLOW
  - Comment line 2: FRIDAY-DATA-STRUCTURE
  - Comment line 3: {short description of the change}

/friday-2-create-definitions

- This is step 2 of friday workflow. Create all function definition’s applicable for the given change/feature/plan. Treat frontent UI component functions also as definitions. Add multiline comment on top of each code chunk added or modified:
  - Comment line 1: FRIDAY-WORKFLOW
  - Comment line 2: FRIDAY-DEFINITION
  - Comment line 3: {short description of the definition}

/friday-3-create-todos

- This is step 3 of friday workflow. Create step by step logical todo’s from the FIRST LINE INSIDE all the definitions created in the previous step (marked with comment ‘FRIDAY-DEFINITION’ throughout the codebase). Add multiline comment for each todo:
  - Comment line 1: FRIDAY-WORKFLOW
  - Comment line 2: FRIDAY-TODO
  - Comment line 3: FRIDAY-TODO-STATUS: PENDING
  - Comment line 4: TODO 1: ….
  - Comment line 5: TODO 2: ….

/friday-4-implement-todos

- This is step 4 of friday workflow. Implement all the todo’s marked with comment: ‘FRIDAY-TODO-STATUS: PENDING’

  IMPORTANT: dont remove or change implementation of any todo which has whose status is either not specified or DONE

/friday-5-cleanup

- This is step 5 of friday workflow. Remove ALL the helper comments added in all previous steps. All are marked with ‘ FRIDAY-WORKFLOW’ at the top of each of them.
