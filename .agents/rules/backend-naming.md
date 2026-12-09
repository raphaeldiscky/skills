# Backend naming: use the database's words, never the frontend's

**Backend names must match the database design and the backend's domain terms. Never name backend code after the
frontend.** Screens, labels and copy change freely; the backend changes only through a migration or a contract
change. A backend name borrowed from the UI goes stale with the next redesign, or forces a backend rename for a
copy edit.

- It covers every backend name: variables, fields, types, functions, files, queries, endpoint paths and query
  parameters, API request and response fields, and event and message payloads.
- Make it the easy thing first: where the stack supports it, generate the backend's types and queries from the
  schema (for example sqlc, jOOQ, or Prisma or Drizzle introspection), so names follow the database by
  construction. A project Opengrep rule can flag known frontend words in backend code. Each is a dependency:
  propose it.
- Take the name from the schema: the same words as the table or column, in each language's case convention.
  The column `organization_id` is `OrganizationID` in Go and `organizationId` in TypeScript and JSON, never
  `teamId` because the sidebar says "Team".
- Where the schema has no name yet, use the backend's established term (its code, ADRs, API spec or domain
  glossary), and name the new table or column with that term too.
- The frontend owns the translation: it maps backend names to its labels in frontend code (a view model, a
  formatter, i18n strings). Renaming something in the UI changes only frontend code and copy.
- A frontend task that needs a new backend concept names it in backend terms first, as part of the database
  design, and shows that name to the user with the design.
- If the database name itself is wrong, renaming it is a schema change: propose it and wait for approval. Don't
  hide the problem by giving the code a different name.
- Report existing backend names that use frontend terms. Rename internal ones in their own change. API fields,
  endpoints and events are contracts: ask first, then rename by expanding, migrating, then contracting.
