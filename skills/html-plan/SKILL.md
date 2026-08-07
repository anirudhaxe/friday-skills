---
name: html-plan
description: Create a thorough implementation plan in a single self-contained HTML file. Use when the user asks for implementation planning, architecture design, technical design documents, or wants to think through a feature before coding. Generates mockups, data flow diagrams, code snippets, and decision logs in a single easy-to-read HTML artifact.
---

# HTML Plan

Create a thorough implementation plan as a single self-contained HTML file. The plan must be comprehensive, scannable, and useful for both the developer implementing it and anyone reviewing it later.

## Output format

Write the output to a single `.html` file in the current working directory. Use a descriptive filename like `plan-{feature-name}.html`. The HTML must be fully self-contained (no external dependencies, CSS and JS inline). Create the output in dark mode (adjust colors of the elements like text etc if needed for good dark mode visibility).

## Structure

Every plan HTML **must** include these sections in order:

### 1. Header
- Title: `Implementation Plan: {Feature Name}`
- Status badge (draft / in-review / approved)
- Date and author context

### 2. Summary
- 2-3 sentence overview of what this plan covers
- Bullet list of key goals

### 3. Mockups / Visual Design
- Use HTML/CSS to create realistic-looking mockups of key screens or components
- Annotate mockups with callouts showing what changes where
- Show before/after states where useful
- For APIs or backend work, show request/response wireframes instead

### 4. Data Flow
Show how data moves through the system:
- Use CSS box diagrams with arrows (pure HTML/CSS, no SVG library needed)
- Label each step clearly
- Show: user action → event → handler → data layer → response → UI update
- Include error paths as dashed-line branches

### 5. Key Code Snippets
- Show 3-6 critical code snippets the implementer will need to reference
- Include: types/interfaces, core logic, edge-case handling
- Annotate important lines or patterns with inline notes
- Keep snippets focused — no more than ~40 lines each

### 6. Implementation Steps
Numbered, ordered steps in implementation order:
- Each step: what file to touch, what to change, any dependencies on prior steps
- Mark risky/complex steps with a warning icon

### 7. Open Questions / Decisions
- Bullet list of unresolved questions
- For each: the question, options considered, recommended choice, and what blocks on it
- Place this section at the very bottom of the HTML

## Style guidelines

- Use a clean, readable font stack (system-ui or similar)
- Color scheme: light background, dark text, one accent color for highlights
- Code blocks should use a monospace font with subtle background
- Use `max-width: 960px` centered container for readability
- Interactive: add collapsible sections for details that would otherwise cause scrolling fatigue
- Keep the file size reasonable — no large embedded images or heavy JS libraries
- Print-friendly: the plan should read well when printed to PDF

## After writing

End your response with: `Plan created: {filename}` — providing a relative path to the HTML file.
