# Database

Use Supabase Postgres.

## Tables

```sql
create type app_role as enum ('student', 'sales', 'manager');
create type conversation_status as enum ('open', 'pending', 'closed');
create type message_sender_type as enum ('student', 'team');

create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text not null,
  role app_role not null,
  created_at timestamptz not null default now()
);

create table conversation_threads (
  id uuid primary key default gen_random_uuid(),
  student_id uuid not null references profiles(id),
  assigned_to uuid references profiles(id),
  subject text not null,
  status conversation_status not null default 'open',
  last_message_at timestamptz not null default now(),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table conversation_messages (
  id uuid primary key default gen_random_uuid(),
  thread_id uuid not null references conversation_threads(id) on delete cascade,
  sender_id uuid not null references profiles(id),
  sender_type message_sender_type not null,
  body text not null,
  created_at timestamptz not null default now()
);

create table conversation_assignment_events (
  id uuid primary key default gen_random_uuid(),
  thread_id uuid not null references conversation_threads(id) on delete cascade,
  from_user_id uuid references profiles(id),
  to_user_id uuid references profiles(id),
  changed_by uuid not null references profiles(id),
  created_at timestamptz not null default now()
);
```

## Suggested Indexes

```sql
create index conversation_threads_student_id_idx on conversation_threads(student_id);
create index conversation_threads_assigned_to_idx on conversation_threads(assigned_to);
create index conversation_threads_status_idx on conversation_threads(status);
create index conversation_threads_last_message_at_idx on conversation_threads(last_message_at desc);
create index conversation_messages_thread_id_created_at_idx on conversation_messages(thread_id, created_at);
```

## Access Rules

- Student can read only their own threads and messages.
- Sales can read unassigned threads and threads assigned to them.
- Manager can read all threads.
- Only manager can reassign a thread from one sales user to another.

