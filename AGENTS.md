# Commands
- Type check: pnpm exec tsc --noEmit
- After schema changes: pnpm db:generate, then pnpm db:migrate

# Rules
- Check permissions in the server action, never only in the UI.
- Use teamMembers.role for team permissions, not users.role.
- Wrap signed-in form actions in validatedActionWithUser.
- Limit every team query by teamId.
- Form values arrive as strings, so convert numbers in the Zod schema.
- Log team changes with logActivity.
- Never read or commit .env.
- Change only what the task needs. Ask before adding packages.