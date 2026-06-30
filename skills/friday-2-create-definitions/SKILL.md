---
name: friday-2-create-definitions
description: Step 2 of the Friday workflow. Create all function definitions (function signatures, method stubs, React component declarations) for a given change, feature, or plan — without implementing the bodies. Treat frontend UI component functions as definitions too. Use only when explicitly told to execute Step 2 of the Friday workflow.
---

# Friday Step 2: Create Function / Component Definitions

This is the second step in the Friday workflow. After data structures are defined (Step 1), create the full set of function and component signatures that will be implemented in Step 4. **No implementation logic** is written in this step — only signatures, parameters, return types, and JSDoc/TSDoc comments.

## When to use

- User explicitly says "Friday step 2" or "friday-2"
- Following a Friday workflow where Step 1 is already complete
- User provides a plan and asks to create definitions

Do **not** use this skill for standalone function definitions outside the Friday workflow.

## Workflow

### 1. Gather context

- Read the data structures created in Step 1
- Read the feature plan or description
- Identify every function, method, handler, and component needed

### 2. For each definition, add the Friday comment block

Every code chunk added or modified **must** be preceded by a multiline comment:

```
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DEFINITION
 * {short description of the definition}
 */
```

### 3. What counts as a "definition"

Create definitions for **all** of these that apply:

- **Backend functions** — exported function signatures with params and return types
- **API handlers** — route handlers, controller methods, middleware signatures
- **Service methods** — class methods with full signatures
- **React/UI components** — component function declarations with props interface and JSDoc
- **Custom hooks** — hook function signatures with param/return types
- **Utility functions** — helper function signatures
- **Event handlers** — callback type signatures
- **Test stubs** — test file structure with describe/it blocks (no assertions yet)

### 4. What to include in each definition

- Complete type annotations for all parameters
- Return type
- TSDoc/JSDoc comment describing what it does (not how — that comes in Step 4)
- `@throws` / `@error` annotations if applicable
- `async` keyword if the function will be async
- For React components: the Props interface, the component function signature with proper typing
- For hooks: input params, return value interface

### 5. What NOT to include

- No implementation logic, algorithms, or business rules
- No database queries, API calls, or side effects
- No JSX beyond the component shell (return null or a placeholder)
- No test assertions

### 6. Placement

- Create files alongside existing code following the project's conventions
- If the project uses barrel exports, add exports
- If the function belongs in an existing file, add the definition there
- If the function warrants a new file, create it

## Example

```typescript
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DEFINITION
 * Service function to create a team with invite code generation
 */
export async function createTeam(
  params: CreateTeamParams,
  options?: { generateInvite?: boolean }
): Promise<Team>;
```

```tsx
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DEFINITION
 * Team settings page component with member management
 */
interface TeamSettingsPageProps {
  teamId: string;
  initialData?: Team;
}

export function TeamSettingsPage({
  teamId,
  initialData,
}: TeamSettingsPageProps): JSX.Element;
```

## After completing

Summarize what definitions were created/modified with file paths. Do not move to Step 3 unless instructed.
