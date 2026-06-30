---
name: friday-1-create-data-structures
description: Step 1 of the Friday workflow. Create or modify data structures (structs, types, DB schemas, interfaces) needed for a given change, feature, or plan. Use only when explicitly told to execute Step 1 of the Friday workflow or when following a Friday workflow plan that starts with data structure creation.
---

# Friday Step 1: Create / Modify Data Structures

This is the first step in the Friday workflow. Before any logic is written, define the data shapes that will underpin the implementation.

## When to use

- User explicitly says "Friday step 1" or "friday-1"
- User says "start Friday workflow" or "run Friday plan"
- User provides a plan/feature description and asks to begin with data structures

Do **not** use this skill for standalone data structure work outside the Friday workflow.

## Workflow

### 1. Understand the scope

- Read the plan, feature description, or PR to identify every entity/type/table needed
- Look at existing data structures in the codebase for consistency
- Identify: new structs/types, modified existing structures, DB migrations

### 2. For each structure, add the Friday comment block

Every code chunk added or modified **must** be preceded by a multiline comment:

```
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DATA-STRUCTURE
 * {short description of the change}
 */
```

### 3. Types of data structures to create

Depending on the project, create whichever are applicable:

- **Go structs** — with JSON/DB tags matching conventions
- **TypeScript types/interfaces** — using the project's existing style (interface vs type, generics, etc.)
- **DB schema** — SQL migrations, Prisma schema, Drizzle schema, etc.
- **Protobuf / Thrift / IDL definitions**
- **GraphQL types** — type definitions for schema
- **Zod / Yup / Joi validation schemas**
- **Enum / constant definitions**
- **Frontend state shapes** — Redux slices, Zustand stores, React context types

### 4. Naming and placement

- Follow existing codebase conventions for naming and file placement
- Place new types close to where they are used — co-located with the feature module, not in a central types file unless the project convention demands it
- If a project uses a dedicated types directory, add there

### 5. Review

- Verify all referenced types exist (imports are valid)
- Verify field types match the feature requirements
- Check that nullable/optional fields are correctly marked

## Example

Given a plan to add "team management with invite codes":

```typescript
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DATA-STRUCTURE
 * Team entity for multi-tenant organization support
 */
export interface Team {
  id: string;
  name: string;
  slug: string;
  ownerId: string;
  createdAt: Date;
  updatedAt: Date;
}

/*
 * FRIDAY-WORKFLOW
 * FRIDAY-DATA-STRUCTURE
 * Invite code for team membership with expiration
 */
export interface TeamInvite {
  id: string;
  teamId: string;
  code: string;
  expiresAt: Date;
  maxUses: number;
  currentUses: number;
  createdAt: Date;
}
```

## After completing

Summarize what structures were created/modified with file paths. Do not move to Step 2 unless instructed.
