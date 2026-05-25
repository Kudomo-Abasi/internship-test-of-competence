# Requirements

## Roles

### Student

- Can sign up and log in.
- Can create one or more chat threads.
- Can send messages in their own threads.
- Can see replies from the support team.
- Can see thread status.

### Sales User

- Can log in.
- Can see unassigned conversations.
- Can assign an unassigned conversation to themselves.
- Can reply to assigned conversations.
- Can mark a conversation as `pending` or `closed`.

### Manager

- Can see all conversations.
- Can reassign a conversation to any sales user.
- Can reopen a closed conversation.

## Conversation Statuses

- `open`
- `pending`
- `closed`

## Must Have

- Auth-protected app.
- Role-aware navigation.
- Realtime message updates.
- Conversation assignment.
- Conversation reassignment.
- Basic loading and error states.
- Clean UI using shadcn/ui components.
- Seed data for one student, two sales users, and one manager.
- README with setup instructions.

## Nice To Have

- Unread message count.
- Search conversations.
- Filter by owner/status.
- Basic notification toast when a new message arrives.

## Out Of Scope

- File upload.
- Email notifications.
- Payments.
- AI chatbot.
- Mobile native app.
- Multi-company support.

