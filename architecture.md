# Architecture

## Frontend

Use Vite + React as a single-page app.

Suggested structure:

```txt
src/
  app/
    router.tsx
    queryClient.ts
  components/
    layout/
    ui/
  features/
    auth/
    conversations/
    dashboard/
  lib/
    apiClient.ts
    supabaseClient.ts
    realtime.ts
  pages/
    LoginPage.tsx
    StudentInboxPage.tsx
    SalesInboxPage.tsx
    ConversationPage.tsx
    ManagerQueuePage.tsx
```

## Backend

Use Cloudflare Workers + Hono for API routes.

Suggested structure:

```txt
worker/
  src/
    index.ts
    middleware/
      auth.ts
    routes/
      conversations.ts
      messages.ts
      users.ts
    services/
      conversationsService.ts
      messagesService.ts
    lib/
      supabaseAdmin.ts
```

## Auth Model

Use Supabase Auth for login/signup.

Store app role in a `profiles` table:

- `student`
- `sales`
- `manager`

The Worker should verify the Supabase JWT and load the user profile before allowing protected routes.

## Realtime Model

Use Supabase Realtime subscriptions for:

- new messages
- conversation status changes
- assignment changes

The frontend can subscribe by conversation ID when viewing a thread.

For inbox pages, subscribe to conversation changes and refresh the TanStack Query cache.

