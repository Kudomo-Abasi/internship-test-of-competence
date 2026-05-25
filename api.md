# API

Base URL:

```txt
/api
```

All protected requests should include:

```txt
Authorization: Bearer <supabase_access_token>
```

## Auth/Profile

```txt
GET /me
```

Returns the current profile.

## Conversations

```txt
GET /conversations
```

Query params:

- `status`
- `assignedTo`
- `q`

Role behavior:

- Student: returns own conversations.
- Sales: returns unassigned and assigned-to-self conversations.
- Manager: returns all conversations.

```txt
POST /conversations
```

Student creates a new conversation.

Body:

```json
{
  "subject": "Question about admission",
  "message": "I need help choosing a university."
}
```

```txt
GET /conversations/:threadId
```

Returns thread details and messages.

```txt
PATCH /conversations/:threadId/status
```

Body:

```json
{
  "status": "pending"
}
```

```txt
PATCH /conversations/:threadId/assign
```

Body:

```json
{
  "assignedTo": "user_uuid"
}
```

Sales can assign an unassigned thread to themselves.

Manager can assign/reassign to any sales user.

## Messages

```txt
POST /conversations/:threadId/messages
```

Body:

```json
{
  "body": "Thanks, we will help you with that."
}
```

## Realtime Channels

Subscribe to:

```txt
conversation_messages:thread_id=eq.<threadId>
conversation_threads:id=eq.<threadId>
```

Inbox pages may subscribe to `conversation_threads` and invalidate list queries.

