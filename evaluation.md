# Evaluation

## Required To Pass

- App runs locally from README instructions.
- Supabase Auth login/signup works.
- Student can create a conversation.
- Student and sales user can exchange messages.
- Messages update in realtime or near realtime.
- Sales user can assign an unassigned conversation to themselves.
- Manager can reassign a conversation.
- Status changes work.
- UI is usable and built with shadcn/ui.
- Data persists in Supabase Postgres.

## Strong Submission

- Clean TypeScript types.
- Sensible database schema.
- TanStack Query used for API state.
- Auth state is handled cleanly.
- Loading, empty, and error states are visible.
- Realtime subscriptions are cleaned up correctly.
- Role permissions are enforced on the backend, not only hidden in the UI.

## Suggested Scoring

| Area | Points |
| --- | ---: |
| Auth and roles | 15 |
| Conversation CRUD | 20 |
| Assignment/reassignment | 15 |
| Realtime messages | 20 |
| UI quality | 15 |
| Code organization | 10 |
| README/setup | 5 |

Total: 100

