# UI Wireframes

Use shadcn/ui components:

- `Button`
- `Card`
- `Input`
- `Textarea`
- `Badge`
- `Tabs`
- `Table`
- `Dialog`
- `Select`
- `ScrollArea`
- `Avatar`
- `DropdownMenu`
- `Sheet`

## Login

```txt
+--------------------------------------------------+
| Student Support Chat                             |
|--------------------------------------------------|
| Email                                            |
| [ student@example.com                         ]  |
| Password                                         |
| [ ********                                    ]  |
|                                                  |
| [ Login ]                         [ Sign up ]    |
+--------------------------------------------------+
```

## Student Inbox

```txt
+--------------------------------------------------------------------------------+
| Support Chat                                                [ New Conversation ] |
|--------------------------------------------------------------------------------|
| Tabs: [ Open ] [ Pending ] [ Closed ]                                           |
|                                                                                |
| +-----------------------------+  +--------------------------------------------+ |
| | My Conversations            |  | Selected Conversation                      | |
| |-----------------------------|  |--------------------------------------------| |
| | Admission question   Open   |  | Admission question                  Open  | |
| | Visa documents      Pending |  |                                            | |
| | Tuition fee         Closed  |  | Student: I need help choosing a program.  | |
| |                             |  | Sales: Can you share your target country? | |
| |                             |  |                                            | |
| |                             |  | [ Type a message...                    ] | |
| |                             |  |                              [ Send ]      | |
| +-----------------------------+  +--------------------------------------------+ |
+--------------------------------------------------------------------------------+
```

## Sales Inbox

```txt
+--------------------------------------------------------------------------------+
| Sales Inbox                           [ Unassigned ] [ Mine ] [ All: Manager ]   |
|--------------------------------------------------------------------------------|
| Filters: Status [ Open v ] Search [ admission                       ]           |
|                                                                                |
| +--------------------------------------+ +-------------------------------------+ |
| | Queue                                | | Conversation                        | |
| |--------------------------------------| |-------------------------------------| |
| | New student question    Unassigned   | | New student question          Open  | |
| | Visa question           Me           | | Owner: Unassigned                   | |
| | Dormitory               Aigerim      | |                                     | |
| |                                      | | [ Assign to me ] [ Reassign ]       | |
| |                                      | |                                     | |
| |                                      | | Student: Hello, I need help.        | |
| |                                      | | Team: Sure, we can help.            | |
| |                                      | |                                     | |
| |                                      | | [ Reply...                       ]  | |
| |                                      | |                         [ Send ]     | |
| +--------------------------------------+ +-------------------------------------+ |
+--------------------------------------------------------------------------------+
```

## New Conversation Dialog

```txt
+----------------------------------------------+
| New Conversation                             |
|----------------------------------------------|
| Subject                                      |
| [ Admission requirements                  ]  |
| Message                                      |
| [ Write your question...                  ]  |
| [                                          ] |
|                                              |
|                       [ Cancel ] [ Create ]  |
+----------------------------------------------+
```

## Manager Reassignment Dialog

```txt
+----------------------------------------------+
| Reassign Conversation                        |
|----------------------------------------------|
| Current owner: Aigerim                       |
| New owner                                    |
| [ Select sales user v                     ]  |
|                                              |
|                     [ Cancel ] [ Reassign ]  |
+----------------------------------------------+
```

