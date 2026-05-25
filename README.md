# Intern Project: Student Support Chat

Build a small support chat app where students can log in, start conversations, and a sales/support team can assign, reassign, and reply to those conversations.

## Target

- Level: Bachelor-level intern
- Duration: 1 week
- Goal: Prove they can build a useful full-stack feature with auth, CRUD, realtime updates, and a clean UI

## Stack

- Vite
- React
- TypeScript
- React Router
- TanStack Query
- shadcn/ui
- Tailwind CSS
- Cloudflare Workers
- Hono
- Supabase Auth
- Supabase Postgres
- Supabase Realtime

## Core Demo Flow

1. Student signs up or logs in.
2. Student starts a support chat.
3. Sales user sees the new unassigned conversation.
4. Sales user assigns it to themselves.
5. Sales user replies.
6. Student receives the reply in realtime.
7. Manager/admin reassigns the conversation to another sales user.
8. Conversation can be marked `open`, `pending`, or `closed`.

## Files

- [requirements.md](./requirements.md)
- [architecture.md](./architecture.md)
- [database.md](./database.md)
- [api.md](./api.md)
- [ui-wireframes.md](./ui-wireframes.md)
- [evaluation.md](./evaluation.md)

